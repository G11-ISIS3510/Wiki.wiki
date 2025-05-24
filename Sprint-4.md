# Description

This sprint continues to strengthen the mobile application by focusing on performance analysis, security, and evaluation readiness. It is structured into four micro-sprints, each targeting key areas of advanced mobile development:

1. **Profiling and Performance (MS13):** This micro-sprint focuses on profiling tools, bug tracking, and performance assessment. Additionally, Sprint 3 deliverables are submitted, consolidating the progress made so far.

2. **Execution Modes and Optimizations (MS14):** Core concepts such as execution modes, general optimization, and micro-optimizations are covered to enhance the system’s efficiency and responsiveness under various conditions.

3. **Safety and Presentations (MS15):** This stage addresses safety concerns within the application, including a practical lab session. It also includes presentations of Sprint 3, offering a chance to showcase project achievements.

4. **Midterm 2 Week (MS16):** This micro-sprint is reserved for the second midterm exam, providing a checkpoint to solidify the knowledge acquired throughout the sprint.

# Sprint 4 - Final Deliverable

## 1. Value Proposition

Biteback connects restaurants and supermarkets with unsold, high-quality food to consumers seeking affordable and sustainable meal options. By offering surplus meals and near-expiration products at reduced prices, the app creates a win-win ecosystem: businesses recover potential losses, consumers save money, and food waste is significantly minimized. Unlike traditional food delivery or discount platforms, Biteback is purpose-built for surplus food and food close to its expiration date, offering specific functionalities that are useful for this type of products and combining classic functionalities of traditional food applications to achieve an excellent user experience.

Our core features empower users to making informed dining decisions. With specifics details about the products offeres and their restaurant or associated business, users can quickly evaluate their options. Our filters allow users to look only at those products that meet their gastronomic needs, while our recommendation system of nearby restaurants allows the user to enjoy excellent products without having to travel far. Additionally, the mistery box removes decision fatigue, offering users an exciting way to explore different products. 

BiteBack implemented business questions demonstrate our commitment to data-driven decisions. By analyzing metrics such as the most popular categories, load times, and interaction patterns, we ensure that the platform evolves to meet user expectations. For example, identifying frequently clicked categories helps us fine-tune recommendations and provide valuable insights to restaurant partners. 

Biteback’s revenue model is designed to ensure both stability and sustainable growth, while promoting a fair ecosystem for supermarkets and restaurants. We don’t charge for listings, we only take a small commission on successful sales, aligning our success with that of our partners. Additionally, Biteback does not use advertising. Our mission is to reduce food waste, and we believe in providing a clean, distraction-free experience for users focused solely on saving good food.

Our technical optimizations enhance user experience and ensure efficient performance. For example, caching strategies, such as storing menu items locally or optimizing image handling with an LRU cache, reduce latency and improve app responsiveness. By minimizing memory usage and network dependency, these micro-optimizations deliver a smoother experience, even on resource-constrained devices. Additionally, features like local storage in the profile screen enhance personalization and reliability, ensuring a consistent user experience even when offline.

At its core, Biteback is more than just a platform, it's a movement toward a more conscious, efficient, and sustainable food system. Every design decision, feature, and business practice is guided by our commitment to reducing food waste without compromising user experience or business value. By seamlessly connecting surplus supply with real-time demand, we help communities make the most of their food resources while empowering users to make choices that are both economical and environmentally responsible. Biteback is not only an app, it’s a smarter way to save food, support local businesses, and shape a more sustainable future.

## 2. Implemented Features

### Sprint 2

1. Search bar that allows you to search by name within the products available in the application. Allows both text and voice search.

2. List of all the restaurants available in the application along with their weekly and overall rating. In addition to the list you can sort by rating, either weekly or overall, to determine the best restaurants.

3. Switch between dark and light mode automatically using the system clock. between 7pm and 6am the application is in dark mode, while the rest of the time it is in light mode.

4. Recommendation of restaurants and products close to the user's location. the application recommends products and restaurants within a range of 5km.

5. Authentication and login either using google credentials, email or cell phone number.

6. Persistence of all application information in a secure and efficient way using non-relational databases in firestore.

7. Listing of all products available in the application using informative and user-friendly cards. 

8. Detailed view of the products highlighting their image, description, time remaining until expiration date, discount and distance to the restaurant.

### Sprint 3

1. List of products recently searched by the user. It makes use of local storage to maintain the searches and allows the cleaning of the history.

2. Keep the session logged on the device to improve the user experience and add the button to log off the session.

3. Shopping cart for each user, which shows the products added, while allowing to delete them and modify their quantity.

4. Checkout and payment process for products added in the user's shopping cart.

### Sprint 4

1. User profile management tool. Enables users to update key personal information, including their profile picture, name, and phone number. Additionally, it provides a view of the user’s accumulated points, enhancing transparency and engagement.

2. Mystery box – Random product selection. Allows users to purchase a randomized selection of 1 to 5 products. This feature is designed to encourage product discovery and create a more engaging and surprising shopping experience, especially during special events.

3. Product location on map. Displays the location of a product on an interactive map relative to the user’s current position. This feature helps users easily identify how far a product is from them, enabling better decision-making based on proximity and facilitating in-person pickups or faster deliveries.

## 3. Implemented Business Questions

### Sprint 2

- **What is the average response time for loading the main surplus food listing page?**

> This is a type 1 question because it focuses on measuring app performance (specifically loading time) using internal telemetry data. It is used solely by the development team to monitor stability and speed rather than being presented to users.

- **What restaurants and supermarkets have been the most liked or positively reviewed this week?**

> This is a type 2 question because it looks to improve the user experience through highlighting in the list the restaurants and supermarkets that gets a lot of likes and positive reviews, these will be shown depending on the area in which the user is located. Consequently, the user will get to know, go or try a restaurant/supermarket that has a great offer. This question's answer is related to the user context by location, it uses the user interactions with a restaurant, uses the system internal information and will help the user find a restaurant/supermarket that he/she might like.

- **Which restaurant or supermarket categories are gaining popularity among users in the last three months?**

> This is a type 2 question because it tracks evolving user preferences over time. By
analyzing which categories (e.g., vegan restaurants, organic supermarkets) are trending,
the system can adjust recommendations accordingly. This ensures that users are shown
options that align with emerging interests, enhancing engagement.

- **Which filtering options are most frequently used by user?**

> This is a type 3, as it examines usage patterns of different filtering options within the app. By identifying the most frequently used filters, businesses can determine which aspects of the search functionality provide the most value to users. These insights help prioritize development efforts, such as improving popular filters or refining the user interface for better accessibility. Conversely, if certain filters are rarely used, the business might consider modifying or removing them to simplify the user experience and reduce interface clutter. The data for this analysis would come from internal tracking of user interactions with filtering features over time.

