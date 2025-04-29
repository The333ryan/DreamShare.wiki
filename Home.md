Welcome to the DreamShare wiki!

# What is DreamShare?

**Description:** DreamShare is an app that aims to help people remember their dreams, get feedback on them to gain insights into themselves through the use of AI interpretation of the dreams. It also allows users to share their dreams with other users, and comment on others dreams!

**Purpose:**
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

**A/B Testing**
    - Service: Firebase Remote Config + A/B Testing
    - Usage: Conducts experiments (e.g., varying notification styles, timing, or UI elements).
         Metrics collected through Firebase Analytics to evaluate experiment performance.
    - Example: Testing different AI interpretation display formats to measure engagement.
**Remote Configuration**
    - Service: Firebase Remote Config
    - Usage: Dynamically updates UI elements and feature toggles without requiring an app update.
       Example: Enables or disables new features (e.g., advanced AI interpretations) based on user group or A/B test.

**Other Services** 
   - AI Interpretation API:
       External API processes dream text and returns interpretations.
       Secured with an API key.

