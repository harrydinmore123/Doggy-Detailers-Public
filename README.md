# Doggy Detailers: A Full-Stack SaaS Ecosystem

### 📱 App Previews

**Management App (DDMA)**

<p align="left">
  <img src="screenshot5.png" width="18%" alt="Management App Screenshot 1" />
  <img src="screenshot1.png" width="18%" alt="Management App Screenshot 2" />
  <img src="screenshot2.png" width="18%" alt="Management App Screenshot 3" />
  <img src="screenshot3.png" width="18%" alt="Management App Screenshot 4" />
  <img src="screenshot4.png" width="18%" alt="Management App Screenshot 5" />
</p>

**Client App (DDCA)**

<p align="left">
  <img src="screenshot6.png" width="18%" alt="Client App Screenshot 1" />
  <img src="screenshot7.png" width="18%" alt="Client App Screenshot 2" />
  <img src="screenshot8.png" width="18%" alt="Client App Screenshot 3" />
  <img src="screenshot9.png" width="18%" alt="Client App Screenshot 4" />
  <img src="screenshot10.png" width="18%" alt="Client App Screenshot 5" />
</p>

A professional grooming management suite and client-facing mobile application.
This repository serves as a public documentation hub for a multi-repo private project. It demonstrates the architecture, data modeling, and deployment of a commercial-grade serverless ecosystem.

## 📱 The Ecosystem at a Glance

The system is comprised of three primary components designed for scalability and high-performance mobile UX:

- **Management App (DDMA):** A React Native (New Architecture) "Admin" tool for business owners to manage schedules, clients, dogs, and billing.
- **Client App (DDCA):** A customer-facing React Native app for 2FA login, live booking, gallery viewing, and at-home care instructions.
- **Serverless API:** A Node.js/TypeScript backend running on Azure Functions, backed by Azure SQL and Azure Blob Storage.

## 🏗 System Architecture

```mermaid
graph TD
    subgraph "Mobile Clients (React Native / Expo)"
        A[Client App - DDCA]
        B[Management App - DDMA]
    end

    subgraph "State Management"
        A --> Z1[Zustand Store]
        B --> Z2[Zustand Store]
    end

    Z1 & Z2 <-->|REST API / Auth| C{Azure Functions}

    subgraph "Cloud Infrastructure (Azure)"
        C --> D[(Azure SQL Database)]
        C --> E[Azure Blob Storage]
        C --> F[Application Insights]
    end

    subgraph "External Services"
        C <--> G[Twilio SMS API]
        A & B <--> H[Expo Push Notifications]
    end

    style C fill:#0078d4,color:#fff
    style D fill:#0078d4,color:#fff
    style E fill:#0078d4,color:#fff
```

The "Single-Request Hydration" Pattern
To ensure a "snappy" mobile experience, I designed a Consolidated Data Pattern. Instead of making 10+ API calls on app boot, the mobile clients hit a single Azure Function. This function executes a complex SQL View that joins Clients, Dogs, Services, and Jobs, returning a single JSON payload that hydrates the global Zustand store instantly.
🛠 Tech Stack
Frontend (Mobile)
Framework: React Native 0.81 (Expo 54) with New Architecture (Fabric) enabled.
State Management: Zustand (Global Store) + React Context.
Navigation: React Navigation v7 / Expo Router.
Validation: Zod (Schema-based form validation).
Styling: Styled-Components & React Native Paper (Material Design).
Distribution: EAS (Expo Application Services) for CI/CD and App Store/Play Store submissions.
Backend (Serverless & Database)
Runtime: Azure Functions v4 (Node.js & TypeScript).
Database: Azure SQL (Managed relational database).
Communication: Twilio API for 2FA and two-way SMS integration.
Storage: Azure Blob Storage for dog photos and legal consent forms.
ORM/Querying: Raw mssql with heavy use of Stored Procedures and Table-Valued Parameters (TVPs) for atomic, high-performance writes.
🌟 Key Engineering Challenges & Solutions

1. Atomic Batch Transactions (SQL TVPs)
   Challenge: When adding a new client, the system often needs to add multiple dogs and service preferences simultaneously. Multiple API calls would risk data inconsistency.
   Solution: I implemented SQL Table-Valued Parameters (TVPs). This allows the API to pass an entire array of "Dog" objects to a single Stored Procedure, ensuring the Client and all associated Dogs are created in a single atomic transaction.
2. High-Security Auth on a Budget
   Challenge: Providing secure access for clients without the overhead of a full identity provider like Auth0.
   Solution: Built a custom 2FA SMS Flow using Twilio. The backend generates a secure OTP, validates it, and issues a session token. On the mobile side, I implemented session persistence using AsyncStorage and a re-validation hook on app cold-starts.
3. Offline-Ready State Management
   Challenge: Mobile users (especially groomers on the go) may have spotty internet.
   Solution: Leveraged Zustand to create a centralized state. By fetching the "Consolidated Data" at boot and storing it in-memory, the apps remain fully functional and "read-fast" even if the connection drops during a session.
   📸 Project Deep Dive
   The Management App
   Dynamic Calendar: Built using react-native-calendars, allowing the owner to manage high-volume daily bookings.
   Image Pipeline: Integration with react-native-image-crop-picker and Azure Blob Storage to document grooming results and store legal consent signatures.
   The Client App
   Live Booking: Real-time availability checks against the Azure SQL database.
   At-Home Care: A specialized feature providing owners with tailored care tips for their specific breeds, driven by structured data from the management app.
   🚀 DevOps & Deployment
   CI/CD: Managed via Azure DevOps and EAS Build.
   Environments: Strict separation of local and production configurations using environment variables and local.settings.json.
   Monitoring: Leveraging Azure Application Insights for backend telemetry and error tracking.
   Note on Code Access:
   The source code for these repositories is private for proprietary reasons. However, I am happy to walk through the codebase, architectural diagrams, or provide a live demo during an interview.
   Contact: [Your Name] – [Your Email/Website/LinkedIn]
