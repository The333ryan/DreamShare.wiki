**Purpose:**
This section outlines the structure of DreamShare’s Firestore database, including collections, documents, fields, and data types. It also provides a visual schema and JSON schema examples to aid developers in understanding and expanding the database.

**Collections and Documents**

**Each document represents a registered user**

- Fields:

    uid (String): User ID
    email (String)
    display_name (String)
    profile_picture (String)
    bedtime (String)
    wakeup_time (String)
    timezone (String)
    created_at (Timestamp)
    fcm_token (String)

**Each document represents a dream entry.**

-Fields:

    dream_id (String): Unique ID
    user_id (Reference): Linked to users
    dream_text (String)
    mood_before_sleep (String)
    reflection (String)
    timestamp (Timestamp)
    shared (Boolean)

**Each document represents a comment on a dream.**
-Fields:

    comment_id (String)
    dream_id (Reference): Linked to dreams
    user_id (Reference): Linked to users
    comment_text (String)
    timestamp (Timestamp)

**JSON Schema Example (dreams document)**
```json
{
  "dream_id": "abc123",
  "user_id": "users/uid001",
  "dream_text": "I was flying over a city...",
  "mood_before_sleep": "anxious",
  "reflection": "Long day at work",
  "timestamp": "2025-04-27T07:32:00Z",
  "ai_interpretation": {
    "summary": "You may be seeking freedom.",
    "symbols": ["flying", "city"],
    "patterns": ["recurring themes of escape"]
  },
  "shared": true
}
```