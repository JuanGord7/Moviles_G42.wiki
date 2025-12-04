## Value Proposition

Our app creates value by making clothing donation effortless, reliable, and meaningful for users while giving charities digital support they rarely have access to. By combining an intuitive experience with strong offline-first behavior, background synchronization, and personalized matchmaking between donors and foundations, the app increases the volume, consistency, and quality of donations reaching vulnerable communities. This not only strengthens the circular economy but also reduces waste and improves access to clothing for those who need it most.

At the same time, the platform generates important operational and behavioral insights that help foundations improve planning, measure demand, and understand how donors interact with their services. These insights support a sustainable revenue model based on analytics, visibility services, and sponsored campaigns; ensuring the app remains free for donors while providing high value to foundations. The data collected is used ethically to enhance reliability, optimize logistics, and deepen impact, positioning the app as a modern digital infrastructure for social good.

# Micro-optimization strategies

## **A. Profiling BEFORE (Inefficient Implementation)**

<img width="975" height="499" alt="image" src="https://github.com/user-attachments/assets/667535e8-3cae-45ab-b489-67f14ac4db20" />
<img width="975" height="493" alt="image" src="https://github.com/user-attachments/assets/12797081-e13f-4835-90de-3a5ca1c4f860" />


Before the optimization, the profiling screenshots show that the CPU usage was consistently elevated during the lifetime of the Map screen. The issue came from an overly complex `LaunchedEffect` that re-ran multiple times per second, triggered by multiple keys (`isMapLoaded`, `markersCreatedCount`, `visiblePoints`, `currentNearestPoint`).

Inside this effect, the app was:

* recalculating the nearest donation point repeatedly
* running a `while` loop with delays until the marker existed
* calling `showInfoWindow()` multiple times
* delaying the composition with unnecessary suspensions

This produced **continuous recompositions**, redundant background work, and noticeable CPU overhead.
Memory remained mostly stable because the issue was CPU-related, not due to object retention.

---

## **B. Optimization Implementation**

### **BEFORE (Expensive `LaunchedEffect`)**

```kotlin
LaunchedEffect(isMapLoaded, markersCreatedCount.intValue, visiblePoints, currentnearestPoint?.id) {
    if (!isMapLoaded) return@LaunchedEffect
    if (visiblePoints.isEmpty()) return@LaunchedEffect
    if (markersCreatedCount.intValue < visiblePoints.size) return@LaunchedEffect

    delay(100)

    viewModel.findAndShowClosestPoint()

    val nearest = viewModel.currentnearestPoint.value ?: return@LaunchedEffect

    var attempts = 0
    val maxAttempts = 10
    while (!markerStates.containsKey(nearest.id) && attempts < maxAttempts) {
        delay(50)
        attempts++
    }

    markerStates[nearest.id]?.let { ms ->
        ms.showInfoWindow()
        viewModel.selectedMarkerState.value = ms
    }
}
```

### **Problems**

* `LaunchedEffect` triggered excessively
* CPU waste due to repeated nearest-point calculations
* Busy-wait loop with repeated delay calls
* Logic tightly coupled to marker creation timing
* Multiple conditions firing recompositions

---

### **AFTER (Optimized & Minimal `LaunchedEffect`)**

```kotlin
LaunchedEffect(userLocation, visiblePoints, isMapLoaded) {
    viewModel.findAndShowClosestPoint()

    markerStates[currentnearestPoint?.id]?.let { ms ->
        ms.showInfoWindow()
    }
}
```

### **Techniques Used**

* **Removed unnecessary recompositions** by reducing the key set
* **Eliminated polling loops** (`while` + delays)
* **Reduced logic inside the effect** → faster and cleaner execution
* **Removed dependency on marker creation timing**
* **Kept the effect only tied to meaningful state changes**

This reduces CPU work significantly and stabilizes UI thread activity.

---

## **C. Profiling AFTER**
<img width="975" height="506" alt="image" src="https://github.com/user-attachments/assets/0ad540aa-9229-4b8a-beaa-617a69b555e6" />
<img width="975" height="473" alt="image" src="https://github.com/user-attachments/assets/12e7aa3e-6c26-4b73-9e33-28a9f62563d4" />


