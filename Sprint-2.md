# Business Questions

Question | Type | Justification | App
-- | -- | -- | --
Which categories does the user save the most favorites from? | 2 | This is a type 2 question because it aims to improve the user's direct experience. The information analyzed is used to personalize the user's home screen, displaying recommended products based on their preferences.| Kotlin
How much do users interact with the "Go" feature to recommended stores on MarketAndes?| 3 | This is a Type 3 - Feature Analysis question because it seeks to evaluate the use of a specific feature, the "Go" button, to understand how users interact with it. This information is key to making decisions about implementing, modifying, or removing the feature. This information is not presented directly to the user, but rather as part of an internal analysis aimed at improving the application. | Kotlin  
How many users who save articles to their favorites actually revisit those articles within a week? | 2 | This question aims to measure the effectiveness of the 'favorites' feature in keeping users engaged. By tracking how many users revisit their saved items within a week, it helps assess whether the feature is providing sufficient value and relevance to users. If the revisit rate is low, it could indicate that users are not finding enough incentive to return to the platform, suggesting a need for improvements such as reminders, notifications, or a more appealing user interface. This data-driven insight allows for optimizing the user experience and increasing long-term engagement with the app. | Kotlin
How often do users access the map functionality from an chat, and what does this behavior reveal about the perceived usefulness of the automatic meeting point suggestion?| 3 | This question seeks to analyze how the use of the map functionality in the application reflects the perceived value of the automatic meeting point suggestion. Measuring the frequency with which users transition from the chat view to the map view will help determine if this feature is perceived as useful and relevant in the meeting place choice process. If the frequency is high, it could indicate that users trust the suggested point recommendation, justifying its usefulness and functionality within the application flow. | Kotlin
How can user behavior data from the platform be leveraged to create partnerships with academic publishers, bookstores, or service providers? | 4 | This question helps identify ways to use aggregated transaction and browsing data to form collaborations with third-party organizations. Insights from user interests and purchasing habits could allow for tailored discounts, special offers, or strategic advertising opportunities, generating revenue for the platform while benefiting students. | Kotlin & 
How satisfied are users with the purchasing process experience?|3|Focuses on usability and user experience by identifying potential issues in the interface or purchasing flow. This helps to improve the app so that users complete more purchases smoothly.| Flutter
How long do users spend on the app before completing a purchase or exchange?|1|This question is based on app telemetry as it analyzes interaction data and time spent by users on the platform, allowing us to understand user behavior and optimize the purchase/exchange flow if excessive times or blockages are detected in the process.| Flutter
How many days have passed since the last interaction in each purchase-sale conversation without a finalized agreement?|2|This is a type 2 question because it focuses on improving the user journey. By detecting stalled conversations, the app can trigger alerts to re-engage users, reduce drop-offs, and enhance the overall purchase experience.| Flutter
---
# Analytics Pipeline Kotlin
### Interactions 'Ir' MarketAndes
![image](https://github.com/user-attachments/assets/a03a9d1c-dde2-4bd9-8703-67e9afaada58)
[MarketAndesInteractions](https://uniandes-my.sharepoint.com/:u:/g/personal/d_parram2_uniandes_edu_co/EfYHQZzy1cJNpHz8dslxLJ8BILCe-PmOVxJ458v49-BuaQ?e=rD4v0J)

[Analityc Pipeline (PDF)](https://github.com/user-attachments/files/19395204/Resumen_de_Firebase_Sprint2.pdf)
###  User Activity Over Time
This graph displays how user activity has evolved within the app between **March 1st and March 21st, 2025**. It presents data across daily, weekly, and 30-day intervals, allowing for the identification of usage trends, activity peaks, or moments of low interaction. This visualization is especially useful for evaluating the impact of new features, communication campaigns, or technical issues that may have influenced user engagement.
###  Active Users by App Version
This section breaks down user activity by the specific version of the app in use. It is particularly important when new updates are released or bugs are fixed, as it helps determine whether users are migrating to newer versions and how this affects overall performance. It also helps identify if a specific version has lower retention or usability issues.
###  Page Views by Screen Title and Class
This chart shows how many times different screens within the app have been viewed. For example, `MainActivity` recorded **380 views**, while `PreviewActivity` had only **11**. This information is valuable for understanding user navigation, identifying the most and least accessed areas of the app, and assessing whether the user flow is effectively designed.
### Event Counts by Event Name
This section highlights how many times specific events were triggered:
- `screen_view` (**391 times**): indicates screen views.
- `user_engagement` (**78 times**): shows active interaction with the app during a session.
- `session_start` (**47 times**): reflects how many times sessions were initiated.
- `first_open` (**6 times**): tracks users who opened the app for the first time.
These metrics help track the user journey from their initial interaction with the app, as well as measure engagement and frequency of use.
### Users by Country
In this case, the data shows active users located in **Colombia** (6 users). It can guide localization, marketing efforts, and even the availability of products or features.
### Active Users by Device Model
This metric reveals which device models users are using to access the app (e.g., **One Fusion+** and **SM-G996U**). While not critical at an early stage, this information becomes important as the user base grows, helping ensure compatibility and optimize performance on the most popular devices.

# Analytics Pipeline Flutter
![Imagen de WhatsApp 2025-04-20 a las 22 12 09_8156ce83](https://github.com/user-attachments/assets/69a3c133-a860-4192-abcf-98c3102211c8)
[Analityc Pipeline (PDF)](https://github.com/user-attachments/files/19400770/reporte_completo.7.pdf)
## Purchase Time Distribution
- Most purchases are completed within **10 to 20 seconds**, indicating an efficient checkout process.
- Optimization could focus on reducing times beyond **20 seconds**.

## User Purchases
- Majority of users make **1 to 2 purchases**, with few repeating more.
- Suggest introducing **loyalty programs** to increase repeat transactions.

## Purchase Time Stability
- Consistent purchase times indicate **system stability**.
- Further optimization could enhance performance during peak usage.

## Platform Usage
- **100% of logins come from Android**, indicating either **Android exclusivity** or **user preference**.
- Consider developing an **iOS version** to expand the user base.

## Login Frequency
- A few devices dominate login activity, suggesting **active core users**.
- Implement **push notifications** to re-engage inactive users.

## User Ratings
- Most ratings are **4 or 5 stars**, indicating **high satisfaction**.
- Investigate reasons behind **lower ratings (1-3)** to improve the experience.


---
# Architectural Design
| Architectural Design | Image | App |
|--|--|--|
| Class diagram | ![Image](https://github.com/user-attachments/assets/d43f24b1-4220-4963-bd62-a1e6224945eb)| Kotlin |
| Component Diagram | ![Image](https://github.com/user-attachments/assets/468aba2e-9330-4951-8e15-97a032eed303) | Kotlin |
| Deployment Diagram | ![DiagramaComponentes](https://github.com/user-attachments/assets/2ce573fe-b7fa-408d-b42e-c5061ed6f8a8) | Kotlin |
| Class diagram |![image](https://github.com/user-attachments/assets/59db87ae-82a0-4ea9-a7ad-3e0b81ab90d9)| Flutter |
| Component Diagram |![image](https://github.com/user-attachments/assets/0cf47d77-19f5-49c6-9d62-b53a83e45a4e)| Flutter |
| Deployment Diagram |![deployment](https://github.com/user-attachments/assets/b8c048c0-76a0-49a5-9b60-f0ff23b41f38)| Flutter |

## Architecture and Design Patterns Flutter

### Architecture Style
MarketAndes uses a **Client-Server Architecture** with **Event-Driven Architecture** for real-time updates and notifications through Firebase. The backend follows a **Microservices Architecture** for modularity and scalability. The system is structured in **Layered Architecture** for separation of concerns.

### Design Patterns

#### 1. Model-View-Controller (MVC)
- **View:** UI components (HomePage, ChatPage, AddPage).
- **Controller:** Handles user interactions and data updates.
- **Model:** Product and User objects from Firebase.

#### 2. Singleton Pattern
- Ensures a single instance of `AuthService` and `FirebaseService`.
- Centralizes authentication and data handling.

#### 3. Observer Pattern
- Uses **Notifiers** to update the UI when user data changes.
- Listens to Firebase real-time updates.

#### 4. Factory Pattern
- Creates product cards dynamically in the HomePage.
- Simplifies product UI generation.

#### 5. Builder Pattern
- Constructs product objects from raw data in `fetchProducts()`.

### Tactics

#### Performance
- Uses **Firebase Realtime Database** for low-latency updates.
- Caching data locally to reduce API calls.

#### Security
- Firebase Authentication for secure login.
- Token-based authentication to protect API endpoints.

#### Availability
- Real-time database replication in Firebase.
- Automatic reconnection and data sync.

#### Scalability
- Microservices allow horizontal scaling.
- Asynchronous updates via Firebase.
---
# List of Implemented Features
| Implemented Feature | Justification |
|--|------------------|
| a. 1 functionality that uses at least one sensor in the phone. | Store GPS system detects the user's proximity to points of sale and displays contextual notifications. |
| b. 1 functionality that answers type 2 questions. | - Kotlin: The home screen displays a section of recommended products from your favorite category based on saved products.<br>- Flutter: Rating screen that allows you to rate and give opinions on how your experience was during the purchasing process. |
| c. 1 functionality that is context-aware. | Chat with the seller allows users to find a recommended meeting location based on nearby stores. |
| d. 1 functionality that is considered a smart feature. | Home screen displays recommended products based on the user's preferences and previous purchases. |
| e. 1 functionality that allows user authentication. | Login screen implementation enables users to register and securely authenticate their credentials. |
| f. 1 functionality that uses external services. (One functionality different from authentication should be connected to the backend) | Integration with Firebase Firestore to retrieve and store the list of products for sale and user chat history. |
---
# Ethics Video

[Ethics video](https://youtu.be/6H0JLxKwLb4)