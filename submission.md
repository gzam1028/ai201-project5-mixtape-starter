AI usage:Claude
What i asked for: Help understanding the overall structure of the app before touching any bugs, like waht models.py defines, what each route file does, and how routes relates to services.
What it gave me: A walkthrough of models.py, explaining uniqueConstraint, association tables, and files like routes/songs.py line by line.

AI used: Claude
What i asked for: A way to reproduce the bug without going through the HTTP API, since I couldn't naturally hit a real Sunday during testing, I wanted a way to simulate the exact 1-day gap directly against the function itself.
What it gave me:Claude wrote a standalone Python script (run via the venv, using app.app_context(), without touching Flask/HTTP at all) that called update_listening_streak directly with hand-built datetime objects, a Saturday last_listened_at and a Sunday now, to isolate the function from the rest of the app. 




Starting with models.py, we have 7 classes
User, that represents the variables that all users would have and need, like id, username, listening streak, email, etc

Tag, which has your id and name

Song, which has the variables of id, title, artist, and all variables that a song would need.

ListeningEvent is for when a user begins to play a song, like when listened to, etc

Rating, the USER rates the SONG with a SCORE at a certain TIME.
    inside rating, there is a uniqueContraint that must make a given user can have at most one rating row for a given song. If it was rated again, the database would reject it. Possibly the reason for the crash for the notifications?

Playlist, which was created by a USER at a certain TIME, and is potentially collaborative.

Notification, where a USER recievs a notification with information at a certain time.

playlist_entries is an association table that has position, added_by, added_at, so it can support orering and track who added which song, which makes them collaborative rather than a regular list.

Friendships association table allows you to have Friends on the platform, and joins them on a table.

song_tags table makes it so each song has an id, with many different tags, and all tags can be put to as many songs, many-to-many.

Routes/

songs.py
    Search reads a parameter, that calls search_songs(query), and returns 400 if missing query

    get_song_detail(song_id) from the <song_id> , it calls the get_song function from search_service.py. If it raises a ValueError, its turned into 404

    Rate(song_id) reads the json of the POST request, validates they exist, then calls rate_song from notification_service.py, or else calls 400 error.
        bit strange that rating logic is inside notification
    
    listen(song_id), that reads the json, validates,then calls the record_listening_event from streak_services.py

    all of these parse the input, validate the presence, call the logic function, and then catch errors.

from here, i figured that the problem #4 lives inside notification_service.py. 

notification_service.py

    add_to_playlist records that a user added a song to a playlist, and notifys the song's sharer. This has a special section towards the end of this function that calls create_notification and makes a notification.

    rate_song saves a users rating for a song. It takes the user_ID, song_ID, and the score.
        seeming missing the notification section, which could be the core of the bug. 
            i took the basis of the notification inside add_to_playlist and added it to rate_song to give notifications.

RCA Entry #1
1) Issue #4: notified when a friend adds a song to playlist but not when they rate it
2) How it was reproduced: rated "Midnight Drive" as darius (not the sharer nova), checked novas notifications before (1, unrelated) and after (still 1, missing rating notification).
3) How i found it: My path was routes/songs.py-> notification_service.rate_song-> compared against add_to_playlist. The absence of create_notification call contrasted with its presence in the sibling function.
4) The root cause: Rate_song saves the rating record, but never calls create_notification, so no notification row is ever created for the song's original sharer when someone rates their song.
5) Fix and side effect: I added the If/Create_notification block. I verified via API testing that rating a song as a different user (darius rating nova's song) now produces a new notification with the correct sende, song title, and score in the body. I also verified that rating your own songs does not self-notify. Nova rating her own song 'Still Waters' left her notification count unchanged at 2.


RCA Entry #2
1) Issue #2: Friends listening now shows people from yesterday
2) How it was reproduced: Check darius's feed, since nova his friend has a listening event from 2 hours ago. Nova's event shows up in darius's 'Listening now' feed, right alongside simone's event from 21:58:41, nearly 2 horus apart, yet both presented as 'currently listening'.
3) How it was found: Off the bat, using the open issues, i opened feed_service.py, found get_friends_listening_now, noticed the recent_threshold = timedelta(hours=24) constant at the top of the file and connected it to the seed data's own comments stating events "within the past 30 minutes" should count as listening now.
4) The root cause: RECENT_THRESHOLD was set to 24 hours, so any listening event from up to a full day ago passed the listeningEvent.listened_at >= cutoff filter and was included in the "listening now" results, even though the feature is meant to represent live/real-time activity, not "sometime in the last day".
5) Fix and side effect check - I changed RECENT_THRESHOLD to timedelta(minutes=30). This narrows the window to match the intended boundary. The previously-broken sale event (Nova's ~2 hour old event) no longer shows up. I also verified the positive boundary case: after creating a fresh listening event for sione, it immediately appeared in darius's listening now feed. I additionally checked get_activity_feed, which doesn't use RECENT_THRESHOLD at all, and confirmed it still returns older events unaffected by this change.

RCA Entry #3
1) Issue #1: Listening streak keeps resetting
2) How it was reproduced: I isolated update_listening_streak directly in a python script (not through the HTTP API). Simulating a user with last_listened_at on Saturday, July 4, 2026 and calling the function with now set to Sunday, July 5, 2026 — a clean 1-day gap. The streak dropped from 5 to 1 instead of incrementing to 6.
3) How I found the root cause: I read update_listening_streak's docstring (which states the rule: "if the user listened yesterday, increment"), then found the actual elif condition included an extra clause not mentioned anywhere in that rule: and today.weekday() != 6. The mismatch between the intent pointed me to the root cause.
4) Root cause:.weekday()== 6 means sunday, and when !=6 clause correctly detected 1-day gap, it fell through to the else branch and reset to 1 whenever today was a sunday.
5) I removed "and today.weekday() !=6", leaving the increment condition as just days_since_last==1. This restores the documented rule because it no longer resets when its sunday. I verified, Sunday case now correctly increments, non-sunday case still works, same-day case still returns unchanged, and 3-day gap still resets to 1.

