# List of Implemented Features
| Description | Type | Technology |
|:---|:---|:---|
| Store GPS system detects the user's proximity to points of sale and displays contextual notifications. | 2 | Kotlin |
| - Kotlin: The home screen displays a section of recommended products from your favorite category based on saved products.<br>- Flutter: Rating screen that allows you to rate and give opinions on how your experience was during the purchasing process. | 2 | Kotlin - Flutter |
| Chat with the seller allows users to find a recommended meeting location based on nearby stores. | 2 | Flutter |
| Home screen displays recommended products based on the user's preferences and previous purchases. | 2 | Kotlin |
| Login screen implementation enables users to register and securely authenticate their credentials. | 2 | Flutter |
| Integration with Firebase Firestore to retrieve and store the list of products for sale and user chat history. | 2 | Flutter |
| In the "My Posts" section, in addition to displaying the list of uploaded products, you can also view statistics for each post (such as the number of views). | 3 | Kotlin |
| When a user adds a new product, it is initially saved in a local database (Room). If there is no internet connection, the product is marked as pending synchronization. When connectivity is detected again, the product is automatically uploaded to the remote server and removed from the local database. While the product is pending, a clock icon is displayed as a visual indicator of its status. | 3 | Kotlin |
| To optimize the loading of images in the catalog or product history, even without an Internet connection, the use of the Glide library was implemented. | 3 | Kotlin |
| Category interaction tracking system that records user interactions with categories and adjusts the user interface based on those interactions to improve navigation and product visibility. | 3 | Kotlin |
| Real-time map calculates the midpoint route between the two users to suggest the optimal meeting point. | 3 | Flutter |
| Contact list in the chat section displays the users with whom transactions have been initiated or completed. | 3 | Flutter |
| Message list system for each purchase and sale, allowing users to view the complete history of conversations related to their transactions. | 3 | Flutter |
| User registration system saves new users into Firebase Authentication and Firestore, ensuring proper integration with login and chat functionalities. | 2 | Flutter |
| A favorites button was added to each product, allowing users to add products to a favorites section where they can consult them later. | 3 | Flutter - Nicolas Lara |
| Implemented eventual connectivity in chat: messages are queued when sent offline and automatically delivered when connectivity is restored. | 3 | Flutter - Nicolas Lara |
| Local storage system for contacts: contacts are updated when changes are detected and stored locally to reduce database calls. | 3 | Flutter - Joan Amaya |
| Local storage system for messages: messages are stored locally using Shared Preferences per device, and Firebase is only used to retrieve the latest unread messages. | 3 | Flutter - Joan Amaya |
| After closing a chat, users select the meeting point where they met with the seller on a map, allowing validation of the midpoint suggestion feature. | 3 | Flutter - Joan Amaya | 
| Added cache for loading product images in the HomePage, improving loading speed and offline viewing experience. | 3 | Flutter - Pablo Lara |
| Added cache for loading product images in the ProductDetailPage, ensuring faster display and offline access. | 3 | Flutter - Pablo Lara |
| Implemented a BQ to track which types of university products are most in demand and how this demand changes throughout the semester, by recording purchases categorized by month in Firebase. | 3 | Flutter - Pablo Lara |
---

# Strategies implemented

## Kotlin

