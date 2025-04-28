Welcome to the DreamShare wiki!

# What is DreamShare?

**Description:** DreamShare is an app that aims to help people remember their dreams, get feedback on them to gain insights into themselves through the use of AI interpretation of the dreams. It also allows users to share their dreams with other users, and comment on others dreams!

**Purpose:** Often times people forget their dreams, which we believe to be powerful insights into a persons mental well being. Through our app, people will be able to learn more about themselves and how they are feeling, and also share funny or wild dreams with others to try and find others with similar experiences.

## Main Features
- Dream Logging to recall dreams days after they happened
- AI Interpretation of dreams to give insights into the meaning of the dream
- Share dreams with other users and comment on others
- Personalized bedtime and wakeup notifications to encourage consistent journaling
- Mood and reflection tracking before sleep to provide context for dream entries

## Technologies
- Frontend: Flutter / FlutterFlow for cross-platform mobile development
- Backend:
     Firebase Authentication (email/password, social logins)
     Firestore (dream storage, user profiles, comments, AI interpretations)
     Firebase Cloud Functions (scheduling notifications, push messaging)
     Firebase Messaging (push notifications)
     Firebase Remote Config (A/B testing, dynamic UI updates)
     Firebase Analytics (user engagement and behavior trackin
- AI Integration: External AI API for dream interpretation and pattern recognition
- Development Tools: GitHub (version control), Figma (UI/UX design), Firebase Test Lab (multi-device testing)

##Architecture
**Purpose:** This section provides an overview of DreamShare’s system architecture, detailing the structure and components of both the frontend and backend. It illustrates how different services interact to deliver a seamless user experience.
- Frontend Architecture
    Built using Flutter and FlutterFlow for cross-platform mobile development (iOS & Android).
    UI components are structured around pages (Onboarding, Dream Journal,     Dream Feed, Notifications, Profile).

-Custom Functions:
    formatTimeToHHmm for displaying user time preferences.
-Custom Actions:
     pickTime (DateTime picker).
     userTimezone (retrieves the user's local timezone using the flutter_timezone package).

- Backend Architecture

     - Firebase Authentication: Handles user login and registration (email/password, Google).
     - Firestore Database: Stores user profiles, dream entries, comments, AI interpretations.
     - Firebase Cloud Functions:
     - sendPushNotificationsTrigger: Sends notifications 15 minutes before bedtime/wakeup time.
    - addFcmToken: Stores FCM tokens for messaging.
    - scheduleNotifications: Calculates notification times based on user settings and timezones.
     - Firebase Messaging: Delivers push notifications for reminders and community engagement.
     - Firebase Remote Config: Controls A/B testing parameters and adjusts UI dynamically without app redeployment.
     - AI API: External service analyzes dream text and returns pattern recognition or interpretations.