In the “After” profiling screenshots:

### **CPU**

* CPU usage shows a **clear reduction**, especially during map movement and location updates.
* The app no longer performs constant recalculations or delayed loops.
* UI thread is more idle → smoother panning and faster interactions.

### **Memory**

* Memory remains almost unchanged, which is expected.
  The optimization targeted **recompositions and CPU load**, not memory leaks.

### **Conclusion**

The optimization successfully reduced CPU workload by simplifying the reactive logic and removing redundant work inside the `LaunchedEffect`. The map screen now triggers only necessary recompositions, leading to better responsiveness and more predictable performance.

---

## Donation Flow

### Without multi-threading

<img width="1822" height="806" alt="image" src="https://github.com/user-attachments/assets/2c48e032-754c-4e73-a0e3-e8592dc894b9" />

### With multi-threading

<img width="1818" height="586" alt="image" src="https://github.com/user-attachments/assets/c9c8ba37-3ca5-4930-b898-4cc9dcfb3c08" />

### Use of Multi-Threading When Communicating With a Remote Database

When interacting with a remote database, multi-threading is often introduced to prevent blocking the main execution flow. Database operations—especially network-dependent ones—can experience variable latency due to factors such as connection overhead, server load, or data volume. Offloading these operations to background threads helps maintain a responsive application by ensuring that the main thread is not forced to wait while remote calls complete.

After applying a micro-optimization strategy to our donation flow, we measured performance with and without multi-threading. In our current environment, the difference in memory usage and response time is minimal. This is likely because the number of database operations is still relatively low, and the remote service responds quickly under normal load. As a result, the influence of threading on overall performance is not yet significant.

However, it would be interesting to evaluate this approach in a scenario with higher query volume or increased database latency. In such environments, the benefits of multi-threading become more pronounced, helping prevent bottlenecks and improving throughput when multiple operations are queued or when the server takes longer to respond. Further testing in a heavier or more realistic production-like workload would likely provide clearer insights into its impact.

### Performance Analysis: Before vs After Micro-Optimization Implementation

Before 
<img width="1502" height="1012" alt="Screenshot 2025-11-29 at 4 48 40 AM" src="https://github.com/user-attachments/assets/ea6b7c33-12d7-4b7c-a16c-176b8a7d53da" />

After 
<img width="1498" height="1009" alt="Screenshot 2025-11-29 at 4 53 58 AM" src="https://github.com/user-attachments/assets/41fc1939-9add-4dac-89fd-92a5283abc66" />

The performance analysis images summarize the impact of the implemented micro-optimizations by comparing execution metrics before and after the changes. The first table shows improvements in key CPU threads, particularly a reduction in Main Thread workload (-4.9%) and a significant decrease in Runner Thread time (-20.2%), which indicates a more efficient distribution of tasks across background threads. The rendering analysis highlights minor increases in paint operations, likely due to normal variability or additional visible UI elements, but these do not negatively affect overall responsiveness. The conclusions section demonstrates that, although total execution time remains similar, the internal distribution of work is notably improved, reducing UI blocking and enhancing smoothness. Finally, the summary confirms that multithreading, caching, and eventual connectivity are functioning as intended, with heavy computations shifted off the main thread and faster initial load times due to cache usage.


## Implemented features

