# Sprint 1 – Solution context and design


## 1. Problem, Solution and Value Proposition
- ### **Problem**
Every year, large amounts of clothing in good condition are discarded instead of being reused. At the same time, many charities struggle to reach potential donors and communicate their real needs, making it difficult to connect surplus clothing with vulnerable communities.
- ### **Proposed Solution** 
A mobile application that simplifies and motivates clothing donations through filters by cause, an interactive map of donation points, quick donation tools, impact dashboards, and charity profiles. The app builds trust and engagement with stories, seasonal campaigns, and personal dashboards, while also offering volunteering options and opportunities for partnerships with brands.
- ### **Revenue model**

  * **Featured Allies**: Companies pay to be featured as allies supporting social impact.  
  * **Sponsored Campaigns**: Brands sponsor seasonal campaigns (e.g., *“500 kids kept warm this winter powered by [Brand]”*).  
  * **Charity Subscriptions**: Basic listing is free, but charities can pay a subscription for advanced tools such as analytics dashboards, priority visibility, and targeted campaigns.  
  * **Micro-Donations**: When users donate clothes, they can also add little cash contributions to support app operations.  
  * **Data Insights**: Aggregated, anonymized data about donation trends can be provided to governments or NGOs for planning social programs.
  * **Mall Partnerships**: Shopping centers pay to promote donation campaigns within the app, attracting more visitors by linking their physical spaces to social impact initiatives.  


- ### **Value proposal** 

Our app provides an easy and trustworthy way to donate clothes, helping users free up space at home while directly supporting people in need. Unlike traditional donation methods that are slow, unclear, or inconvenient, our platform connects donors with charities through interactive maps, quick donation options, and impact dashboards. This not only ensures that clothing reaches the right beneficiaries but also motivates users by showing the real difference their contributions make in society and the environment.

## 2. PAS (Problem – Alternative – Solution)
Problem (User) | Alternative (What they do today) | Solution (Our app)
-- | -- | --
Doesn’t know where to donate clothes. | Searches on Google or asks acquaintances. | Interactive map with donation points.
Wants to donate quickly but the process is tedious. | Stores clothes in bags and forgets about them. | Quick donate button with photo and description.
Doesn’t trust that clothes reach those in need. | Donates only during annual charity campaigns. | Confirmation photo sent to donor upon delivery.
Doesn’t know which garments charities need. | Donates randomly. | Suggestions based on causes and location.
Loses motivation because they don’t see results. | Stops donating. | Visual counter of collective impact.
Wants to support specific causes. | Donates in campaigns seen on social media. | Filters by cause (children, refugees, homeless).
Doesn’t know when campaigns are happening. | Finds out late through Facebook. | Campaign notifications in the app.
Would like to support the same organization consistently. | Follows the NGO on Instagram. | Save favorite charities in the app.
Doesn’t keep track of how much they’ve donated. | Keeps a manual record. | Personal dashboard “My Charity.”
Also wants to volunteer. | Asks local foundations. | Volunteering option in the app.
Wants to know the organization better. | Searches its website. | Profile with mission, photos, and list of needs.
Lives in a neighborhood with few visible foundations. | Donates clothes to neighbors or local churches. | Suggestions based on geolocation.
Wants to donate but has no transportation. | Waits for street collection campaigns. | Information on mobile collection points.
Companies want to help but there isn’t a unified platform for large and small charities. | Donate sporadically without continuity and only to large charities. | “About Us” section to attract brand allies with social impact and implement coupons to motivate users to donate.


