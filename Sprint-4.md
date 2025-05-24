# Value Proposition

**MarketAndes** is a data-driven marketplace tailored for university environments. It connects students through a platform that supports efficient buying, selling, and trading of academic products, while leveraging contextual and behavioral data to enhance user experience and optimize supply-demand dynamics.

## Key Strengths and Value

### Personalization and Adaptivity
- The application dynamically adjusts its interface based on user interactions with categories, offering personalized product recommendations.
- A dedicated module, "Products to Promote", highlights underrepresented categories to sellers, encouraging balanced supply across the catalog.

### Offline Support and Reliability
- Offline functionality includes caching of product images and local storage of user messages and posts, allowing access without internet connectivity.
- The app queues messages sent offline and synchronizes them once connectivity is restored.
- Integration with Firebase Authentication and Firestore ensures secure access, session management, and real-time updates.

### Streamlined Transaction Flow
- Key features like favorites, seller chat, and automated rating capture simplify the user journey from product discovery to transaction.
- Location-based suggestions for meetup points help users coordinate exchanges efficiently.

## Business Intelligence Alignment

The application is built with specific business questions in mind to enable continuous improvement:

- **How does showing users low-supply interests affect the number of posts in those categories?**  
  Evaluates the effectiveness of promoting underrepresented categories to encourage new listings.

- **How much do users interact with the "My Posts" feature in MarketAndes?**  
  Analyzes usage data to assess the perceived usefulness of the feature and guide future interface adjustments.

- **Are users using the suggested meetup points on the map when arranging transactions?**  
  Monitors adoption rates of the map feature to improve usability or reallocate resources.

- **How does saving products as favorites impact users' purchasing behavior?**  
  Measures the conversion impact of the favorites feature to validate its influence on user engagement and purchase likelihood.

- **What types of university products are most in demand within the university area, and how does this demand vary throughout the semester?**  
  Uses semester-based purchase data to forecast trends and support recommendations, promotions, or third-party partnerships.

- **How does tracking category interactions influence the personalization of the user experience in MarketAndes?**  
  Analyzes how category interaction data improves navigation, visibility, and relevance of product listings.

- **Which action do users most often choose between "Sell" and "Trade," and how does their choice vary by day of the week?**  
  Informs interface and UX design decisions based on user intent trends.

## Revenue Model Potential

Based on its architecture and collected data, MarketAndes supports several monetization strategies:

- Sponsored product placements or local business advertising targeting the university demographic.
- Subscription-based premium features for sellers, such as analytics dashboards, automatic reposting, or trend-based insights.
- Data reports summarizing anonymized student buying trends, offered to bookstores, academic suppliers, or institutional partners.



# Micro-optimization strategy

## Micro-optimization in CPU (Flutter)

In this section, we document the process of designing, implementing, and justifying micro-optimization strategies in our Flutter application. We start by profiling the app before applying any optimizations, then introduce targeted improvements in code, and finally measure the new performance using Flutter DevTools.

### Initial Performance Profiling

Before applying any micro-optimizations, we profiled the application using the **CPU Flame Chart** tool in **Flutter DevTools**. The chart below shows high CPU usage, with frame times exceeding 5 seconds. This indicates a bottleneck in the widget rebuild and paint pipeline.

