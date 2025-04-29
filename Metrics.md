**Purpose:** 
This section describes how DreamShare collects, tracks, and analyzes user engagement and experience using the HEART framework. Metrics help evaluate how users interact with the app and inform decisions for improvements.
 
**Metrics Description - HEART Framework**


**Metrics Collection**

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
