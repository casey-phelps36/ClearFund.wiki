## Purpose

This page details the structure and components of the ClearFund app, including both the frontend and backend architecture. ClearFund was built using FlutterFlow for the frontend and Firebase for backend services. The purpose of this page is to help future developers understand how the app is organized, how data flows through the system, and how different services interact with each other.

ClearFund is a budgeting and financial planning app designed to help financially inexperienced young adults enter income, expenses, savings, and debt information so they can view a clear financial summary and make more confident financial decisions.

---

## Architecture Diagram

The diagram below shows the main parts of the ClearFund system and how they interact.

```mermaid
flowchart TD
    A[User] --> B[ClearFund App Frontend]
    B --> C[FlutterFlow UI Pages]

    C --> D[Login and Sign Up Screens]
    C --> E[Dashboard Screen]
    C --> F[Financial Info Screen]
    C --> G[Profile Screen]
    C --> H[Goals Screen]
    C --> I[Feedback Form / NPS]

    D --> J[Firebase Authentication]
    E --> K[Cloud Firestore]
    F --> K
    G --> K
    H --> K

    B --> L[Firebase Analytics]
    B --> M[Firebase Remote Config]
    M --> N[Firebase A/B Testing]

    B --> O[Firebase Test Lab]
    I --> P[Google Forms / Feedback Data]

    J --> Q[Authenticated User ID]
    Q --> K

    K --> E
    K --> F
```

---

## System Overview

ClearFund follows a client-server style architecture, but instead of a custom server, it uses Firebase-managed backend services. The user interacts with the app through the FlutterFlow frontend. The frontend sends authentication requests, reads and writes financial data, records analytics events, and uses Firebase tools for testing and configuration.

The main flow of the app is:

1. The user opens ClearFund.
2. The user signs up or logs in through Firebase Authentication.
3. Once authenticated, the user is taken to the dashboard.
4. The user enters or updates financial information.
5. The app stores the information in Cloud Firestore.
6. The dashboard reads the stored data and displays a financial summary.
7. Firebase Analytics records usage data for HEART framework metrics.
8. Firebase Test Lab is used to test the app through Robo Tests.

---

# Frontend Architecture

## Overview

The frontend of ClearFund was built using FlutterFlow, which generates a Flutter-based mobile and web application. FlutterFlow was used to design the app screens, connect UI components to Firebase, handle navigation, and configure actions such as authentication, data saving, and page transitions.

The frontend is responsible for:

- Displaying the user interface.
- Handling user input.
- Navigating between screens.
- Calling Firebase Authentication for login and sign-up.
- Reading and writing Firestore data.
- Displaying financial summaries on the dashboard.
- Triggering analytics events.
- Connecting to Remote Config values when needed.

---

## Major Frontend Components

### Login and Sign-Up Screens

The login and sign-up screens are responsible for user authentication. Users enter their email and password, and the app sends that information to Firebase Authentication. If authentication is successful, the user is redirected to the main dashboard.

Main responsibilities:

- Collect user email and password.
- Send login or sign-up request to Firebase Authentication.
- Display error messages for incorrect credentials or missing information.
- Redirect authenticated users to the dashboard.

---

### Dashboard Screen

The dashboard is the main screen users see after logging in. It displays the user’s financial summary, including budget information and monthly overview values.

Main responsibilities:

- Read saved financial data from Firestore.
- Display financial totals and summary information.
- Provide navigation to other parts of the app.
- Help users quickly understand their financial situation.

Future improvements may include an AI recommendation widget on the dashboard that gives users a personalized budget suggestion based on their stored financial information.

---

### Financial Info Screen

The Financial Info screen allows users to enter and update their financial information. This includes income, expenses, savings, investments, and debt.

Main responsibilities:

- Allow users to enter monthly salary and additional income.
- Allow users to enter categorized expenses.
- Allow users to enter savings and debt information.
- Save financial information to Firestore.
- Autofill previously saved financial information when the user returns to edit it.
- Prevent users from losing data if there is a network or saving error.

---

### Profile Screen

The Profile screen allows users to view and manage account-related options.

Main responsibilities:

- Display user account information.
- Provide access to edit profile options.
- Provide a change password option.
- Allow users to manage their account experience.

---

### Goals Screen

