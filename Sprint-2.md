# Description

This sprint focuses on refining, validating, and implementing the proposed mobile app solution while adhering to best design and development practices. The sprint is structured as follows:

1. **UI/UX Design and Validation (MS5):** The team designs the UI/UX models for the app, consolidates the overall solution design, and validates proposals through real user feedback to ensure usability and effectiveness.

2. **Initial Development (MS6):** With the foundation set, the team begins coding, transforming conceptual designs into functional software components.

3. **Architectural Design and Patterns (MS7):** A deep dive into software architecture, programming designs, and patterns helps structure the app effectively, ensuring scalability and maintainability.

4. **Midterm Evaluation (MS8):** The sprint culminates with a critical milestone—midterms—where teams assess their progress, refine their implementations, and demonstrate their solutions to showcase their best work.

# Table of Content

The table of contents associated with the Sprint 2 is presented below. Click on the content you wish to consult and you will be redirected to the corresponding page.

1. [Micro Sprint 6](https://github.com/G11-ISIS3510/Wiki/wiki/Sprint-2-%E2%80%90-MS6)
2. [Micro Sprint 7](https://github.com/G11-ISIS3510/Wiki/wiki/Sprint-2-%E2%80%90-MS7)

# Sprint 2 - Final Deliverable

## 1. Implemented Business Questions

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

## 2. Analytics Pipeline 

![analitycs pipeline](https://github.com/user-attachments/assets/d9497c8e-f85a-4660-a61b-aa022b0bd15a)
For better resolution, visit: [Pipeline Analytics Diagram](https://github.com/G11-ISIS3510/Wiki/blob/main/Sprint%202/Pipeline%20-%20diagram%20vf.pdf)


The following diagram represents a structured process for collecting, analyzing, and presenting app data in BiteBack. This pipeline is designed to answer key business questions related to surplus food listings, restaurant popularity, user interactions with filtering options, search behavior, and category engagement trends. It consists of the following components:

### 2.1 Data Source
This layer gathers unstructured data from user interactions within the app, capturing essential insights into user behavior, app performance, and food listing trends. It includes data on page load times, restaurant reviews, filtering preferences, search queries, and product interactions. By collecting this information, the system provides a foundation for understanding which restaurants are most liked, which filters are frequently used, and what food categories users are most interested in exploring.

### 2.2 Ingestion
The data ingestion process detects and logs key user activities, ensuring structured data collection for detailed analysis.

* It monitors lifecycle events on the surplus food listing page, capturing response times from request initiation to full page load.
* User review submissions are tracked, storing restaurant ratings, comments, and timestamps to identify trends in restaurant popularity.
* Filtering interactions are recorded to measure which filters users apply most frequently and how they refine their searches.
* Food item listings from restaurants and supermarkets are categorized based on predefined tags, storing their frequency and tracking emerging food trends.
* User searches are captured and processed using Natural Language Processing (NLP) techniques to normalize terms and identify frequently searched cuisines or food preferences.
* Click interactions on food items are logged, linking product selections to their categories and allowing the system to measure engagement across different food types.
By structuring this diverse set of data sources, the ingestion process enables a comprehensive view of user behavior within the app.

### 2.3 Integration
The collected data is mapped to structured fields within Firebase collections to ensure consistency and ease of processing. User interactions are formatted as JSON objects and transmitted to an API, which organizes them into a structured NoSQL database. This integration ensures that app interactions, such as searches, filter usage, and product clicks, are captured in a unified and scalable manner.

### 2.4 Storage
BiteBack uses Firebase Firestore (NoSQL) for scalable and efficient data storage, ensuring fast retrieval and structured organization of user interactions. The database maintains collections for:

* Homepage load times to analyze app performance.
* Restaurant reviews to track user satisfaction and rankings.
* Filter usage data to understand how users refine their searches.
* Food listings to monitor the availability and popularity of surplus food items.
* User searches to capture trending cuisines and food preferences.
* Click interactions to measure user engagement with different food categories.

### 5. Data Computation
The collected data is processed using Python, Pandas, and FastAPI to generate meaningful insights for business decision-making.

* App performance trends are analyzed by measuring response times and identifying potential performance bottlenecks.
* Restaurant popularity metrics are computed by aggregating user reviews and calculating average ratings.
* Filtering behavior and search analytics are processed to determine which food preferences are trending and how users refine their selection criteria.
* Category popularity scores are calculated using a weighted formula that combines search activity, filter usage, and click interactions.
* User engagement patterns are analyzed to provide personalized recommendations and optimize surplus food distribution strategies.
This computational layer transforms raw user interactions into structured business intelligence, allowing the BiteBack team to make data-driven decisions.

### 6. Presentation
Insights derived from the data computation stage are visualized through interactive dashboards and reports to facilitate decision-making.

* Box plots illustrate trends in page load times and app performance.
* Bar charts highlight the highest-rated restaurants based on user reviews.
* Bar charts display the frequency of applied filters to reveal user search behavior.
* Bar charts present the most frequently searched food categories and terms, normalized through NLP techniques.
* Bar charts rank the most popular restaurant and supermarket categories based on user engagement scores.
By presenting these insights in an intuitive format, the dashboard enables real-time monitoring of user trends, app performance, and food listing engagement.

This pipeline offers a detailed understanding of how users interact with the BiteBack app, helping refine its features, improve performance, and enhance the efficiency of surplus food distribution. The following is the specific process for answering each business question.

---

### Detailed Description of the Analytics Pipeline Processes

Below is a comprehensive description of how the analytics pipeline processes data originating from the Flutter application. This explanation details how the system collects, processes, stores, and visualizes data related to each business question.

### Data Origin: Flutter Application

In this architecture, the Flutter application is responsible for generating and sending telemetry and interaction data. Every time a user interacts with the app—for example, when a page loads, a restaurant is reviewed, a filter is applied, or a food item is listed—the Flutter code records an event. Each event includes a timestamp (date) generated directly by the application along with other contextual data (e.g., load time, review score, filter name, food category). This data is sent to Firestore, where it is stored in dedicated collections such as `homepage_load_time`, `restaurant_reviews`, `filter_buttons_usage`, and `food_listing`.

### Detailed Process in the Analytics Pipeline

The analytics pipeline, built with FastAPI and powered by Firebase Admin and SQLAlchemy, processes the data collected from Firestore. Below is an explanation of the main processes for each business question:

***

## **1. What is the Average Response Time for Loading the Main Surplus Food Listing Page?**
### **Objective**
Monitor the performance of the surplus food listing page by calculating the average response (or load) time. This metric is crucial for the development team to ensure that the page loads quickly and reliably.

### **Data Collection**
- The Flutter app logs each page load event by sending a document to the **homepage_load_time** collection in Firestore.
- Each document includes:
  - `load_time`: The duration (in milliseconds) taken from request initiation to full page load.
  - `timestamp`: The exact time when the page finishes loading.

### **Data Ingestion & Transformation**
- The analytics pipeline retrieves all documents from Firestore and converts them into a Pandas DataFrame.
- The `timestamp` field is converted into a datetime object.
- The **load times are aggregated** to compute:
  - The **average load time** for all users.
  - The **weekly trends** to detect performance fluctuations.
  - **Outliers** using statistical methods like IQR.
  
### **Data Storage**
- Processed records are inserted or updated in the **PostgreSQL database** using the **HomepageLoadInformation** model to support fast querying and historical analysis.

### **Visualization & Insights**
- A **box plot** displays the distribution of load times, identifying median, quartiles, and outliers.
- A **histogram** shows the frequency of different load time intervals.
- The visualization helps in **performance monitoring**, identifying slow response times, and optimizing the app experience.

---

## **2. What Restaurants and Supermarkets Have Been the Most Liked or Positively Reviewed This Week?**
### **Objective**
Enhance user experience by showcasing restaurants or supermarkets that have received high positive reviews, tailored to the user’s location.

### **Data Collection**
- The Flutter application captures user review interactions and sends data to the **restaurant_reviews** collection in Firestore.
- Each review record includes:
  - `restaurant_name`
  - `review_score` (rating from 1 to 5)
  - `timestamp` of the review

### **Data Ingestion & Transformation**
- The analytics pipeline retrieves the review documents and converts them into a Pandas DataFrame.
- It processes the `timestamp` field to extract:
  - The **week number** (`week`) using an ISO calendar function.
  - The **year** (`year`) to support historical trends.
- Data is **grouped by restaurant name, week, and year**, calculating:
  - **Average review score per week** for each restaurant.
  - **Number of reviews received** to assess engagement.

### **Data Storage**
- The aggregated data is inserted or updated in the **PostgreSQL database** using the **RestaurantReviews** model, allowing for efficient querying and trend analysis.

### **Visualization & Insights**
- A **bar chart** displays the **highest-rated restaurants and supermarkets** for the current week.
- Users can filter by **week and year** to explore historical trends.
- The insights help highlight **top-performing restaurants** and **identify user preferences** over time.

---

## **3. Which Filtering Options Are Most Frequently Used by Users?**
### **Objective**
Identify the most popular filters within the app to inform enhancements in search functionality and user interface design. Understanding filter usage patterns helps optimize the app by focusing on the most valuable options and possibly removing or refining less-used ones.

### **Data Collection**
- User interactions with filtering options are recorded by the Flutter application and stored in the **filter_buttons_usage** collection.
- Each record contains:
  - `filter_name`: The name of the filter applied.
  - `count`: The number of times this filter was used.

### **Data Ingestion & Transformation**
- The analytics pipeline fetches this data and converts it into a Pandas DataFrame.
- It **groups the data by filter_name**, summing the **total usage counts**.
- The pipeline calculates the **percentage each filter contributes** relative to the overall count.

### **Data Storage**
- The processed data is stored in a **PostgreSQL table** (using the **FilterButtonsUsage** model), which supports quick future queries and trend analysis.

### **Visualization & Insights**
- A **bar chart** shows the **most frequently used filters**.
- Insights help optimize **user experience** by identifying **important filtering criteria**.

---

## **4. What Are the Most Common Categories of Surplus Food Items Listed by Restaurants and Supermarkets on the App?**
### **Objective**
Analyze supply-side trends by determining which food categories are most frequently listed. This insight helps businesses make informed decisions regarding inventory and supply chain management.

### **Data Collection**
- Each surplus food listing event is logged by the Flutter application and sent to the **food_listing** collection in Firestore.
- Every document includes:
  - `category_name`: The type of food (e.g., "Dairy", "Baked Goods").
  - `count`: The number of times an item in this category has been listed.

### **Data Ingestion & Transformation**
- The analytics pipeline retrieves documents from Firestore and converts them into a Pandas DataFrame.
- Data is **grouped by category_name** to sum up the total counts.
- The pipeline calculates the **percentage share of each food category** relative to the overall listings.

### **Data Storage**
- The aggregated results are stored in a **PostgreSQL table** (using the **FoodListing** model), ensuring fast access for future analysis and historical tracking.

### **Visualization & Insights**
- A **bar chart** ranks the **most commonly listed surplus food categories**.
- This data helps optimize **inventory management** and **food redistribution strategies**.

---

## **5. Which Restaurant or Supermarket Categories Are Gaining Popularity Among Users in the Last Three Months?**
### **Objective**
Track evolving user preferences to adjust recommendations accordingly, ensuring that users are shown options that align with emerging interests.

### **Data Collection**
- User interactions across **three different sources** are tracked:
  - **Searches (`searches_analytics`)**: When a user searches for a category.
  - **Filter selections (`filter_buttons_usage`)**: When a user applies a category filter.
  - **Product clicks (`click_interactions`)**: When a user clicks on a product related to a category.

### **Data Ingestion & Transformation**
- Each dataset is retrieved and converted into Pandas DataFrames.
- The **search terms** are **normalized using lemmatization**, ensuring similar terms (e.g., "vegan" and "vegans") are grouped together.
- Each dataset is **normalized using min-max scaling**:
  - Searches → `S'`
  - Filter usage → `F'`
  - Clicks → `C'`
The **popularity index** is calculated as:
P = 0.2`S'` + 0.3`F'` + 0.5`C'`
* Searches contribute **20%**.
* Filters contribute **30%**.
* Clicks contribute **50%** (higher weight as it represents strong user interest).
- The final **popularity score is scaled to 100** and stored in the `popularity_index` table.

### **Visualization & Insights**
- A **bar chart** ranks the **most popular restaurant and supermarket categories**.
- Users can filter by **time period (last 3 months, 6 months, etc.)**.
- This helps **track emerging food trends** and identify **seasonal changes in user preferences**.

---

## **6. What Are the Most Frequently Searched Cuisines or Food Preferences Within the App?**
### **Objective**
Understand which cuisines or food types are in high demand to help businesses adjust their offerings.

### **Data Collection**
- Every user search is recorded in the **searches** collection.
- The event includes:
- `text`: The search term entered by the user.

### **Data Ingestion & Transformation**
- Search terms are **normalized using lemmatization**.
- Similar terms (e.g., "burger" and "burgers") are **grouped** using **fuzzy matching**.
- The **total number of searches for each term is counted**.
- The structured dataset is stored in the `searches_analytics` table.

### **Visualization & Insights**
- A **bar chart** displays the **most frequently searched food preferences**.
- This helps businesses **align their inventory and promotions** with user demand.


***

### Summary

The analytics pipeline seamlessly integrates data from the Flutter application, which provides real-time telemetry and user interaction data. This data is ingested from Firestore, processed using Pandas within a FastAPI framework, and stored in a PostgreSQL database via SQLAlchemy. The pipeline not only ensures the efficient processing and updating of data but also facilitates the visualization of key metrics—ranging from page load times and user reviews to filter usage and food category frequencies—in a user-friendly dashboard. This systematic approach enables both development and business teams to monitor app performance, enhance user experience, and make data-driven decisions.

## 3. Architectural Design

### 1. Domain Model

![image](https://github.com/user-attachments/assets/e8d173eb-f6ff-4d1c-97cb-606d4d753a17)

Here we can see a domain model capturing the primary concepts for our system. The main entity here is Business, which model both restaurants and supermarkets and store essential information such as its name, location (using latitude and longitude), address, an overall rating, a representative image and its operating hours (open and close).

A Business can offer a set of Products, each having details like a name, description, a representative image, the discount associated with its surplus nature, an expiration date, a price, and additional tagging attributes that describe its category.

We also have a User entity, which includes attributes like name, email, phone number, earned points, and a profile image. A User can purchase multiple Products. Additionally, Users can like or rate different Businesses, forming a many-to-many relationship—meaning a User may rate multiple Businesses, and a Business can be rated by many Users.

### 2. Firebase Collections

![image](https://github.com/user-attachments/assets/b8c0e39c-33a3-436d-bb60-82d9a9ac4db9)

In this schema, the main concepts of the domain model are maintained (Business, Product, and User) while taking advantage of the flexibility of non-relational databases (NoSQL) to embed structures and favor query speed. For example, each business has a list of the products it offers, thus favoring fast querying of its products, reducing the need to perform multiple queries and simplifying data retrieval. Similarly, each product has an ID reference to the business that offers it, allowing for quick retrieval of business information.

The User collection is focused on user-specific information, as this information does not affect the other collections.  The “likes” relationship is omitted because user likes only impact the rating attribute, so there is no need for explicit tracking.

### 3. Deployment Diagram

![ArquiMóviles - Página 1](https://github.com/user-attachments/assets/8275a6fb-686d-4ec5-bebe-027c404c2f99)

Here, we describe the different environments that make up the BiteBack app and how they interact with each other. Following a client-server architecture pattern, a user’s device runs the BiteBack app, consisting of the view, view model, and model. The app connects to the Maps Library through the view and to the Firebase Library through the model. It is important to note that communication with Google Maps Services is conducted via HTTPS, while the communication with the Firebase Storage Services, and the Authentication Service (provided by Firebase) is conducted via TCP/IP.

The analytics pipeline runs on a cloud-based device and consumes data stored in Firebase to process and store it in the analytics database, which runs on PostgreSQL. The entire ETL process is implemented using FastAPI, Pandas and NLTK, where the API orchestrates the extraction of Firestore data and its storage in the analytics database. Since the database, ETL, and API processes run on the same device, they communicate via TCP.

Finally, another device consumes the information stored in the analytics database and visualizes it using Python-based dashboards, this dashborad runs in a application made with the StreamLit framework. This communication happens via TCP/IP.

### 4. Components Diagram - Flutter

![DiagramaComponentes](https://github.com/user-attachments/assets/b108373f-1714-4eb6-94b0-cfff48dae774)

In the previous diagram we can take a look at the Componentes Diagram that the Flutter team implemented. In a general term, this diagram allows to visualize the distribution of the **MVVM** pattern architecture that will be implemented. At the bottom the Views are located, some of them interact between each other, such as ProductDetailScreen and HomeScreenView, this is stated because ProductDetailScreen obtains the product information from the HomeScreenView. The Views interact with their respective ViewModel in order to preserve the pattern and obtain the information they need and display it. The ViewModels interact with the Models (Repositories) to obtain information from the data base located in Firebase, the Repositories are responsible to invoke the external services (Firebase), then the data continues to the ViewModels and finally the Views. This separation of concerns allows for better maintainability and testability of the app.

### 5. Components Diagram - Kotlin
![DiagramaCOmponentesKotlin](https://github.com/G11-ISIS3510/Wiki/blob/main/Sprint%202/Diagrama%20de%20componentes%20Kotlin.png)

This component diagram represents the architecture of a system that integrates Firebase as its database. The system is structured into three main managers: PurchasingManager, UserProfileManager, and BusinessSalesManager, each handling specific functionalities. The MainUI and Navigation components serve as the entry point, directing users to different modules. Each manager has associated models (e.g., ModelProduct, ModelUser, ModelBusiness) and repositories for database interactions (RepositoryProduct, RepositoryUser, RepositoryBusiness). The UI components within each manager, such as ShoppingCartUI, ProfileUI, and OwnerHomeUI, interact with corresponding ViewModels to manage data flow. The PurchasingManager deals with product purchases and shopping cart management, UserProfileManager handles user authentication and profile management, and BusinessSalesManager supports business-related functionalities like scanning and uploading products. This structured approach ensures modularity, maintainability, and seamless integration with Firebase.

### 6. Architectural Patterns - Flutter

***

### Repository 

![ArquiMóviles - Página 4](https://github.com/user-attachments/assets/834f74f9-5e67-47f1-b8ee-32ebd154ebde)

The Repository Pattern is a design pattern used to abstract the data access layer of an application, allowing it to separate business logic from the code that accesses data from various sources (such as databases, web services, or APIs). This pattern is composed of three key layers.

1. **Business Logic Layer:** This place is hold by the HomeViewModel, that doesn't care where the product data is coming from. It calls the ProductRepository get the list of products available.

```dart
Future<void> _loadProducts() async {

  _allProducts = await _productsRepository.getProducts();
  _filteredProducts = _allProducts;
  notifyListeners();
    
}
```

2. **Repository layer:** The ProductRepository manages interactions between the business logic and the data source (FirestoreService). It contains the function getProducts that fetchs the products in the FirestoreService.

```dart
class ProductsRepository {

  final FirebaseFirestore _db = FirebaseFirestore.instance;

  Future<List<Product>> getProducts() async {
    try{
      QuerySnapshot querySnapshot = await _db.collection('products').get();
      return querySnapshot.docs.map((doc) {
        Map<String, dynamic> data = doc.data() as Map<String, dynamic>;
        return Product(
          id: doc.id,
          name: data['name'],
          image: data['image'],
          discount: (data['discount'] as num).toDouble(),
          description: data['description'],
          expirationDate: (data['expirationDate'] as Timestamp).toDate(),
          price: (data['price'] as num).toDouble(),
          category: data['category'],
          categoryImage: data['categoryImage'],
          businessId: data['businessId']);
      }).toList();
    }
    catch (e) {
      return [];
    }
  }
}
```

3. **Data access layer:** The FirestoreService directly handles Firestore queries and returns raw data. It’s entirely encapsulated, meaning the rest of the app doesn't know it's using Firestore.

Finally, it is worth mentioning that the business logic layer is consumed by the view for its visualization due to the use of the Model-View-ViewModel pattern.

***

### Model-View-ViewModel

![ArquiMóviles - Página 4 (1)](https://github.com/user-attachments/assets/cf72b01a-1c0b-441f-9dc9-c4072cac6266)

The MVVM (Model-View-ViewModel) pattern separates an application into three distinct layers, promoting modularity, testability, and maintainability. It is widely used in UI-based applications to decouple business logic from UI components while facilitating data binding and state management.

1. **Model:** It represents the data layer of the application. In our case it is used to represent the information retrieved from the database, more specifically, in the given example it is used to build and represent Products as objects.

```dart
class Product {

  final String id;
  final String category;
  final String name;
  final String image;
  final String categoryImage;
  final double price;
  final double discount;
  final String description;
  final DateTime expirationDate;
  final String businessId;

  Product({
    required this.id,
    required this.category,
    required this.name,
    required this.image,
    required this.categoryImage,
    required this.price,
    required this.discount,
    required this.description,
    required this.expirationDate,
    required this.businessId
  });
}
```

2. **View:** It is in charge of rendering the UI and capturing user interactions. In our application it lists all the Products, the Products close to the user's location and allows to search on them.

```dart
Widget _buildAllProducts() {
  return Consumer<HomeViewModel>(
    builder: (context, viewModel, child) {
      final List<Product> productsToShow = viewModel.filteredProducts;

      if (productsToShow.isEmpty) {
        return Center(child: Text("No se encontraron productos."));
      }

      return Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 4, vertical: 8),
            child: Text(
              viewModel.searchQuery.isNotEmpty || viewModel.selectedCategory.isNotEmpty
                  ? "Resultados de la búsqueda"
                  : "Todos los productos",
              style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
          ),
          SizedBox(height: 8),
          SingleChildScrollView(
            scrollDirection: Axis.horizontal,
            child: Row(
              children: productsToShow.map((product) {
                return _productCard(product, context);
              }).toList(),
            ),
          ),
        ],
      );
    },
  );
}

Widget _productCard(Product product, BuildContext context) {
  return GestureDetector(
    onTap: () {
      Navigator.push(
        context,
        MaterialPageRoute(
          builder: (context) => ProductDetailScreen(product: product),
        ),
      );
    },
    child: ClipRRect(
      borderRadius: BorderRadius.circular(20),
      child: Container(
        margin: EdgeInsets.only(right: 10),
        width: 160,
        decoration: BoxDecoration(
          borderRadius: BorderRadius.circular(20),
          color: Colors.white,
        ),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Stack(
              children: [
                ClipRRect(
                  borderRadius: BorderRadius.vertical(top: Radius.circular(20)),
                  child: Image.network(product.image, height: 100, width: 160, fit: BoxFit.cover),
                ),
                if (product.discount > 0)
                  Positioned(
                    top: 8,
                    left: 8,
                    child: Container(
                      padding: EdgeInsets.symmetric(horizontal: 6, vertical: 2),
                      decoration: BoxDecoration(
                        color: Colors.red,
                        borderRadius: BorderRadius.circular(20),
                      ),
                      child: Text(
                        "${product.discount.toInt()}% off",
                        style: TextStyle(color: Colors.white, fontWeight: FontWeight.bold),
                      ),
                    ),
                  ),
              ],
            ),
            SizedBox(height: 5),
            Padding(
              padding: EdgeInsets.symmetric(horizontal: 8),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(product.name, style: TextStyle(fontWeight: FontWeight.bold)),
                  Text("\$${product.price.toStringAsFixed(2)}",
                      style: TextStyle(color: Colors.orange, fontWeight: FontWeight.bold)),
                ],
              ),
            ),
          ],
        ),
      ),
    ),
  );
}
```

3. **ViewModel:** It is responsible for handling the status changes reported by the view and preparing the data for display. In our case it responds to queries, groups nearby Products, etc.

```dart
void _loadNearbyProducts() {
  if (_location == null) return;
  const double maxDistance = 5000; 
  List<Product> nearbyProducts = [];

  for (var restaurant in _allRestaurants) {
    double distance = Geolocator.distanceBetween(
      _location!.latitude, 
      _location!.longitude, 
      restaurant.latitude, 
      restaurant.longitude
    );

    if (distance <= maxDistance) {
      nearbyProducts.addAll(restaurant.products);
    }
  }

  _nearbyProducts = nearbyProducts;
  notifyListeners();
}

void filterProducts(String query) {
    
  _searchQuery = query; 

  _filteredProducts = _allProducts.where((product) {
    bool matchesQuery = query.isEmpty || product.name.toLowerCase().contains(query.toLowerCase());
    bool matchesCategory = _selectedCategory.isEmpty || product.category == _selectedCategory;
    return matchesQuery && matchesCategory;
  }).toList();

  notifyListeners(); 
}
```

***
### Singleton Pattern 

![ArquiMóviles - Página 1](https://github.com/user-attachments/assets/e9f13c62-30ed-4874-ab79-f0b0672f607c)

**The Singleton Pattern** is a design pattern used to ensure that a class has only one instance throughout the application and provides a global point of access to it. This pattern is commonly used for managing shared resources such as database connections, logging services, and, in this case, navigation handling.  

### **Explanation of the Singleton Pattern in NavigationService**  

The **Singleton Pattern** is implemented in the `NavigationService` class to ensure a single instance manages all navigation operations across the app. This avoids creating multiple instances that could lead to inconsistencies in handling navigation states.  

#### **Diagram Breakdown:**  
1. **NavigationService (Singleton Instance)**  
   - Holds a single instance (`_instance`) and a `navigatorKey` used by the `MaterialApp` to handle route navigation.  
   - Provides `navigateTo(routeName)` to navigate to a screen and `goBack()` to return to the previous screen.  

2. **MainApp (Application Root)**  
   - Uses `NavigationService().navigatorKey` as the global navigator key, centralizing navigation logic.  

3. **HomeScreen & ProductDetailScreen (Views Using Navigation)**  
   - **HomeScreen** calls `NavigationService().navigateTo('/productDetail')` to navigate to the product details page.  
   - **ProductDetailScreen** calls `NavigationService().goBack()` to return to the previous screen.  

In a multi-screen application, navigation is a critical component that needs to be centrally managed. If every widget instantiated its own navigation service, there would be a risk of multiple conflicting navigation states. By using a Singleton, all navigation requests go through a single shared `NavigationService` instance, ensuring that navigation actions are executed consistently throughout the app.

### Singleton Implementation in the BiteBack Mobile App

#### 1. NavigationService as a Singleton
The `NavigationService` is implemented as a **Singleton** using Dart's private constructor pattern. This guarantees that only one instance of the navigation service exists throughout the app lifecycle.

```dart
class NavigationService {
  static final NavigationService _instance = NavigationService._internal();

  factory NavigationService() {
    return _instance;
  }

  NavigationService._internal();

  final GlobalKey<NavigatorState> navigatorKey = GlobalKey<NavigatorState>();

  Future<dynamic> navigateTo(String routeName, {Object? arguments}) {
    return navigatorKey.currentState!.pushNamed(routeName, arguments: arguments);
  }

  void goBack() {
    return navigatorKey.currentState!.pop();
  }
}
```


#### Using the Singleton in Widgets
Any widget in the application can now access the NavigationService without needing BuildContext.

```dart
GestureDetector(
  onTap: () {
    NavigationService().navigateTo('/productDetail', arguments: product);
  },
  child: Card(
    child: Column(
      children: [
        Text(product.name),
        Text("\$${product.price}"),
      ],
    ),
  ),
)
```

#### Advantages of Using the Singleton Pattern in NavigationService
1. Centralized Navigation Management.
Ensures all navigation actions are handled consistently throughout the app.
Reduces code duplication by providing a single access point for navigation.
2. Prevents Multiple Instances.
Guarantees that only one NavigationService instance exists.
Avoids potential navigation state conflicts caused by multiple service instances.

3. Improves Maintainability.
Keeps navigation logic encapsulated in a single class.
Allows modifications to be applied globally without affecting multiple widgets.
4. Optimizes Performance.
Prevents unnecessary object creation.
Reduces redundant calls to Navigator.of(context), improving efficiency.

***

### 7. Architectural Patterns - Kotlin

***

### MVVM (Model-View-ViewModel) Pattern

The MVVM (Model-View-ViewModel) pattern is used to separate concerns in the application. It improves modularity, testability, and maintainability, making it a widely used pattern in modern Android applications.

### Model

The Model layer represents the data of the application, typically retrieved from a database (Firestore in our case). It encapsulates the business logic and exposes data to the ViewModel.

```kotlin
data class Product(
    val id: String,
    val category: String,
    val name: String,
    val image: String,
    val categoryImage: String,
    val price: Double,
    val discount: Double,
    val description: String,
    val expirationDate: String,
    val businessId: String
)
```

### View 

The View is responsible for rendering the UI and capturing user interactions. It observes changes in the ViewModel and updates the UI accordingly.

```kotlin
@Composable
fun HomeScreen(viewModel: HomeViewModel = viewModel(), navController: NavController) {
    val products by viewModel.products.collectAsState()

    Column {
        products.forEach { product ->
            ProductCard(product = product) {
                navController.navigate("productDetail/${product.id}")
            }
        }
    }
}
```

### ViewModel

The ViewModel acts as a bridge between the View and the Model. It holds the UI logic, handles data transformations, and exposes it to the View in a lifecycle-aware manner.

```kotlin
class HomeViewModel(private val repository: ProductRepository) : ViewModel() {
    private val _products = MutableStateFlow<List<Product>>(emptyList())
    val products: StateFlow<List<Product>> = _products

    init {
        fetchProducts()
    }

    private fun fetchProducts() {
        viewModelScope.launch {
            _products.value = repository.getProducts()
        }
    }
}
```

***

### 2. Observer Pattern with StateFlow & MutableStateFlow

The Observer Pattern is implemented using StateFlow and MutableStateFlow, ensuring reactive state management.

- StateFlow allows reactive UI updates, making sure that UI components observe and react to changes in the ViewModel.

- MutableStateFlow is used inside the ViewModel to store and modify state.

```kotlin
class ProductViewModel(private val repository: ProductRepository) : ViewModel() {
    private val _product = MutableStateFlow<Product?>(null)
    val product: StateFlow<Product?> = _product

    fun getProductById(productId: String) {
        viewModelScope.launch {
            _product.value = repository.getProductById(productId)
        }
    }
}
```

### Usage in View

```kotlin
@Composable
fun ProductDetailScreen(viewModel: ProductViewModel = viewModel(), productId: String) {
    LaunchedEffect(productId) {
        viewModel.getProductById(productId)
    }

    val product by viewModel.product.collectAsState()

    product?.let {
        Text(text = it.name)
    }
}
```

Whenever the repository fetches new data, StateFlow ensures the UI updates automatically.

### 3. Factory Pattern in ViewModels

The Factory Pattern is used to instantiate ViewModels that require dependencies, such as repositories.

ViewModels need a repository instance to fetch data. However, Android's default ViewModelProvider does not support constructors with parameters. The Factory Pattern solves this by providing a custom way to instantiate ViewModels.

### Factory Implementation

```kotlin
class ProductViewModelFactory(private val repository: ProductRepository) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(ProductViewModel::class.java)) {
            return ProductViewModel(repository) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}
```

### Usage in a View

```kotlin
val repository = ProductRepository()
val factory = ProductViewModelFactory(repository)
val viewModel: ProductViewModel = viewModel(factory = factory)
```

***

## 4. List of Implemented Features

### a. Functionality that use at least one sensor

For the functionality that makes use of at least one sensor, we implemented the functionality in which product searches can be carried out by means of the user's voice. That is, the product search bar makes use of the cell phone microphone and translates the content received to carry out the search.

### b. Functionality that answer type 2 questions

For the functionality that answers type 2 questions we implemented a view in which all the restaurants in the application are listed along with their cumulative overall rating and the rating obtained in the week. In this view it is possible to sort the restaurants by either of the two ratings, which allows us to answer the question of which were the best rated restaurants (both overall and in the last week).

### c. Functionality that is context aware

For context aware functionality we automate the switching between light and dark mode of the application depending on the time of day. That is, the application is automatically rendered in dark mode from 7 pm to 6 am. This function is context aware as it takes into account the system time and favors the usability in low or high light contexts.

### d. Functionality that is considered as a smart feature

For the smart feature we decided to implement a restaurant recommendation system based on the user's current location. The application determines the user's location and based on this it recommends nearby restaurants. It is considered a smart feature as it makes use of data to offer better decisions and experience to the user.

### e. Functionality that allows user authentication

For the authentication functionality, two views were created, one for registration and one for log in, which allow access using a user created or using the user's google accounts.

### f. Functionality that uses external services

The application has several functionalities that use external services, however, the vast majority of these are based on the use of cloud storage (firestore) for the response and consultation of user requirements. Firestore is used to list the available products, the restaurants, store the information of authenticated users, the application logs, etc.

## 5. Ethics Component
https://youtu.be/4Rrv2Gj6koc