- **What are the most common categories of surplus food items listed by restaurants and supermarkets on the app**

> This is a type 4 question because it focuses on gathering information about which food catergories are the most commonly listed, information that can be sold to businesses to identify which products are not commonly sold and from this they can make decisions regarding their supply chain and inventory management. In addition, the main source of this information comes from the restaurants and supermarkets, which are the ones that publish or offer in the application.

- **What are the most frequently searched cuisines or food preferences within**
**the app?**

> This is a Type 4 question because it collects information on user preferences and trends,
which can be useful for businesses looking to tailor their offerings. By understanding
which cuisines or food types are in high demand, restaurants and supermarkets can
adjust their menus or stock accordingly. This data can also be monetized by providing
insights to businesses that want to align their inventory or promotions with user
demand. The main source of this information comes from users' search activity within
the app.

### Sprint 3

- **What is the number of users registered per device model?**  
> This is a type 1 question because it focuses on obtaining information associated with the devices on which the application is used, which allows us to identify the coverage being achieved and the distribution of users by platform from a technical point of view.

- **How long does it take for users to complete a purchase since they add a product to the cart?**  
> This is a type 2 question because it measures a specific user journey friction point, enabling the business to optimize checkout speed and directly improve conversion rates through UX enhancements.

- **How many times do users forget to pay for products added to their cart?**  
> This is a type 2 question because it identifies a specific usability issue in the checkout flow, allowing the business to optimize the process (e.g., with reminders or a simpler payment UI) and directly improve the user experience.

- **Which are the top-selling products weekly?**  
> This is a type 4 question because it is based on collecting information on the most popular products per week, which can be sold to both businesses and analytics companies to establish production patterns and determine consumption trends.

- **What day of the week is the one with most sales?**  
> This is a type 4 question, as it gathers information about the most profitable days. This information may be of interest to the company when creating an advertising campaign.

- **What is the average time users spend browsing before making a purchase?**  
> This is a hybrid Type 2 and Type 3 question because it provides insights into user decision-making and app usability. If users spend too long browsing before making a purchase, it may indicate difficulty in finding the right items. The business can use this information to improve search functionality, recommendations, and UI design to streamline the purchase process.

### Sprint 4

- **What is the number of users per Android version?**
> This is a type 1 question because it focuses on collecting telemetry data from users' devices to understand the distribution of Android operating system versions among the app's users. This allows the development team to make informed decisions about backward compatibility, OS-specific bug tracking, and future support requirements. The data is strictly internal and used by the development team, not shown to end users.

- **Which product pairs are most frequently bought together each week?**
> This is a type 4 question because it leverages internally collected purchase data to extract patterns in user buying behavior. These insights can be monetized by informing cross-selling strategies or offering targeted promotions, and potentially shared with third-party vendors for business intelligence purposes. The question is not focused on user experience directly but rather on the business opportunities that arise from aggregate user data.

- **What is the average cart screen loading time each week?**
> This is a type 1 question because it focuses on monitoring app performance by measuring how long it takes for the cart screen to load, based on internal telemetry data. The insights are used exclusively by the development team to ensure the app meets performance standards, and they are not visible to the end user.

- **What product categories have the highest click-to-purchase ratio?**  
> This is a Type 2 question because it identifies mismatches between user interest and actual purchases. By analyzing which product categories are frequently clicked but rarely purchased, businesses can uncover potential issues in pricing, product presentation, or checkout flow. Addressing these gaps can improve conversion rates and enhance user experience. The data comes from the comparison of click events and purchase records within the app.

- **What is the number of users per Android SDK version?**
> This is a type 1 question because it collects internal telemetry data about the specific Android SDK versions that users are running. This information is useful to monitor adoption of new SDKs, assess technical constraints when introducing new features, and ensure platform compatibility. The output is only relevant to the technical team and not displayed to the end user.

- **Which pairs of product categories are most frequently purchased together?**  
> This is a Type 4 question because it provides insights into co-purchasing behavior that can support product bundling, cross-promotion, and inventory planning. By understanding which category combinations appear most often in purchases, businesses can create targeted marketing strategies and recommend relevant product combos. This information is valuable for both internal decision-making and potential monetization via business reports.

## 4. Micro-optimizations Implemented

### Flutter

While exploring micro-optimization opportunities, we identified several potential improvements. One key change was replacing for-each loops with indexed for loops. This modification enhances performance, as indexed loops are generally faster and more memory-efficient. Given the high number of loop iterations in our codebase, this optimization provides a noticeable improvement in both execution time and memory usage. The following two code fragments show the transformation performed on all the for cycles used in the view model of the application.

```dart
void _linkProductsToRestaurants() {
    for (var restaurant in _allRestaurants) {
        restaurant.products = _allProducts.where((product) => product.businessId == restaurant.id).toList();
    }
    notifyListeners();
}
```

```dart
void _linkProductsToRestaurants() {
    for (int i = 0; i < _allRestaurants.length; i++) {
        final restaurant = _allRestaurants[i];
        restaurant.products = _allProducts
        .where((product) => product.businessId == restaurant.id)
        .toList();
    }
    notifyListeners();
}
```

Also, the following images shows the status of the memory consumed by the application before and after performing the micro-optimizations.

