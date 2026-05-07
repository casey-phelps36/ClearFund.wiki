## Purpose

This page documents the Web APIs, Firebase services, and backend data formats used by the ClearFund app.

ClearFund does not currently use a traditional REST API with custom public endpoints. Instead, the app uses Firebase services as its backend. These services include Firebase Authentication, Cloud Firestore, Firebase Analytics, Firebase Remote Config, Firebase A/B Testing, and Firebase Test Lab.

---

## API Endpoints

ClearFund currently uses Firebase-managed services rather than custom REST API endpoints.

| Service | Purpose | Endpoint Type |
|---|---|---|
| Firebase Authentication | Handles user sign-up, login, and account authentication | Firebase-managed authentication service |
| Cloud Firestore | Stores user financial information, including income, expenses, savings, and debt values | Firebase-managed database service |
| Firebase Analytics | Tracks app usage events and HEART framework metrics | Firebase-managed analytics service |
| Firebase Remote Config | Stores remote app configuration values used for testing and app behavior changes | Firebase-managed configuration service |
| Firebase A/B Testing | Supports experiments using Remote Config parameters | Firebase-managed experiment service |
| Firebase Test Lab | Runs automated Robo Tests and UI testing reports | Firebase-managed testing service |
| Google Forms Feedback Form | Collects user feedback and recommendation ratings | External Google Forms link |


## Request and Response Formats

Because ClearFund uses Firebase services through FlutterFlow, most requests and responses are handled through Firebase SDK integrations instead of manually written HTTP requests.

The most important backend data format is the user financial information stored in Cloud Firestore.

---

## Firestore Data Format

### User Financial Information

ClearFund stores financial information for each authenticated user. This data is connected to the user’s Firebase Authentication account.

Example Firestore document structure:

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