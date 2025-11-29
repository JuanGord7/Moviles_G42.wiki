# Value Proposition

The value proposition of our application is centered on empowering non-professional workers to access better job opportunities while helping clients find reliable labor quickly and confidently. This is supported by the features implemented during the sprint, the business questions guiding our decisions, the proposed revenue model, and the data collected so far.

Our implemented features enable the structured collection and organization of worker profiles, ensuring that clients can easily discover talent that matches their needs. These features also allow us to analyze user behavior and preferences, which directly addresses the key business questions that determine how workers and clients interact, what information they value most, and which factors increase trust and hiring likelihood.

Building on these insights, our proposed revenue model leverages the platform’s ability to connect workers and clients effectively by offering value-added services such as visibility boosts, featured listings, and potential transaction-based fees. This model aligns with the needs identified in our collected data, particularly the gaps in digital presence and job accessibility for non-professional workers.

Overall, the app creates value by simplifying the hiring process, improving worker visibility, and using data-driven insights to guide platform evolution and monetization.

#Implemented features

| Implemented Feature | Sprint    | Local Storage Strategy(ies) | Multi-threading Strategy(ies)                         | Caching Strategy(ies) |
|---------------------|-----------|------------------------------|---------------------------------------------------------|------------------------|
| Users can request a pickup at their home address. The system validates the input, schedules the request, and processes it asynchronously to ensure a smooth user experience. | Sprint 4  | —                            | Worker-thread per request + async I/O processing | —                      |