| **Strategy** | **Description** |
|-----------------------------|-----------------------------|
|**Eventual connectivity**|1. Navigation functionality on the store map. If the user presses the "Ir" button to navigate to a store but has a poor connection, the app displays a clear message: "You don't have a stable connection. Store address: [address selected]. This allows the user to still reach their destination using the text address, without the need for real-time navigation. This solution improves the app's resilience and allows the system to remain useful even under adverse network conditions.<br>2. When the user writes and “sends” a chat message without network, it’s saved in Room with a pendingSync flag. The UI shows it immediately (e.g. greyed-out or with a clock icon). A WorkManager job (SyncMessagesWorker) periodically runs in the background; once connectivity is restored it uploads all pending messages to Firestore and then removes them from the local DB. This ensures the user can keep chatting even when offline, and their messages arrive as soon as the network returns.|
|**Local Storage**|1. This strategy is especially applicable to the process of uploading new products. When a user adds a product for sale and there is no connection available, the data is temporarily saved in the local database and the product is marked as "pending sync." Visually, these products are distinguished by a clock icon, indicating they are waiting for connectivity to be uploaded to the server. Once the device detects that it has regained connection, automatic syncing occurs, uploading the products to the remote database and deleting them from local storage. This strategy not only ensures data is not lost, but also allows for a seamless user experience even without a network.<br>2. Every incoming and outgoing message is stored in a local MessageEntity table via MessageDao. On opening a chat, the app first loads messages from Room (so the history appears instantly, offline or online), then attaches a Firestore listener for new messages. This guarantees persistence of the full conversation locally and a seamless experience when network conditions fluctuate.|
|**Multi-threading / Concurrency**|1. This strategy is applied in the "My Posts" section, where, in addition to the product list, specific statistics for each post (e.g., number of views) are displayed. To prevent the app from becoming slow or unresponsive when loading a lot of data simultaneously, an asynchronous approach is used: each post launches a separate task using async {}, and then all tasks are coordinated using awaitAll() to collect the results at the same time. This allows statistics to be queried in parallel without blocking the UI, ensuring fast response times even when there are many posts to process simultaneously.<br>2. In ChatDetailViewModel, fetching the local Room history and attaching the Firestore addSnapshotListener are launched in parallel on viewModelScope. Incoming snapshots fire on a background thread, and updates are posted to Compose state without blocking the UI. Additionally, the background WorkManager sync runs off the main thread, ensuring that neither message loading nor syncing ever freezes the interface.|
|**Caching**|1. Regarding image management, a local caching strategy was designed using the Glide library, focused on improving the app's visual performance and reducing mobile data consumption. With this strategy, images displayed in sections such as the catalog or product history are automatically cached once downloaded. This means that if the user views the same images again later, they don't need to re-download them from the internet, significantly improving loading times and smoother browsing.<br>2. We load chat profile pictures (in both PagChat and ChatDetailScreen) with GlideImage (or AsyncImage with Coil) configured to cache images on disk and in memory. Once a user’s avatar or product image is loaded, subsequent views read it from the local cache instead of re-downloading, drastically speeding up rendering and cutting data usage, especially when scrolling through many chats or reopening a conversation.|


## Flutter


| **Strategy** | **Description** |
|:-------------|:----------------|
| **Eventual connectivity - Implemented by Nicolas Lara** | When a user sends a chat message without an internet connection, the app immediately adds it to the conversation view with a pending status indicator (with a clock icon), ensuring a seamless user experience. Simultaneously, the message is saved locally using Room with a pendingSync flag. A background task managed by WorkManager (SyncMessagesWorker) periodically checks for network availability. Once connectivity is restored, the app automatically uploads all pending messages to Firestore and updates the local database, removing the pending status from the UI. This approach ensures that users can continue their conversations without interruption, maintaining a responsive and resilient chat experience even in offline scenarios. |
| **Local Storage - Implemented by Joan Amaya** | A local storage system for contacts and messages was developed. Contact information is stored locally and synchronized only when the `lastUpdate` flag detects a change, reducing redundant calls to Firestore and optimizing performance. Messages are stored locally using Shared Preferences per device, ensuring that message histories are device-specific. Firebase is only used to retrieve the latest unread messages instead of the full conversation history, significantly reducing database load and improving offline resilience. |
| **Multi-threading / Concurrency - Implemented by Nicolas Lara, Pablo Lara and Joan Amaya** | Although Flutter does not use traditional multi-threading, asynchronous programming was implemented through Futures and async/await to manage concurrent tasks efficiently. For example, fetching user preferences, favorites, and product information from Firestore was handled using async functions. This allowed heavy operations, such as network requests, to run without blocking the main UI thread, keeping the app responsive and improving the user experience. |
| **Caching - Implemented by Pablo Lara** | When a user browses the product catalog, each image is automatically downloaded and stored locally using flutter_cache_manager. This ensures that once an image has been loaded for the first time, it is retrieved from the device's cache in future sessions—even without an internet connection. If the cache entry is missing or expired, the system gracefully falls back to the network. This strategy significantly reduces load times, enhances perceived performance, and provides a seamless browsing experience by ensuring product images are instantly available even in offline scenarios. |