The Goals screen is used for financial goal-related features. This may include savings goals, budget goals, or future planning tools.

Main responsibilities:

- Display goal-related information.
- Allow users to view or manage financial goals.
- Connect goal data to the authenticated user.

---

### Feedback / NPS Form

ClearFund uses a feedback form to collect user satisfaction information. This supports the Happiness category in the HEART framework.

Main responsibilities:

- Collect user recommendation scores.
- Collect feedback about problems or improvement ideas.
- Help the team identify future changes based on user reviews.

---

## Frontend Libraries and Tools

| Tool / Library | Purpose |
|---|---|
| FlutterFlow | Main frontend development platform |
| Flutter | Framework generated and used by FlutterFlow |
| Dart | Programming language used by Flutter |
| Firebase Authentication Integration | Connects login and sign-up screens to Firebase |
| Firestore Integration | Reads and writes user financial data |
| Firebase Analytics Integration | Tracks app usage and user activity |
| Remote Config Integration | Allows app behavior or UI values to be changed remotely |

---

## Frontend Navigation

ClearFund uses a multi-page navigation structure. After login, the user can navigate between the major screens through app navigation controls, such as a bottom navigation bar.

Main navigation areas include:

- Dashboard
- Goals
- Profile
- Finance / Financial Info
- Logout

The navigation structure is designed so that the dashboard acts as the central page. Users can move from the dashboard to financial input, profile settings, goals, and feedback-related features.

---

# Backend Architecture

## Overview

ClearFund does not currently use a custom backend server. Instead, it uses Firebase as the backend platform. Firebase provides authentication, database storage, analytics, remote configuration, A/B testing, and automated testing tools.

The backend is responsible for:

- Managing user accounts.
- Storing user financial data.
- Connecting data to the authenticated user.
- Supporting app usage analytics.
- Supporting experiments through Remote Config and A/B Testing.
- Supporting automated testing through Firebase Test Lab.

---

## Firebase Authentication

Firebase Authentication is used to manage ClearFund user accounts. Users must be authenticated before accessing their dashboard and personal financial information.

Authentication responsibilities:

- Create user accounts.
- Log users into the app.
- Verify user credentials.
- Provide a unique Firebase user ID.
- Connect each user to their own financial data.

The Firebase user ID is important because it allows the app to store and retrieve data for the correct user.

---

## Cloud Firestore

Cloud Firestore is the main database used by ClearFund. It stores financial information entered by users, such as income, expenses, savings, investments, and debt.

Firestore responsibilities:

- Store user financial information.
- Retrieve saved financial information for the dashboard.
- Update existing financial information when users edit their data.
- Connect financial documents to the authenticated user.

Example financial data fields may include:

```json
{
  "userId": "firebase-auth-user-id",
  "monthlySalary": 5000,
  "additionalIncome": 1200,
  "housingExpense": 1500,
  "utilitiesExpense": 300,
  "foodExpense": 600,
  "transportationExpense": 250,
  "monthlySavingsGoal": 800,
  "investmentContributions": 500,
  "totalOutstandingDebt": 12000,
  "monthlyDebtPayment": 400,
  "updatedAt": "2026-05-06T00:00:00Z"
}
```

---

## Firebase Analytics

Firebase Analytics is used to track how users interact with ClearFund. This supports the HEART framework metrics used in the final project.

Analytics responsibilities:

- Track active users.
- Track engagement time.
- Track screen views.
- Track app usage patterns.
- Support metrics such as Engagement, Adoption, Retention, and Task Success.

Examples of useful analytics metrics include:

- Average engagement time per active user.
- Engaged sessions per active user.
- Daily active users.
- Screen views.
- Custom Golden Path completion events.

---

## Firebase Remote Config

Firebase Remote Config is used to control certain app values remotely without requiring a full app update. In ClearFund, Remote Config was used as part of experimentation and configuration work.

Remote Config responsibilities:

- Store remote parameters.
- Allow app behavior or UI values to be changed from Firebase.
- Support A/B testing experiments.
- Help test variations without changing the app code directly.

An example use case is changing a visual element, such as a login screen background value, through a Remote Config parameter.

---

## Firebase A/B Testing

Firebase A/B Testing is used with Remote Config to compare different app experiences. For ClearFund, A/B testing can help evaluate which version of a feature performs better.

