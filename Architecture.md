**Purpose:**  This section provides an overview of DreamShare’s system architecture, detailing the structure and components of both the frontend and backend. It illustrates how different services interact to deliver a seamless user experience.
- **Frontend Architecture:**
    Built using Flutter and FlutterFlow for cross-platform mobile development (iOS & Android).
    UI components are structured around pages (Onboarding, Dream Journal,     Dream Feed, Notifications, Profile).

- **Custom Functions:**
    formatTimeToHHmm for displaying user time preferences.
- **Custom Actions:**
     pickTime (DateTime picker).
     userTimezone (retrieves the user's local timezone using the flutter_timezone package).

- **Backend Architecture:**

     - Firebase Authentication: Handles user login and registration (email/password, Google).
     - Firestore Database: Stores user profiles, dream entries, comments, AI interpretations.
     - Firebase Cloud Functions:
     - sendPushNotificationsTrigger: Sends notifications 15 minutes before bedtime/wakeup time.
    - addFcmToken: Stores FCM tokens for messaging.
    - scheduleNotifications: Calculates notification times based on user settings and timezones.
     - Firebase Messaging: Delivers push notifications for reminders and community engagement.
     - Firebase Remote Config: Controls A/B testing parameters and adjusts UI dynamically without app redeployment.
     - AI API: External service analyzes dream text and returns pattern recognition or interpretations.

