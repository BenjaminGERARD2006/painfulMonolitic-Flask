# GameHub — Understanding the system

10 questions to test your understanding of the data flow and architecture.
Work through them in order: read the code first, then run the app, then try to break things.

---

## How to investigate

You will need three things:

**1. Read the source code**
Start with `models.py` (the schema), then `seed.py` (the data), then `app.py` (the logic).
Many questions are answered entirely by reading carefully.

**2. Run the app and interact with it**
Use the UI at `http://localhost:5000` or send requests with curl or Postman.
Observe what actually happens — don't just reason about it.

```bash
# Example: log an activity for nova (id=1) on Hollow Knight (id=1)
curl -X POST http://localhost:5000/activities \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "game_id": 1, "action": "started"}'
```

**3. Query the database directly**
Open `gamehub.db` with a SQLite tool and inspect the actual rows.

```bash
sqlite3 gamehub.db
.tables
SELECT COUNT(*) FROM notifications;
SELECT * FROM notifications WHERE user_id = 1;
```

Or use a GUI: **DB Browser for SQLite** (free, recommended).

---

## Suggested approach

| Phase | Questions | What you are doing |
|-------|-----------|-------------------|
| Read first | 1, 4, 8, 10 | Understand the code before touching anything |
| Then run it | 3, 6, 9    | Observe actual behaviour                     |
| Then break it | 2, 5, 7  | Try things, hit walls, reason about why      |

---

## Questions

**1.** When a user logs a new activity, how many database tables are written to?
List them and explain why each one is affected.
Two tables are written to:

activities — stores the activity itself
notifications — stores one notification per friend/follower

When a user logs an activity, the app first creates the activity row, then fans out notifications to connected users.

**2.** You call `DELETE FROM users WHERE id = 3` directly in SQLite.
What happens, and why? What would you need to do instead?
The delete fails because of foreign key constraints.

Other tables still reference that user:

activities
notifications
friends
user_games

SQLite blocks deleting a parent row while child rows still exist.

You must delete dependent rows first, then delete the user.

**3.** User `nova` changes her username to `nova_2`.
She then checks her friends' notification feeds.
What do they see — the old name or the new one? Why?
Friends see:

the old username inside the notification message text
the new username in live profile/joined user data

This happens because the notification message is stored permanently when created, while usernames are fetched live from the users table later

**4.** Trace the full journey of a `POST /activities` request.
Starting from the HTTP call, list every operation that happens before the response is returned.
Flow of POST /activities:

1.HTTP request reaches Flask route
2.JSON body is parsed
3.SQLite connection opens
4.Activity row inserted
5.Transaction committed
6.Newly created activity fetched
7.User information fetched
8.Game information fetched
9.Friend list fetched
10.One notification created per friend
11.Notifications committed
12.Connection closed
13.HTTP response returned

**5.** `pixel_queen` opts out of activity tracking.
A teammate adds an `opted_out` boolean column to the `users` table and updates the `POST /activities` API route to check it.
Is the feature fully implemented? What did they miss?
No, the feature is incomplete.

They only updated one API route.

The notification/activity logic is duplicated elsewhere (the web UI route), so users can still generate notifications through another code path.

The real issue is duplicated business logic.

**6.** How many rows are created in the database when `nova` logs one activity, given the current seed data?
Show your working.
nova logging one activity creates:

1 row in activities
3 rows in notifications

Total: 4 rows

Because the seed data gives nova three friends, and each friend receives a notification

**7.** You need to delete `maya_r`.
In what order must you delete rows across the tables, and why does the order matter?
Correct deletion order:

notifications
activities
user_games
friends
user

Order matters because foreign keys require child rows to be removed before parent rows.

**8.** The `notifications` table has a foreign key pointing to `activities`.
What happens if you try to delete an activity that has notifications attached to it?
The delete fails with a foreign key constraint error.

notifications references activities, so SQLite prevents deleting an activity that still has notifications attached.

**9.** A bug is found in the game catalog — wrong genre for one game.
You fix it and restart the app to ship the change.
What else just went down, and for how long?
Restarting the app takes down the whole monolith temporarily.

That means:

API
notifications
activity tracking
frontend
authentication

all become unavailable during the restart/deploy window.

The downtime lasts as long as the application restart takes.

**10.** A teammate says: *"let's just move the notification logic into its own function in `app.py`"*.
Does that solve the problem described in Task 4?
What is the actual architectural issue?
No.

Moving the notification logic into another function only improves code organization and reduces duplication. It does not fix the architectural problem.

The real issue is that:

activity creation
notification generation
database writes
business rules

are all tightly coupled inside the same synchronous Flask request.

The system is still a monolith where one request directly handles multiple responsibilities.

Because of this:

notification failures can affect activity creation
notifications cannot scale independently
every feature change touches the core app
the request does too much work
deployment/restarts affect everything together

The actual architectural issue is tight coupling between services/responsibilities.

A better design would separate activity creation from notification delivery using:

events
queues
background workers
pub/sub architecture

So the activity system would emit an event like:

“user logged activity”

and a separate notification service would react to it independently.