![BEFORE](https://github.com/user-attachments/assets/9b981b1b-75d1-43cb-a07f-9e1e27c0ba59)

![AFTER](https://github.com/user-attachments/assets/1c4d633b-de9a-4309-ac21-fa4ea06fd364)

As can be seen, there was a reduction (albeit small) in the memory used by the application, while a better user experience in loading times was evidenced. Although the reduction was small, with more data this would be more evident and, therefore, increases the performance of the application.

The next aspect that was optimized was the rendering of the views, for this, several types of changes were made that improved the performance considerably. first, the way in which the viewmodels were injected as providers was changed, as can be seen in the following code fragment.

```dart
Widget _buildHeader() {
    return Consumer<HomeViewModel>(
        builder: (context, homeViewModel, _) {
        return Consumer<AuthViewModel>(
            builder: (context, authViewModel, _) {
            return Padding(
```

```dart
Widget _buildHeader() {
    return Consumer2<HomeViewModel, AuthViewModel>(
        builder: (context, homeViewModel, authViewModel, child) {
        return Padding(

```

Similarly, several unchanging widgets were defined as constant widgets and microtask was implemented to handle asynchronous calls, thus ensuring that components are rendered only when they are ready and that unchanging components are not rendered again, as evidenced in the following code snippets.

```dart
ScaffoldMessenger.of(context).showSnackBar(
    const SnackBar(
        content: Text("Conexión recuperada"),
        backgroundColor: Colors.green,
        duration: Duration(seconds: 2),
    ),
);
viewModel.wasPreviouslyOffline = false;
```

```dart
Future.microtask(() {
    ScaffoldMessenger.of(context).showSnackBar(
    const SnackBar(
        content: Text("Conexión recuperada"),
        backgroundColor: Colors.green,
        duration: Duration(seconds: 2),
        ),
    );
viewModel.wasPreviouslyOffline = false;
});

```

In the following images you can see the amount of renderings necessary to perform the same interaction on the main screen, as well as the loading time both before and after making the changes.

![BEFORE 2](https://github.com/user-attachments/assets/42ec3d5c-3ea8-4b0b-8b3e-bb86e6fb1b6f)

![BEFORE 3](https://github.com/user-attachments/assets/6dde48c5-8e38-4d7b-b520-aecd1db37d25)

![AFTER 2](https://github.com/user-attachments/assets/18a2e37d-9c59-4ad3-9fb7-35e6b801c30c)

![image](https://github.com/user-attachments/assets/d5c11627-7b4c-43d4-af9b-2958c842b411)

As can be seen there is a better rendering time for the main view after the micro-optimizations, as well as a considerable reduction in view construction time.

***

### Kotlin

#### Map Performance

- Android Studio Profiler
- Task: **Find CPU Hotspots (Callstack Sample)**
- Flame Chart, Top Down, Thread View

> `63 threads` running concurrent tasks.

![ThreadsMapaKotlin](https://github.com/user-attachments/assets/ebab7a61-f224-4d88-a2cf-ae9219708905)

**Main threads involved**

| Thread              | Activity                            |
|---------------------|--------------------------------------|
| `RenderThread`      | UI composition + Map rendering       |
| `OkHttp Dispatch`   | Transfer of MapTiler tiles           |
| `pi.maptiler.com`   | Active map requests                  |
| `FirestoreWorker`   | Business data loading                |
| `DefaultExecutor`   | Possibly recomposition or ViewModel tasks |

**Callstack and CPU Usage**
- Direct CPU usage by Kotlin methods is low in the current profile.
- 100% of time is attributed to `CallStaticVoidMethod` and threads related to Android framework invocation.

![FlameChartMapaKotlin](https://github.com/user-attachments/assets/d7d582bd-1621-447a-9e2d-e39c962713bf)

### Base state conclusion

| Metric                         | Value             |
|--------------------------------|-------------------|
| Profiling time                | `13.77s`          |
| Execution time                | `63`              |
| Render Time (map/UI)          | Significant       |
| Active network calls          | Relevant (tiles and styles) |

### Micro-optimizations Implemented (Post-Profiler)

The implemented micro-optimizations implemented consist of the use of multithreading with dispatcher as seen in the following snippet:

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    cacheMapTiles(context, businessLat, businessLng)
}
```

Also, the use of caché to save previously-loaded map regions and local storage to download the tiles to give format to the map just as seen in the following snippets:

```kotlin
 val metadata = byteArrayOf()

    offlineManager.createOfflineRegion(definition, metadata,
        object : OfflineManager.CreateOfflineRegionCallback {
            override fun onCreate(region: OfflineRegion) {
                region.setDownloadState(OfflineRegion.STATE_ACTIVE)
            }
```
```kotlin
CoroutineScope(Dispatchers.IO).launch {
    cacheMapTiles(context, businessLat, businessLng)
}
...
private fun cacheMapTiles(context: Context, lat: Double, lng: Double) {
    val offlineManager = OfflineManager.getInstance(context)

    val bounds = LatLngBounds.Builder()
        .include(LatLng(lat + 0.01, lng + 0.01))
        .include(LatLng(lat - 0.01, lng - 0.01))
        .build()

    val definition = OfflineTilePyramidRegionDefinition(
        "https://api.maptiler.com/maps/streets/style.json?key=oVWS2FelneSuNcAhLzee",
        bounds,
        10.0,
        16.0,
        context.resources.displayMetrics.density
    )

    val metadata = byteArrayOf()

    offlineManager.createOfflineRegion(definition, metadata,
        object : OfflineManager.CreateOfflineRegionCallback {
            override fun onCreate(region: OfflineRegion) {
                region.setDownloadState(OfflineRegion.STATE_ACTIVE)
            }

            override fun onError(error: String) {
                Log.e("MapLibre", "Error creando región offline: $error")
            }
        }
    )
}
```

### This is the impact these optimizations had in the app performance:

> Thread number increased from `63 to 66`

![PostThreadsMapaKotlin](https://github.com/user-attachments/assets/81f692c0-e8c8-4899-b7f6-2331a5130e10)

### Callstack & CPU

- No increase in CPU Self Time.
- `CallStaticVoidMethod` and `Looper.loop()` times remain constant.
- Flame Chart shows a more distributed load.

![PostFlameChartMapKotlin](https://github.com/user-attachments/assets/2a1330ee-ff34-40c2-a14b-0e6221196713)

### Summary

The micro-optimizations implemented improved the distribution of workload assigned to the threads by creating three more and assigning them specific tasks.

___

### Load User Profile
We identified a performance bottleneck in the method loadUserProfile() from UserProfileViewModel. This method is executed upon screen initialization to retrieve the user’s profile information. Although it already leveraged coroutines for concurrency, its structure led to redundant local storage access and excessive coroutine overhead.

### Initial Profiling Analysis
To detect this, we used the Android Profiler in Android Studio, specifically the CPU profiler with Flame Chart view. We filtered for the function loadUserProfile and observed that its execution lasted approximately 15.04 seconds, as shown in the image below.

<img width="1134" alt="LoadUserProfile -" src="https://github.com/user-attachments/assets/56fb6fe2-7b75-4a70-8bce-fb835116c7a5" />

This long execution time of 15 seconds suggested inefficient handling of local storage reads and unnecessary object creation inside the coroutine block.

### Optimization Applied

To reduce function call overhead, we stored the values retrieved from LocalStorage in local variables once, and reused them instead of calling the same method multiple times. This reduced disk I/O operations and simplified branching.

<img width="1197" alt="LoadUserProfile" src="https://github.com/user-attachments/assets/e1d8d04e-810d-40a6-9166-84d864819a3b" />

After applying this small but impactful optimization, we ran the Android Profiler again under the same conditions. The new profiling session shows that the execution time of loadUserProfile() dropped to 3.21 seconds.

### Summary

By avoiding repeated access to local storage methods and minimizing unnecessary object instantiation within the coroutine, we reduced the execution time of the loadUserProfile() function by nearly 80%, improving app responsiveness and lowering CPU load on startup. This micro-optimization demonstrates how small changes in data access patterns can yield significant performance improvements.

Moreover, in the new profiling session, we observed an increase in active threads from 45 to 64, reflecting enhanced parallel task handling and asynchronous execution. This boost in thread usage allowed background tasks to run more independently without congesting the main UI thread, further improving perceived app responsiveness.

#### Home Performance
### **Use Case:**

The `LazyRow` is utilized in the home screen to display a horizontally scrollable list of filtered products. The goal is to efficiently show products with smooth scrolling and minimal memory usage, while also offering quick navigation to product details upon user interaction.

### **Implementation Details:**

```kotlin
LazyRow(
    modifier = Modifier.fillMaxWidth(),
    contentPadding = PaddingValues(horizontal = 16.dp),
    horizontalArrangement = Arrangement.spacedBy(12.dp)
) {
    items(filteredProducts) { product ->
        FoodCard(
            image = product.image,
            title = product.name,
            discount = product.discount,
            location = product.businessName,
            price = product.price,
            expanded = false,
            onAddClick = {
                searchViewModel.onProductClicked(product)
                val productId = product.id
                navController.navigate("productDetail/$productId")
            }
        )
    }
}
```
LazyRow is used to create a horizontally scrollable list that only loads items currently visible on the screen. This is a significant micro-optimization, as it prevents the app from loading all items at once, which could negatively impact performance, especially when dealing with large datasets. For example.by lazily loading the items, memory consumption is reduced, and the user interface remains smooth and responsive, even when the list of products grows.

### Optimization Applied
The primary reason for choosing LazyRow is its ability to load only the items visible to the user at any given time. This is an essential micro-optimization for the home screen, where many products may be shown in a horizontal scrollable list. Moreover. This approach minimizes the memory footprint and ensures that the app remains responsive, even with large datasets of products, which is particularly important for mobile performance.

### Summary
Using LazyRow in the home screen is an effective micro-optimization that improves performance, reduces memory usage, and ensures a smooth user experience when displaying a large list of products. This approach maximizes the app's efficiency while maintaining a high-quality interface that users will find responsive and pleasant to interact with.

## 5. Eventual Connectivity Strategies

### 1. Sign In

| **Event Description** | **The user wants to sign in but has no internet connection** |
|------------------------|---------------------------------------------------------------|
| **System Response**    | The system will notify the user to sign-in later with connection via a pop up message |
| **Possible Antipatterns** | #1 Blocked Application, #3 Non-informative message |
| **Caching + Retrieving Strategy** | Not applicable/Not used |
| **Storage Type**       | Not applicable/Not used |
| **Stored Data Type**   | Not applicable/Not used |
| **Rationale**          | Signing in requires real-time server authentication to validate user credentials, making an internet connection essential. To prevent user frustration from unsuccessful attempts, the system promptly informs the user to try again when online. This clear messaging reduces confusion and ensures data security, as caching sign-in credentials without connectivity could risk incomplete authentication and user privacy |

| **Event Description** | **The user wants to sign in and looses connectivity while the app is checking their credentials** |
|------------------------|---------------------------------------------------------------|
| **System Response**    | The system will notify that the internet connection was lost and authentication cannot be performed |
| **Possible Antipatterns** | #1 Blocked Application, #3 Non-informative message |
| **Caching + Retrieving Strategy** | Not applicable/Not used |
| **Storage Type**       | Not applicable/Not used |
| **Stored Data Type**   | Not applicable/Not used |
| **Rationale**          | Signing in requires real-time server authentication to validate user credentials, making an internet connection essential. To prevent user frustration from unsuccessful attempts, the system promptly informs the user to try again when online. This clear messaging reduces confusion and ensures data security, as caching sign-in credentials without connectivity could risk incomplete authentication and user privacy |

### 2. Sign Up

| **Event Description** | **The user wants to sign up but has no internet connection** |
|------------------------|---------------------------------------------------------------|
| **System Response**    | The system will notify the user to sign-up later with connection |
| **Possible Antipatterns** | #1 Blocked Application, #3 Non-informative message |
| **Caching + Retrieving Strategy** | Not applicable/Not used |
| **Storage Type**       | Not applicable/Not used |
| **Stored Data Type**   | Not applicable/Not used |
| **Rationale**          | Since sign-up is a one-time action that requires a stable connection to authenticate and save the user’s data, it’s essential that it occurs online. Without internet access, the system avoids caching any data to prevent incomplete or failed sign-up attempts. Instead, it promptly informs the user to retry with an internet connection, which helps avoid confusion and ensures a smooth onboarding process when connectivity is available |

### 3. User Session

| **Event Description** | **The user is authenticated within the application and loses internet connection** |
|------------------------|---------------------------------------------------------------|
| **System Response**    | The system will keep the user's session and credentials until the user decides to log out |
| **Possible Antipatterns** | #4 Lost content (lost functionality) |
| **Caching + Retrieving Strategy** | The information associated with the user's credentials is stored in the firebase cache, along with the keys necessary for the operation of the application|
| **Storage Type**       | Firebase local cache |
| **Stored Data Type**   | Not applicable/Not used |
| **Rationale**          | Since the user is already logged into the device and the necessary validations with the authentication database have already been performed, it is useful and less confusing for the user to keep the session logged in than to log out each time he/she is disconnected. this reduces user logins and improves the user experience. |

### 4. Nearby Restaurants and User Location

| **Event Description** | **The user is looking for nearby restaurants without internet connection** |
|------------------------|---------------------------------------------------------------|
| **System Response**    | The system will inform that it cannot access the user's location and therefore cannot recommend nearby restaurants |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non informative messsage |
| **Caching + Retrieving Strategy** | Not applicable/Not used |
| **Storage Type**       | Not applicable/Not used |
| **Stored Data Type**   | Not applicable/Not used |
| **Rationale**          | Since determining the user's location requires an internet connection, there is no point in recommending nearby restaurants if the user's location cannot be determined. The application informs that without internet it is not possible to determine the location and disables the nearby restaurants section|

### 5. Products Listing

| **Event Description** | **The user is looking at products and loses internet connection** |
|------------------------|---------------------------------------------------------------|
| **System Response**    | The system will continue to display the list of restaurants using the cached information |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non informative messsage, #4 Lost content |
| **Caching + Retrieving Strategy** | The system tries to get the products from the repository, if it is not possible due to the lack of connection, it uses the products stored in the cache of both firebase and flutter. |
| **Storage Type**       | Flutter Cache and Firebase Local Cache |
| **Stored Data Type**   | All the information related with the product as a JSON, the image as a bitmap |
| **Rationale**          | In order not to damage the user experience, when the connection is lost the user can continue to see the products that were available the last time he was online, so he can continue interacting with the application and make decisions when he recovers the internet connection|

| **Event Description** | **The user try to look at products without internet connection** |
|------------------------|---------------------------------------------------------------|
| **System Response**    | The system will continue to display the list of restaurants using the cached information, also the system will display a message informing the lost of the connection |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non informative messsage, #4 Lost content |
| **Caching + Retrieving Strategy** | The system tries to get the products from the repository, if it is not possible due to the lack of connection, it uses the products stored in the cache of both firebase and flutter. |
| **Storage Type**       | Flutter Cache and Firebase Local Cache |
| **Stored Data Type**   | All the information related with the product as a JSON, the image as a bitmap |
| **Rationale**          | In order not to damage the user experience, when the user tries to view the products without an internet connection, he will be shown the products that were available the last time he was online, so he can continue interacting with the application and make decisions when he regains internet connection |


### 6. Restaurants Listing

| **Event Description** | **The user is looking at restaurants and loses internet connection** |
|------------------------|--------------------------------------------------------------------|
| **System Response**    | The system will continue to display the list of restaurants using the cached information |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non informative message, #4 Lost content |
| **Caching + Retrieving Strategy** | The system tries to get the restaurants from the repository, if it is not possible due to the lack of connection, it uses the restaurants stored in the cache of both Firebase and Flutter. |
| **Storage Type**       | Flutter Cache and Firebase Local Cache |
| **Stored Data Type**   | All the information related with the restaurant as a JSON, the image as a bitmap |
| **Rationale**          | In order not to damage the user experience, when the connection is lost the user can continue to see the restaurants that were available the last time they were online, so they can keep interacting with the app and make decisions once the internet connection is restored |

| **Event Description** | **The user tries to look at restaurants without internet connection** |
|------------------------|------------------------------------------------------------------------|
| **System Response**    | The system will continue to display the list of restaurants using the cached information, also the system will display a message informing the loss of the connection |
| **Possible Antipatterns** | #2 Stuck progress notification, #3 Non informative message, #4 Lost content |
| **Caching + Retrieving Strategy** | The system tries to get the restaurants from the repository, if it is not possible due to the lack of connection, it uses the restaurants stored in the cache of both Firebase and Flutter. |
| **Storage Type**       | Flutter Cache and Firebase Local Cache |
| **Stored Data Type**   | All the information related with the restaurant as a JSON, the image as a bitmap |
| **Rationale**          | In order not to damage the user experience, when the user tries to view the restaurants without an internet connection, they will be shown the restaurants that were available the last time they were online, so they can keep interacting with the application and make decisions when the internet connection is restored |

### 7. Adding Products to the shopping cart

| **Event Description** | **The user tries to add a product to the basket without internet connection** |
|------------------------|------------------------------------------------------------------------|
| **System Response**    | The system informs the user that the product will be added once the connection is restored and temporarily queues the action using local persistence. |
| **Possible Antipatterns** | #2 Stuck action without feedback, #3 Misleading UI state, #4 Duplicate items on retry |
| **Caching + Retrieving Strategy** | The system saves the product to a local persistent queue (shared_preferences). Once internet is restored, the queued item is added to the basket automatically. |
| **Storage Type**       | Flutter Shared Preferences |
| **Stored Data Type**   | The product details encoded as a JSON string |
| **Rationale**          | To maintain a seamless user experience, especially when connectivity is lost during action, the app provides immediate visual feedback and automatically performs the action when the connection is restored, without requiring user repetition. |

### 8. Payment

| **Event Description** | **The user initiates a payment but loses internet connection during the process** |
|------------------------|------------------------------------------------------------------------|
| **System Response**    | The system notifies the user that the payment will be completed automatically when the connection is restored. It suspends the process and retries upon reconnection. |
| **Possible Antipatterns** | #2 Duplicate transaction risk, #3 Misleading success screen, #4 Lost session tracking |
| **Caching + Retrieving Strategy** | The system delays the call to finalize the purchase and listens for connectivity restoration to safely complete the transaction using session and cart data already in memory. |
| **Storage Type**       | In-memory and optionally persisted session info |
| **Stored Data Type**   | Session duration, cart items, and total cost as structured data |
| **Rationale**          | Ensures transactional integrity and avoids failed or duplicate payments by deferring finalization logic until stable connectivity returns. It reassures the user and ensures confidence in the reliability of the system. |

### 9. Visualization on the map

| **Event Description** | **The user is viewing the location of a product on the map and the internet connection is lost** |
|------------------------|------------------------------------------------------------------------|
| **System Response**    | The system maintains the location based on the last coordinates of the user. The map is maintained. |
| **Possible Antipatterns** | #2. Blank Map |
| **Caching + Retrieving Strategy** | The system stores the user's last coordinates and marker information on the map. |
| **Storage Type**       | In-memory and optionally persisted session info |
| **Stored Data Type**   | The coordinates corresponding to the markers on the map and the information of the displayed map section. |
| **Rationale**          | Ensures that if the internet is lost while viewing a location, the location is maintained by making use of the user's latest data, allowing them to maintain their experience in the application |

## 6. Local Storage Strategies

The following is the general strategy for managing the storage of information relevant to the operation of the application. It should be noted that both information that is stored in external services and information that makes use of the device's local storage are mentioned.

![image](https://github.com/user-attachments/assets/02c520ad-35e8-4d09-a418-a0d2e7588fd8)

### Flutter

In the Flutter implementation of BiteBack the local storage strategy is implemented using the shared preferences API. SharedPreferences is a simple key-value storage for saving small amounts of data locally on the user's device. It's commonly used for storing user preferences, settings, and other small pieces of persistent data that should be retained across app sessions.

The main application of this strategy is in the search feature for saving the recent searches for products of the user. To do so, the home_viewmodel class define a couple of functions that manage this local storing mechanism. The first one this saveLastSearchResults() that after loading and parsing the SharedPreferences for the app from disk, saves a list of strings, represented a list of each id from the last searched products by the user to persistent storage in the background. We can appreciate the implementation as following.

```dart
Future<void> _saveLastSearchResults() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    List<String> idList = _recentSearchResults.map((product) {
        return product.id.toString();
    }).toList();
    await prefs.setStringList('lastSearchResults', idList);
}
```

The second function is the related to loading the last search results from the persistent storage. This instruction retrieves a list of ids belonging to the last searched products and then use the ids to get the associated products by applying a filter on the list that has all the products listed in the application. We can appreciate the implementation as following.

```dart
Future<void> _loadLastSearchResults() async {
    SharedPreferences prefs = await SharedPreferences.getInstance();
    List<String>? idList = prefs.getStringList('lastSearchResults');

    if (idList != null) {
        _recentSearchResults = idList.map((id) {
            try {
                return _allProducts.firstWhere((r) => r.id == id);
            } 
            catch (_) {
                return null; 
            }
        }).whereType<Product>().toList();
    } 
    else {
        _recentSearchResults = [];
    }
    notifyListeners();
}
```

### User Profile Information

On the other hand, the user profile view (accessible via the bottom navigation menu) uses a local relational database to persist user data such as display name, phone number, and earned points. This allows the app to support full offline functionality for viewing and editing profile information.

The local storage mechanism is implemented using the [Sqflite](https://pub.dev/packages/sqflite) package, which provides an SQLite-based database for structured storage. The profile information is saved under a table named `user_profile`, uniquely identified by the user’s UID. When the app is offline, this information is queried directly from the local database and populated in the UI. If the user updates their profile, the changes are immediately written to the local DB and later synchronized remotely when connectivity is restored.

This approach ensures fast access, offline availability, and structured persistence of critical user information. It also supports efficient updating of records using `ConflictAlgorithm.replace`.

> **Where it's stored:**  
> `Local:` SQLite database via Sqflite

#### Sample code excerpt (`core/local_user_db.dart`)
```dart
static Future<void> saveUserProfile(UserProfile profile) async {
  final db = await getDb();
  await db.insert('user_profile', profile.toMap(),
      conflictAlgorithm: ConflictAlgorithm.replace);
}

static Future<UserProfile?> getUserProfile(String uid) async {
  final db = await getDb();
  final result =
      await db.query('user_profile', where: 'uid = ?', whereArgs: [uid]);
  if (result.isNotEmpty) {
    return UserProfile.fromMap(result.first);
  }
  return null;
}
```
This local persistence mechanism plays a key role in providing a seamless and responsive experience when viewing or updating user details.


### Kotlin

#### **User Profile**
In Sprint 4, the Kotlin implementation of the local storage strategy was extended to support user profile persistence. This feature enables the application to locally store and retrieve critical user details such as name and phone number using SharedPreferences via a helper class named LocalStorage.

##### Use Cases:
- Load user profile data (name and phone number) from local storage upon screen initialization.
- Save updated profile data locally when the user edits their profile, regardless of remote update success.

##### Load data locally at ViewModel initialization:
```kotlin
private val _tempName = MutableStateFlow(LocalStorage.getUserName(context, userEmail))
val tempName: StateFlow<String> = _tempName

private val _tempPhoneNumber = MutableStateFlow(LocalStorage.getUserPhone(context, userEmail))
val tempPhoneNumber: StateFlow<String> = _tempPhoneNumber
```

##### Save updated profile data locally:
```kotlin
LocalStorage.saveUserName(context, userEmail, name)
LocalStorage.saveUserPhone(context, userEmail, phone)
```
To implement the local storage strategy in the User Profile feature, the Kotlin app leverages Android’s `SharedPreferences` through a custom utility class called `LocalStorage`. This class acts as a wrapper that simplifies reading and writing key-value pairs for each user based on their email. Upon initializing the `UserProfileViewModel`, the application retrieves the user's name and phone number directly from local storage using `LocalStorage.getUserName()` and `LocalStorage.getUserPhone()`. When the user updates their profile, these values are saved back to disk using `LocalStorage.saveUserName()` and `saveUserPhone()`. This ensures that the profile information is instantly available for offline usage and survives app restarts, even if remote synchronization with Firebase fails or is delayed. This approach enhances user experience and resilience by minimizing dependency on real-time connectivity.

## Local Storage Strategy for MysteryBox Cart in Kotlin

In Sprint 5, the Kotlin implementation was extended to support **persistent storage for MysteryBox products** in the cart using Android’s `DataStore`. Additionally, a lightweight **Least Recently Used (LRU) cache** strategy was introduced to retain quick access to the five most recently added MysteryBox items.

This implementation allows the application to persist and retrieve custom `MysteryCart` objects from local storage using serialization via Kotlinx Serialization and Gson, ensuring seamless user experience even when offline.

---

### Use Cases:

- Add a new `MysteryCart` object to the cart and persist the full list locally.
- Retrieve all `MysteryCart` items stored in the cart.
- Maintain a short LRU cache of the 5 most recently added mystery boxes.

---

### Add a new MysteryBox to the persistent cart

```kotlin
suspend fun addMysteryBoxToCart(context: Context, mysteryBox: MysteryCart) {
    context.dataStore.edit { prefs ->
        val currentList = prefs[MYSTERY_CART_KEY]?.let {
            Json.decodeFromString<List<MysteryCart>>(it)
        } ?: emptyList()

        val updatedList = listOf(mysteryBox) + currentList
        prefs[MYSTERY_CART_KEY] = Json.encodeToString(updatedList)
    }
}
```
This function allows the app to insert a new mystery box product into the persistent cart, serialized as a JSON string. It first loads the existing cart content (if any), adds the new item to the beginning of the list (newest first), and then encodes the updated list back into storage.
```kotlin
suspend fun saveRecentMysteryBox(context: Context, box: MysteryCart) {
    val gson = Gson()
    val prefs = context.dataStore.data.first()
    val currentListJson = prefs[PreferencesKeys.RECENT_MYSTERY_BOXES] ?: "[]"
    val currentList = gson.fromJson(currentListJson, object : TypeToken<List<MysteryCart>>() {}.type) as List<MysteryCart>

    // Mantener solo los últimos 5
    val updatedList = listOf(box) + currentList.take(4)
    val updatedJson = gson.toJson(updatedList)

    context.dataStore.edit { prefs ->
        prefs[PreferencesKeys.RECENT_MYSTERY_BOXES] = updatedJson
    }
}
```
This function maintains a short LRU-style cache of the 5 most recent mystery boxes. It loads the previous list, adds the new box to the beginning, trims it to the latest five entries, and persists the result. This design enables features such as "Recently Viewed Boxes" or contextual suggestions based on recent activity.

## 7. Multi-threading/concurrency strategies

### Flutter

The Flutter application uses Future and await as its multithreading/concurrency strategy. Future and await allows the app to continue its main process (or threat) while another porcess happens simultaneously. In other words, the app continue while it waits for the response of a call or another processing. The use of these operators takes place in various parts of the code, especially where database accesses are performed or external services such as authentication and location are used. As an example, the following code fragment shows how await is used to wait for the response from the api, while marking the return type as Future.

```dart
static Future<String> getAddressFromCoordinates(Position position) async {
    try { 
        List<Placemark> placemarks = await placemarkFromCoordinates(position.latitude, position.longitude);
      
        if (placemarks.isNotEmpty) {
            Placemark place = placemarks.first;
            return "${place.street}, ${place.locality}, ${place.country}";
        } 
        else {
            return "Dirección no encontrada";
        }
    } 
    catch (e) {
        return "No hay conexión a internet.";
    }
}
```

Similarly, in the following code fragment, Future.wait is used to execute the two data loading processes, wait for their execution to finish and, once the necessary data is available, continue with the main execution thread.

```dart
Future<void> _loadUserData() async {

    User? user = FirebaseAuth.instance.currentUser;
    if (user != null) {
        _userName = user.displayName ?? user.email ?? "Usuario";
    }

    _isOffline = !(await hasConnection());

    if (_isOffline) {
        _address = "Ubicación no disponible debido a la falta de conexión a internet.";
    } 
    else {
        try {
            Position? position = await LocationService.getCurrentPosition();
            if (position != null) {
                _location = UserLocation(latitude: position.latitude, longitude: position.longitude);
                _address = await LocationService.getAddressFromCoordinates(position);
            } 
            else {
                _address = "No se pudo obtener la ubicación.";
            }
        } 
        catch (e) {
            _address = "No se pudo obtener la ubicación: $e";
        }
    }    

    notifyListeners();

    await Future.wait([_loadRestaurants(), _loadProducts()]);
    _linkProductsToRestaurants();
    _loadNearbyProducts();

    if (!_isOffline) {
        await _cacheRestaurants();
        await _cacheProducts();
    }
}
```

In the Flutter implementation of BiteBack, the multithreading strategy is also implemented using Dart isolates. Isolates are Dart's mechanism for running code concurrently, in separate memory heaps, allowing for parallel execution without shared state. This is particularly useful for performing CPU-intensive operations or expensive computations without blocking the main UI thread.

A practical use of isolates in BiteBack is found in the **mystery box feature**, where the app selects a subset of random products from the full list of available products. Since this list can be large and the shuffling plus slicing operation may be non-trivial in terms of processing time, the logic is offloaded to a background isolate. This ensures the UI remains responsive while the computation is performed in parallel.

The `MysteryBoxViewModel` class defines a static method `_selectRandomProducts` that delegates the operation to a background isolate using `Isolate.spawn`. The implementation is as follows:

```dart
static Future<List<Product>> _selectRandomProducts(int count, List<Product> products) async {
  final receivePort = ReceivePort();
  await Isolate.spawn(_isolateEntry, [receivePort.sendPort, products, count]);
  return await receivePort.first;
}
```

* `ReceivePort` is used to receive messages from the spawned isolate.
* `Isolate.spawn` takes a static entry point `_isolateEntry`, and the arguments (including the `SendPort` to send back the result).

The `_isolateEntry` method executes in the background isolate:

```dart
static void _isolateEntry(List<dynamic> args) {
  final SendPort sendPort = args[0];
  final List<Product> products = args[1];
  final int count = args[2];

  products.shuffle(Random());
  final selected = products.take(count).toList();
  Isolate.exit(sendPort, selected);
}
```

* It unpacks the arguments, shuffles the list of products, selects the first `count` items, and sends the result back via the `SendPort`.

This isolate-based architecture guarantees that the potentially costly computation of generating a mystery box does not affect the main thread's performance, enhancing user experience during the interaction.


***

### Kotlin
#### **User Profile**


##### Use Cases:
- Fetching user profile information from Firebase.
- Uploading a new profile image to remote storage.
- Updating user information in the backend.

##### Implementation Details

Launching background operations with `viewModelScope.launch`:
All asynchronous operations in the `UserProfileViewModel` are wrapped inside coroutine scopes using `viewModelScope.launch`. This ensures they are tied to the lifecycle of the ViewModel and automatically canceled if the ViewModel is cleared, avoiding memory leaks.

```kotlin
viewModelScope.launch {
    _isLoading.value = true
    try {
        val userProfile = repository.loadUserProfile()
        _user.value = userProfile
    } catch (e: Exception) {
        _updateMessage.value = "Error loading profile"
    } finally {
        _isLoading.value = false
    }
}
```
##### Uploading a profile image with concurrency:
The process of uploading a profile picture is also handled using coroutines to ensure non-blocking execution, allowing the UI to remain responsive during the network operation.

```kotlin
viewModelScope.launch {
    _isUploadingImage.value = true
    try {
        val imageUrl = repository.uploadProfileImage(imageUri)
        repository.updateProfile(..., profileImageUrl = imageUrl)
    } finally {
        _isUploadingImage.value = false
    }
}
```
By offloading these operations from the main thread, we improved both responsiveness and stability of the profile screen, especially when dealing with slow uploads or remote failures.

## **Concurrent Operations for MysteryBox in Kotlin**

### **Use Cases:**

- **Fetching recent mystery boxes from the cart**: Load and display the most recent mystery boxes added to the cart by the user.
- **Adding new mystery box to the cart**: Add a new mystery box item to the cart and update the recent list.
- **Fetching updated list of mystery boxes**: Retrieve the updated list of mystery boxes from the cart, reflecting all recent changes.

### **Implementation Details**

#### **Recent mystery boxes from the cart**

The function `loadRecentMysteryBoxes()` is responsible for fetching the most recent mystery boxes stored in the cart repository. By using coroutines and `viewModelScope.launch`, this operation is offloaded to a background thread, preventing it from blocking the UI and ensuring the app remains responsive.

```kotlin
fun loadRecentMysteryBoxes() {
    viewModelScope.launch {
        val boxes = cartRepository.loadRecentMysteryBoxes()
        _mysteryBoxes.value = boxes
    }
}
```
this coroutine launches an asynchronous operation to load the recent mystery boxes using cartRepository.loadRecentMysteryBoxes()

```kotlin
viewModelScope.launch {
    DataStoreManager.addMysteryBoxToCart(context, item)
    addRecentBox(context, item)
    fetchMysteryBoxes()
}
```
DataStoreManager.addMysteryBoxToCart(context, item): Adds the new mystery box to the cart. Also, addRecentBox(context, item): Updates the list of recently added mystery boxes. Finally, fetchMysteryBoxes(): Retrieves the updated list of mystery boxes from the cart to reflect the changes.
## 8. Caching Strategies

### Flutter

The caching strategy involves saving images of restaurants and products using the cached_network_image package, which leverages local storage to keep downloaded images accessible offline. When an image is requested, it checks for a local copy of the restaurant/product image. If available, it serves the cached version, reducing redundant network calls and enhancing load speeds. If a cached copy does not exist, the image is downloaded, displayed, and stored in cache for future use. This setup is optimized for offline accessibility and efficient loading, reducing network usage for frequently requested restaurant/product images. The proposed configuration of the cache handler can be seen as follows.

```dart
class CustomImageCacheManager {
    static CacheManager instance = CacheManager(
        Config(
            'customImageCache',
             stalePeriod: const Duration(days: 7),
             maxNrOfCacheObjects: 100,
        ),
    );
}
```

the class defined above defines a cache that can store up to 100 images for a maximum of 7 days. Having this, the images are called directly from the views making use of the cache handler, which is in charge of retrieving and storing them in case they are not saved yet. In the following fragment you can see the use of the cache in the card that shows the products.

```dart
...
ClipRRect(
    borderRadius: BorderRadius.vertical(top: Radius.circular(20)),
    child: CachedNetworkImage(
        imageUrl: product.image,
        cacheManager: CustomImageCacheManager.instance,
        height: 100,
        width: 160,
        fit: BoxFit.cover,
        placeholder: (context, url) => const SizedBox(
            height: 100,
            width: 160,
            child: Center(child: CircularProgressIndicator(strokeWidth: 2)),
        ),
        errorWidget: (context, url, error) => const SizedBox(
            height: 100,
            width: 160,
            child: Center(child: Icon(Icons.broken_image)),
        ),
    ),
),
...
```

This approach significantly improves restaurant/products image loading times, allowing the app to handle high-frequency image requests with reduced latency and less network dependency. Also, it helps the app to keep and show the images even in scenarios without internet connection. The Room example in our App was developed as follows:





The caching strategy for the Mystery Box feature is implemented using a Least Recently Used (LRU) pattern to optimize memory usage and ensure high-priority product data remains accessible. This strategy is handled by the `LruMysteryBoxCache` class, which leverages a `LinkedHashMap` to maintain insertion order and simulate LRU behavior.

This cache stores a limited number of mystery boxes per user. When a new box is cached and the limit (e.g., 100 boxes) is reached, the least recently accessed entry is removed to make space for the new one. This keeps the memory footprint low and ensures that the most relevant data is always readily available.

The implementation of the LRU cache handler can be seen as follows:

```dart
class LruMysteryBoxCache {
  static final LruMysteryBoxCache _instance = LruMysteryBoxCache._internal();
  factory LruMysteryBoxCache() => _instance;
  LruMysteryBoxCache._internal();

  final int _maxSize = 100; 
  final LinkedHashMap<String, List<Product>> _cache = LinkedHashMap();

  void cacheBox(String userId, List<Product> products) {
    if (_cache.containsKey(userId)) {
      _cache.remove(userId);
    } else if (_cache.length >= _maxSize) {
      _cache.remove(_cache.keys.first);
    }
    _cache[userId] = List<Product>.from(products);
  }

  List<Product>? getCachedBox(String userId) {
    if (!_cache.containsKey(userId)) return null;
    final products = _cache.remove(userId)!;
    _cache[userId] = products;
    return products;
  }

  void clearCache(String userId) {
    _cache.remove(userId);
  }

  bool hasCache(String userId) {
    return _cache.containsKey(userId);
  }
}
```

This class ensures that the mystery box data remains in memory for quick retrieval while removing the least accessed data when needed.

In the mystery box workflow, once a box is generated via the `MysteryBoxViewModel`, the selected products are saved to the cache using this manager:

```dart
LruMysteryBoxCache().cacheBox(uid, selectedProducts);
```

This ensures that even if the user revisits the screen or navigates away and returns, the same mystery box can be quickly retrieved and reloaded, improving user experience and performance.

This caching approach is highly suitable for short-lived but frequently accessed data like temporary cart items or session-specific product bundles and ensures that the application remains performant without exhausting system memory.



***

### Kotlin
#### **User Profile**

##### Use Cases:
- Displaying the user's profile image with minimal loading time.
- Avoiding repeated downloads of the same profile image.
- Supporting offline access to previously fetched profile pictures.

##### Implementation Details
#### Load image with caching using Coil's `AsyncImage`:
```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(user.profileImageUrl)
        .crossfade(true)
        .diskCachePolicy(CachePolicy.ENABLED) // Ensures persistent disk caching
        .memoryCachePolicy(CachePolicy.ENABLED) // Enables in-memory cache
        .build(),
    contentDescription = "Profile Picture",
    modifier = Modifier
        .size(100.dp)
        .clip(CircleShape)
)
```
The above configuration tells Coil to store the image both in memory (for quick access during the session) and on disk (to survive app restarts). When the user reopens the profile view, Coil checks the cache first, drastically improving perceived performance. This approach is aligned with Android best practices for image handling and delivers a more responsive experience without requiring manual cache management logic.

## 🗄️ **Using Cache in CartRepository with LruCache**

The `CartRepository` class implements a **cache** system using the `LruCache` class to store and manage `MysteryCart` instances, which are the recent items in the shopping cart. This allows for quick access to recently loaded products without needing to repeatedly access the persistent data source.

### **Implementation Details**

```kotlin
class CartRepository(private val context: Context) {

    private val recentCache = LruCache<String, MysteryCart>(5)

    suspend fun loadRecentMysteryBoxes(): List<MysteryCart> {
        val stored = DataStoreManager.getRecentMysteryBoxes(context)
        stored.forEach { recentCache.put(it.id, it) }
        return recentCache.snapshot().values.toList()
    }

    fun addToRecent(mysteryBox: MysteryCart) {
        recentCache.put(mysteryBox.id, mysteryBox)
    }

    fun getCachedRecent(): List<MysteryCart> {
        return recentCache.snapshot().values.toList()
    }
}
```
Using LruCache allows quick access to the most recent products without the need to query the persistent storage or perform expensive operations over the network. Also, by limiting the number of stored items to 5, the cache ensures that only the most relevant products are kept in memory. If the 5 items limit is reached, the oldest ones are automatically removed. Moreover, the CartRepository class combines data persistence with in-memory caching, where data is first retrieved from DataStoreManager (or any other persistent source) and then stored in the cache for quick access in future requests. In general, the implementation of LruCache in CartRepository provides an efficient mechanism for storing recent shopping cart products in memory, optimizing data access, and improving the overall performance of the application. This approach reduces the need to frequently access persistent storage, resulting in a faster and more efficient user experience.


## 9. Ethics Video 

https://www.youtube.com/watch?v=-c2vnA9Petk&t=19s