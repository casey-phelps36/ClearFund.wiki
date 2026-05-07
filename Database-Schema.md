## Purpose

This page documents the structure of the Firestore database used by the ClearFund app. ClearFund uses Cloud Firestore to store authenticated user records and the financial data entered by each user.

The purpose of this page is to help future developers understand how ClearFund stores data, what fields exist in the `users` collection, what data types are used, and how this data supports the app's dashboard, financial input flow, and HEART framework metrics.

---

# Database Overview

ClearFund uses **Cloud Firestore** as its main database. Firestore is a NoSQL document database, which means data is organized into collections and documents instead of traditional relational database tables.

In the current ClearFund implementation, the main Firestore data is stored in the `users` collection. Each user document contains both account-related fields and financial fields. The user document is connected to Firebase Authentication through the user's Firebase UID.

Main data stored in the `users` collection includes:

- User account information
- User profile information
- Income information
- Expense information
- Savings and investment information
- Debt information
- Dashboard calculation values
- Goal-related values

---

# Database Diagram

The diagram below shows the current Firestore structure for ClearFund.

```mermaid
erDiagram
    USERS {
        string email
        string display_name
        string uid
        datetime created_time
        string photo_url
        string phone_number
        double monthly_income
        double saving_goal
        double investment_goal
        double total_expenses
        double monthly_salary
        double additional_income
        double rent
        double utilities
        double groceries
        double transportation
        double total_debt
        double monthly_debt
        double investmentAndGoals
        double current_savings
        double current_investment
        string income_type
        string goalInput
        double availableSpendings
        double totalIncome
        double bills
        double maxBudget
    }
```

---

# Firestore Collection Structure

The current ClearFund Firestore structure is shown below.

```text
Firestore Database
│
└── users
    └── {userId}
        ├── email
        ├── display_name
        ├── uid
        ├── created_time
        ├── photo_url
        ├── phone_number
        ├── monthly_income
        ├── saving_goal
        ├── investment_goal
        ├── total_expenses
        ├── monthly_salary
        ├── additional_income
        ├── rent
        ├── utilities
        ├── groceries
        ├── transportation
        ├── total_debt
        ├── monthly_debt
        ├── investmentAndGoals
        ├── current_savings
        ├── current_investment
        ├── income_type
        ├── goalInput
        ├── availableSpendings
        ├── totalIncome
        ├── bills
        └── maxBudget
```

---

# Collections and Documents

## `users` Collection

## Purpose

The `users` collection stores user account information and financial information for ClearFund. Each document represents one authenticated user. This collection is the main database collection used by the app.

The `users` collection supports:

- User authentication data lookup
- User profile information
- Financial information storage
- Dashboard budget calculations
- Golden Path task completion
- HEART framework Task Success measurement

## Document ID

Recommended document ID:

```text
{userId}
```

The document ID should match the Firebase Authentication UID when possible. The document also includes a `uid` field that stores the Firebase Authentication UID.

## Example Document Path

```text
users/{userId}
```

## Example Document

```json
{
  "email": "student@example.com",
  "display_name": "Test User",
  "uid": "firebase-auth-user-id",
  "created_time": "2026-05-06T00:00:00Z",
  "photo_url": "users/profilePhotos/example.png",
  "phone_number": "555-555-5555",
  "monthly_income": 6200.0,
  "saving_goal": 800.0,
  "investment_goal": 500.0,
  "total_expenses": 2650.0,
  "monthly_salary": 5000.0,
  "additional_income": 1200.0,
  "rent": 1500.0,
  "utilities": 300.0,
  "groceries": 600.0,
  "transportation": 250.0,
  "total_debt": 12000.0,
  "monthly_debt": 400.0,
  "investmentAndGoals": 1300.0,
  "current_savings": 2000.0,
  "current_investment": 1000.0,
  "income_type": "Monthly",
  "goalInput": "Save for emergency fund",
  "availableSpendings": 1850.0,
  "totalIncome": 6200.0,
  "bills": 1800.0,
  "maxBudget": 3550.0
}
```

---

# Fields and Data Types

## Account and Profile Fields