![sin mejora](https://github.com/user-attachments/assets/a59cb88d-0ba0-4c4c-9fb9-30300c3f4303)

**Key observations:**
- Heavy usage of `setState` triggered unnecessary widget rebuilds.
- The `build` and `paint` phases consumed excessive CPU time.
- Some widgets were being rebuilt even when their state hadn't changed.

### Bottleneck Example Before Optimization

Before optimization, we were rebuilding the entire widget tree every time a counter was incremented:

```dart
// Original (non-optimized) version
setState(() {
  counter++;
});
```

This caused the entire widget subtree to rebuild, even if only one value was updated.

---

### Micro-Optimization Implementation

To optimize, we introduced the following strategies:

1. **Use of `ValueListenableBuilder`** instead of `setState` for isolated updates.
2. **Minimization of rebuild scope** by extracting widgets into smaller components.
3. **Use of `const` constructors** and stateless widgets to reduce build overhead.

#### Optimized Code Example

```dart
final ValueNotifier<int> counter = ValueNotifier<int>(0);

// Replaced setState with ValueListenableBuilder
ValueListenableBuilder<int>(
  valueListenable: counter,
  builder: (context, value, _) {
    return Text('$value', style: const TextStyle(fontSize: 24));
  },
);

// Increment logic
ElevatedButton(
  onPressed: () => counter.value++,
  child: const Text('Increment'),
);
```

This change ensures that only the `Text` widget is rebuilt when the counter updates, not the entire widget tree.

---

### Performance After Optimization

After implementing the changes, we profiled the application again using Flutter DevTools. The flame chart shows a **significant reduction in frame time and CPU usage** — dropping from over 5 seconds to around 2.4 seconds.

![con mejora](https://github.com/user-attachments/assets/f8d3e894-63ea-4675-91e6-0d1c3d6f8040)

**Key improvements:**
- The `build` phase is shallower and faster.
- Fewer widget rebuilds are triggered.
- `paint` operations are now more efficient.

---

### Results

| Metric                          | Before Optimization | After Optimization | Improvement        |
|--------------------------------|----------------------|---------------------|--------------------|
| CPU Frame Time                 | ~5.2s                | ~2.4s               | ~53% faster     |
| Rebuild Scope                  | Entire Tree          | Isolated Widgets    | Reduced Overhead |
| Paint & Build Complexity       | High                 | Low                 | Simplified Flow  |

These changes not only improve performance but also make the application more maintainable and responsive under load.

---



# CPU Optimization Comparison in `MapaEncuentroPage`

This document shows a before-and-after comparison of micro-optimizations made to the `MapaEncuentroPage` component, which renders an interactive map in Flutter between two users.

---

## Initial State

The `_drawFrame` method initially had an execution time of approximately **3.1 seconds**, causing frame jank and rendering delays during map interactions.

### CPU Chart Before Optimization

```
![Befor micro optimization](https://github.com/user-attachments/assets/28a30514-2475-4cec-af94-9448de188a8a)
```

---

## Optimizations Applied

### 1. Polyline Point Reduction

```dart
Polyline(
  points: [
    for (int i = 0; i < ruta.length; i += 5) ruta[i],
  ],
  strokeWidth: 4.0,
  color: Colors.blueAccent,
),
```

Reduced the number of points rendered to lighten graphical load without impacting the user experience.

### 2. Tile Isolation Using `RepaintBoundary`

```dart
Expanded(
  child: RepaintBoundary(
    child: FlutterMap(
      ...
    ),
  ),
)
```

And inside the `TileLayer`:

```dart
tileBuilder: (context, tileWidget, tile) =>
  RepaintBoundary(child: tileWidget),
```

Encapsulating tiles to prevent unnecessary global repainting when one tile updates.

### 3. Correct Buffer Usage

```dart
keepBuffer: 2,
backgroundColor: Colors.transparent,
```

Prevents continuous redrawing of out-of-view tiles and fixes type mismatch issues from previous usage of `false`.

### 4. Frame-Safe State Updates

```dart
WidgetsBinding.instance.addPostFrameCallback((_) {
  if (mounted) {
    setState(() {
      ruta = nuevaRuta;
    });
  }
});
```

Delays `setState` until after the current frame to avoid interrupting rendering.

### 5. Cancelable Routing Operations

```dart
_rutaPendiente?.cancel();

final operation = CancelableOperation.fromFuture(
  _obtenerRuta(inicio, fin),
  onCancel: () {
    print('Ruta cancelada antes de completarse');
  },
);
_rutaPendiente = operation;
```

Prevents multiple routing calls from overlapping and overloading CPU during user movement or frequent updates.

### 6. Default Location Fallback

```dart
if (!await Geolocator.isLocationServiceEnabled()) {
  return MapaEncuentroModel.puntoAleatorioBogota();
}
```

Prevents app from hanging on location fetch failure by providing a default fallback.

### 7. Async-Aware Connectivity Check

```dart
final connectivityResult = await Connectivity().checkConnectivity();
setState(() {
  tieneConexion = connectivityResult != ConnectivityResult.none;
});
```

Ensures map initialization only proceeds when connectivity is available.

---

## Final State

After applying the above changes, `_drawFrame` time dropped to **2.2 seconds** with improved map fluidity and fewer UI hitches.

### CPU Chart After Optimization

![after micro optimization](https://github.com/user-attachments/assets/8a18c9e4-77db-490d-ba05-7a9b5467c0f8)


---






# List of Implemented Features
| Description | Sprint| Technology |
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
| A view was created in the app that allows users to choose whether to list products for sale or exchange. Depending on the action, users can register their products through a simple and intuitive form, making it easier to list them on the platform. | 4 | Kotlin - Daniela|
| The application's home page was modified to implement a filter that allows products to be filtered by category. | 4 | Flutter - Nicolas |
| Exchange products listing screen with offline-first support     |   4    | Kotlin – Juan Jose |
| Exchange product detail screen with caching and seller lookup   |   4    | Kotlin – Juan Jose |
| A new protected view “My Products” was implemented, allowing users to view only the products they have published. Each visit to this screen is recorded in Firebase to analyze seller engagement patterns. | 4 | Flutter – Pablo Lara |
---

# Strategies implemented

## Kotlin

| **Strategy** | **Description** | **Sprint**|
|-----------------------------|-----------------------------|-----------------------------|
|**Eventual connectivity**|1. Navigation functionality on the store map. If the user presses the "Ir" button to navigate to a store but has a poor connection, the app displays a clear message: "You don't have a stable connection. Store address: [address selected]. This allows the user to still reach their destination using the text address, without the need for real-time navigation. This solution improves the app's resilience and allows the system to remain useful even under adverse network conditions.<br>2. When the user writes and “sends” a chat message without network, it’s saved in Room with a pendingSync flag. The UI shows it immediately (e.g. greyed-out or with a clock icon). A WorkManager job (SyncMessagesWorker) periodically runs in the background; once connectivity is restored it uploads all pending messages to Firestore and then removes them from the local DB. This ensures the user can keep chatting even when offline, and their messages arrive as soon as the network returns.|3|
|**Local Storage**|1. This strategy is especially applicable to the process of uploading new products. When a user adds a product for sale and there is no connection available, the data is temporarily saved in the local database and the product is marked as "pending sync." Visually, these products are distinguished by a clock icon, indicating they are waiting for connectivity to be uploaded to the server. Once the device detects that it has regained connection, automatic syncing occurs, uploading the products to the remote database and deleting them from local storage. This strategy not only ensures data is not lost, but also allows for a seamless user experience even without a network.<br>2. Every incoming and outgoing message is stored in a local MessageEntity table via MessageDao. On opening a chat, the app first loads messages from Room (so the history appears instantly, offline or online), then attaches a Firestore listener for new messages. This guarantees persistence of the full conversation locally and a seamless experience when network conditions fluctuate.|3|
|**Multi-threading / Concurrency**|1. This strategy is applied in the "My Posts" section, where, in addition to the product list, specific statistics for each post (e.g., number of views) are displayed. To prevent the app from becoming slow or unresponsive when loading a lot of data simultaneously, an asynchronous approach is used: each post launches a separate task using async {}, and then all tasks are coordinated using awaitAll() to collect the results at the same time. This allows statistics to be queried in parallel without blocking the UI, ensuring fast response times even when there are many posts to process simultaneously.<br>2. In ChatDetailViewModel, fetching the local Room history and attaching the Firestore addSnapshotListener are launched in parallel on viewModelScope. Incoming snapshots fire on a background thread, and updates are posted to Compose state without blocking the UI. Additionally, the background WorkManager sync runs off the main thread, ensuring that neither message loading nor syncing ever freezes the interface.|3|
|**Caching**|1. Regarding image management, a local caching strategy was designed using the Glide library, focused on improving the app's visual performance and reducing mobile data consumption. With this strategy, images displayed in sections such as the catalog or product history are automatically cached once downloaded. This means that if the user views the same images again later, they don't need to re-download them from the internet, significantly improving loading times and smoother browsing.<br>2. We load chat profile pictures (in both PagChat and ChatDetailScreen) with GlideImage (or AsyncImage with Coil) configured to cache images on disk and in memory. Once a user’s avatar or product image is loaded, subsequent views read it from the local cache instead of re-downloading, drastically speeding up rendering and cutting data usage, especially when scrolling through many chats or reopening a conversation.|3|
|**Eventual connectivity**| 1. An eventful connectivity strategy was implemented, allowing users to upload trade items even when they are offline. If offline, the trade item is saved locally and automatically uploaded once the connection is reestablished, ensuring a seamless experience without data loss.(Daniela) |4|
|**Local Storage**| 1. Local storage was used to temporarily store trade items that users wish to post when offline. This ensures that information is not lost and can be later synchronized with the server, providing resilience in environments with intermittent connectivity.(Daniela) |4|
|**Multi-threading / Concurrency**| 1.Concurrency was implemented when managing operations such as synchronizing locally saved trade items with the server, preventing them from blocking the user interface. This allows the user to continue interacting with the app while the upload and synchronization processes occur in the background.(Daniela) |4|
|**Caching**| 1. A caching strategy was implemented to optimize the use of images in the application, reducing data consumption and improving loading times. This was achieved by using specialized libraries that store previously loaded images in memory or on disk, such as Glide.(Daniela) |4|
| **Eventual connectivity**       | 1. In **PagIntercambiar**, when offline the UI shows a “no connection” banner and loads products from Room; as soon as connectivity returns, the ViewModel syncs with Firestore and updates both cache and UI automatically.<br>2. In **PagIntercambiarDetail**, detail data is first read from local cache when offline, then on reconnect the detail ViewModel re-fetches the remote document, updates Room, and refreshes the view.  (Juan Jose) |     4      |
| **Local Storage**               | 1. Both screens persist exchange product entities in Room via `ExchangeProductDao`, ensuring data is always available offline.<br>2. All create/update operations write immediately to Room, so the UX remains consistent even without network.  (Juan Jose)                                                                                                                                                                                                                        |     4      |
| **Multi-threading / Concurrency** | 1. Repository methods wrap Firestore and Room calls in `withContext(Dispatchers.IO)` and coroutines (`viewModelScope.launch`) to keep the main thread free.<br>2. Firestore snapshot listeners and background cache updates run off the UI thread, and ViewModels coordinate parallel loads without blocking Compose rendering.  (Juan Jose)                                                                                                                                     |     4      |
| **Caching**                     | 1. Entity caching: Room holds a local copy of all exchange products, so screens render instantly on launch.<br>2. Image caching: we use a Compose `GlideImage` helper (Glide-Compose) to load and cache images in memory and on disk, drastically speeding up scrolling and offline image display. (Juan Jose)                                                                                                                                                                   |     4      |




## Flutter


| **Strategy** | **Description** | **Sprint**|
|-----------------------------|-----------------------------|-----------------------------|
| **Eventual connectivity - Implemented by Nicolas Lara** | When a user sends a chat message without an internet connection, the app immediately adds it to the conversation view with a pending status indicator (with a clock icon), ensuring a seamless user experience. Simultaneously, the message is saved locally using Room with a pendingSync flag. A background task managed by WorkManager (SyncMessagesWorker) periodically checks for network availability. Once connectivity is restored, the app automatically uploads all pending messages to Firestore and updates the local database, removing the pending status from the UI. This approach ensures that users can continue their conversations without interruption, maintaining a responsive and resilient chat experience even in offline scenarios. |3|
| **Local Storage - Implemented by Joan Amaya** | A local storage system for contacts and messages was developed. Contact information is stored locally and synchronized only when the `lastUpdate` flag detects a change, reducing redundant calls to Firestore and optimizing performance. Messages are stored locally using Shared Preferences per device, ensuring that message histories are device-specific. Firebase is only used to retrieve the latest unread messages instead of the full conversation history, significantly reducing database load and improving offline resilience. |3|
| **Multi-threading / Concurrency - Implemented by Nicolas Lara, Pablo Lara and Joan Amaya** | Although Flutter does not use traditional multi-threading, asynchronous programming was implemented through Futures and async/await to manage concurrent tasks efficiently. For example, fetching user preferences, favorites, and product information from Firestore was handled using async functions. This allowed heavy operations, such as network requests, to run without blocking the main UI thread, keeping the app responsive and improving the user experience. |3|
| **Caching - Implemented by Pablo Lara** | When a user browses the product catalog, each image is automatically downloaded and stored locally using flutter_cache_manager. This ensures that once an image has been loaded for the first time, it is retrieved from the device's cache in future sessions—even without an internet connection. If the cache entry is missing or expired, the system gracefully falls back to the network. This strategy significantly reduces load times, enhances perceived performance, and provides a seamless browsing experience by ensuring product images are instantly available even in offline scenarios. |3|
| **Local Storage - Implemented by Nicolas Lara** | Implemented local storage of product categories using SharedPreferences to cache categories locally. This reduces repeated network calls to Firestore, improving app startup time and offline resilience. Categories are loaded from local storage on app start; if none exist, they are fetched from Firestore and then saved locally. This strategy optimizes data retrieval and enhances user experience in low connectivity scenarios. |4|
| **Multi-threading / Concurrency - Implemented by Nicolas Lara, Pablo Lara and Joan Amaya** | Although Flutter does not use traditional multi-threading, asynchronous programming was implemented through Futures and async/await to manage concurrent tasks efficiently. For example, fetching user preferences, favorites, and product information from Firestore was handled using async functions. This allowed heavy operations, such as network requests, to run without blocking the main UI thread, keeping the app responsive and improving the user experience. |4|
| **Eventual connectivity - Login (Implemented by Joan Amaya)** | When the user is offline, the login button is disabled to prevent failed authentication attempts. As soon as connectivity is restored, the button is re-enabled automatically. This avoids user confusion and ensures login attempts are only made under reliable conditions. | 3 |
| **Eventual connectivity - Register (Implemented by Joan Amaya)** | The registration process checks for active internet before submitting. If no connection is found, the registration button is disabled, and re-enabled once the network returns. This prevents partial or failed registration entries in Firestore. | 3 |
| **Eventual connectivity - Offline login recovery (Implemented by Joan Amaya)** | When a user logs in using offline credentials (stored via Hive), a snackbar appears upon reconnection offering to reload the full app state. If accepted, it re-authenticates and syncs user data with Firestore, ensuring the UI is fully updated. | 3 |
| **Local Storage - Offline users using Hive (Implemented by Joan Amaya)** | Users who log in offline have their credentials and basic profile stored in Hive. This enables authentication without internet and supports delayed syncing. Once reconnected, the app refreshes the session with Firebase and ensures full feature availability. | 3 |
| **Caching - Exchange Images (Implemented by Joan Amaya)** | For the new product exchange feature, product images are automatically cached using `flutter_cache_manager`. Once an image is downloaded, it is stored locally and reused in future sessions—even offline. This improves perceived performance, reduces image loading times, and allows users to browse exchange items seamlessly without relying on network availability. | 4 |


# Business Questions

| **Question** | **Type** | **Justification** | **App** | **Sprint** | 
|--------------|----------|-------------------|---------|------------|
Which categories does the user save the most favorites from? | 2 | This is a type 2 question because it aims to improve the user's direct experience. The information analyzed is used to personalize the user's home screen, displaying recommended products based on their preferences.| Kotlin | 2 |
How much do users interact with the "Go" feature to recommended stores on MarketAndes?| 3 | This is a Type 3 - Feature Analysis question because it seeks to evaluate the use of a specific feature, the "Go" button, to understand how users interact with it. This information is key to making decisions about implementing, modifying, or removing the feature. This information is not presented directly to the user, but rather as part of an internal analysis aimed at improving the application. | Kotlin   | 2 |
How many users who save articles to their favorites actually revisit those articles within a week? | 2 | This question aims to measure the effectiveness of the 'favorites' feature in keeping users engaged. By tracking how many users revisit their saved items within a week, it helps assess whether the feature is providing sufficient value and relevance to users. If the revisit rate is low, it could indicate that users are not finding enough incentive to return to the platform, suggesting a need for improvements such as reminders, notifications, or a more appealing user interface. This data-driven insight allows for optimizing the user experience and increasing long-term engagement with the app. | Kotlin | 2 |
How often do users access the find a nearby location functionality from the chat page?| 3 | This question seeks to analyze how the use of the map functionality in the application reflects the perceived value of the automatic meeting point suggestion. Measuring the frequency with which users transition from the chat view to the map view will help determine if this feature is perceived as useful and relevant in the meeting place choice process. If the frequency is high, it could indicate that users trust the suggested point recommendation, justifying its usefulness and functionality within the application flow. | Kotlin | 2 |
How can user behavior data from the platform be leveraged to create partnerships with academic publishers, bookstores, or service providers? | 4 | This question helps identify ways to use aggregated transaction and browsing data to form collaborations with third-party organizations. Insights from user interests and purchasing habits could allow for tailored discounts, special offers, or strategic advertising opportunities, generating revenue for the platform while benefiting students. | Kotlin | 2 |
How satisfied are users with the purchasing process experience?|3|Focuses on usability and user experience by identifying potential issues in the interface or purchasing flow. This helps to improve the app so that users complete more purchases smoothly.| Flutter | 2 |
How long do users spend on the app before completing a purchase or exchange?|1|This question is based on app telemetry as it analyzes interaction data and time spent by users on the platform, allowing us to understand user behavior and optimize the purchase/exchange flow if excessive times or blockages are detected in the process.| Flutter | 2 |
How many days have passed since the last interaction in each purchase-sale conversation without a finalized agreement?|2|This is a type 2 question because it focuses on improving the user journey. By detecting stalled conversations, the app can trigger alerts to re-engage users, reduce drop-offs, and enhance the overall purchase experience.| Flutter | 2 |
| How does showing users low-supply interests affect the number of posts in those categories? | Type 3 | This question aims to evaluate the impact of an implemented feature that displays underrepresented categories to users. The goal is to understand whether this strategy encourages sellers to publish products in those areas, helping balance the supply across interests and improve catalog diversity. | The app includes a screen called “Products to promote” that informs sellers about interests with low product availability. This information is intended to motivate them to publish in those categories through the selling interface. | 3 |
| ¿How much do users interact with the "My Posts" feature in MarketAndes? | Type 3 |This question seeks to analyze the level of user interaction with the "My Posts" feature, evaluating metrics such as frequency of use, the number of unique users who access this section, and session duration. The information collected will determine whether this feature is perceived as useful and relevant, and whether it adds value to the overall user experience in the app. | Use the collected data to improve or redesign the feature, adjust its visibility within the navigation flow, or prioritize new features based on actual user behavior. It can also inform decisions about segmentation and personalization. | 3 |
| Are users using the suggested meetup points on the map when arranging transactions? | Type 3 | This question aims to evaluate the adoption and usage rate of the meetup map feature in the app. By analyzing how often users open the map and select a meetup point, we can determine if this functionality is intuitive and valuable, or if improvements in UX/UI are needed to make it more effective. | Analyze the collected telemetry data to decide whether to redesign the meetup map experience, increase its visibility, or eventually remove it if its adoption is critically low. This ensures resources are focused on high-impact features. | 3 |
| How does saving products as favorites impact users' purchasing behavior? | Type 3 | This question aims to explore the influence of the "Favorites" feature on users' purchasing decisions. By analyzing how frequently users who save products as favorites end up making a purchase, we can understand if the feature serves as a reminder, increases user engagement, or helps users make more informed purchasing decisions. | The app allows users to save products they are interested in as favorites, which are then easily accessible from their profile. This feature aims to keep products in users' minds, potentially encouraging future purchases. Data collected from user interactions can be used to assess whether this feature is effectively driving conversions and improving user experience. | 3 |
|What types of university products are most in demand within the university area, and how does this demand vary throughout the semester?|Type 4|This question aims to leverage user data to identify demand patterns for different product categories at various points in the academic semester. Understanding these trends will allow the business to make better data-driven decisions, optimize product recommendations, and explore potential partnerships or advertising opportunities with local businesses.|The app includes features such as product listings, product detail views, favorites, and selling interfaces. By analyzing user interaction data across these features, the app can offer better targeted recommendations, promote trending products at the right time, and potentially sell insights to third-party vendors interested in student purchasing trends.| 3 |
|How does tracking category interactions influence the personalization of the user experience in MarketAndes?|Type 2|This question aims to analyze how monitoring user interactions with different categories impacts the ability to personalize the browsing experience and product visibility. The goal is to understand if collecting interaction data allows for better presentation of categories, promoting those with less interaction or highlighting the more popular ones.|The app uses the category interaction counter to dynamically adjust the user interface, providing greater visibility to categories with fewer interactions or personalizing the experience based on users' interests and behaviors in real-time. This improves accessibility to categories and optimizes the way users discover relevant products.| 3 |
| Which action do users most often choose between "Sell" and "Trade," and how does their choice vary by day of the week?| Type 3 | This is a Type 3 question because it analyzes a specific feature of the app the "Sell" and "Trade" buttons. It seeks to understand how users interact with that specific part of the interface, without evaluating the app's overall performance or impact. | It helps identify which actions users prefer and when they use them most. This helps improve interface design, prioritize features, and make informed decisions to offer an experience more aligned with actual user behavior.| 4 |
| What are the most selected product categories in the category filter feature on the home page and how does this affect users' purchasing behavior? | Type 3 | This question seeks to evaluate how users interact with the category filter feature on the home page and how this interaction influences their purchasing behavior. By understanding which categories are most frequently selected, we can assess whether this feature is effectively guiding users toward purchases, and which categories generate the most interest. | The app provides a category filter on the home page that allows users to narrow down product listings. Analyzing the frequency of category selections and subsequent purchase actions can reveal user preferences, inform improvements to the filtering experience, and guide merchandising strategies. | 4 |
| How often do users revisit an exchange detail within 24 hours after initial view?                              | Type   3     | Helps assess the “saved” interest in specific offers; if revisit rates are high, consider adding reminders or notifications to drive successful exchanges.            | Kotlin   |     4      |
| How often do users access the “My Products” section and how does this correlate with their seller activity? | Type 3 | This is a Type 3 question because it analyzes usage of the “My Products” feature. It evaluates whether users who frequently visit this section are also more active sellers, for instance by publishing more items or engaging more in buyer chats. This insight can inform enhancements to seller features and help identify opportunities to increase engagement. | Flutter | 4 |
|How long does it take for users to load and interact with key features like chat list, chat messages, and meeting map? | Type 1 | This is a Type 1 question because it relates to internal app telemetry. It helps monitor performance by tracking execution times of critical features. The data is used solely by the development team to detect slowdowns, optimize code, and improve perceived responsiveness. | Flutter | 4 |


# Ethics video
https://www.youtube.com/watch?v=0jZmaGBfyjo