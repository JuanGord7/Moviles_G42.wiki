## Eventual connectivity scenarios

### Scenario 1: Donation Submission While Offline

- Kotlin:

| **Aspect** | **Description** |
|-------------|----------------|
| **Scenario** | The user fills in the donation form, attaches an image, and submits it while disconnected from the internet. |
| **Problem** | Without connectivity, the app cannot immediately upload the donation data to Firestore. |
| **Strategy** | Temporarily store donation data (form fields, image, and metadata) in local storage using Room. A background task (WorkManager) monitors connectivity and uploads pending donations when the network is available again. |
| **User Feedback** | The user sees a confirmation message like “Donation saved locally. It will be uploaded once you're online.” |
| **App Behavior (Offline)** | Data is saved locally, and the UI marks the donation as “Pending Sync.” |
| **App Behavior (Online Again)** | When connectivity is restored, WorkManager automatically uploads the data to Firebase. A success notification is shown: “Your donation has been successfully synced.” |
| **Technologies Used** | Room (local cache), WorkManager (background sync), Firebase Firestore (remote database), Toast (UI feedback). |
| **Benefits** | Ensures no data loss, provides smooth offline experience, and maintains user trust. |

- iOS:

| **Aspect** | **Description** |
|-------------|----------------|
| **Scenario** | The user fills in the donation form, attaches an image, and submits it while disconnected from the internet. |
| **Problem** | Without connectivity, the app cannot immediately upload the donation data to Firestore. |
| **Strategy** | Cache-first with deferred sync: store the donation locally (fields + metadata + local file paths to photos). When the network returns, a background sync posts only the textual data to Firestore; photos remain on disk and are referenced by path. |
| **User Feedback** | Non-blocking confirmation: “Donation saved locally. It will be uploaded once you’re online.” Badge Pending Sync in the list. |
| **App Behavior (Offline)** | Record is persisted locally and shown as Pending Sync. |
| **App Behavior (Online Again)** | A background sync detects connectivity, pushes pending donations to Firestore, and updates the local status to Synced; after max retries → Failed – Retry CTA. |
| **Technologies Used** | Flutter: Hive/Drift (local queue), path_provider (photo paths), connectivity_plus (signal). iOS: NWPathMonitor (network), BackgroundTasks (BGAppRefreshTask/BGProcessingTask) or DispatchQueue.global for sync, UserNotifications for confirmations. |
| **Benefits** | Ensures no data loss, provides smooth offline experience, and maintains user trust. |

### Scenario 2: Schedule Donation While Offline

- Kotlin:

| **Aspect** | **Description** |
| -- | -- |
| **Scenario** | The user schedules a Pick-Up at Home while the device is offline. |
| **Problem** | Without connectivity the app cannot persist the pickup request to Firestore, risking data loss and a bad UX. |
| **Strategy** | Use a local queue with Room to store the pickup request (address, date/time, note). Enqueue a WorkManager job constrained to NetworkType.CONNECTED that retries until the request is uploaded to Firestore using a client-generated ID for idempotency. |
| **User Feedback** | Immediately show “Pickup saved locally. We’ll sync it when you’re online.” and keep the UI responsive. When synced, a local notification confirms: “Your pickup was uploaded.” |
| **App Behavior (Offline)** | The request is stored in `pending_pickups` table and the UI returns to Home; no network calls are attempted. |
| **App Behavior (Online Again)** | WorkManager wakes up, pushes queued requests to Firestore, deletes them from Room, and posts a confirmation notification. |
| **Technologies Used** | Room (local cache), WorkManager (background/resumable sync), Firebase Firestore (remote DB), Toast/Notifications (UI feedback), MVVM + Repository separation. |
| **Benefits** | Zero data loss, smooth offline experience, battery-friendly retries, and idempotent writes that avoid duplicates. |

- iOS:

