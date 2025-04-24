# Description

This sprint emphasizes enhancing the mobile application's robustness by focusing on connectivity, performance, and development best practices. It is organized into four micro-sprints, each targeting a critical area of mobile development:

1. **Analytics and Lifecycle Management (MS9):** This micro-sprint explores the Analytics Pipeline, eventual connectivity challenges, activity stack behavior, and application lifecycle management, laying the groundwork for a responsive and reliable app.

2. **Local Storage and Connectivity (MS10):** The team focuses on implementing local storage solutions for mobile devices and ensuring data synchronization through eventual connectivity strategies, enabling offline functionality and consistent user experience.

3. **Performance and Caching (MS11):** With a functional base in place, this sprint targets performance optimization through strategic caching mechanisms, aiming to deliver a smooth and efficient app experience.

4. **Builds, Runs, and Optimization (MS12):** The final stage involves reviewing application performance, streamlining build processes, and running detailed tests to ensure the solution is stable, performant, and ready for broader deployment.

# Sprint 3 - Final Deliverable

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

## Implemented Business Questions 

### Type 1: What is the number of users registered per device model? 

This is a type 1 question because it focuses on obtaining information associated with the devices on which the application is used, which allows us to identify the coverage being achieved and the distribution of users by platform from a technical point of view.

### Type 4: Which are the top-selling products weekly?

This is a type 4 question because it is based on collecting information on the most popular products per week, which can be sold to both businesses and analytics companies to establish production patterns and determine consumption trends.

### Type 5: What is the average time users spend browsing before making a purchase?

This is a hybrid Type 2 and Type 3 question because it provides insights into user decision-making and app usability. If users spend too long browsing before making a purchase, it may indicate difficulty in finding the right items. The business can use this information to improve search functionality, recommendations, and UI design to streamline the purchase process.

## Eventual Connectivity Strategies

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

## Local Storage Strategy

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

### Kotlin
For the Kotlin application, we made use of the Jetpack DataStore functionality. This functionality is responsible for managing persistent data locally on the user's device by storing key-value data asynchronously and securely, something similar to using Android's SharedPreferences. In general DataSotre, allows us to save the user's key interactions without depending on internet connection.

In our mobile application, we use DataStore in three different ways:
1. **Search Queries:** Saves and retrieves what the user last typed in a Home search bar.

```val SEARCH_QUERY_KEY = stringPreferencesKey("search_query")```

2. **Recent products:** Saves the last 5 products that the user has recently viewed/interacted with.

```val RECENT_PRODUCTS_KEY = stringPreferencesKey("recent_products")```

3. **Products added to the cart:** Saves a list with the last 5 products that the user has added to his “cart” or purchase intention (Product).

```val MERCAR_PRODUCTS_KEY = stringPreferencesKey("mercar_products")```

In general, only a single persistence file is used in the local device to store the persistence of the above functionalities. In the following code snippet, you can see each of the methods that allow us to use the LocalStorage for the 3 functionalities mentioned above:

