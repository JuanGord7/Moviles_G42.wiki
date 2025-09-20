## Context

Every year, tons of clothing in good condition end up in the trash or stored without use, while multiple communities and social foundations struggle to receive and manage donations. This disconnection between supply (people with clothing available to donate) and demand (organizations and beneficiaries who need it) generates inefficiencies, waste of resources, and low trust in traditional donation processes.

To address this issue, our team developed a native mobile application prototype, approached from two complementary technological perspectives:
	•	Android implementation (Java/Kotlin): three members of the group focused on building views and functionalities in a native Android environment, ensuring compatibility with most devices and exploring traditional development.
	•	Flutter implementation: two members of the group worked on the multiplatform version, building views and flows in Flutter to demonstrate the versatility of this framework in generating functional prototypes in less time.


## Value of the Solution

Our clothing donation mobile application creates value for donors, foundations, and society at large by facilitating the connection between surplus clothing and vulnerable communities.

### Value Proposition
* For donors: fast, reliable, and personalized donations; frees up space at home while visualizing the social impact of their contributions.
* For foundations: simplifies reception and classification of donations; increases visibility of campaigns; provides digital tools for volunteer management.
* For society: promotes circular economy; prevents waste; supports communities that truly need it.

### Smart Features
* Map with filters (FS3): find nearby donation points by cause, accessibility, and schedule -> generates convenience and precision.
* Impact dashboard (FS7): motivates users by showing contribution metrics (number of garments, beneficiaries, etc.) ->fosters loyalty.
* Campaign notifications (FS4): keeps donors informed of urgent needs -> increases active participation.
* Donation tagging (FS9): enables automatic classification -> improves logistics and ensures clothing reaches those who need it most.
* Smart input validation and personalized welcome (FS1): automatically validates email and password format to prevent errors, displays a personalized welcome message. This enhances user onboarding experience and increases trust in the app.
* Intelligent slot recommendation (FS2): automatically suggests the most convenient dates and times based on availability and user location. This makes scheduling easier and reduces cancellations, increasing effective donations.
* Automatic item categorization and charity matching (FS5): analyzes the photo to classify the type of clothing and recommends charities that currently need those items. This speeds up the donation process and maximizes social impact by directing resources where they are most needed.
* Adaptive authentication and session management (login) → recognizes returning users, offers quick login options, and maintains secure sessions. This improves login speed, security, and overall user experience, increasing user retention.
* Charity Profile (FS6): Visit Charity Profiles and adds them to favorites. Users can add charities to their favorites for easy access and have a quick option to make donations directly from the profile.
* Home Pickup Request (FS10): Select date, time and location easily. The system confirms the appointment and encourages the user to complete the action efficiently.



### CAS Features
* Cloud: cloud storage to centralize donation information and ensure real-time availability.
* Analytics: personal and global impact metrics in the dashboard → fosters transparency and trust.
* Social: connection with campaigns, volunteering, and brand partnerships → boosts collaboration and reach.


## UI/UX in Native Prototype

The prototype was implemented in Android and Flutter as a native application, following UI/UX design principles.

### Color Palette and Design
* Primary: #003137
* Secondary: #6F9AA0
* Background: #AFC7CA
* Typography: Montserrat (Google Fonts)
* Style: minimalist and modern, with clear navigation through a BottomNavigationBar.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/5580709f-8692-476a-8e41-ebd960828a97" />

### Implemented Views

Each group member implemented at least two views. In total, more than 10 native views are presented:
1. Map with filters (FS3)
- Integrated Google Maps.
- Dynamic filters by cause, accessibility, and schedule.

<img src="https://github.com/user-attachments/assets/e5796fa3-6286-4e36-b6ab-a8417318c501" alt="Imagen de WhatsApp" width="300">

2. Impact dashboard (FS7)
- Metric cards.
- Charts showing donations, supported campaigns, and beneficiaries.

<img src="https://github.com/user-attachments/assets/93d9f277-d22f-4f15-ac06-968af31ec6fe" alt="Imagen de WhatsApp" width="300">

3. Campaign notifications (FS4)
- List of active campaigns.
- Option to access more detailed information.

<img src="https://github.com/user-attachments/assets/036709ee-60fb-4a78-8a69-9762fab6c939" alt="Imagen de WhatsApp" width="300">

4. Donation tagging (FS9)
- Text field and chips to classify clothing items.
- Selected tags are stored for donation records.

<img src="https://github.com/user-attachments/assets/1587387d-5545-4850-af7c-6c0f383317aa" alt="Imagen de WhatsApp" width="300">

5. Welcome/Login screen (optional)
- Reinforces the user flow.
- Initiates the donation journey.

<img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/440e8d2e-94c0-4d0e-a723-e6e7919c54f6" />

6. User Registration
- Validates input and creates account.
- Welcomes user and starts donation journey.

<img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/de789ff1-2d55-4e4e-9184-9612ba1fa974" />

7. Schedule a Clothing Donation
- Select date, time, and type easily.
- Confirms appointment and motivates action.

<img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/8fcc8c60-cfe8-4aee-b99d-6af22e9598e8" />

8. Quick Donate with Photo
- Capture and upload items quickly.
- Categorizes clothes and suggests charities.

<img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/b0bd61eb-1dfa-45ae-a74e-f68f2d1e76c7" />

9. Charity Profile (FS6)
- Visit Charity Profiles and adds them to favorites.
- Quick option to donate to that charity.

<img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/e38e9b7a-7952-4a3d-be38-eafe71db09b6" />

10. Home Pickup Request (FS10)
- Select date, time and location easily.
- Confirms appointment and motivates action.

<img width="300" height="650" alt="image" src="https://github.com/user-attachments/assets/1818b816-3736-4af2-986a-53c8d3085d71" />


## Repositorios:
- Android: [https://github.com/jjhc726/kotlin_app.git](https://github.com/jjhc726/kotlin_app.git)
- Flutter: [https://github.com/k-verah/donation-app.git](https://github.com/k-verah/donation-app.git)