| **Aspect** | **Description** |
|-------------|----------------|
| **Scenario** | The user schedules a home pick-up (address, date/time, note) while the device is offline. |
| **Problem** | The request can’t be persisted to Firestore, risking data loss and poor UX. |
| **Strategy** | Enqueue the request in a local queue with a client-generated ID for idempotency. A background task constrained to connectivity flushes the queue when online, deleting local entries upon successful server write. |
| **User Feedback** | Immediately show: “Pickup saved locally. We’ll sync it when you’re online.” When synced, deliver a local notification: “Your pickup was uploaded.” |
| **App Behavior (Offline)** | Insert into a pending_pickups store and return to Home; no network calls. |
| **App Behavior (Online Again)** | Background task wakes, posts queued requests to Firestore, removes them from local storage, and confirms success. |
| **Technologies Used** | Flutter: Hive/Drift (queue), repo pattern + retries/backoff. iOS: NWPathMonitor (connectivity trigger), BackgroundTasks. |
| **Benefits** | Reliable, idempotent writes; battery-friendly retries; seamless UX with transparent confirmations. |

### Scenario 3: Donation Map While Offline

- Kotlin:

| **Aspect** | **Description** |
| -- | -- |
| **Scenario** | The user opens the donation map to view nearby donation points while the device is offline. |
| **Problem** | Without connectivity, the app cannot download or refresh the map tiles or fetch updated donation point data from Firestore. |
| **Strategy** | If the app detects no network and no previously cached data, a blocking message is displayed informing the user that an internet connection is required to load the map for the first time. If donation points have already been saved locally, the app loads them from Room and shows them on the map using the device’s GPS location (which works offline). The app operates in a limited “offline mode” until connectivity is restored. |
| **User Feedback** | If no cached data exists: show an overlay message “Internet connection required to load the map.” If cached data exists: show a non-blocking toast “You are offline. Showing locally saved donation points.” |
| **App Behavior (Offline)** | If it’s the first time and no local data: The map view is blocked with an explanation overlay. If local data exists: Donation points are loaded from Room, and the user’s GPS location updates normally. No network calls are made. |
| **App Behavior (Online Again)** | When connectivity is restored, the app automatically fetches the latest donation points from Firestore, updates the Room cache, and removes the offline message. Map tiles are reloaded normally. |
| **Technologies Used** | Room (local cache for donation points), Fused Location Provider (GPS updates), ConnectivityManager (network state monitoring), Firebase Firestore (remote DB), Toast/UI overlay (feedback). |
| **Benefits** | Provides a graceful offline experience for returning users, avoids app crashes or empty maps, ensures data consistency when back online, and maintains access to essential location features even without Internet. |

- iOS:

| **Aspect** | **Description** |
|-------------|----------------|
| **Scenario** | The user opens the donation map when the internet is slow or unavailable. |
| **Problem** | The app can’t refresh donation points or map tiles for a first-time user; returning users may see stale data. |
| **Strategy** | Cache-then-network for donation points. First-time with no cache → show an explanatory overlay; if cache exists → render cached pins instantly and refresh when online. GPS location updates continue offline. |
| **User Feedback** | If no cache: blocking overlay “Internet required to load the map the first time.” If cache exists: non-blocking banner “Offline: showing locally saved donation points.” |
| **App Behavior (Offline)** | First time + no cache → block map with explanation. If cache exists → load pins from local storage; continue showing user location from GPS. |
| **App Behavior (Online Again)** | Fetch latest points, update local cache, refresh the map; tiles load normally. |
| **Technologies Used** | Flutter: Hive/Drift (points cache), Google Maps iOS SDK plugin, flutter_cache_manager (static icons). iOS: Core Location (GPS), NWPathMonitor (network state). |
| **Benefits** | Graceful offline maps, avoids empty screens/crashes, consistent data when back online, essential location features even without internet. |

