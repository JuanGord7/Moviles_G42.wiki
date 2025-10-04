# Sprint 2 - App Implementation

##  Business Questions

In Sprint 1, the BQs we proposed were more general, helping us to explore the main categories (telemetry, user experience, feature analysis, data value, and mixed).

For Sprint 2, we refined and improved these BQs in two main ways:
1. More actionable and measurable: We reformulated questions to avoid yes/no formats and to ensure that each one can be answered with concrete data and visualizations.
2. Direct alignment with implemented features: Each BQ is now explicitly connected to one or more features developed in Sprint 1 (e.g., FS3 – Map with filters, FS7 – Impact dashboard, FS9 – Donation tagging, FS10 – Home pickup).

This evolution shows continuity: the initial BQs guided our design, and now the refined BQs validate our implementation with specific data-driven insights.

| **Business Question** | **Type** | **Rationale** | **Visualization / Metric** | **Associated Feature (FS)** |
|------------------------|----------|---------------|-----------------------------|------------------------------|
| In which screen or feature does the app crash most often, and on which devices/OS versions? | Type 1 – Telemetry | Detects stability issues and helps prioritize fixes. | Crash logs per feature/OS, bar chart. | General app telemetry (all views) |
| What is the average upload time for a clothing photo in Quick Donate across different devices? | Type 1 – Telemetry | Ensures smooth performance and prevents frustration. | Average & p95 latency, grouped bar chart. | FS9 – Donation tagging (photo upload) |
| How many days have passed since a user’s last donation? | Type 2 – User Experience | Enables re-engagement campaigns and personalized reminders. | Retention curve, histogram. | FS4 – Inactivity Donation Notifications |
| How many donations have been made by all users this month? | Type 2 – User Experience | Provides feedback on community activity and fosters collective impact awareness. | Global KPI counter, trend line, bar chart by week. | FS7 – Track Donation Impact |
| What is the closest charity to the user’s current location? | Type 2 – User Experience | Improves convenience by suggesting the nearest donation option. | Map with distance markers, nearest point metric. | FS3 – Locate Nearby Donation Point |
| Which functionalities are used less than three times per week on average? | Type 3 – Features Analysis | Supports decisions about improving, redesigning, or removing underused features. | Weekly usage by feature, bar chart. | FS3 – Map with filters, FS6 – Charity profiles, FS4 – Notifications |
| Do donors interact more with NGO profiles or with seasonal campaigns? | Type 3 – Features Analysis | Guides prioritization of content that drives higher engagement. | Engagement comparison chart. | FS6 – Charity profiles + FS4 – Campaign notifications |
| Which neighborhoods generate the highest number of donation requests, and at what times? | Type 4 – Data Value | Provides NGOs and sponsors with insights to plan local campaigns. | Heatmap by neighborhood, time-series plot. | FS3 – Map with filters + FS10 – Home pickup |
| What types of clothing are donated the most by season or region? | Type 4 – Data Value | Helps NGOs prepare targeted campaigns and logistics planning. | Stacked bar chart by clothing type/region. | FS9 – Donation tagging |
| Do crashes during photo upload reduce the overall donation completion rate? | Type * – Mixed | Links technical issues with user experience outcomes. | Correlation between crashes and funnel drop-off. | FS9 – Donation tagging |
| Do users prefer scheduling a home pickup or delivering donations at physical points? | Type 3 – Features Analysis | Evaluates comparative usefulness of FS10 vs FS3. | % of donations per method, comparative chart. | FS10 – Home pickup + FS3 – Map with filters |


##  Analytics pipeline (AP)

flowchart LR
  subgraph Client["Android app (Compose)"]
    A1[FS1/FS2 Auth events]:::e
    A2[FS3 Map interactions]:::e
    A3[FS5 Donation started/complete]:::e
    A4[FS6/FS4 Notif opens]:::e
  end

  subgraph Firebase
    FAuth[(Firebase Auth)]
    FStore[(Firestore\n(donations, users, Engagement))]
    FCM[(FCM)]
    FAn[(Firebase Analytics SDK)]
    GCS[(Cloud Storage\n(images))]
  end

  subgraph Streaming / ETL
    EXP[BigQuery Export<br/> (Analytics → BigQuery)]:::svc
    CF1[Cloud Functions\n(triggers on Firestore writes)]:::svc
    PS[(Pub/Sub)]:::svc
    DF[Dataflow / Cloud Run ETL\n(optional enrichment)]:::svc
  end

  subgraph Warehouse
    BQraw[(BigQuery RAW)]:::db
    BQstg[(BigQuery STG)]:::db
    BQm[(BigQuery MARTS)]:::db
  end

  subgraph BI & Activation
    LS[Looker Studio / BI]:::svc
    ADHOC[Notebooks / ad-hoc SQL]:::svc
    CF2[Cloud Functions: Segments → FCM]:::svc
  end

  %% edges
  Client -->|login/register| FAuth
  Client -->|donation, map, notif events| FAn
  Client -->|donation photos| GCS
  Client -->|donation records| FStore
  FStore -- onWrite --> CF1 --> PS --> DF --> BQraw
  FAn -- daily export --> EXP --> BQraw
  BQraw -->|dbt models| BQstg --> BQm
  BQm --> LS
  BQm --> ADHOC
  BQm -->|inactivity segments / goals| CF2 --> FCM

classDef e fill:#EEF,stroke:#557
classDef svc fill:#F7F3,stroke:#999
classDef db fill:#FFF,stroke:#333,stroke-width:2px



##  Architectural design (AD)
...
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