| Implemented Feature | Sprint | Local Storage Strategy(ies) | Multi-threading Strategy(ies) | Caching Strategy(ies) | Eventual Connectivity Strategy(ies) |
|---------------------|--------|------------------------------|-------------------------------|------------------------|--------------------------------------|
| Users can register with email and password. Input is validated, the account is created, and a welcome message is displayed. | 2 | Kotlin: Room DB for offline persistence of user data. Flutter: SharedPreferences for session and state continuity. | Kotlin: Coroutines handle async DB calls. Flutter: Future.wait() for concurrent initialization tasks. | Kotlin: Cached user info via Room. Flutter: SharedPreferences session caching. | Kotlin: Offline-first registration stored in Room and auto-synced via coroutines upon reconnection. Flutter: Local persistence ensures retry after network restore. |
| Users can login with email and password. Input is validated and the user can enter the home page in their own account. | 2 | Kotlin: Room stores session and user info for offline continuity. Flutter: SharedPreferences persists login state. | Kotlin: Coroutines for async sign-in. Flutter: Future.wait() for parallel user/session loads. | Kotlin: User data cached in Room. Flutter: Session state cached locally. | Kotlin: Login attempts or local updates sync when connection returns via coroutine-based retry. Flutter: Session restored and remote sync retried once online. |
| Locate nearby donation points with interactive map, GPS, and filters. | 2 | Kotlin: Room stores donation points for offline map browsing. Flutter: Donation points cached in SharedPreferences (JSON + TTL). | Kotlin: Coroutines for DB sync. Flutter: Future.wait() loads GPS + remote data concurrently; compute() used for heavy distance sorting. | Kotlin: Room offline cache of donation points. Flutter: Cache-first map loading with expiration control. | Kotlin: Cached points and pending updates sync once connectivity returns via coroutine sync job. Flutter: Cached points shown offline; remote refresh performed automatically when online. |
| Quick donate with photo: users upload image + description and the system categorizes and suggests charities. | 2 | Kotlin: Room stores pending quick donations offline. Flutter: SharedPreferences stores local metadata and drafts. | Kotlin: Coroutines for upload + classification tasks. Flutter: Future.wait() for parallel upload & categorization. | Kotlin: Charities and categories cached in Room. Flutter: Cache-first charity suggestions. | Kotlin: Offline donations saved locally and synced to Firebase when reconnection occurs. Flutter: Upload retried automatically after network recovery. |
| Donation notifications: system detects completed donations and notifies the user. | 2 | Kotlin: Room stores donation events offline. Flutter: SharedPreferences saves recent donation activity. | Kotlin: Coroutines detect donation events async. Flutter: Futures handle notification triggers. | Kotlin: Donation logs cached locally. Flutter: Cached recent donation events. | Kotlin: Pending donation events pushed to Firebase once online. Flutter: Local events synced after connectivity returns. |
| Track monthly donation impact and activity history. | 2 | Kotlin: Room stores donation history offline. Flutter: SharedPreferences persist monthly statistics. | Kotlin: Coroutines load history async. Flutter: Future.wait() queries stats in parallel. | Kotlin: Monthly stats cached in Room. Flutter: Cached history snapshot. | Kotlin: Pending history updates sync automatically once online. Flutter: Local stats updated after reconnection. |
| Show last month’s donations on home page. | 2 | Kotlin: Room stores donation timeline. Flutter: SharedPreferences store monthly donation data. | Kotlin: Coroutines query donation timeline async. Flutter: Parallel Firestore + local loads. | Kotlin: Cached monthly donation list. Flutter: Cache-first monthly history. | Kotlin: Pending monthly logs sync when back online. Flutter: Local cached history updates after connectivity resumes. |
| Tag clothes for donation with predefined categories. | 2 | Kotlin: Room stores tags and associations locally. Flutter: SharedPreferences store selected tags. | Kotlin: Coroutines link tags to donations async. Flutter: Futures update tags and associations. | Kotlin: Tags cached in Room. Flutter: Cached categories reused across sessions. | Kotlin: Tag–donation links synced to Firebase once online. Flutter: Local and remote tag data reconciled on reconnect. |
| Quick schedule: users can schedule donation pickup with date/hour. | 3 | Kotlin: Room stores pending scheduled donations offline. Flutter: SharedPreferences stores donation form drafts. | Kotlin: Coroutines run async scheduling operations. Flutter: Futures handle async scheduling calls. | Kotlin: Scheduled donations cached in Room. Flutter: Cached draft for continuity. | Kotlin: Pending scheduled donations uploaded once network is restored. Flutter: Local scheduling cached and retried when online. |
| Seasonal donation campaigns promoting time-limited initiatives. | 3 | Kotlin: Room stores campaign data offline. Flutter: SharedPreferences persist active campaigns. | Kotlin: Coroutines update campaigns async. Flutter: Future.wait() loads campaigns + metadata concurrently. | Kotlin: Campaigns cached in Room. Flutter: Cache-first seasonal data. | Kotlin: Pending campaign updates sync to Firebase once connected. Flutter: Cached campaign data refreshed when online. |
| Users can request a pickup at their home address. The system validates the input, schedules the request, and processes it asynchronously to ensure a smooth user experience. | 4 | Kotlin: Room stores pickup requests offline using a PendingPickupRequest entity. Requests are saved locally even without internet, ensuring persistence and allowing the user to safely continue the flow. | Kotlin: Coroutines (Dispatchers.IO) handle all Firestore operations, Room writes, and background validation asynchronously. A WorkManager worker runs in the background to sync pending pickup requests without blocking the UI. | Kotlin: Foundations are cached locally in Room to avoid repeated Firestore queries. The pickup form loads the cached foundation list instantly and refreshes it asynchronously when connectivity is available. | Kotlin: Pickup requests are stored offline in Room when no connection is available. WorkManager periodically checks for connectivity and automatically syncs unsent pickup requests to Firestore once the device is online. |
| Users can save draft donations locally before submitting | 4 | Kotlin: Room stores donation drafts offline for full persistence. Flutter: SharedPreferences stores draft donation forms locally until submission. | — | — | — |
| Favorite charities view: users can mark charities as favorites and access a list with their profiles. | 4 | Kotlin: Room table for offline list. Flutter: SharedPreferences stores favorite IDs for quick access. | Kotlin: Coroutines update favorites asynchronously. Flutter: Futures update favorites state off the UI thread. | Kotlin: Frequently accessed favorite charities cached in Room to speed up loading and reduce repeated Firestore reads. Cache updated lazily when user revisits the charity profile. | Kotlin: Favorite toggles queued offline and synchronized to Firestore when online. Flutter: Local favorites reconciled with backend once connectivity returns. |