| Field | Firestore Data Type | Required | Description |
|---|---|---:|---|
| `email` | String | Yes | Email address associated with the user's account |
| `display_name` | String | No | User's display name |
| `uid` | String | Yes | Firebase Authentication UID for the user |
| `created_time` | DateTime | No | Date and time when the user account document was created |
| `photo_url` | Image Path | No | Path to the user's profile image, if used |
| `phone_number` | String | No | User's phone number, if collected |

## Income Fields

| Field | Firestore Data Type | Required | Description |
|---|---|---:|---|
| `monthly_income` | Double | No | User's total monthly income or monthly income value used in the app |
| `monthly_salary` | Double | No | User's monthly salary amount |
| `additional_income` | Double | No | Additional income entered by the user |
| `income_type` | String | No | Type or category of income entered by the user |
| `totalIncome` | Double | No | Calculated total income value used by the dashboard |

## Expense Fields

| Field | Firestore Data Type | Required | Description |
|---|---|---:|---|
| `rent` | Double | No | User's housing or rent expense |
| `utilities` | Double | No | User's utilities expense |
| `groceries` | Double | No | User's grocery or food expense |
| `transportation` | Double | No | User's transportation expense |
| `bills` | Double | No | Additional bills value or calculated bill total |
| `total_expenses` | Double | No | Calculated total of user expenses |

## Savings, Investments, and Goals Fields

| Field | Firestore Data Type | Required | Description |
|---|---|---:|---|
| `saving_goal` | Double | No | User's savings goal amount |
| `investment_goal` | Double | No | User's investment goal amount |
| `investmentAndGoals` | Double | No | Combined investment and goal-related value |
| `current_savings` | Double | No | User's current savings amount |
| `current_investment` | Double | No | User's current investment amount |
| `goalInput` | String | No | User-entered goal description or goal text |

## Debt Fields

| Field | Firestore Data Type | Required | Description |
|---|---|---:|---|
| `total_debt` | Double | No | User's total outstanding debt |
| `monthly_debt` | Double | No | User's monthly debt payment |

## Dashboard Calculation Fields

| Field | Firestore Data Type | Required | Description |
|---|---|---:|---|
| `availableSpendings` | Double | No | Calculated amount available for spending |
| `maxBudget` | Double | No | Maximum budget value displayed or used by the dashboard |
| `totalIncome` | Double | No | Total income value used in budget calculations |
| `total_expenses` | Double | No | Total expense value used in budget calculations |
| `investmentAndGoals` | Double | No | Combined investments and goals value used in budget calculations |

---

# Data Relationships

## Firebase Authentication to Firestore User Document

Relationship:

```text
One Firebase Authentication user has one matching Firestore user document.
```

The `uid` field in the Firestore `users` document should match the user's Firebase Authentication UID.

Example:

```text
Firebase Authentication UID == users/{userId}.uid
```

This relationship is important because it allows ClearFund to connect each authenticated user to their own financial data.

---

# Data Usage by App Feature

| App Feature | Firestore Collection Used | Fields Used | Purpose |
|---|---|---|---|
| Login / Sign Up | `users` and Firebase Authentication | `email`, `uid`, `created_time` | Authenticates the user and creates or connects a user record |
| Dashboard | `users` | `availableSpendings`, `maxBudget`, `totalIncome`, `total_expenses`, `monthly_income` | Displays the user's financial summary |
| Financial Info Screen | `users` | `monthly_salary`, `additional_income`, `rent`, `utilities`, `groceries`, `transportation`, `saving_goal`, `investment_goal`, `total_debt`, `monthly_debt` | Saves and updates financial information |
| Profile Screen | `users` | `display_name`, `email`, `photo_url`, `phone_number` | Displays and manages profile information |
| Goals Features | `users` | `saving_goal`, `investment_goal`, `goalInput`, `current_savings`, `current_investment` | Stores and displays goal-related values |
| HEART Task Success Metric | `users` | Financial fields such as `monthly_salary`, `rent`, `total_expenses`, or `availableSpendings` | Counts users who successfully saved financial data |
| HEART Adoption Metric | Firebase Authentication and `users` | `uid`, `email` | Counts registered users |

---

# Task Success Measurement Using Firestore

ClearFund can measure Task Success by checking the `users` collection to determine how many registered users have financial information saved.

A user can be counted as successfully completing the Golden Path if their user document contains saved financial values such as:

