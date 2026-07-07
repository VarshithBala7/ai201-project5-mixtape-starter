# Mixtape Bug Hunt — Submission

## AI Usage

I used AI assistance at a few points during codebase navigation and 
debugging. When I shared a service file and asked for help finding the 
bug, the AI pointed out suspicious code (e.g. the unused join in 
search_songs(), the day-of-week condition in update_listening_streak(), 
the missing notification call in rate_song()), but I verified each 
diagnosis myself by re-reading the relevant function and confirming it 
against the model definitions and the reported bug behavior before 
treating it as the actual root cause. I also used AI help to draft the 
initial structure of my codebase map after sharing README.md and 
models.py. One useful correction happened during testing: an early 
flask shell test script for the streak fix had a timing mismatch that 
made a working fix look broken, and I had to work through the test logic 
again before trusting the result.

## Codebase Map

### Main Files
- `app.py` — Flask app factory and database setup.
- `models.py` — SQLAlchemy models: User, Tag, Song, ListeningEvent, Rating, 
  Playlist, Notification, plus three association tables: `friendships` 
  (symmetric many-to-many between users), `song_tags` (many-to-many song/tag), 
  and `playlist_entries` (many-to-many playlist/song, with extra columns: 
  `position`, `added_by`, `added_at` — songs in a playlist have an explicit 
  order, not just insertion order).
- `routes/` — one file per resource: `songs.py`, `playlists.py`, `users.py`, 
  `feed.py`. Routes parse requests and delegate to services; no business 
  logic lives in the routes layer.
- `services/` — business logic layer, one file per concern: 
  `streak_service.py`, `feed_service.py`, `search_service.py`, 
  `notification_service.py`, `playlist_service.py`. Each of the 5 known 
  bugs lives in exactly one of these files.
- `tests/` — existing tests for streaks, search, and playlists 
  (`test_streaks.py`, `test_search.py`, `test_playlists.py`). No existing 
  tests for feed or notifications.

### Data Flow — a friend interacts with a shared song

**Adding to playlist (working):** `POST /playlists/<id>/songs` in 
`routes/playlists.py` calls `notification_service.add_to_playlist()`. That 
function fetches the Song, User, and Playlist, appends the song to 
`playlist.songs` if it isn't already present, commits, then — if the adder 
isn't the song's original sharer — calls `create_notification()` to notify 
the sharer with a message like "{adder} added your song '{title}' to the 
playlist '{name}'."

