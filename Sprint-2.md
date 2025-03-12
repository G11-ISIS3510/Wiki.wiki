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

![domain](https://github.com/user-attachments/assets/8fda4496-327b-4bd8-a0a2-08708213e989)

Here we can see a domain model capturing the primary concepts for our system. The main entity here is Business, which model both restaurants and supermarkets and store identifying information such as its name, location (using latitude and longitude), an overall rating, an image URL, and its operating hours (start and end, or open and close).

A Business can offer a set of Products, each having details like a name, description, an image URL, the discount associated with its surplus nature, an expiration date, a price, and additional tagging attributes that describe its category.

We also have a User entity, which includes attributes like name, email, phone number, earned points, and a profile image. A User can purchase multiple Products. Additionally, Users can like or rate different Businesses, forming a many-to-many relationship—meaning a User may rate multiple Businesses, and a Business can be rated by many Users.

### 2. Firebase Collections

![firebase](https://github.com/user-attachments/assets/ff789e96-c3e0-4987-bd39-12c3305c9b61)

In this schema, we retain the main concepts from the domain model (Business, Product, and User) while leveraging NoSQL’s flexible data structures. For example, within the Business collection, each document can embed a products map keyed by product IDs, allowing businesses to store product details directly. This approach reduces the need for multiple queries and simplifies data retrieval.

Meanwhile, the User collection focuses on user-specific information (e.g., name, email, phone number, earned points, and profile image). The “likes” relationship is omitted because user likes only impact the rating attribute, so there is no need for explicit tracking. Finally, the Product document schema defines attributes such as name, image, discount, expiration_date, and price.

### 3. Deployment Diagram

![image](https://github.com/user-attachments/assets/6fad8419-87e0-4b24-b4f5-ce4116f06cff)

Here, we describe the different environments that make up the BiteBack app and how they interact with each other. Following a client-server architecture pattern, a user’s device runs the BiteBack app, consisting of the view, view model, and model. The app connects to the Maps Library through the view and to the Firebase Library through the model.

It is important to note that communication with Google Maps Services, Firebase Services, and the Authentication Service (provided by Firebase) is conducted via HTTPS, which operates over TCP.

The analytics pipeline runs on a cloud-based device (or another device separate from the user’s device) and consumes data stored in Firebase to process and store it in the analytics database, which runs on PostgreSQL. The entire ETL process is implemented using FastAPI and Pandas, where the API orchestrates the extraction of Firestore data and its storage in the analytics database. Since the database, ETL, and API processes run on the same device, they communicate via TCP.

Finally, another device (which may be the same one if we run the analytics pipeline locally) consumes the information stored in the analytics database and visualizes it using tools like Power BI and Python-based dashboards. In the diagram, we indicate that the communication occurs via TCP because, at the moment, both components are running on the same machine.

### 4. Components Diagram - Flutter

### 5. Components Diagram - Kotlin

### 6. Architectural Patterns - Flutter

### 7. Architectural Patterns - Flutter

## 4. List of Implemented Features

## 5. Ethics Component



