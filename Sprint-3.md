# Storages Strategies

The following are the storage strategies proposed for the application

![image](https://github.com/user-attachments/assets/15d35138-b7f2-4555-b111-d4c1cf3d8402)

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

# Eventual Connectivity Diagram

### Scenario VC-001: Voice Search without Internet Connection


### Scenario VC-002: Viewing Restaurant Ratings without Internet


### Scenario VC-003: Nearby Restaurant Recommendations Offline


### Scenario VC-004: Login/Register Without Connectivity


### Scenario VC-005: Firestore-based Data Access while Offline











