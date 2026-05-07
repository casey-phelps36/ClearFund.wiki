## Purpose

This page documents the backend services integrated into the ClearFund app. ClearFund uses Firebase as its main backend platform, including Firebase Authentication, Cloud Firestore, Firebase Analytics, Firebase Remote Config, Firebase A/B Testing, and Firebase Test Lab.

The purpose of this page is to help future developers understand how backend services are configured, how user data is protected, how metrics are collected, and how experiments or remote configuration values are managed.

---

# Authentication

## Service Used

ClearFund uses **Firebase Authentication** to manage user accounts and login.

## Authentication Method

The app uses **email/password authentication** through Firebase Authentication and FlutterFlow.

Users can:

- Create an account with an email and password.
- Log in with an existing email and password.
- Access their personal dashboard after authentication.
- Use account-related features such as changing their password.

## How Authentication Works

1. The user enters their email and password on the ClearFund login or sign-up screen.
2. FlutterFlow sends the authentication request to Firebase Authentication.
3. Firebase verifies the user credentials.
4. If authentication is successful, the user is redirected to the dashboard.
5. The app uses the authenticated user’s Firebase user ID to connect them to their personal financial information in Firestore.

## Authentication Usage in ClearFund

Authentication is required because ClearFund stores personal financial information. Each user needs their own account so their income, expenses, savings, and debt information can be saved and retrieved securely.

The authenticated user ID is used to connect Firestore documents to the correct user.

## Custom Rules or Integrations

ClearFund does not currently use custom authentication providers such as Google, Facebook, or Apple login. The main authentication method is Firebase email/password authentication.

Future improvements could include:

- Google Sign-In.
- Password reset flow improvements.
- Account deletion request handling.
- Stronger onboarding after account creation.

---

# Cloud Functions

## Overview

ClearFund does not currently use custom Firebase Cloud Functions.

The app relies on Firebase-managed services and FlutterFlow’s built-in Firebase integrations instead of custom server-side backend functions.

## Current Status

| Cloud Function | Trigger | Purpose | Status |
|---|---|---|---|
| None currently used | N/A | N/A | Not implemented |

## Future Cloud Functions

Future developers may add Cloud Functions to support more advanced backend logic.

Possible future Cloud Functions include:

| Future Function | Trigger | Purpose |
|---|---|---|
| `generateBudgetRecommendation` | Firestore write or HTTPS request | Generate an AI-based budget recommendation using user financial data |
| `validateFinancialInfo` | HTTPS request or Firestore trigger | Validate income, expense, savings, and debt values before saving |
| `generateWeeklySummary` | Scheduled trigger | Generate a weekly summary of the user’s financial progress |
| `sendBudgetReminder` | Scheduled trigger | Send reminders to users to update their budget |
| `handleAccountDeletionRequest` | HTTPS request | Process or record user account deletion requests |

## Code Documentation

Since no Cloud Functions are currently implemented, there is no Cloud Function code to document. If Cloud Functions are added in the future, developers should include:

- Function name.
- Function purpose.
- Trigger type.
- Input data.
- Output data.
- Error handling.
- Deployment instructions.
- Any related Firestore collections.

## Deployment

No Cloud Functions are currently deployed for ClearFund.

Future Cloud Functions would be deployed through the Firebase CLI using a command such as:

```bash
firebase deploy --only functions
```

---

# Database Security

## Database Service Used

ClearFund uses **Cloud Firestore** as its database.

Firestore stores user financial data, including income, expenses, savings, investments, debt, and profile-related information.

## Purpose of Database Security

Database security is important because ClearFund stores personal financial information. Users should only be able to access their own data, and unauthenticated users should not be able to read or write protected financial documents.

## Where Security Rules Are Set

Firestore security rules are set in the Firebase Console.

Typical location:

```text
Firebase Console > Firestore Database > Rules
```

Security rules can also be stored in the project code as a `firestore.rules` file if the project is configured for Firebase CLI deployment.

## Expected Security Rule Behavior

The database should follow these security expectations:

- Users must be authenticated before reading or writing financial data.
- Users should only be able to access documents connected to their own Firebase Authentication user ID.
- Users should not be able to access another user’s financial information.
- Passwords should never be stored directly in Firestore.
- Sensitive financial data should be protected by authentication-based rules.

## Example Security Rule Concept

```text
A user should only be able to read or write a financial document if the document belongs to their authenticated Firebase user ID.
```

