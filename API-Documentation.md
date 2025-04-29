**Purpose:** 
This section documents the external AI API used for dream interpretation and the Firebase Cloud Functions that power backend operations. It includes endpoints, request/response formats, and authentication details.

**API Endpoints**

- AI Dream Interpretation API

    **Purpose:** Sends user dream text to the AI for interpretation and pattern recognition.
    Request Format: 
```json
{
  "user_id": "uid001",
  "dream_text": "I was flying over a city..."
}
```
   Response Format: 
```json
{
  "summary": "You may be seeking freedom.",
  "symbols": ["flying", "city"],
  "patterns": ["recurring themes of escape"]
}
```
**Firebase Cloud Functions** 

-sendPushNotificationsTrigger

   **Trigger:** Firestore schedule (15 min before bedtime/wakeup)  
   **Purpose:** Sends push notifications reminding users to log dreams or prepare for sleep.  
   **Request/Response:** Internal trigger, no external request/response needed.

-addFcmToken

   Trigger: HTTPS Callable Function
   Purpose: Adds or updates the FCM token for a user.
   Request Format: 
```json
{
  "user_id": "uid001",
  "fcm_token": "fcm_example_token"
}
```
   Response Format:
```json
{
  "status": "success"
}
```
- scheduleNotifications

   Trigger: Firestore write (when user updates bedtime/wakeup)
   Purpose: Calculates the correct notification times in the user's timezone.
   Request/Response: Internal trigger, adjusts scheduling data.

**Authentication**

   Firebase Authentication handles user login and registration.
   AI API uses an API key for secure communication.
