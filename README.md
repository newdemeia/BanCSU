# BanCSU – Banking Management System

**Your Money. Your Future.**

BanCSU is a web-based banking management system designed to help members and organizations manage their accounts and banking transactions through a user-friendly interface. It also provides administrators with tools for account management, deposit processing, loan monitoring, financial reports, and analytics.

BanCSU is an academic project and is not an official banking service of Caraga State University.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [User Roles](#user-roles)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Folder Structure](#project-folder-structure)
- [Requirements](#requirements)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Building the Application](#building-the-application)
- [Data and Security Notes](#data-and-security-notes)
- [Future Improvements](#future-improvements)
- [Author](#author)

## Project Overview

BanCSU is developed to demonstrate how banking operations can be organized into a centralized web application. It provides separate interfaces for members, organizations, and administrators, with features for account management, transaction processing, loan monitoring, and financial reporting.

The application uses Vue 3, TypeScript, Vite, Vue Router, Pinia, and a JSON Server-based development API.

## Objectives

The main objectives of BanCSU are to:

1. Provide a convenient interface for personal and organizational account management.
2. Organize banking transactions in a centralized system.
3. Support administrator-managed deposits and withdrawals.
4. Allow users to review transaction histories and account information.
5. Monitor loans and identify qualifying early repayments.
6. Present financial information through reports, charts, and analytics.
7. Apply responsive design and basic accessibility practices.

## User Roles

### 1. Member

Members can access personal banking features, including:

- Registering and signing in.
- Viewing account balances and dashboard information.
- Sending transfers and reviewing transaction histories.
- Submitting deposits for cashier or administrator processing.
- Viewing deposit records and available deposit analytics.
- Generating and scanning QR codes.
- Reviewing loan information and repayment details.
- Managing profile and account preferences.

### 2. Organization

Organization accounts support organizational banking activities, including:

- Registering an organization account.
- Viewing organizational account information.
- Using available banking transaction features.
- Submitting deposits for administrator or cashier processing.
- Reviewing transaction histories and deposit records.
- Accessing applicable loan and account information.

Organization registration may require administrator approval before account access, depending on the implemented workflow.

### 3. Administrator

Administrators can access management features, including:

- Viewing the administrative dashboard.
- Managing members and organization accounts.
- Reviewing organization registration requests.
- Processing deposit and withdrawal transactions.
- Recording deposits to selected member or organization accounts.
- Reviewing loan applications and repayment records.
- Viewing transaction reports and financial summaries.
- Monitoring early loan repayments.
- Exporting supported reports as CSV files.
- Reviewing administrative activity where implemented.

## Features

### Authentication and Account Management

- Member and administrator login interfaces.
- Personal and organization registration.
- Role-based navigation and route protection.
- Password validation and confirmation.
- Account profile management.
- Password recovery workflows where configured.

### Member and Organization Banking

- Account dashboard and balance display.
- Transaction history and filtering.
- Transfers with recipient validation.
- Deposit request and processing workflow.
- Withdrawal request and approval workflow.
- QR code generation and scanning for account identification.
- Loan information and repayment monitoring.

### Deposit Management

The deposit workflow is designed to support deposits handled by a cashier or administrator.

1. A member or organization submits a deposit request or presents the deposit details.
2. The cashier or administrator identifies the correct account.
3. The administrator records the amount received.
4. The account balance and transaction record are updated when the deposit is successfully processed.
5. The deposit appears in the applicable transaction history and reporting views.

The administrative deposit interface is intended to make it easier to search for and select a specific member or organization account.

Deposit analytics may include weekly, monthly, and yearly totals, deposit dates, and comparisons of organizational deposit activity, depending on the implemented reporting logic.

### Loan Management and Early Payer Reporting

- Loan application and review workflows.
- Loan status monitoring.
- Repayment tracking.
- Identification of qualifying early repayments.
- Early-payer rate and completed-loan summaries.
- Repayment breakdown visualization.
- Loan portfolio summaries.
- CSV export for supported reports.

### Administrative Reports and Analytics

- Transaction volume and transaction type summaries.
- Deposit, withdrawal, and transfer statistics.
- Loan portfolio summaries.
- Early-payer metrics and repayment breakdown charts.
- Searchable and filterable transaction reports.
- CSV exports for supported datasets.

## Technology Stack

| Technology | Purpose |
|---|---|
| Vue 3 | Frontend framework |
| TypeScript | Type-safe application development |
| Vite | Development server and build tool |
| Vue Router 4 | Application routing and navigation |
| Pinia | Shared application state management |
| Axios | HTTP requests to the backend API |
| JSON Server 0.17.4 | Development REST API and data storage |
| Chart.js and vue-chartjs | Charts and analytics visualizations |
| QR code libraries | QR code generation and scanning |
| CSS | Styling and responsive interface design |
| Vitest and Vue Test Utils | Testing tools, where configured |

## Project Folder Structure

The following structure is based on the files visible in the VS Code Explorer for `BanCSU-Updated_Frontend`.

```text
BanCSU-Updated_Frontend/
├── node_modules/
│
├── public/
│   ├── images/
│   └── BanCSULogo.png
│
├── server/
│   ├── server.js
│   └── db.json
│
├── src/
│   ├── router/
│   │   └── index.ts
│   │
│   ├── stores/
│   │   └── bank.ts
│   │
│   ├── views/
│   │   ├── admin/
│   │   │   └── features/
│   │   │       ├── AdminAnalyticsFeature.vue
│   │   │       ├── AdminAuditFeature.vue
│   │   │       ├── AdminDepositFeature.vue
│   │   │       ├── AdminLoansFeature.vue
│   │   │       ├── AdminOrganizationsFeature.vue
│   │   │       ├── AdminOverviewFeature.vue
│   │   │       ├── AdminQueuesFeature.vue
│   │   │       ├── AdminReportsFeature.vue
│   │   │       ├── AdminSettingsFeature.vue
│   │   │       └── AdminUsersFeature.vue
│   │   │
│   │   ├── member/
│   │   │   └── features/
│   │   │       ├── MemberHistoryFeature.vue
│   │   │       ├── MemberLoanFeature.vue
│   │   │       ├── MemberMoneyFeature.vue
│   │   │       ├── MemberProfileFeature.vue
│   │   │       ├── MemberQrFeature.vue
│   │   │       └── MemberScanFeature.vue
│   │   │
│   │   ├── AccountTypeView.vue
│   │   ├── AdminView.vue
│   │   ├── BankingView.vue
│   │   ├── DashboardView.vue
│   │   ├── LoginView.vue
│   │   └── RegisterView.vue
│   │
│   ├── App.vue
│   ├── main.ts
│   ├── styles.css
│   └── vite-env.d.ts
│
├── FEATURES-GUIDE.md
├── index.html
├── package-lock.json
├── package.json
├── README.md
├── tsconfig.app.json
├── tsconfig.app.tsbuildinfo
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

**Folder structure notes:**

- `public/` contains static files, including the BanCSU logo.
- `server/` contains the development server and JSON data file.
- `src/router/` defines application routes and navigation.
- `src/stores/` contains shared application state.
- `src/views/admin/features/` contains modular administrator features.
- `src/views/member/features/` contains modular member features.
- `src/views/` contains the main page components.
- `FEATURES-GUIDE.md` provides additional feature documentation.
- `package.json` contains project dependencies and npm scripts.
- `vite.config.ts` contains Vite development configuration.

*Note: The tree reflects the visible files from your screenshots and may not include hidden files or files inside collapsed folders. `node_modules/` is generated by npm and is normally excluded from Git.*

## Requirements

Before running BanCSU, install:

- [Node.js](https://nodejs.org/)
- npm, included with Node.js
- Visual Studio Code or another code editor
- A modern web browser

## Installation and Setup

### Step 1: Open the project

Open the `BanCSU-Updated_Frontend` folder in Visual Studio Code.

Open the integrated terminal using **Terminal → New Terminal**. Ensure the terminal is in the project root, where `package.json` is located.

### Step 2: Install dependencies

Run:

```bash
npm install
```

Wait for the installation to finish.

### Step 3: Start the application

Run the development command configured in `package.json`:

```bash
npm run dev
```

If the project scripts start both Vite and the backend, both services should run from this command. Otherwise, start the frontend and backend using their configured scripts separately.

## Running the Application

The default Vite frontend address is usually:

```text
http://localhost:5173
```

If the development API is configured to use port `3001`, its local address is:

```text
http://localhost:3001
```

The actual addresses depend on the project configuration and terminal output. Keep the required development processes running while using the application.

## Building the Application

To run the configured TypeScript checks and build the frontend, use:

```bash
npm run build
```

Resolve any reported errors before deploying the application.

## Data and Security Notes

**BanCSU is an academic development project, not a production banking platform.**

- Do not use real financial information or sensitive customer data.
- JSON Server is intended for development and is not a substitute for a secure production banking backend.
- Authentication, authorization, transaction processing, and session handling must be reviewed and hardened before real-world deployment.
- A production system would require secure server-side authorization, password hashing, robust database transactions, audit logging, input validation, and appropriate data protection measures.

## Future Improvements

Possible future enhancements include:

- Stronger authentication and verification workflows.
- More comprehensive transaction audit trails.
- Expanded automated testing.
- Improved deposit and account analytics.
- Enhanced reporting and CSV exports.
- Production database integration.
- Additional accessibility and usability testing.
- Production deployment and security hardening.

---

**BanCSU — Your Money. Your Future.**