## Example Firestore Rule Structure

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{userId} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }

    match /financialInfo/{documentId} {
      allow read, write: if request.auth != null
                         && request.resource.data.userId == request.auth.uid;
    }
  }
}
```

---

# Metrics / Analytics

## Service Used

ClearFund uses **Firebase Analytics** to collect app usage metrics. These metrics support the HEART framework used to evaluate the final version of the app.

The HEART framework includes:

- Happiness
- Engagement
- Adoption
- Retention
- Task Success

## Happiness

### Metric Used

Happiness is measured using user feedback and recommendation scores, such as an NPS-style survey question.

### Backend Service or Tool

- Google Forms
- Firestore or spreadsheet storage, depending on where survey results are saved

### How It Is Collected

Users complete a feedback form and rate how likely they are to recommend ClearFund. The team calculates the average recommendation score from the collected responses.

Example calculation:

```text
(8 + 8 + 6) / 3 = 7.33
```

### What It Measures

This metric measures user satisfaction and whether users had a positive experience with ClearFund.

---

## Engagement

### Metric Used

Engagement is measured using Firebase Analytics values such as:

- Average engagement time per active user
- Engaged sessions per active user
- Screen views
- User activity over time

### Backend Service

- Firebase Analytics

### How It Is Collected

Firebase Analytics automatically tracks user engagement when users interact with the app. For example, the final app usage screenshot showed:

```text
Average engagement time per active user: 4 minutes and 59 seconds
Engaged sessions per active user: 0.89
```

### What It Measures

This metric shows how long users interact with ClearFund and whether they are spending meaningful time in the app.

---

## Adoption

### Metric Used

Adoption is measured by the number of registered users.

### Backend Service

- Firebase Authentication

### How It Is Collected

The team checks Firebase Authentication to see how many users created accounts in ClearFund.

### What It Measures

This metric shows how many users started using the app by creating an account.

---

## Retention

### Metric Used

Retention is measured by whether users return to the app after initially signing up or using it.

### Backend Service

- Firebase Analytics
- Firebase Authentication login activity, if available

### How It Is Collected

The team can use Firebase Analytics to check returning users or compare a starting group of users to users who logged in or used the app again during a selected time period.

Example formula:

```text
Retention % = returning users from starting cohort / registered users at start of period × 100
```

### What It Measures

This metric shows whether users come back to ClearFund after their first use.

---

## Task Success

### Metric Used

Task Success is measured by checking how many users successfully saved financial information in Firestore.

### Backend Service

- Cloud Firestore
- Firebase Authentication

### How It Is Collected

The team checks Firestore to see how many authenticated users have saved financial information. A user is counted as successful if they have income, expenses, savings, or debt information stored in the database.

Example formula:

```text
Task Success Rate = users with saved financial info / total registered users × 100
```

### What It Measures

This metric connects directly to the ClearFund Golden Path. The main task of the app is for users to input financial information and view a clear financial summary. If a user has financial information stored in Firestore, that indicates they successfully completed the core task.

---

# A/B Testing

## Service Used

ClearFund uses **Firebase A/B Testing** with **Firebase Remote Config**.

## Purpose

A/B Testing is used to compare different versions of an app feature and determine which version performs better based on user behavior.

## ClearFund A/B Test Example

### Test Name

Financial Edit Flow Test

### User Story Connected to Test

US4: Golden Path financial information input and update flow.

### Problem Being Tested

Users need to update financial information easily. If editing is difficult or hidden, users may not complete the financial update process.

### Hypothesis

If users can edit financial information directly from the dashboard, then the financial edit completion rate will increase compared to requiring users to navigate to a separate Finance page.

### Variants

| Variant | Description |
|---|---|
| Variant A | Users can edit income and spending directly from the dashboard through an inline edit modal |
| Variant B | Users must navigate to the Finance page to edit income and spending |

### Split

The experiment uses a **50/50 split** between the two variants.

### Metric Used to Evaluate

The main metric is **Financial Edit Completion Rate**.

```text
Financial Edit Completion Rate = users who successfully update and save financial information / users who start the edit flow × 100
```

### Expected Duration

The test is designed to run for approximately **4 weeks** or until enough data is collected.

### Success Criteria

The winning variant is the one with the higher financial edit completion rate, assuming the results are meaningful and reliable.

---

# Other Backend Services Used

## Firebase Test Lab

### Purpose

Firebase Test Lab is used to test ClearFund on virtual or real devices.

### Usage

ClearFund used Firebase Test Lab Robo Tests to automatically explore the app and generate testing results.

Test Lab provided:

- Robo crawl results.
- Logs.
- Screenshots.
- Performance metrics.
- Accessibility results.

### Example Results

In the final Robo Test, the test passed and Robo explored parts of the app including:

- Dashboard
- Financial Info screen
- Profile screen
- Feedback form

The Robo Test completed multiple actions, visited multiple screens, and helped verify that the app could launch and be explored successfully.

---

## Google Forms

### Purpose

Google Forms is used to collect user feedback and recommendation scores.

### Usage

Users submit feedback about their ClearFund experience. This information supports the Happiness metric in the HEART framework and helps the team identify future improvements.

### Feedback Examples

Feedback from users identified issues such as:

- The Financial Assistant opened to a blank screen.
- Updated financial information did not autofill with the current saved information.

These observations led to revised or new user stories for future development.

---

## FlutterFlow Firebase Integration

### Purpose

FlutterFlow is connected to Firebase to simplify backend integration.

### Usage

FlutterFlow handles many backend connections visually, including:

- Authentication actions.
- Firestore reads and writes.
- Firebase Analytics events.
- Remote Config usage.
- Navigation after login.
- Data binding between UI components and Firestore fields.

This allows ClearFund to function as a full-stack app without requiring a custom backend server.

---

# Services Not Currently Used

ClearFund does not currently use the following services:

| Service | Current Status |
|---|---|
| Firebase Cloud Messaging | Not currently used |
| Firebase Storage | Not currently used |
| Custom REST API | Not currently used |
| Custom Cloud Functions | Not currently used |
| Google Sign-In | Not currently used |
| Facebook Login | Not currently used |

Future developers may add these services if the app expands.

---

# Summary

ClearFund’s backend is built primarily on Firebase services. Firebase Authentication manages user accounts, Cloud Firestore stores user financial data, Firebase Analytics collects HEART framework metrics, Remote Config supports dynamic app settings, A/B Testing supports feature experiments, and Firebase Test Lab supports automated UI testing.

This backend setup allows ClearFund to store user-specific financial information, measure app usage, test app behavior, and support future improvements without requiring a custom backend server.