# Eventual Connectivity Strategies


| **Id connectivity scenario** | 3 |
|------------------------------|---|
| **Event description** | The user wants to send a message via chat to a buyer or seller, but there is no internet connection. |
| **System response** | The system will queue the message and mark it with a clock (similar to WhatsApp), waiting for the connection to be restored. |
| **Possible Antipatterns** | 3,5,8 |
| **Caching + Retrieving strategy** | 3 |
| **Storage Type** | 3.b |
| **Stored data type** | document: { senderUuid, receiverUuid, content, date } |


| **Id connectivity scenario** | 4 |
|------------------------------|---|
| **Event description** | The user clicks on the "Save to Favorites" button while viewing a product detail, but there is no internet connection. |
| **System response** | The app stores the favorite locally using Room and informs the user that the product will be added to favorites once connectivity is restored. Upon reconnection, the app syncs the data with Firestore and removes it from local storage. |
| **Possible Antipatterns** | 3, 5, 7 |
| **Caching + Retrieving strategy** | Write-through cache |
| **Storage Type** | 2.a |
| **Stored data type** | document: { productId, productName, imageUrl, timestamp } |

| **Id connectivity scenario** | 5 |
|------------------------------|---|
| **Event description** | The user edits their profile (name, phone number, or birthdate) while offline. |
| **System response** | The app temporarily saves the changes in SharedPreferences and informs the user that changes will be synced once internet is available. When the connection is restored, the profile is updated in Firestore. |
| **Possible Antipatterns** | 3, 5, 7 |
| **Caching + Retrieving strategy** | Write-behind |
| **Storage Type** | 2.c |
| **Stored data type** | key-value: { "user_name": "Juan Perez", "user_birthdate": "2001-10-12", "user_phone": "3211234567" } |


| **Id connectivity scenario** | 6 |
|------------------------------|---|
| **Event description** | The user opens the app or navigates to the home screen to view product listings, but the device is not connected to the internet. |
| **System response** | The app retrieves product data from the local Room database (previously cached) and displays it. When the connection is restored, it fetches updated data from Firestore and refreshes the cache. |
| **Possible Antipatterns** | 1, 4, 6 |
| **Caching + Retrieving strategy** | Cache-first (offline-first), then refresh from network |
| **Storage Type** | 2.a |
| **Stored data type** | list of documents: { productId, name, description, price, imageUrl, lastUpdated } |

| **Id connectivity scenario** | 3 |
|-----------------------------|---|
| **Event description**       | The device regains connectivity and there are one or more messages marked pendingSync in the local database. |
| **System response**         | A background WorkManager task (SyncMessagesWorker) runs, reads all pending messages from Room, uploads them to Firestore, and then clears their pendingSync flags locally. |
| **Possible Antipatterns**   | 7 (Unavailable functionality after connection recovery), 9 (Unexpected result from background process) |
| **Caching + Retrieving strategy** | Cache then network (background sync): cached writes are flushed to the network automatically when online. |
| **Storage Type**            | 2.b – Room |
| **Stored data type**        | MessageEntity: { chatId: String, text: String, senderId: String, timestamp: Long, pendingSync: Boolean } |

| **Id connectivity scenario** | 4 |
|-----------------------------|---|
| **Event description**       | The user taps the “Ver ubicación” button to open the chat map screen while the device is offline. |
| **System response**         | 1. Show a dialog: “No tienes conexión. Conéctate para visualizar el mapa.”<br>2.Load and display cached user locations from Room if available.<br>3. Disable real-time navigation controls until connectivity is restored.|
| **Possible Antipatterns**   | 1 (Blocked app), 4 (Lost content), 6 (Generic fallback without data) |
| **Caching + Retrieving strategy** | Network falling back to cache: attempt fresh data from Firestore first, but on failure read from Room’s cached locations. |
| **Storage Type**            | 2.b – Room |
| **Stored data type**        | ChatLocationEntity: { chatId: String, userUID: String, latitude: Double, longitude: Double, timestamp: Long } |