## 3. Context Canvas
* [Context Canvas](https://github.com/JuanGord7/Moviles_G42/blob/main/ContextCanvas/README.md)

## 4. Personas
* [Prospective persona 1](https://github.com/JuanGord7/Moviles_G42/blob/main/Personas/Persona%2001.jpeg)
* [Prospective persona 2](https://github.com/JuanGord7/Moviles_G42/blob/main/Personas/Persona%2002.jpeg)
* [Analytics persona](https://github.com/JuanGord7/Moviles_G42/tree/main/AnalyticsPerson)

## 5. Empathy maps
* [Empathy Map 1](https://github.com/JuanGord7/Moviles_G42/blob/main/Empathy%20Maps/Empathy%20Map%2002.jpg)
* [Empathy Map 2](https://github.com/JuanGord7/Moviles_G42/blob/main/Empathy%20Maps/Empathy%20Map%2005.jpeg)
* [Empathy Map 3](https://github.com/JuanGord7/Moviles_G42/blob/main/Empathy%20Maps/Empathy%20Map%2004.png)
* [Empathy Map 4](https://github.com/JuanGord7/Moviles_G42/blob/main/Empathy%20Maps/Empathy%20Map%2006.png)


## 6. Business Questions

Type | Question | Justification
-- | -- | --
Type 1 - App's telemetry | How quickly does the interactive donation point map load? | This is a telemetry question because it measures the app’s technical performance, stability, and responsiveness.
Type 1 – App's telemetry | What percentage of image uploads through “Quick Donate” fail or take longer than 5 seconds? | This telemetry data helps monitor technical performance and ensures smooth user experience with critical donation functionality.
Type 2 – Direct user experience improvement | How many days has it been since the user’s last donation? | This is UX-focused, as the answer can be used to send a reminder directly to the user to re-engage with donations.
Type 2 – Direct user experience improvement | Which donation points are closest to the user’s current location? | Directly improves user experience by guiding them to accessible donation spots, based on contextual (external/internal) data.
Type 2 – Direct user experience improvement | What is the impact score of the user’s donations (e.g., number of families supported)? | Provides direct, personalized feedback to users to boost motivation and engagement.
Type 2 – Direct user experience improvement | Which current seasonal campaigns that match the user’s preferred cause (e.g., winter coats for shelters)? | Enhances the user experience by offering timely and personalized campaign suggestions.
Type 3 – Features analysis | Which functionalities (filters, stories, impact dashboards, volunteering options) are used the least per week? | Helps decide whether to improve, remove, or redesign underused features.
Type 3 – Features analysis | Do users engage more with charity profiles or with seasonal campaigns? | Supports strategic decisions on which feature drives more value for users and should be prioritized.
Type 3 – Features analysis | Are users engaging more with donation filters by cause or with charity profiles? | This is features analysis because it helps identify which core functionality brings more value to users. Depending on the result, the app team can decide whether to enhance filters, improve charity profiles, or reconsider the design of one of them.
Type 3 – Features analysis | Which notification types (campaigns, confirmations, impact updates) drive the highest re-engagement rates? | Supports decisions about which notifications are most effective and worth further investment.
Type 4 – Benefits from data | Which neighborhoods show the highest clothing donation activity and what types of items are most commonly donated? | The business can monetize or share these insights with partner charities, municipalities, or clothing brands (profit/partnership opportunity).
Type 4 – Benefits from data | Which seasonal campaigns generate the highest overall donations by region? | Valuable insight for brands or sponsors to decide where to support campaigns and for charities to optimize their efforts.
Type 5 – Mixed type | At which points in the donation flow do users spend the most time? | Mixed type because it involves telemetry (time spent in the flow), UX (identifying user friction or engagement), and business benefit (ad placement for sponsors).
Type 5 – Mixed type | How many users who receive campaign notifications actually complete a donation, and how long does it take them? | This combines telemetry (time to complete action), UX (effectiveness of notifications), and business benefits (measuring conversion rates for sponsors and charities).

## 7. VD Map
* [VD Map](https://github.com/JuanGord7/Moviles_G42/tree/main/VDMap)

## 8. FS functional scenarios

### FS1 – User registration
- **User Action:** The user opens the app and registers with their email and password.  
- **System Response:** The system validates the input, creates a new account, and displays a welcome message.  
- **Execution Context:** User is connected to the internet, using a smartphone with the app installed.  

### FS2 – Schedule a clothing donation
- **User Action:** The donor selects "Schedule Donation," chooses date, time, and type of clothes to donate.  
- **System Response:** The system saves the appointment and sends a confirmation notification.  
- **Execution Context:** Donor is logged in, app connected to the internet, donation slots available.  

### FS3 – Locate Nearby Donation Point
- **User Action:** The donor opens the map and searches for the closest donation location.  
- **System Response:** The app shows nearby donation points with filters (by cause, opening hours, accessibility).
- **Execution Context:** Donor is logged in, GPS is enabled and internet connection available.

### FS4 – Get Seasonal Campaign Notifications
- **User Action:** The user enables campaign alerts in settings. 
- **System Response:** When a campaign starts, the app sends a push notification tailored to the user’s interests.
- **Execution Context:** User has opted in for notifications, campaigns active in their area.

### FS5 – Quick Donate with Photo
- **User Action:** The donor clicks the "Quick Donate" button, takes a photo of the clothes, and adds a short description.
- **System Response:** The system uploads the photo, categorizes the item, and suggests suitable charities that currently need those clothes.
- **Execution Context:** Donor is logged in, device camera and internet connection available.

### FS6 – Save Favorite Charities

- **User Action:** The user visits a charity’s profile and selects “Add to Favorites.”
- **System Response:** The app saves the charity in the user’s dashboard and enables notifications for updates from that charity.
- **Execution Context:** User is logged in, app connected to the internet, charity profiles available.

### FS7 – Track Donation Impact

- **User Action:** The donor opens the "My Charity Dashboard" to view their history of donations and total impact.
- **System Response:** The system displays metrics such as number of items donated, estimated beneficiaries, and contribution to collective goals.
- **Execution Context:** Donor is logged in, donation history stored in backend, internet connection available.

### FS8 – Volunteer Sign-Up

- **User Action:** The user selects the option “Volunteer” in a charity profile and chooses an available activity (e.g., sorting clothes, distribution).
- **System Response:** The system confirms the sign-up, adds the event to the user’s calendar, and notifies the charity.
- **Execution Context:** User is logged in, app connected to the internet, charity has posted volunteer opportunities.

### FS9 – Donation Sorting Guide

- **User Action:** The user selects the “Sort My Clothes” option before donating. The app displays categories such as children’s clothing, shoes, etc. The user tags the items they have according to these categories.
- **System Response:** The system analyzes the photo, automatically tags the items by category, and suggests the best way to distribute them among suitable organizations or campaigns.
- **Execution Context:** User is logged in, app has access to the device camera and a stable internet connection, backend image recognition is active and up to date.

### FS10 – Home Pickup Request

- **User Action:** The user selects “Home Pickup,” enters their address, preferred time window, and a brief description of the donation bags.
- **System Response:** The system displays a list of available foundations with their phone numbers or email addresses for direct communication.
- **Execution Context:** User is logged in, internet connection available, at least one foundation providing pickup services in the area.

## 9. QS Quality Scenarios 

### QS1 – Fast Login
- **Quality Attributes:** Performance, Usability  
- **App Status and Context:** User is opening the app on a smartphone with stable internet.  
- **Changes in the Context:** User enters email and password.  
- **System Reaction:** The system validates credentials and logs the user in within 3 seconds.  

### QS2 – Donation Confirmation Notification
- **Quality Attributes:** Reliability, Availability  
- **App Status and Context:** Donor has scheduled a drop-off at a partner store.  
- **Changes in the Context:** The server generates confirmation of the donation appointment.  
- **System Reaction:** The app immediately sends a push notification and email confirmation, ensuring 99% delivery success rate.  

### QS3 – Fast Map Loading
- **Quality Attributes:** Performance, Usability
- **App Status and Context:** User opens the interactive map to look for donation points.
- **Changes in the Context:** User applies filters, zooms, or pans.  
- **System Reaction:** Map tiles and markers load in < 3 seconds on stable connection; filters respond without freezing.

### QS4 – Notification Timeliness
- **Quality Attributes:** Performance, Usability
- **App Status and Context:** A new seasonal campaign is created in the admin panel.
- **Changes in the Context:** A large user segment needs to receive the notification.
- **System Reaction:** Push notification is delivered to all targeted users within 1 minute.

### QS5 – Secure Data Storage
- **Quality Attributes:** Security, Reliability  
- **App Status and Context:** User has registered and stored personal data (name, email, donation history).  
- **Changes in the Context:** A malicious actor attempts unauthorized access.  
- **System Reaction:** All sensitive user data remains encrypted at rest (AES-256) and access is blocked with alert logs generated.  

### QS6 – High Availability During Campaign Peaks
- **Quality Attributes:** Availability, Scalability  
- **App Status and Context:** A national campaign launches and thousands of users open the app simultaneously.  
- **Changes in the Context:** Spike in concurrent requests.  
- **System Reaction:** Backend scales automatically, maintaining uptime > 99.9% and response time < 5 seconds.  

### QS7 – Fast Image Upload
- **Quality Attributes:** Performance, Usability  
- **App Status and Context:** User is donating clothes using the “Quick Donate” feature.  
- **Changes in the Context:** User takes a photo and uploads it with a short description.  
- **System Reaction:** The image is compressed and uploaded in less than 5 seconds on a stable 4G connection, ensuring smooth user experience without app freezing.

### QS8 – Accessibility for All Users
- **Quality Attributes:** Usability, Accessibility  
- **App Status and Context:** A visually impaired user navigates the app.  
- **Changes in the Context:** User activates screen reader or high-contrast mode.  
- **System Reaction:** The app fully supports accessibility standards, providing readable labels and smooth navigation.

### QS9 – Accurate Clothing Categorization
- **Quality Attributes:** Accuracy, Usability, Reliability
- **App Status and Context:** The user uploads photos of clothing items through the “Sort My Clothes” feature.
- **Changes in the Context:** The system processes images and generates automatic tags for each item.
- **System Reaction:** At least 90% of the suggested categories must be correct. If the system is uncertain, it must prompt the user to confirm or adjust the category before finalizing.

### QS10 – Accurate Donation Tracking
- **Quality Attributes:** Reliability, Usability, Performance
- **App Status and Context:** The user opens the “My Charity Dashboard” to review their past donations and overall impact.
- **Changes in the Context:** New donations or updates from partner organizations are synced with the app.
- **System Reaction:** The dashboard must display accurate and up-to-date information within 5 seconds of loading, with no missing or duplicated records, ensuring the user can fully trust the data presented.

## 10. Ethics

[Ethics Component Video](https://youtu.be/7qLtNJskh4c)