```kotlin
object DataStoreManager  {
    private const val PREFERENCES_NAME = "search_preferences"
    private val Context.dataStore by preferencesDataStore(name = PREFERENCES_NAME)
    // Key for search bar
    private val SEARCH_QUERY_KEY = stringPreferencesKey("search_query")
    // Key for recent products
    private val RECENT_PRODUCTS_KEY = stringPreferencesKey("recent_products")
    // Key for mercadeo products
    private val MERCAR_PRODUCTS_KEY = stringPreferencesKey("mercar_products")


    suspend fun saveSearchQuery(context: Context, query: String) {
        context.dataStore.edit { prefs ->
            prefs[SEARCH_QUERY_KEY] = query
        }
    }

    fun getSearchQuery(context: Context): Flow<String> {
        return context.dataStore.data
            .map { prefs -> prefs[SEARCH_QUERY_KEY] ?: "" }
    }


    suspend fun addRecentProduct(context: Context, product: ProductWithBusiness) {
        context.dataStore.edit { prefs ->
            val currentList = prefs[RECENT_PRODUCTS_KEY]?.let {
                Json.decodeFromString<List<ProductWithBusiness>>(it)
            } ?: emptyList()

            val updatedList = listOf(product) + currentList.filter { it.id != product.id }
            val limitedList = updatedList.take(5)

            prefs[RECENT_PRODUCTS_KEY] = Json.encodeToString(limitedList)
        }
    }

    fun getRecentProducts(context: Context): Flow<List<ProductWithBusiness>> {
        return context.dataStore.data.map { prefs ->
            prefs[RECENT_PRODUCTS_KEY]?.let {
                Json.decodeFromString(it)
            } ?: emptyList()
        }
    }


    suspend fun mercarProduct(context: Context, product: Product) {
        context.dataStore.edit { prefs ->
            val currentList = prefs[MERCAR_PRODUCTS_KEY]?.let {
                Json.decodeFromString<List<Product>>(it)
            } ?: emptyList()

            val updatedList = listOf(product) + currentList.filter { it.id != product.id }
            val limitedList = updatedList.take(5)

            prefs[MERCAR_PRODUCTS_KEY] = Json.encodeToString(limitedList)
        }
    }

    fun getMercadosProducts(context: Context): Flow<List<Product>> {
        return context.dataStore.data.map { prefs ->
            prefs[MERCAR_PRODUCTS_KEY]?.let {
                Json.decodeFromString(it)
            } ?: emptyList()
        }
    }
}
```
## Multi-threading/concurrency strategy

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


### Kotlin

The concurrency and multitasking strategy was implemented mainly with Kotlin **Coroutines**, which is a modern and efficient way to handle asynchronous operations in Android without blocking the main thread. We decided to use **Coroutines**, since they allow running code in the background (e.g. network calls like Firebase) without freezing the UI. This strategy is used in all firebase API calls, as it allows the device to load the UI while querying Firebase in the background. One example of where we use coroutines is in the authentication view .

1. We start  using .launch, since this is a coroutine function that starts a task without blocking. Everything that executes inside the { ... } block will run in the background but without the need to switch threads. This function commonly used in the viewmodel of each View that needs Firebase.

```kotlin
fun registerWithEmail(
        email: String,
        password: String,
        confirmPassword: String,
        context: Context,
        navController: NavController
    ) {
        viewModelScope.launch {
            _authState.value = AuthState.Loading

            // Validaciones previas
            if (password != confirmPassword) {
                _authState.value = AuthState.Error("Las contraseñas no coinciden.")
                return@launch
            }

            if (password.length < 6) {
                _authState.value = AuthState.Error("La contraseña debe tener al menos 6 caracteres.")
                return@launch
            }

            if (!NetworkUtils.isConnected(context)) {
                _authState.value = AuthState.Error("Se requiere conexión a internet para registrarse.")
                return@launch
            }

            // Registro con Firebase
            val success = authRepository.registerWithEmail(email, password)
            _authState.value = if (success) {
                navController.navigate("home")
                AuthState.Success
            } else {
                AuthState.Error("Error al registrar usuario.")
            }
        }
    }
}
```

2. The `registerWithEmail` function is a suspending function that attempts to register a new user in Firebase using email and password. This function uses `await()` to wait without blocking the main thread until Firebase responds the query.
```kotlin
    suspend fun registerWithEmail(email: String, password: String): Boolean {
        return try {
            val result = auth.createUserWithEmailAndPassword(email, password).await() // Use await to dont block main thread.
            result.user != null 
        } catch (e: Exception) {
            false
        }
    }
```

As said before, in most of the views that use the Firebase API call, we use **Coroutines** to avoid blocking the application while bringing the content from outside.

## Caching Strategy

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





### Kotlin