- `monthly_salary`
- `additional_income`
- `rent`
- `utilities`
- `groceries`
- `transportation`
- `total_expenses`
- `availableSpendings`

Example formula:

```text
Task Success Rate = users with saved financial information / total registered users × 100
```

This connects directly to the Golden Path because ClearFund's main task is for users to enter financial information and view a clear financial summary.

---

# 305Soft Standard JSON Schema

The following JSON schema describes the expected Firestore data format for the main ClearFund `users` document.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://clearfund.example.com/schemas/user.schema.json",
  "title": "ClearFund User Document",
  "description": "305Soft standard JSON schema for a ClearFund Firestore user document.",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "email": {
      "type": "string",
      "format": "email",
      "description": "Email address associated with the user's account."
    },
    "display_name": {
      "type": "string",
      "description": "User's display name."
    },
    "uid": {
      "type": "string",
      "description": "Firebase Authentication UID for the user."
    },
    "created_time": {
      "type": "string",
      "format": "date-time",
      "description": "Timestamp for when the user document was created."
    },
    "photo_url": {
      "type": "string",
      "description": "Image path for the user's profile photo."
    },
    "phone_number": {
      "type": "string",
      "description": "User's phone number."
    },
    "monthly_income": {
      "type": "number",
      "description": "User's monthly income value."
    },
    "saving_goal": {
      "type": "number",
      "description": "User's savings goal."
    },
    "investment_goal": {
      "type": "number",
      "description": "User's investment goal."
    },
    "total_expenses": {
      "type": "number",
      "description": "Calculated total expenses."
    },
    "monthly_salary": {
      "type": "number",
      "description": "User's monthly salary."
    },
    "additional_income": {
      "type": "number",
      "description": "Additional income entered by the user."
    },
    "rent": {
      "type": "number",
      "description": "User's rent or housing cost."
    },
    "utilities": {
      "type": "number",
      "description": "User's utilities expense."
    },
    "groceries": {
      "type": "number",
      "description": "User's grocery expense."
    },
    "transportation": {
      "type": "number",
      "description": "User's transportation expense."
    },
    "total_debt": {
      "type": "number",
      "description": "User's total outstanding debt."
    },
    "monthly_debt": {
      "type": "number",
      "description": "User's monthly debt payment."
    },
    "investmentAndGoals": {
      "type": "number",
      "description": "Combined investment and goal-related value."
    },
    "current_savings": {
      "type": "number",
      "description": "User's current savings amount."
    },
    "current_investment": {
      "type": "number",
      "description": "User's current investment amount."
    },
    "income_type": {
      "type": "string",
      "description": "Type or category of income."
    },
    "goalInput": {
      "type": "string",
      "description": "User-entered financial goal text."
    },
    "availableSpendings": {
      "type": "number",
      "description": "Calculated available spending amount."
    },
    "totalIncome": {
      "type": "number",
      "description": "Calculated total income."
    },
    "bills": {
      "type": "number",
      "description": "Bills value or calculated bills total."
    },
    "maxBudget": {
      "type": "number",
      "description": "Maximum budget value used by the dashboard."
    }
  },
  "required": [
    "email",
    "uid"
  ]
}
```

---

# Security and Access Expectations

Firestore security rules should protect user data by making sure users can only access their own user document.

Expected security behavior:

- Users must be authenticated before accessing user data.
- A user can only read and write their own document in the `users` collection.
- The `uid` field should match the authenticated user's Firebase UID.
- Users should not be able to read or write another user's financial information.
- Passwords should not be stored in Firestore.
- Authentication should be handled through Firebase Authentication.

Example rule concept:

```text
Allow read and write only when request.auth.uid matches the user's document ID or the document's uid field.
```

---

# Data Validation Expectations

Future developers should validate financial data before saving it to Firestore.

Expected validation rules:

- Income values should be numbers greater than or equal to 0.
- Expense values should be numbers greater than or equal to 0.
- Savings values should be numbers greater than or equal to 0.
- Investment values should be numbers greater than or equal to 0.
- Debt values should be numbers greater than or equal to 0.
- Empty fields should be handled safely and not cause dashboard calculation errors.
- The app should show a clear error message instead of saving invalid values.
- Previously saved values should autofill when the user returns to update financial information.

