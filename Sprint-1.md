# Selected Problem - Proposed Solution - Revenue Model - Value Proposal


---
# YX PAS


---
# Context Canvas


---
# XZ Personas


---
# XY Empathy Maps


---
# Business Questions
|Question|Type|Justification|
|----------------|------------------|-------|
|How many users complete an exchange or purchase after browsing the catalog and how many abandon without taking any action?|1|This question is based on the analysis of application usage data specifically on browsing and conversion metrics. Which allows you to track how users interact with the app and at what point they decide to continue or abandon the process.|
||1||
|Do learners find the process of posting a material for sale or exchange intuitive, or do they abandon before completing it?|2|Focuses on usability and user experience by identifying potential issues in the interface or publishing flow. This helps to improve the app so that users complete more publications smoothly.|
|What are the main difficulties users face when searching for specific materials in the app?|2|It allows to evaluate if the search for materials is efficient or if users have problems finding what they need. This helps to optimize filters, categories or the search function thus improving the user experience.|
|What criteria do students use to trust a seller within the platform?|2|This question helps improve the user experience by understanding how to build trust in the platform. If students are looking for validations such as grades, identity verifications, or feedback from other users, the app can implement these mechanisms to optimize interaction.|
|What factors make it difficult to find specific materials within the platform?|2|It allows you to improve the usability and accessibility of the app by identifying problems in navigation, search filters or categorization. This helps optimize the user experience and increase the platform's efficiency.|
|How do students usually find out about platforms for purchasing or exchanging academic materials?|3|This question seeks to identify the most effective communication channels to attract users and promote the adoption of the app in the university community. It is not focused on optimizing the experience within the platform, but on its growth and attracting more students to the application.|
|What features do students want to be added to the platform to enhance their experience with exchanging materials?|3|This question seeks to identify the features that can improve the platform, like adding functionality for better item searches or social features for peer interaction. This helps the business prioritize features that directly address user needs and improve retention.|
|How do students feel about the current method for verifying items (photos, descriptions, etc) on the platform?|3|By gathering insights on the effectiveness of the current verification process, this question helps identify whether new verification methods or enhancements are needed to improve trust and reliability in the platform.|
||3||
||3||
|What patterns can we observe from the transactions to predict peak demand periods for academic materials?|4|This question uses transaction data to predict trends, helping the business optimize inventory management, marketing strategies, and feature updates. It can drive decisions around promotions or highlighting materials that are more in demand at certain times.|
||4||
|How does the implementation of the faculty filter affect the average search time for users in the application and improve their perception of ease of use?|5|This question is designed to assess the impact of the faculty filter on the overall user experience and technical performance of the application. By analyzing search time reductions, it provides insights into the efficiency of the feature, while feedback on ease of use highlights its contribution to user satisfaction. This dual focus ensures the feature meets both functional and experiential goals, making it a key element in enhancing the usability and relevance of the platform for students.|
||5||

---
# VD Map


---
# FS Functional Scenarios
|#  |User Action|System Response|Execution Contex|
|---|-----------|---------------|----------------|
|1  |The user searches for a calculator in the app’s search section and selects the listing that fits their needs.|The app displays detailed information about the calculator, its availability, and the seller’s location. It also provides a purchase button for the user to proceed.|The user is in the university library, where they are studying for an upcoming exam. The user has an internet connection and is ready to complete the purchase.|
|2  |The user lists their used textbooks for exchange in the app, searching for available lab coats in return.|The app shows a list of available lab coats posted by other users. The user can initiate a message with potential trade partners and confirm the terms of the exchange.|The user is at home, preparing for a new research lab course and needs a lab coat for the upcoming semester. The user has access to Wi-Fi and is actively engaging with the app.|
|3  |.|.|.|
|4  |.|.|.|
|5  |.|.|.|
|6  |.|.|.|
|7  |.|.|.|
|8  |.|.|.|
|9  |.|.|.|
|10 |.|.|.|
|11 |.|.|.|
|12 |.|.|.|

---
# QS Quality Scenarios
|#  |Scenario Name|Quality Attributes|App status and context|Changes in the context|System Reaction|
|---|-------------|------------------|----------------------|----------------------|---------------|
|1  |Lack of internet connection during material search.|Eventual connectivity, resilience.|The user searches for a calculator on the app while in a location with poor internet connectivity.|The app automatically handles the loss of connection by queuing the request. Once the internet is restored, it retries the search and updates the results without data loss.|The user is in an area with weak or no internet connection, and the app manages intermittent connectivity by saving the search query locally and completing it once the connection is re-established.|
|2  |High memory usage when navigating the app with multiple items listed.|Performance, resilience.|The user opens the app and searches for available items while several other apps are running in the background, consuming significant memory.|The app detects that the phone is under memory pressure and minimizes memory usage by offloading some non-essential data to local storage and optimizing background processes.|The user is using the app on a phone with limited memory capacity, and the phone’s operating system is reclaiming memory from background applications to maintain performance.|
|3  |.|.|.|.|.|
|4  |.|.|.|.|.|
|5  |.|.|.|.|.|
|6  |.|.|.|.|.|
|7  |.|.|.|.|.|
|8  |.|.|.|.|.|
|9  |.|.|.|.|.|
|10 |.|.|.|.|.|
|11 |.|.|.|.|.|
|12 |.|.|.|.|.|