For Kotlin, two types of cache were applied, a manual one using Kotlin's Room dependency. **Room** is an Android persistence library of Jetpack that allows us to set up a SQLite database to store Firebase query data in case there is no connection, and integrate with Coroutines and Flow easily.

#### Manual Cache
1. Create a Room Database:
```kotlin
Database(entities = [ProductEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun productDao(): ProductDao
    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun getInstance(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "biteback_db"
                ).build().also { INSTANCE = it }
            }
        }
    }
}
```
2. Create the DAO of the cache data:
```kotlin
@Dao
interface ProductDao {
    @Query("SELECT * FROM products")
    fun getAllProducts(): Flow<List<ProductEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(products: List<ProductEntity>)

    @Query("DELETE FROM products")
    suspend fun clearAll()
}

```
3. Use the Room in the Repository of the View:
```kotlin
suspend fun fetchAndCacheProducts(): List<ProductWithBusiness> = suspendCoroutine { continuation ->
        db.collection("business").get().addOnSuccessListener { businesses ->
            val businessMap = mutableMapOf<String, String>()
            for (doc in businesses) {
                businessMap[doc.id] = doc.getString("name") ?: "Desconocido"
            }

            db.collection("products").get().addOnSuccessListener { products ->
                val productList = products.map { doc ->
                    ProductWithBusiness(
                        businessId = doc.getString("businessId") ?: "",
                        businessName = businessMap[doc.getString("businessId")] ?: "Desconocido",
                        category = doc.getString("category") ?: "",
                        categoryImage = doc.getString("categoryImage") ?: "",
                        description = doc.getString("description") ?: "",
                        discount = doc.getDouble("discount") ?: 0.0,
                        expirationDate = doc.getTimestamp("expirationDate")?.toDate()?.time ?: 0L,
                        id = doc.id,
                        image = doc.getString("image") ?: "",
                        name = doc.getString("name") ?: "",
                        price = doc.getDouble("price") ?: 0.0
                    )
                }

                // Upload Cache from Data Class model to Entity products
                CoroutineScope(Dispatchers.IO).launch {
                    localDb.clearAll()
                    localDb.insertAll(productList.map { it.toEntity() })
                }

                continuation.resume(productList)
            }
        }.addOnFailureListener { continuation.resumeWithException(it) }
    }
    // Get Entity products to Data Class model
    fun getCachedProducts(): Flow<List<ProductWithBusiness>> {
        return localDb.getAllProducts().map { list -> list.map { it.toDomain() } }
    }
```
4. Use NetworkUtils to decide of use cache or call FireStore. Ecah time that we use FireStore, we update the cache data.
```kotlin
fun fetchProducts() {
        viewModelScope.launch {
            val context = getApplication<Application>().applicationContext
            if (NetworkUtils.isConnected(context)) {
                // ONLINE: Download the firestore and reload cache
                val list = repo.fetchAndCacheProducts()
                _products.value = list
            } else {
                // OFFLINE: read data from cache
                repo.getCachedProducts().collect {
                    println("Reading cache data from search products ")
                    _products.value = it
                }
            }
        }
    }
```

As can be seen in the steps implemented above, **the strategy used was Cached on network response**. Since whenever there is a connection, we fetch the data from firebase, and we take the opportunity to update the cache. When the connection fails, we simply use the cache.

