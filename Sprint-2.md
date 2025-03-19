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

- **Which filtering options are most frequently used by user?**

> This is a type 3, as it examines usage patterns of different filtering options within the app. By identifying the most frequently used filters, businesses can determine which aspects of the search functionality provide the most value to users. These insights help prioritize development efforts, such as improving popular filters or refining the user interface for better accessibility. Conversely, if certain filters are rarely used, the business might consider modifying or removing them to simplify the user experience and reduce interface clutter. The data for this analysis would come from internal tracking of user interactions with filtering features over time.

- **What are the most common categories of surplus food items listed by restaurants and supermarkets on the app**

> This is a type 4 question because it focuses on gathering information about which food catergories are the most commonly listed, information that can be sold to businesses to identify which products are not commonly sold and from this they can make decisions regarding their supply chain and inventory management. In addition, the main source of this information comes from the restaurants and supermarkets, which are the ones that publish or offer in the application.

## 2. Analytics Pipeline 

![image](https://github.com/user-attachments/assets/27404df6-1241-4627-9006-b50a0e4af0f9)

The following diagram represents a structured process for collecting, analyzing, and presenting app data in BiteBack, primarily focused on answering key business questions related to surplus food listing, restaurant popularity, and user interactions with filtering options. The artifact is composed of the following parts.

1. **Data Source:** This layer gathers unstructured data from user interactions within the app. It focuses on key questions such as the average response time for loading the surplus food listing page, the most positively reviewed restaurants, frequently used filters, and the most common food categories listed. This raw data forms the foundation for analyzing user behavior, app performance, and food listing trends.

2. **Ingestion:** The data ingestion process detects and logs user activity, such as lifecycle events on the surplus food page, review submissions, and interactions with filtering components. It categorizes surplus food items based on predefined tags, capturing their frequency and trends. This stage ensures structured data collection for deeper insights into app engagement and restaurant performance.

3. **Integration:** Collected data is mapped to Firebase collections by aligning app interactions with structured fields. This is then sent as JSON-formatted data to an API for further processing, ensuring consistent and structured storage of the app’s interaction data.

4. **Storage:** BiteBack utilizes Firebase Firestore (NoSQL) for data storage, organizing different datasets such as page load times, restaurant reviews, filter usage, and food listings. Firestore allows efficient retrieval of key metrics, supporting scalable analytics and reporting.

5. **Data Computation:** Using Python, Pandas, and FastAPI, the collected data is processed to extract insights. This stage enables trend analysis, such as identifying the most popular restaurants, measuring app response times, and understanding user filtering preferences. These computations provide essential business intelligence to improve app functionality and food accessibility.

6. **Presentation:** The insights are visualized through various data representations. Box plots display trends in page load times, histograms show average restaurant ratings, pie charts illustrate filter usage, and bar graphs highlight common food category listings. These visual tools allow the BiteBack team to make data-driven decisions that enhance user experience and optimize surplus food redistribution.

This pipeline offers a detailed understanding of how users interact with the BiteBack app, helping refine its features, improve performance, and enhance the efficiency of surplus food distribution. The following is the specific process for answering each business question.

***

### Detailed Description of the Analytics Pipeline Processes

Below is a comprehensive description of how the analytics pipeline processes data originating from the Flutter application. This explanation details how the system collects, processes, stores, and visualizes data related to each business question.

### Data Origin: Flutter Application

In this architecture, the Flutter application is responsible for generating and sending telemetry and interaction data. Every time a user interacts with the app—for example, when a page loads, a restaurant is reviewed, a filter is applied, or a food item is listed—the Flutter code records an event. Each event includes a timestamp (date) generated directly by the application along with other contextual data (e.g., load time, review score, filter name, food category). This data is sent to Firestore, where it is stored in dedicated collections such as `homepage_load_time`, `restaurant_reviews`, `filter_buttons_usage`, and `food_listing`.

### Detailed Process in the Analytics Pipeline

The analytics pipeline, built with FastAPI and powered by Firebase Admin and SQLAlchemy, processes the data collected from Firestore. Below is an explanation of the main processes for each business question:

***

### 1. What is the Average Response Time for Loading the Main Surplus Food Listing Page?

**Objective:** Monitor the performance of the surplus food listing page by calculating the average response (or load) time. This metric is crucial for the development team to ensure that the page loads quickly and reliably.

- **Data Collection:**  
  - The Flutter app logs each page load event by sending a document to the `homepage_load_time` collection in Firestore.
  - Each document includes a `load_time` field (measured in seconds) and a `timestamp` generated by the Flutter application.

- **Data Ingestion and Transformation:**  
  - The analytics pipeline retrieves all documents from the `homepage_load_time` collection.
  - Documents are converted into a Pandas DataFrame for easy manipulation.
  - Although the endpoint updates the analytics database with each record, the data can later be aggregated (e.g., grouping by day or week) to calculate an average load time.

- **Data Storage:**  
  - Processed records are inserted or updated in a PostgreSQL table (modeled as `HomepageLoadInformation` in the analytics pipeline) to support fast querying and historical analysis.

***

### 2. What Restaurants and Supermarkets Have Been the Most Liked or Positively Reviewed This Week?

**Objective:** Enhance user experience by showcasing restaurants or supermarkets that have received high positive reviews, tailored to the user’s location.

- **Data Collection:**  
  - The Flutter application captures user review interactions and sends data to the `restaurant_reviews` collection in Firestore.
  - Each review record includes the restaurant (or supermarket) name, a `review_score`, and a `timestamp` (provided by the Flutter app).

- **Data Ingestion and Transformation:**  
  - The analytics pipeline retrieves the review documents and converts them into a Pandas DataFrame.
  - It processes the `timestamp` field to extract the week and year (using ISO calendar values) so that the analysis focuses on the current week.
  - Data is grouped by restaurant name, week, and year to calculate the average review score.

- **Data Storage:**  
  - The aggregated data is inserted or updated in the PostgreSQL database using the `RestaurantReviews` model, allowing for efficient querying and trend analysis.

***

### 3. Which Filtering Options Are Most Frequently Used by Users?

**Objective:** Identify the most popular filters within the app to inform enhancements in search functionality and user interface design. Understanding filter usage patterns helps optimize the app by focusing on the most valuable options and possibly removing or refining less-used ones.

- **Data Collection:**  
  - User interactions with filtering options are recorded by the Flutter application and stored in the `filter_buttons_usage` collection.
  - Each record contains a `filter_name` and a count reflecting the number of times the filter has been used.

- **Data Ingestion and Transformation:**  
  - The analytics pipeline fetches this data and converts it into a Pandas DataFrame.
  - It groups the data by `filter_name` to sum up the total usage counts.
  - The pipeline calculates the percentage each filter contributes relative to the overall count.

- **Data Storage:**  
  - The processed data is stored in a PostgreSQL table (using the `FilterButtonsUsage` model), which supports quick future queries and trend analysis.

***

### 4. What Are the Most Common Categories of Surplus Food Items Listed by Restaurants and Supermarkets on the App?

**Objective:** Analyze supply-side trends by determining which food categories are most frequently listed. This insight helps businesses make informed decisions regarding inventory and supply chain management.

- **Data Collection:**  
  - Each surplus food listing event is logged by the Flutter application and sent to the `food_listing` collection in Firestore.
  - Every document includes a `category_name` and a `count` that indicates the number of listings for that category.

- **Data Ingestion and Transformation:**  
  - The analytics pipeline retrieves documents from the `food_listing` collection and converts them into a Pandas DataFrame.
  - Data is grouped by `category_name` to sum up the total counts.
  - The pipeline calculates the percentage share of each food category relative to the overall listings.

- **Data Storage:**  
  - The aggregated results are stored in a PostgreSQL table (using the `FoodListing` model), ensuring fast access for future analysis and historical tracking.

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

### 5. Components Diagram - Kotlin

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

### 7. Architectural Patterns - Kotlin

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



