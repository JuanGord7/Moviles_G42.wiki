## Eventual connectivity scenarios

### Scenario 1: Donation Submission While Offline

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

### Scenario 2: Schedule Donation While Offline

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


## Business Questions
Type | Question | Justification
-- | -- | --
Type 3 – Features analysis | Do users engage more with charity profiles or with seasonal campaigns? | Supports strategic decisions on which feature drives more value for users and should be prioritized.

## Features
- F1: Seasonal Campaigns feature enhances user engagement and social impact by promoting time limited donation initiatives that align with real world needs. It encourages users to participate more actively, increases donation frequency during key seasons, and helps organizations raise awareness and resources for specific causes throughout the year.

## Multi-threading/concurrency strategies
- Kotlin: In our app, we implemented a multithreading and concurrency strategy using Kotlin coroutines to handle all database operations. The core idea behind this approach was to execute long running or blocking tasks such as reading or writing data to Firebase without freezing the user interface. We used the launch builder and suspend functions to perform asynchronous database calls safely and efficiently. Each database interaction, such as saving user data or retrieving documents, is executed inside a coroutine scope for example, within viewModelScope.launch. This allows the main thread to remain responsive while the background operations complete independently. We chose coroutines because they provide a lightweight and structured way to handle concurrency compared to traditional threads or callbacks. Coroutines are easier to manage, consume fewer resources, and integrate seamlessly with Jetpack components like ViewModel. This makes them particularly suitable for Android applications that require both responsiveness and scalability.
A clear example of this strategy can be seen in our SignIn and SignUp flows. When a user signs in or registers, the app communicates with the database asynchronously using coroutines. This ensures that while user credentials are being verified or stored, the app remains fluid preventing UI freezes and improving the overall user experience. Additionally, error handling and result collection become more intuitive, as coroutines support structured concurrency and clear control flow.