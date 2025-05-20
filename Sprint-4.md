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



### Sprint 3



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