## Flutter scenarios

| **Id connectivity scenario**     | 1 |
|----------------------------------|---|
| **Event description**            | The user opens the app to view product images. If the device is offline, the images are retrieved from the local cache instead of the network. |
| **System response**              | Display cached images instantly if available; otherwise, show a fallback icon indicating the image is not available. |
| **Possible Antipatterns**        | 3, 5, 7 |
| **Caching + Retrieving strategy**| Cache first, falling back to network |
| **Storage Type**                 | 2.c |
| **Stored data type**             | Key-value `<string, file>` |

![Imagen de WhatsApp 2025-04-26 a las 01 25 33_72f39c24](https://github.com/user-attachments/assets/7de8ea56-8218-4989-abe3-0a6358eca97f)

| **Id connectivity scenario** | 3 |
|------------------------------|---|
| **Event description** | The user wants to send a message via chat to a buyer or seller, but there is no internet connection. |
| **System response** | The system will queue the message and mark it with a clock (similar to WhatsApp), waiting for the connection to be restored. |
| **Possible Antipatterns** | 3,5,8 |
| **Caching + Retrieving strategy** | 3 |
| **Storage Type** | 3.b |
| **Stored data type** | document: { senderUuid, receiverUuid, content, date } |

First, a test message is sent to check that messages arrive with connectivity enabled (on the left is the sender and on the right is the recipient)

![a](https://github.com/user-attachments/assets/df14db69-562a-4812-990c-ffe5c0c2cc4c)

The sender's internet connection is then disconnected, and a message is sent. The message is queued (you can see the clock indicating that the message is being sent, but it can't because there's no internet connection), and you can see that the recipient hasn't received the message.

![b](https://github.com/user-attachments/assets/4f42417a-926c-4ca0-ac6c-9a3ffbfd3ed2)

Finally the internet is back on, the sender's message is sent and reaches the recipient.

![c](https://github.com/user-attachments/assets/eaa144e9-a79c-43da-a897-6a6478ae1ed0)




| **Id connectivity scenario**     | 7 |
|----------------------------------|---|
| **Event description**            | The user opens the chats tab. The app checks if local data is updated using a lastUpdate timestamp; if it is, it loads from cache. Otherwise, it fetches from Firebase and updates the local storage. |
| **System response**              | Load chats from local storage if up to date; if not, retrieve from Firebase, update local cache, and then display. |
| **Possible Antipatterns**        | 3, 5, 7 |
| **Caching + Retrieving strategy**| 1. Cache, falling back to network |
| **Storage Type**                 | 3.c Other (Flutter) → SharedPreferences |
| **Stored data type**             | Key-value `<string, string>` (serialized list of chat/contact data) |
**Event description:**
When the user accesses the chat list, the app first checks the locally cached contacts. It compares the `lastUpdate` timestamp stored in local storage with the `lastUpdate` in Firebase. If they match, the app loads the contacts from local storage; otherwise, it fetches the updated list from Firebase and replaces the local cache. This ensures quick loading while keeping data consistent.

![image](https://github.com/user-attachments/assets/bd939c44-9b41-4003-9f7b-a4d5e40d8df9)
![image](https://github.com/user-attachments/assets/b299babb-72a8-4e93-8bb2-7896606dfad1)
- If both timestamps match, the app loads the data from local storage and prints "Usando local" in the console.  
- If the timestamps differ, it fetches the updated contacts from Firebase, prints "Firebase filtrado" in the console, and updates the local cache accordingly.  
This mechanism ensures fast loading times while maintaining consistency with the server data.

| **Id connectivity scenario**     | 8 |
|----------------------------------|---|
| **Event description**            | The user opens a chat. All messages are loaded from local storage. The app checks Firebase for a new message (in lastMessage collection) only if it hasn’t been marked as read (`showed: false`). |
| **System response**              | Show all locally cached messages immediately. If a new message is found in Firebase, mark it as read and append it to local storage. |
| **Possible Antipatterns**        | 3, 5, 7 |
| **Caching + Retrieving strategy**| 1. Cache, falling back to network |
| **Storage Type**                 | 3.c Other (Flutter) → SharedPreferences |
| **Stored data type**             | List of messages as JSON-encoded maps `<string, dynamic>` |

**Event description:**
Each device maintains its own independent local message history, similar to WhatsApp when no backup is available.  
When a user accesses a chat from a different device, the previous message history is not synchronized.  
Instead, a new local chat history is created from scratch.  
Messages are not fully stored in Firebase; only the last unread message for the other user is available.  
If an unread message exists, it is retrieved from Firebase, added to the new local history, and marked as read.  
Otherwise, only the locally cached messages are shown.
Pablo chat with android emulator:
![image](https://github.com/user-attachments/assets/7b776f29-3179-46ae-aeed-75074e6ad976)

Pablo chat with phone:

![image](https://github.com/user-attachments/assets/4c25eed2-7b3a-4fb1-ae9a-4d9970326153)

The chat is local storage only, firebase only uploads the last chats that have not being read







# Business Questions

| **Question** | **Type** | **Justification** | **App** |
|--------------|----------|-------------------|---------|
| How does showing users low-supply interests affect the number of posts in those categories? | Type 3 | This question aims to evaluate the impact of an implemented feature that displays underrepresented categories to users. The goal is to understand whether this strategy encourages sellers to publish products in those areas, helping balance the supply across interests and improve catalog diversity. | The app includes a screen called “Products to promote” that informs sellers about interests with low product availability. This information is intended to motivate them to publish in those categories through the selling interface. |
| ¿How much do users interact with the "My Posts" feature in MarketAndes? | Type 3 |This question seeks to analyze the level of user interaction with the "My Posts" feature, evaluating metrics such as frequency of use, the number of unique users who access this section, and session duration. The information collected will determine whether this feature is perceived as useful and relevant, and whether it adds value to the overall user experience in the app. | Use the collected data to improve or redesign the feature, adjust its visibility within the navigation flow, or prioritize new features based on actual user behavior. It can also inform decisions about segmentation and personalization. |
| Are users using the suggested meetup points on the map when arranging transactions? | Type 3 | This question aims to evaluate the adoption and usage rate of the meetup map feature in the app. By analyzing how often users open the map and select a meetup point, we can determine if this functionality is intuitive and valuable, or if improvements in UX/UI are needed to make it more effective. | Analyze the collected telemetry data to decide whether to redesign the meetup map experience, increase its visibility, or eventually remove it if its adoption is critically low. This ensures resources are focused on high-impact features. |
| How does saving products as favorites impact users' purchasing behavior? | Type 3 | This question aims to explore the influence of the "Favorites" feature on users' purchasing decisions. By analyzing how frequently users who save products as favorites end up making a purchase, we can understand if the feature serves as a reminder, increases user engagement, or helps users make more informed purchasing decisions. | The app allows users to save products they are interested in as favorites, which are then easily accessible from their profile. This feature aims to keep products in users' minds, potentially encouraging future purchases. Data collected from user interactions can be used to assess whether this feature is effectively driving conversions and improving user experience. |
|What types of university products are most in demand within the university area, and how does this demand vary throughout the semester?|Type 4|This question aims to leverage user data to identify demand patterns for different product categories at various points in the academic semester. Understanding these trends will allow the business to make better data-driven decisions, optimize product recommendations, and explore potential partnerships or advertising opportunities with local businesses.|The app includes features such as product listings, product detail views, favorites, and selling interfaces. By analyzing user interaction data across these features, the app can offer better targeted recommendations, promote trending products at the right time, and potentially sell insights to third-party vendors interested in student purchasing trends.|
|How does tracking category interactions influence the personalization of the user experience in MarketAndes?|Type 2|This question aims to analyze how monitoring user interactions with different categories impacts the ability to personalize the browsing experience and product visibility. The goal is to understand if collecting interaction data allows for better presentation of categories, promoting those with less interaction or highlighting the more popular ones.|The app uses the category interaction counter to dynamically adjust the user interface, providing greater visibility to categories with fewer interactions or personalizing the experience based on users' interests and behaviors in real-time. This improves accessibility to categories and optimizes the way users discover relevant products.|

Ethics video : https://www.youtube.com/watch?v=TVM3oKLMqE8


---