**Rating a song (fixed, Issue #4):** `POST /songs/<id>/rate` in 
`routes/songs.py` calls `notification_service.rate_song()`. That function 
validates the score is between 1 and 5, fetches the Song and User, creates 
or updates a Rating row (there's no separate "already rated" check that 
blocks re-rating — it updates the existing row via a unique constraint on 
`user_id` + `song_id`), and commits. Originally it never called 
`create_notification()`, so the rating was persisted correctly and visible 
on the song, but no notification was ever generated for the song's 
original sharer. This has been fixed to mirror `add_to_playlist()`'s 
pattern — see the RCA entry below.

### Patterns Noticed
- Routes never contain business logic directly; every route immediately 
  delegates to a function in `services/`.
- The `User` model stores streak state as two scalar fields 
  (`listening_streak` int, `last_listened_at` datetime) rather than a log 
  of listen dates — streak continuity has to be inferred by comparing 
  `last_listened_at` to "now" each time a listen event occurs, rather than 
  counted from a history table. This is a likely source of boundary-
  condition bugs around day/week transitions.
- `Playlist.songs` and `Song.tags` both use `secondary=` many-to-many 
  relationships with `lazy="subquery"`, but neither declares an explicit 
  `order_by`. For `playlist_entries`, which has a `position` column 
  specifically meant to preserve insertion order, the absence of an 
  `order_by` on the relationship is a notable gap worth checking if 
  Issue #5 is tackled next.
- Functions that should be structurally parallel (`add_to_playlist()` and 
  `rate_song()` both mutate data and are expected to notify the original 
  sharer) were not actually kept in sync — one had the notification step, 
  the other didn't. This suggests the codebase doesn't enforce a shared 
  pattern for "notify the sharer after an interaction."

## Root Cause Analysis Entries

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:**
Used `flask shell` to set a test user's `listening_streak` to 12 and 
`last_listened_at` to exactly one day before a simulated Sunday date (built 
by computing the next Sunday from the real current date, so the test would 
work regardless of what day it actually was when I ran it). Called 
`update_listening_streak()` with that simulated Sunday as `now` and 
confirmed the streak reset to 1 instead of incrementing to 13 — reproducing 
kenji's report of losing his streak specifically on Sundays.

**How I found the root cause:**
Opened `services/streak_service.py` and read `update_listening_streak()` 
top to bottom. The function has three branches based on `days_since_last`: 
0 (no change), 1 (increment), and anything else (reset to 1). The increment 
branch stood out: `elif days_since_last == 1 and today.weekday() != 6:` — 
an added day-of-week condition on what should be a pure day-gap check. 
Confirmed via Python's documented `datetime.weekday()` behavior 
(Monday=0 ... Sunday=6) that `!= 6` excludes Sundays specifically, matching 
kenji's report exactly.

**The root cause:**
The increment condition in `update_listening_streak()` checked 
`days_since_last == 1 and today.weekday() != 6`. The second clause had no 
logical justification — whether a listen is "consecutive" only depends on 
the gap between `last_listened_at` and `now`, not on which day of the week 
`now` falls on. Because `weekday() == 6` corresponds to Sunday, any user 
who listened on a Sunday after listening the day before (Saturday) failed 
this condition, fell through to the `else` branch, and had their streak 
reset to 1 — even though exactly one day had passed, which is the 
definition of a valid consecutive-day listen.

**My fix and side-effect check:**
Changed the condition to `elif days_since_last == 1:`, removing the 
day-of-week clause entirely, so the increment branch depends only on the 
actual day gap. Re-ran the simulated-Sunday test after the fix and 
confirmed the streak now correctly increments to 13 instead of resetting. 
Verified the `days_since_last == 0` (same-day, no change) and 
`days_since_last > 1` (gap, reset to 1) branches were untouched and still 
behave correctly.

### Issue #3 — The same song keeps showing up twice in search

**How I reproduced it:**
Called `GET /songs/search?q=Anthem` against the seeded data before making 
any changes and observed that a song with multiple tags appeared multiple 
times in the results (once per associated tag), while songs with fewer 
tags appeared fewer times.

**How I found the root cause:**
Opened `services/search_service.py` and read `search_songs()`. The query 
performs `.outerjoin(song_tags, Song.id == song_tags.c.song_id)` but the 
subsequent `.filter()` only references `Song.title` and `Song.artist` — 
`song_tags` is never used in the filter condition at all. Recognizing that 
`song_tags` is a many-to-many association table (confirmed in `models.py`), 
I traced what a join like this produces: one result row per matching row 
in the joined table, not one row per `Song`. This meant a song's row count 
in the results would scale with its number of tags, which directly matches 
simone's report of a 3-tag song appearing 3 times while other songs 
appeared once.

**The root cause:**
`search_songs()` joins `Song` to the `song_tags` many-to-many association 
table via `.outerjoin()`, but never uses that join in the filter and never 
deduplicates the resulting rows. Because each song can have multiple rows 
in `song_tags` (one per tag), the join produces one result row per 
song-tag pairing rather than one row per song. A song with 3 tags 
generates 3 identical `Song` rows in the query result; a song with 0 tags 
generates exactly 1 (preserved by the outer join). The duplicates are not 
visually different because they are literally the same underlying `Song` 
row, repeated once for each tag association.

**My fix and side-effect check:**
Added `.distinct()` to the query chain before `.all()`, which collapses 
duplicate `Song` rows back to one per song without changing the filter 
logic or removing the join. Re-ran the search and confirmed songs with 0, 
1, and multiple tags all now return exactly one result each. Confirmed 
`get_song()` and other callers of `Song` were unaffected since the fix is 
scoped entirely to `search_songs()`.

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:**
Used `flask shell` to call `rate_song()` directly with a rater who was not 
the song's original sharer, then queried `Notification` for the sharer's 
user ID. The rating was saved correctly (visible on the song), but the 
notification list contained no entry for it — confirming aaliya's report.

**How I found the root cause:**
Traced the call chain from the README's documented example: 
`POST /songs/<id>/rate` → `routes/songs.py` → `notification_service.rate_song()`. 
Opened `notification_service.py` and compared `rate_song()` against the 
working `add_to_playlist()` function, since both are meant to notify the 
song's original sharer after an interaction. `add_to_playlist()` ends with 
a conditional call to `create_notification()`; `rate_song()` ended with 
`db.session.commit()` and a `return` — no notification call anywhere in 
the function.

**The root cause:**
`rate_song()` in `services/notification_service.py` created or updated a 
`Rating` row and committed it, but never called `create_notification()`. 
This was a missing step, not a conditional bug — there was no code path in 
`rate_song()`, correct or otherwise, that generated a notification. The 
working `add_to_playlist()` function in the same file demonstrates the 
intended pattern (create/update the underlying record, then conditionally 
notify the original sharer if they aren't the one performing the action) — 
`rate_song()` implemented the first half of that pattern but not the 
second.

**My fix and side-effect check:**
Added a `create_notification()` call at the end of `rate_song()`, mirroring 
the sharer check used in `add_to_playlist()` (only notify if 
`song.shared_by != user_id`, so users don't get notified for rating their 
own songs). Re-ran the flask shell test after the fix and confirmed the 
sharer's notification list now includes both the playlist-add and rating 
notifications, e.g.: `["darius added your song 'Midnight Drive' to the 
playlist 'Late Night Vibes'.", "darius rated your song 'Midnight Drive' 5 
stars."]`. Verified the existing `add_to_playlist()` notification flow 
still works unchanged.

## git log --oneline

Commit history on the bugfix/mixtape branch shows 3 separate fix: commits, 
one per bug: "fix: add missing notification call in rate_song()", 
"fix: deduplicate search results caused by many-to-many tag join", and 
"fix: remove erroneous Sunday exclusion in streak increment logic". 
(Screenshot attached separately in Course Portal submission.)