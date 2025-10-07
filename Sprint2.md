# Sprint 2 - App Implementation

##  Business Questions

In Sprint 1, the BQs we proposed were more general, helping us to explore the main categories (telemetry, user experience, feature analysis, data value, and mixed).

For Sprint 2, we refined and improved these BQs in two main ways:
1. More actionable and measurable: We reformulated questions to avoid yes/no formats and to ensure that each one can be answered with concrete data and visualizations.
2. Direct alignment with implemented features: Each BQ is now explicitly connected to one or more features developed in Sprint 1 (e.g., FS3 – Map with filters, FS7 – Impact dashboard, FS9 – Donation tagging, FS10 – Home pickup).

This evolution shows continuity: the initial BQs guided our design, and now the refined BQs validate our implementation with specific data-driven insights.

| **Business Question** | **Type** | **Rationale** | **Visualization / Metric** | **Associated Feature (FS)** |
|------------------------|----------|---------------|-----------------------------|------------------------------|
| How many days have passed since a user’s last donation? | Type 2 – User Experience | Enables re-engagement campaigns and personalized reminders. | Retention curve, histogram. | FS4 – Inactivity Donation Notifications |
| How many donations have been made by all users this month? | Type 2 – User Experience | Provides feedback on community activity and fosters collective impact awareness. | Global KPI counter, trend line, bar chart by week. | FS7 – Track Donation Impact |
| What is the closest charity to the user’s current location? | Type 2 – User Experience | Improves convenience by suggesting the nearest donation option. | Map with distance markers, nearest point metric. | FS3 – Locate Nearby Donation Point |
| Do users prefer scheduling a home pickup or delivering donations at physical points? | Type 3 – Features Analysis | Evaluates comparative usefulness of FS10 vs FS3. | % of donations per method, comparative chart. | FS10 – Home pickup + FS3 – Map with filters |
| At what times of the day are most donations made? | Type 2 – Behavioral Insight | Helps identify the time ranges (morning, afternoon, night) when users are more active, enabling the optimization of notifications, campaigns, and scheduling recommendations. | Bar chart segmented by time range (Morning, Afternoon, Night) | FS7 – Dashboard: Donation Time Analysis |


##  Analytics pipeline (AP)
* [Analytic pipeline](https://github.com/JuanGord7/Moviles_G42/blob/main/Analytics%20Pipelines/Analityc%20pipeline.png)


Component | Description | Responsibilities | Interaction / Flow
-- | -- | -- | --
UI Screen (Android Compose) | Represents the user interface where users interact with the app. | Collects user input for login, register, or donations and displays data updates. | Sends user actions to the ViewModel.
ViewModel | Acts as the mediator between the UI and the Repository layer. | Handles logic, manages UI state, and triggers repository operations (register, login, donation). | Receives input from the UI and calls repository functions.
User/Donation Repository | Central layer that connects the app logic with Firebase services. | Executes authentication through Firebase Auth, writes and reads data in Firestore, and uploads structured data to Cloud Storage. | Communicates with Firebase Auth, Firestore, and Cloud Storage using coroutines.
Firebase Auth | Firebase authentication service. | Manages user registration and login, and issues ID tokens. | Sends tokens to the Repository for validating user identity and session.
Firestore | Cloud Firestore database used by the app. | Stores user profiles and donation data; enforces access using security rules. | Receives data requests from Repository and applies read/write permissions.
Cloud Storage | Cloud file storage managed by Firebase. | Used to upload and store structured data (text/JSON) related to donations, since image uploads are not implemented. | Repository uploads backup or detailed donation information as text.
Security Rules | Firebase Firestore and Storage security layer. | Ensures users only access their own data, validating ID tokens for secure operations. | Validates each read/write operation triggered by the Repository.



##  Architectural design (AD)
* [Architectural design](https://github.com/JuanGord7/Moviles_G42/blob/main/ArquitectureDiagram/arquiDiagram.png)




**Data flow**

Step | From | To | Purpose
-- | -- | -- | --
Auth | Login/Register UI | Firebase Auth | Create or sign in user
Donate | QuickDonationActivity -> DonationViewModel | DonationRepository -> Firestore | Persist donation and image
Monthly list | HomePageActivity -> DonationViewModel | DonationRepository -> Firestore listener | Load and keep the month donations
Map | InteractiveMapActivity -> DonationMapViewModel | Google Maps SDK | Show donation points and filters
Notifications | Firestore events / schedulers | NotificationsRepository -> FCM -> MyFirebaseMessagingService | Send/receive push alerts
Display alerts | MyFirebaseMessagingService | NotificationsViewModel / Home bottom sheet | Show notification history and last donation time


**Design patterns and tactics**

Pattern / Tactic | Where used | Why
-- | -- | --
MVVM + Repository | UI <-> ViewModels <-> Repositories | Separation of concerns, testability, single source of truth
Observer | ViewModels -> UI | Real time, lifecycle aware updates
Service abstraction | MyFirebaseMessagingService, Google Maps | Isolate SDK/platform from domain
DTO/Mapping | Repositories <-> Firestore/Storage | Decouple app models from backend schema
serverTimestamp | DonationRepository | Consistent ordering and resilience
Dependency inversion | UI depends on repos instead of SDKs | Easier testing and backend swaps


**Firebase services**

Firebase Service | Used by | Key data
-- | -- | --
Auth | UserRepository | User accounts (email/password)
Firestore | DonationRepository, NotificationsRepository | donations, engagement, indexed queries
Cloud Storage | DonationRepository | Donation images
FCM | NotificationsRepository, MyFirebaseMessagingService | Push messages and tokens




## List of implemented features (IF)

1. **FS1 – User Registration**
   - Users can register with email and password.
   - Input is validated, account is created, and a welcome message is displayed.

2. **FS2 – User Login**
   - Users can login with email and password.
   - Input is validated and the user can enter to the home page in their own account.

3. **FS3 – Locate Nearby Donation Point**
   - Interactive map shows the nearest donation locations using GPS.
   - Includes filters by cause, opening hours, and accessibility options.

4. **FS4 – Inactivity Donation Notifications**
   - The system tracks the time since the user’s last donation.
   - When 30 days of inactivity are reached, the app sends a personalized notification to encourage a new donation.

5. **FS5 – Quick Donate with Photo**
   - Donors can quickly donate by taking a photo of clothes and adding a description.
   - The app uploads the photo, categorizes items, and suggests suitable charities.

6. **FS6 – Donation notifications**
   - The system detects when the user has made any donation.
   - When the user just made a donation, the app sends a notification showing that the user completed the donation and shows the date of the donation.

7. **FS7 – Track Donation Impact**
   - Includes a monthly list of all user donations to highlight recent activity and community impact.

8. **FS8 – Last month donations**
   - The app adds to the home page the donations made by the user in the last month.


9. **FS9 – Tag Clothes for Donation**
   - Users can tag their donations with predefined categories (e.g., shirts, jackets).
   - The system saves tags and links them to donation records.


## Repositories:
- Android: [https://github.com/jjhc726/kotlin_app.git](https://github.com/jjhc726/kotlin_app.git)
- Flutter: [https://github.com/k-verah/donation-app.git](https://github.com/k-verah/donation-app.git)

## Ethics:

[Ethics Component Video](https://youtu.be/FbSJzvMXzW8)