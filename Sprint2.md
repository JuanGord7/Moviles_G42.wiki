# Sprint 2 

##  Business Questions – Sprint 2

Business Questions (BQs) guide how our team collects, processes, and visualizes data in Recyclothes.  
Each BQ is classified into one of five types:  
- **Type 1 – Telemetry:** app performance and stability.  
- **Type 2 – User Experience:** flows, accessibility, re-engagement.  
- **Type 3 – Features Analysis:** which features drive value, which can be improved or removed.  
- **Type 4 – Data Value:** external/strategic insights for NGOs, sponsors, and society.  
- **Type * – Mixed:** combines two or more categories.  


| **Business Question** | **Type** | **Rationale** | **Visualization / Metric** | **Associated Feature (FS)** |
|------------------------|----------|---------------|-----------------------------|------------------------------|
| In which screen or feature does the app crash most often, and on which devices/OS versions? | Type 1 – Telemetry | Detects stability issues and helps prioritize fixes. | Crash logs per feature/OS, bar chart. | General app telemetry (all views) |
| What is the average upload time for a clothing photo in Quick Donate across different devices? | Type 1 – Telemetry | Ensures smooth performance and prevents frustration. | Average & p95 latency, grouped bar chart. | FS9 – Donation tagging (photo upload) |
| How many steps does a donor complete before abandoning the donation flow? | Type 2 – User Experience | Identifies friction points to simplify the process. | Funnel chart (photo → category → location → confirmation). | FS9 – Donation tagging + FS10 – Home pickup |
| How many days have passed since a user’s last donation? | Type 2 – User Experience | Enables re-engagement campaigns and personalized reminders. | Retention curve, histogram. | FS7 – Impact dashboard |
| Which functionalities are used less than three times per week on average? | Type 3 – Features Analysis | Supports decisions about improving, redesigning, or removing underused features. | Weekly usage by feature, bar chart. | FS3 – Map with filters, FS6 – Charity profiles, FS4 – Notifications |
| Do donors interact more with NGO profiles or with seasonal campaigns? | Type 3 – Features Analysis | Guides prioritization of content that drives higher engagement. | Engagement comparison chart. | FS6 – Charity profiles + FS4 – Campaign notifications |
| Which neighborhoods generate the highest number of donation requests, and at what times? | Type 4 – Data Value | Provides NGOs and sponsors with insights to plan local campaigns. | Heatmap by neighborhood, time-series plot. | FS3 – Map with filters + FS10 – Home pickup |
| What types of clothing are donated the most by season or region? | Type 4 – Data Value | Helps NGOs prepare targeted campaigns and logistics planning. | Stacked bar chart by clothing type/region. | FS9 – Donation tagging |
| Do crashes during photo upload reduce the overall donation completion rate? | Type * – Mixed | Links technical issues with user experience outcomes. | Correlation between crashes and funnel drop-off. | FS9 – Donation tagging |
| Do users prefer scheduling a home pickup or delivering donations at physical points? | Type 3 – Features Analysis | Evaluates comparative usefulness of FS10 vs FS3. | % of donations per method, comparative chart. | FS10 – Home pickup + FS3 – Map with filters |