A/B Testing responsibilities:

- Split users into experiment groups.
- Compare feature variations.
- Measure outcomes using Analytics.
- Support data-driven design decisions.

Example experiment:

- Variant A: User edits financial information directly from the dashboard.
- Variant B: User navigates to the Finance page to edit financial information.
- Metric: Financial Edit Completion Rate.

---

## Firebase Test Lab

Firebase Test Lab is used to test ClearFund on virtual or real devices. Robo Tests automatically explore the app and generate reports.

Test Lab responsibilities:

- Run automated Robo Tests.
- Generate screenshots.
- Generate logs.
- Report performance data.
- Report accessibility results.
- Help identify crashes or UI issues.

For ClearFund, Firebase Test Lab was used to verify that the app could launch and that Robo could explore screens such as the Dashboard, Financial Info page, Profile page, and Feedback form.

---

## Third-Party Services

### Google Forms

ClearFund uses a Google Form to collect user feedback and recommendation ratings. This supports the Happiness metric in the HEART framework.

Google Forms responsibilities:

- Collect user feedback.
- Collect recommendation scores.
- Help identify issues and future improvements.

Example feedback identified through the survey included:

- The Financial Assistant opened to a blank screen.
- Updating financial information did not autofill with the current information.

---

## Data Flow

The data flow for ClearFund works as follows:

1. A user signs up or logs in.
2. Firebase Authentication verifies the user.
3. Firebase provides the app with the user’s authenticated user ID.
4. The user enters financial information in the frontend.
5. The app saves the financial information to Cloud Firestore.
6. The dashboard reads the saved information from Firestore.
7. The app displays a financial summary to the user.
8. Firebase Analytics records usage and engagement data.
9. Feedback data is collected through the feedback form.

---

## Security Architecture

ClearFund uses Firebase Authentication to protect user-specific data. Users should only be able to access their own financial information.

Security expectations:

- Users must be logged in before viewing financial information.
- Firestore data should be tied to the authenticated user ID.
- Firestore security rules should prevent users from reading or writing other users’ data.
- Passwords should never be stored directly in Firestore.
- Sensitive financial information should only be displayed to the correct authenticated user.

Example security rule expectation:

```text
A user should only be able to read or write financial documents where the document userId matches their Firebase Authentication user ID.
```

---

## Development and Production Environments

ClearFund uses separate development and production environments. This helps the team test changes safely before they affect the final production version of the app.

### Development Environment

The development environment is used for:

- Testing new features.
- Connecting to a development Firebase project.
- Running experiments.
- Debugging issues.
- Avoiding changes to production data.

### Production Environment

The production environment is used for:

- The final version of the app.
- Final project demonstration.
- User testing.
- Collecting final app usage metrics.

Keeping development and production separate helps prevent test data, unfinished features, or broken changes from affecting real users.

---

## Current Architecture Limitations

The current ClearFund architecture works well for a class project and prototype, but there are areas that future developers could improve.

Current limitations include:

- No custom backend server or Cloud Functions.
- Limited AI functionality.
- Financial Assistant may fail to load and show a blank screen.
- Financial information update fields need to consistently autofill with saved values.
- More detailed analytics events could be added for Golden Path completion.
- Additional security rules and validation should be reviewed before public release.

---

## Future Architecture Improvements

Future developers could improve the ClearFund architecture by adding:

- A Cloud Function for AI-generated budget recommendations.
- A dashboard AI recommendation widget.
- A Cloud Function for validating financial information before saving.
- A weekly budget summary generator.
- Push notifications or reminders.
- More detailed Firestore security rules.
- More advanced analytics events for tracking feature usage.
- Stronger error handling for failed backend requests.
- Improved accessibility testing and manual usability testing.

---

## Summary

ClearFund uses a FlutterFlow frontend connected to Firebase backend services. The frontend handles user interaction, navigation, financial input, and dashboard display. The backend uses Firebase Authentication for user accounts, Cloud Firestore for financial data, Firebase Analytics for HEART metrics, Remote Config and A/B Testing for experiments, and Firebase Test Lab for automated testing.

This architecture allows ClearFund to function as a full-stack app without requiring a custom backend server. Future developers can build on this structure by adding Cloud Functions, stronger AI features, improved analytics, and better error handling.
