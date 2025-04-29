**Purpose:** 
This section describes the user experience flow within DreamShare, outlining the navigation structure, user interactions, and how users transition between screens.

**App Screen Flow** 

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