#### Firebase automatic Cache
Firebase contains automatic persistence among its features. Therefore, our application for each of the queries contains the Firebase automatic cache. To activate it, it is done in the `MainActivity.kt` as follows:
```kotlin
        super.onCreate(savedInstanceState)
        FirebaseApp.initializeApp(this) // Init Firebase

        // Enable/Disable Cache configs for firestore
        val settings = FirebaseFirestoreSettings.Builder()
            .setPersistenceEnabled(true)
            .setCacheSizeBytes(FirebaseFirestoreSettings.CACHE_SIZE_UNLIMITED)
            .build()
        FirebaseFirestore.getInstance().firestoreSettings = settings
```
If you need more information about this way of handling persistence in cache with Firebase, you can consult it at [Official Firebase documentation on offline capabilities](https://firebase.google.com/docs/database/android/offline-capabilities?hl=es-419)



# Eventual Connectivity Scenarios

### Scenario VC-001: Voice Search without Internet Connection
- **Event description:** The user tries to search for a product using voice input while being offline.  
- **System response:** The system notifies the user that the voice search is unavailable offline and suggests switching to text input.  
- **Possible antipatterns:** Not providing feedback, leading the user to think the feature is broken.  
- **Caching and retrieving strategy:** Cache recent homepage products and apply the text search over those products so the user can still explore something.  
- **Storage type:** Local storage.
- **Stored data type:** Recent homepage products, voice input error logs.

---

### Scenario VC-002: Viewing Restaurant Ratings without Internet
- **Event description:** The user tries to view restaurant ratings but loses connectivity during the request.  
- **System response:** The system shows cached data if available, or displays an offline message with an option to retry.  
- **Possible antipatterns:** App crashes or shows empty screens without explanation.  
- **Caching and retrieving strategy:** Cache last fetched ratings (both overall and weekly) and store timestamps.  
- **Storage type:** Local storage  
- **Stored data type:** Restaurant names, ratings (overall and weekly), last updated time  

---

### Scenario VC-003: Nearby Restaurant Recommendations Offline
- **Event description:** The user opens the app while offline and wants to see nearby restaurant recommendations.  
- **System response:** The app uses the last known location and cached data to recommend restaurants.  
- **Possible antipatterns:** Feature entirely disabled even when cached data could be used.  
- **Caching and retrieving strategy:** Store previous location-based results and use last known GPS data.  
- **Storage type:** Local storage  
- **Stored data type:** Last known coordinates, list of nearby restaurants, distance, ratings  

---

### Scenario VC-004: Login/Register Without Connectivity
- **Event description:** The user tries to log in or register but is offline.  
- **System response:** The app notifies the user that login/registration requires internet and blocks the action.  
- **Possible antipatterns:** Showing infinite loading spinners without error feedback.  
- **Caching and retrieving strategy:** None (authentication must be online). Optionally allow offline session token if previously authenticated.  
- **Storage type:** Secure local storage (e.g., Keychain/Encrypted SharedPrefs)  
- **Stored data type:** Authentication token, session expiration, last login time  

---

### Scenario VC-005: Firestore-based Data Access while Offline
- **Event description:** The user navigates the app without internet, trying to access products and restaurants.  
- **System response:** The app displays the most recently cached data from Firestore if available.  
- **Possible antipatterns:** Not implementing offline persistence, leading to empty views.  
- **Caching and retrieving strategy:** Use Firestore's offline persistence for automatic local caching and syncing once reconnected.  
- **Storage type:** Firestore's local persistence (IndexedDB / SQLite depending on platform)  
- **Stored data type:** Products list, restaurants, logs, user preferences, etc.  

# Eventual Connectivity Diagrams

### CD-001: Voice Search without Internet Connection
![EVC001](https://github.com/user-attachments/assets/883b2cf5-e28c-4cac-92e0-64d095e96511)

---

### CD-002: Viewing Restaurant Ratings without Internet
![EVC002](https://github.com/user-attachments/assets/df9c7931-1d8e-451a-9c73-f2d8c601ce48)

---

### CD-003: Nearby Restaurant Recommendations Offline
![EVC003](https://github.com/user-attachments/assets/6a26a57e-04f7-4484-81c5-286826819e5d)

---

### CD-004: Login/Register Without Connectivity
![EVC004](https://github.com/user-attachments/assets/d325b731-f29f-42fc-bd38-06049139aad8)

---

### CD-005: Firestore-based Data Access while Offline
![EVC005](https://github.com/user-attachments/assets/a5e092d2-31db-40ea-8360-84377067f934)












