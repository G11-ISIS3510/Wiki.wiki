# Description

This sprint continues to strengthen the mobile application by focusing on performance analysis, security, and evaluation readiness. It is structured into four micro-sprints, each targeting key areas of advanced mobile development:

1. **Profiling and Performance (MS13):** This micro-sprint focuses on profiling tools, bug tracking, and performance assessment. Additionally, Sprint 3 deliverables are submitted, consolidating the progress made so far.

2. **Execution Modes and Optimizations (MS14):** Core concepts such as execution modes, general optimization, and micro-optimizations are covered to enhance the system’s efficiency and responsiveness under various conditions.

3. **Safety and Presentations (MS15):** This stage addresses safety concerns within the application, including a practical lab session. It also includes presentations of Sprint 3, offering a chance to showcase project achievements.

4. **Midterm 2 Week (MS16):** This micro-sprint is reserved for the second midterm exam, providing a checkpoint to solidify the knowledge acquired throughout the sprint.

# Sprint 4 - Final Deliverable

## Value Proposition

Biteback connects restaurants and supermarkets with unsold, high-quality food to consumers seeking affordable and sustainable meal options. By offering surplus meals and near-expiration products at reduced prices, the app creates a win-win ecosystem: businesses recover potential losses, consumers save money, and food waste is significantly minimized. Unlike traditional food delivery or discount platforms, Biteback is purpose-built for surplus food and food close to its expiration date, offering specific functionalities that are useful for this type of products and combining classic functionalities of traditional food applications to achieve an excellent user experience.

Our core features empower users to making informed dining decisions. With specifics details about the products offeres and their restaurant or associated business, users can quickly evaluate their options. Our filters allow users to look only at those products that meet their gastronomic needs, while our recommendation system of nearby restaurants allows the user to enjoy excellent products without having to travel far. Additionally, the mistery box removes decision fatigue, offering users an exciting way to explore different products. 

BiteBack implemented business questions demonstrate our commitment to data-driven decisions. By analyzing metrics such as the most popular categories, load times, and interaction patterns, we ensure that the platform evolves to meet user expectations. For example, identifying frequently clicked categories helps us fine-tune recommendations and provide valuable insights to restaurant partners. 

Biteback’s revenue model is designed to ensure both stability and sustainable growth, while promoting a fair ecosystem for supermarkets and restaurants. We don’t charge for listings, we only take a small commission on successful sales, aligning our success with that of our partners. Additionally, Biteback does not use advertising. Our mission is to reduce food waste, and we believe in providing a clean, distraction-free experience for users focused solely on saving good food.

Our technical optimizations enhance user experience and ensure efficient performance. For example, caching strategies, such as storing menu items locally or optimizing image handling with an LRU cache, reduce latency and improve app responsiveness. By minimizing memory usage and network dependency, these micro-optimizations deliver a smoother experience, even on resource-constrained devices. Additionally, features like local storage in the profile screen enhance personalization and reliability, ensuring a consistent user experience even when offline.

At its core, Biteback is more than just a platform, it's a movement toward a more conscious, efficient, and sustainable food system. Every design decision, feature, and business practice is guided by our commitment to reducing food waste without compromising user experience or business value. By seamlessly connecting surplus supply with real-time demand, we help communities make the most of their food resources while empowering users to make choices that are both economical and environmentally responsible. Biteback is not only an app, it’s a smarter way to save food, support local businesses, and shape a more sustainable future.

## Implemented Features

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

## Implemented Business Questions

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

To do - BQ Sprint 4

## Micro-optimizations Implemented

To do - Per languge

## Eventual Connectivity Strategies

To do - General

## Local Storage Strategies

To do - Per language

## Multi-threading/concurrency strategies

To do - Per language

## Caching Strategies

To do - Per languge

## Ethics Video 

To do

