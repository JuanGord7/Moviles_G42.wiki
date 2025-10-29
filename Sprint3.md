## Eventual connectivity scenarios

### 🛰️ Scenario 1: Donation Submission While Offline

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
