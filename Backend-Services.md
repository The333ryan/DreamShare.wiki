## Backend Services 

**Purpose:** This section details the configuration and usage of the backend services integrated into DreamShare. It covers authentication, cloud functions, database security, analytics, A/B testing, remote configuration, and messaging.

**Authentication**
    **Service:** Firebase Authentication  
    **Methods Supported:** Email/Password, Google Sign-In  
    **Usage:** Handles user login, registration, and session management.  
Integrated with Firestore for storing additional user data (bedtime, wakeup time, timezone, etc.).


**Cloud Functions**

    sendPushNotificationsTrigger: Sends bedtime and wakeup notifications 15 minutes prior to the user’s schedule.
Triggered by a Firestore schedule.  
    **addFcmToken:** HTTPS Callable Function. Stores or updates the user’s FCM token for push notifications.
    **scheduleNotifications:** Triggered when a user updates their bedtime or wakeup time in Firestore. Calculates notification times based on the user’s timezone.


**Database Security**  
    **Service:** Firestore Security Rules  
    **Usage:** Restricts access to user-specific data.   
    **Example rule:**
```python
match /users/{userId} {
  allow read, write: if request.auth.uid == userId;
}
```
Ensures that users can only access or modify their own dreams, comments, and profile data.

**Metrics / Analytics**  
    **Service:** Firebase Analytics  
    **Usage:** Tracks key HEART framework metrics such as dream logging, sharing, and notification engagement. Provides data visualizations and reports for improving user experience.
