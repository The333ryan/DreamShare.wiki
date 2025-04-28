Welcome to the DreamShare wiki!

# What is DreamShare?

** Description: ** DreamShare is an app that aims to help people remember their dreams, get feedback on them to gain insights into themselves through the use of AI interpretation of the dreams. It also allows users to share their dreams with other users, and comment on others dreams!

** Purpose: **
Often times people forget their dreams, which we believe to be powerful insights into a persons mental well being. Through our app, people will be able to learn more about themselves and how they are feeling, and also share funny or wild dreams with others to try and find others with similar experiences.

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

## Architecture

** Purpose: **  This section provides an overview of DreamShare’s system architecture, detailing the structure and components of both the frontend and backend. It illustrates how different services interact to deliver a seamless user experience.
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

## UX Flow 
** Purpose: ** This section describes the user experience flow within DreamShare, outlining the navigation structure, user interactions, and how users transition between screens.
** App Screen Flow ** 

- Onboarding
    New users set up their profile, enter wakeup/bedtime preferences, and timezone (auto-detected via userTimezone action).
    Collects mood and sleep routine preferences.
- Login / Registration
    Firebase Authentication (email/password, Google).
- Home Screen (Dream Feed)
    Displays shared dreams from other users.
    Users can like, comment, and share dreams.
- Dream Journal
    Allows users to log new dreams via text. 
    Prompts users to reflect on their mood and events before sleep.
- Dream Interpretation
    After logging a dream, AI-generated insights appear, highlighting patterns or themes across entries.
- Notifications
    Users receive bedtime and wakeup notifications based on their schedule (15 minutes prior).
    Notifications are timezone-aware.
- Profile Screen
    View and edit personal information.
    Access dream history, manage notification settings, and review AI interpretations.
- Comments Section
    Engage with other users' dreams by commenting, creating community interaction.

## Database Schema

** Purpose: **
This section outlines the structure of DreamShare’s Firestore database, including collections, documents, fields, and data types. It also provides a visual schema and JSON schema examples to aid developers in understanding and expanding the database.

** Collections and Documents **

** Each document represents a registered user **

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

** Each document represents a dream entry. **

-Fields:

    dream_id (String): Unique ID
    user_id (Reference): Linked to users
    dream_text (String)
    mood_before_sleep (String)
    reflection (String)
    timestamp (Timestamp)
    shared (Boolean)

** Each document represents a comment on a dream. **
-Fields:

    comment_id (String)
    dream_id (Reference): Linked to dreams
    user_id (Reference): Linked to users
    comment_text (String)
    timestamp (Timestamp)

** JSON Schema Example (dreams document) **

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

## Metrics

** Purpose: ** This section describes how DreamShare collects, tracks, and analyzes user engagement and experience using the HEART framework. Metrics help evaluate how users interact with the app and inform decisions for improvements.
 
** Metrics Description - HEART Framework **


** Metrics Collection **

    Firebase Analytics is used for event tracking.
    Example events tracked:
    dream_logged (parameters: dream length, mood before sleep)
    dream_shared (parameters: shared status, number of comments)
    ai_interpretation_received (parameters: response time, pattern identified)
    notification_received and notification_opened (parameters: notification type - bedtime/wakeup)
    user_registered (parameters: method - email/password, Google)

- NPS Survey
    Triggered after a user logs 5 dreams.
    Collects user feedback on their experience (Happiness metric).

## API Documentation

** Purpose: ** 
This section documents the external AI API used for dream interpretation and the Firebase Cloud Functions that power backend operations. It includes endpoints, request/response formats, and authentication details.

** API Endpoints **

- AI Dream Interpretation API

    Purpose: Sends user dream text to the AI for interpretation and pattern recognition.
    Request Format: 
    {
  "user_id": "uid001",
  "dream_text": "I was flying over a city..."
}
   Response Format: 
   {
  "summary": "You may be seeking freedom.",
  "symbols": ["flying", "city"],
  "patterns": ["recurring themes of escape"]
}

** Firebase Cloud Functions ** 

-sendPushNotificationsTrigger

   Trigger: Firestore schedule (15 min before bedtime/wakeup)
   Purpose: Sends push notifications reminding users to log dreams or prepare for sleep.
   Request/Response: Internal trigger, no external request/response needed.

-addFcmToken

   Trigger: HTTPS Callable Function
   Purpose: Adds or updates the FCM token for a user.
   Request Format: {
  "user_id": "uid001",
  "fcm_token": "fcm_example_token"
}
   Response Format:{
  "status": "success"
}

- scheduleNotifications

   Trigger: Firestore write (when user updates bedtime/wakeup)
   Purpose: Calculates the correct notification times in the user's timezone.
   Request/Response: Internal trigger, adjusts scheduling data.

** Authentication **

   Firebase Authentication handles user login and registration.
   AI API uses an API key for secure communication.

## Backend Services 

** Purpose:** This section details the configuration and usage of the backend services integrated into DreamShare. It covers authentication, cloud functions, database security, analytics, A/B testing, remote configuration, and messaging.

** Authentication **
    Service: Firebase Authentication
    Methods Supported: Email/Password, Google Sign-In
    Usage: Handles user login, registration, and session management.
Integrated with Firestore for storing additional user data (bedtime, wakeup time, timezone, etc.).


** Cloud Functions **

    sendPushNotificationsTrigger: Sends bedtime and wakeup notifications 15 minutes prior to the user’s schedule.
Triggered by a Firestore schedule.
    addFcmToken: HTTPS Callable Function. Stores or updates the user’s FCM token for push notifications.
    scheduleNotifications: Triggered when a user updates their bedtime or wakeup time in Firestore. Calculates notification times based on the user’s timezone.


** Database Security **
    Service: Firestore Security Rules
    Usage: Restricts access to user-specific data. 
    Example rule:match /users/{userId} {
  allow read, write: if request.auth.uid == userId;
}
Ensures that users can only access or modify their own dreams, comments, and profile data.

** Metrics / Analytics **
    Service: Firebase Analytics
    Usage: Tracks key HEART framework metrics such as dream logging, sharing, and notification engagement. Provides data visualizations and reports for improving user experience.

** A/B Testing **
    - Service: Firebase Remote Config + A/B Testing
    - Usage: Conducts experiments (e.g., varying notification styles, timing, or UI elements).
         Metrics collected through Firebase Analytics to evaluate experiment performance.
    - Example: Testing different AI interpretation display formats to measure engagement.
** Remote Configuration **
    - Service: Firebase Remote Config
    - Usage: Dynamically updates UI elements and feature toggles without requiring an app update.
       Example: Enables or disables new features (e.g., advanced AI interpretations) based on user group or A/B test.

** Other Services ** 
   - AI Interpretation API:
       External API processes dream text and returns interpretations.
       Secured with an API key.

