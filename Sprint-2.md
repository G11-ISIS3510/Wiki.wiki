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

### To do - complement with specific details about the implementation

## 3. Architectural Design

## 4. List of Implemented Features

## 5. Ethics Component