## Business Questions
Type | Question | Justification
-- | -- | --
Type 3 – Features analysis | Do users engage more with charity profiles or with seasonal campaigns? | Supports strategic decisions on which feature drives more value for users and should be prioritized.
Type 3 – Features analysis | Do users prefer “Schedule Pick-Up” or “Drop-off Location” after starting a donation? | Helps determine which action users choose more often, guiding UX adjustments and communication strategies for the preferred method.
Type 3 – Features analysis | Which filter is applied more on the map — By Category or By Distance? | Supports strategic design decisions about which map controls provide the most value and should receive further performance or UX optimization.
Type 3 – Features analysis | Which functionalities (filters, stories, impact dashboards, volunteering options) are used the least per week? | Helps decide whether to improve, remove, or redesign underused features.
Type 3 – Features analysis | What combination of filters (cause/access/schedule) has the highest demand and which donation points are most used by users? | A tracking system was implemented that automatically records filter usage and donation point selections. Data is aggregated to identify the most popular filter combinations and the most visited points, displayed in a dashboard with charts. This information enables strategic decisions about resource distribution and improves user experience based on real usage data.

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

4. **FS4 – Schedule Donations**
- Users can schedule the donation of an item with date and hour
- The app collects the information about the item and the date that is planned to be donated.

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

10. **FS10 – Seasonal Campaigns**
- Enhances user engagement and social impact by promoting time limited donation initiatives that align with real world needs.
- It encourages users to participate more actively, increases donation frequency during key seasons, and helps organizations raise awareness and resources for specific causes throughout the year.

   


## Multi-threading/concurrency strategies
- Kotlin: In our kotlin app, we implemented a multithreading and concurrency strategy using Kotlin coroutines to handle all database operations. The core idea behind this approach was to execute long running or blocking tasks such as reading or writing data to Firebase without freezing the user interface. We used the launch builder and suspend functions to perform asynchronous database calls safely and efficiently. Each database interaction, such as saving user data or retrieving documents, is executed inside a coroutine scope for example, within viewModelScope.launch. This allows the main thread to remain responsive while the background operations complete independently. We chose coroutines because they provide a lightweight and structured way to handle concurrency compared to traditional threads or callbacks. Coroutines are easier to manage, consume fewer resources, and integrate seamlessly with Jetpack components like ViewModel. This makes them particularly suitable for Android applications that require both responsiveness and scalability.
A clear example of this strategy can be seen in our SignIn and SignUp flows. When a user signs in or registers, the app communicates with the database asynchronously using coroutines. This ensures that while user credentials are being verified or stored, the app remains fluid preventing UI freezes and improving the overall user experience. Additionally, error handling and result collection become more intuitive, as coroutines support structured concurrency and clear control flow.

- Flutter: The strategy combines Dart's Future.wait() and preparation for Flutter's compute() to execute independent operations in parallel without blocking the main UI thread. In LocationProvider.init(), loading donation points from the datasource and obtaining the current GPS location execute simultaneously using Future.wait(), reducing initial load time from approximately double the slowest operation's time to just the slowest operation's time. In AnalyticsProvider.loadStats(), filter combination statistics and point usage statistics load in parallel from Firestore, allowing both database queries to execute concurrently instead of sequentially. For heavy computations like sorting large lists of points by distance using the Haversine formula, the structure was prepared in sort_points_compute.dart to use compute() in a separate isolate, keeping the UI fully responsive even when processing hundreds of points. This concurrency approach significantly improves performance, reduces perceived load time, and keeps the UI fully responsive during all background operations, following Flutter asynchronous programming best practices.

## Local storage managing strategies

- Kotlin: In our Kotlin app, we implemented a local storage management strategy using Room Database to ensure that donations and donation points are properly handled even when the device is offline. The core idea behind this approach is to guarantee data persistence and continuity of user actions regardless of network availability. When a user attempts to make a donation without an internet connection, the donation data is temporarily saved in a local Room database as a pending record. This ensures that no donation is lost, even if the network is unavailable at the time of submission. Similarly, donation points displayed on the map are also saved locally. This strategy combines offline-first principles with data synchronization mechanisms to create a reliable user experience. Users can continue interacting with the app, donating items, and viewing donation points without disruption. The Room database provides structured local persistence, while Firebase ensures that all data remains consistent across devices once connectivity returns. By integrating local storage with asynchronous operations, we ensure smooth synchronization and minimal user impact. This makes the application robust against network failures and enhances overall reliability and usability.