## Business Questions

| Business Question                                                                                               | Type                               | Sprint |
|------------------------------------------------------------------------------------------------------------------|------------------------------------|--------|
| How many days have passed since a user’s last donation?                                                         | Type 2 – User Experience           | 2      |
| How many donations have been made by all users this month?                                                      | Type 2 – User Experience           | 2      |
| What is the closest charity to the user’s current location?                                                     | Type 2 – User Experience           | 2      |
| Do users prefer scheduling a home pickup or delivering donations at physical points?                            | Type 3 – Features Analysis         | 2      |
| At what times of the day are most donations made?                                                               | Type 4 – Behavioral Insight        | 2      |
| Do users engage more with charity profiles or with seasonal campaigns?                                          | Type 3 – Features Analysis         | 3      |
| Do users prefer “Schedule Pick-Up” or “Drop-off Location” after starting a donation?                            | Type 3 – Features Analysis         | 3      |
| Which filter is applied more on the map — By Category or By Distance?                                           | Type 3 – Features Analysis         | 3      |
| Which functionalities (filters, stories, impact dashboards, volunteering options) are used the least per week?  | Type 3 – Features Analysis         | 3      |
| What combination of filters (cause/access/schedule) has the highest demand and which donation points are most used by users? | Type 3 – Features Analysis | 3 |
| How fast does the map load when users open the “Donation Map” feature?                                        | Type 1 – App’s Telemetry           | 4      |
| How many pickup requests fail to sync due to offline usage, and how quickly are they eventually synchronized?    | Type 1 – App’s Telemetry           | 4      |
| How many donation drafts are created but never submitted?                                                       | Type 3 – Features Analysis         | 4      |
| What are the most common time slots in which users schedule pick-ups or reserved donations? | Type 3 – Features Analysis         | 4      |
| Which charities are favorited the most by users?                                                                | Type 4 – Benefits from Data        | 4      |
| How often do users retry a pickup request because the address autocomplete suggests the wrong location?         | Type 2 – User Experience           | 4      |


## Repositories
- Android: [https://github.com/jjhc726/kotlin_app.git](https://github.com/jjhc726/kotlin_app.git)
- Flutter: [https://github.com/k-verah/donation-app.git](https://github.com/k-verah/donation-app.git)

## Ethics

[Ethics Component Video](https://youtu.be/CAujaSMCqJI)