- Flutter: Local storage is implemented using SharedPreferences to persist critical data directly on the device and enable full functionality without an internet connection. The system stores three main types of data: filter preferences (Cause, Access, Schedule) are automatically saved in LocalStorageDataSource.saveFilterPreferences() every time the user changes a filter in LocationProvider.setFilters(), and are restored immediately when initializing the app via LoadFilterPreferences, allowing users to continue where they left off. The last known location is cached locally using SaveLastLocation when a valid GPS location is obtained, and is retrieved with LoadLastLocation if GPS fails or is unavailable, providing a continuous experience even without GPS signal. Donation points are cached via CacheDonationPoints after each successful load from the datasource, stored as serialized JSON in SharedPreferences along with a timestamp. The LoadCachedPoints method verifies that the cache is valid (less than 24 hours) before returning data, and if the cache has expired or doesn't exist, returns null to force an update. The strategy follows a "cache-first" approach: in LocationProvider.init(), cached data is first loaded and displayed for immediate user response, then network operations execute in the background to update with fresh data. If the connection fails or network operations fail, the app continues functioning perfectly with locally stored data, ensuring users can always view donation points and use saved filters. This implementation significantly improves user experience by eliminating initial wait times, enables full offline usage, and maintains application continuity regardless of network or GPS status.

## Eventual connectivity strategies

- Kotlin: In our Kotlin application, we implemented an eventual connectivity strategy to ensure that all user actions—especially donations and data synchronization are successfully completed once network access becomes available. The main goal of this strategy is to provide a seamless user experience in environments with unstable or intermittent connectivity. When users perform actions such as submitting a donation while offline, the app first stores the donation data locally using Room Database. Instead of showing an error or blocking the process, the app notifies the user that their donation has been saved locally and will be uploaded automatically once the device reconnects to the internet. This approach ensures eventual consistency, meaning that all data will eventually synchronize with Firebase when the network connection is restored. The synchronization process is handled asynchronously through Kotlin coroutines. When connectivity is detected again, a background coroutine automatically triggers the syncPendingDonations() function, which attempts to upload all pending local donations to Firebase. If the upload is successful, the local entries are removed, ensuring data consistency between local and remote storage. Additionally, the same strategy applies to donation points and user information. Cached map data and user actions are updated progressively to reflect the latest state from Firebase once the connection stabilizes. This asynchronous and resilient approach prevents data loss and avoids blocking the user interface, even during network fluctuations. By combining coroutines with local persistence and connectivity monitoring, our eventual connectivity strategy enables the app to operate efficiently in both offline and online modes. This design improves user trust, maintains data integrity, and ensures that all operations are eventually completed, achieving a smooth transition between disconnected and connected states.

## Caching strategy

- Kotlin: In our Kotlin app, we implemented a local caching strategy for the “Charities” feature using Room Database to ensure that information about charitable organizations remains accessible even when the device is offline. The main goal of this approach is to provide fast data retrieval, minimize unnecessary network requests, and maintain usability under poor or no internet connectivity. When the app launches, it first attempts to load the list of charities from the local Room database. If the cached data exists and is still valid, it is displayed immediately, providing a fast and smooth user experience. Otherwise, the app fetches updated data from the remote source and stores it locally for future access.This strategy effectively combines local caching with network synchronization. It ensures that users can always view the list of available charities, their descriptions, and active campaigns, regardless of connectivity. The Room database serves as a structured local cache layer, while simulated remote data fetching (or potential integration with Firebase) provides up-to-date information when a network connection is available. By integrating asynchronous operations through coroutines, the app maintains a responsive interface and seamless data updates. Overall, this caching implementation enhances reliability, performance, and user satisfaction by applying offline-first principles and ensuring consistent access to charity information across sessions.

## Repositories
- Android: [https://github.com/jjhc726/kotlin_app.git](https://github.com/jjhc726/kotlin_app.git)
- Flutter: [https://github.com/k-verah/donation-app.git](https://github.com/k-verah/donation-app.git)

## Ethics

[Ethics Component Video](https://youtu.be/NYjUsEiInaM)