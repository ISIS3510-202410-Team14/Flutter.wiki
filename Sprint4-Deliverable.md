# Repositories

- Kotlin repository: [Android-App](https://github.com/ISIS3510-202410-Team14/Kotlin)

- Flutter repository: [Flutter Android App](https://github.com/ISIS3510-202410-Team14/Flutter)

# 1. Value Proposition


# 2. Micro-optimization 

Before starting to design and implement micro-optimizations, it's crucial to first assess the application's current performance across areas like memory management, GPU rendering, and threading. We will employ the profiling tools covered in the course for this evaluation.

To maintain uniformity and consistency in our tests both before and after implementing the micro-optimizations, we will establish a testing routine. This routine will include running the application's most critical functions as well as those that are most likely to affect its performance. It's important to note that all tests were conducted on an actual device to ensure that the starting conditions were as consistent as possible.

#### Test Routine
1. Open the application
2. Register with a new account
3. Log in with the new account
4. Scroll the universites in the home menu
5. Go to the details for one university and display the information of each section
6. Access to the chat of the university and send an opinion
7. Go to the voice search and search for one university
8. Go to the details for one residence and display information of each section
9. Go to the web site for the residence seller
10. Go to the Map View and go to the live location 
11. Go to the profile view, edit the user information and save it
12. Go to the main view and log off

#### Android Device for Kotlin
- Device: Pixel 4 A
- Ram: 2 GB RAM
- Storage: 64 GB
- Processor: Dual-core 1.0 GHz
- OS: Android 9.0

## Kotlin
### Initial Performance Evaluation
#### Threading (Time Profiler)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/bd9a3642-a7fd-4030-83cb-1aa774d854c3)

#### Memory Usage and Allocations
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/dba53e60-a646-47f7-be2c-e0de0c443022)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/e09c18bd-5f6e-4be5-a386-ec3121beb483)

#### GPU Rendering
<img width="327" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/51fc35fa-a3b7-43d0-b10b-3ee45c6fa0c5">
<img width="325" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/a07b700e-5c50-4243-b2a0-a968f3824150">


<img width="334" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/5c309c11-2692-43b8-8fac-d63f59206a12"> 
<img width="329" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/75f6c015-3fcf-43b7-a35d-ab0f405831e8">

<img width="333" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/f8345c97-8230-4606-ac0b-b0eae496a11a"> 
<img width="328" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/2bcd5212-42dd-4b80-a2e7-45919fa3859c">

### Micro-optimization Implementations

### Final Results with the Changes
#### Threading (Time Profiler)
#### Memory Usage and Allocations
#### GPU Rendering
## Flutter

### Initial Performance Evaluation

#### Threading (Time Profiler)

#### Memory Usage and Allocations

#### GPU Rendering

### Micro-optimization Implementations

### Final Results with the Changes

#### Threading (Time Profiler)
#### Memory Usage and Allocations
#### GPU Rendering

# 3. List of Implemented Features 

## Kotlin

### Sprint 2 Features
- **Authentication:** The application implements an authentication system using Firebase Authentication on Android, providing security and convenience for users. This integration guarantees a robust login process adapted to different platforms. By using Firebase Authentication, the app ensures the protection of sensitive user data and simplifies the login flow, thereby improving the overall user experience.

- **Register:** The registration activity allows users to create new accounts in the application. By filling out the form with their name, email address, and password, users can register a personalized account that is uploaded to the Firebase database.

- **Map with Live Location:** The map shows markers for various relevant locations, such as universities and educational centers in different parts of the world. In addition, the map activity incorporates functionalities related to the user's location. By activating the location option, users can see their current position on the map.

- **Microphone - Voice Search:** The voice search activity allows users to search using voice commands instead of manually entering text. By accessing this functionality, users can activate their device's microphone to dictate the search they want to perform.

- **University Information:** This function allows you to enter the details of each university, observing information such as the requirements to apply for the exchange and the possibility of accessing its website.

### Sprint 3 Features
- **Forms:** The forms activity allows students to place comments about the universities they are interested in. With a login, this activity can be accessed by anyone. This feature is combined with caching and local storage, keeping the messages that the user is sending even without internet .

- **Local Storage:** It is possible to save photos on files in any of the platforms. In this way, it is possible to access these no matter how good is internet connection.

- **Multithreading:** It is possible to save photos on files in any of the platforms. In this way, it is possible to access these no matter how good is internet connection.

### Sprint 4 Features
## Flutter

### Sprint 2 Features
- **Login:** Implemented with Firebase Authentication in Flutter, providing secure and convenient user authentication. The feature includes error handling for failed login attempts and feedback on the UI for ongoing login processes.
- **Registration:** Users can create accounts via a form that collects name, email, and password. This data is stored securely in Firebase, and the app handles both successful registrations and errors (such as duplicate emails).
- **Home Page:** The main interface post-login that serves as a dashboard, displaying university information, also equip with a home tab in which the user can access features such as the map, search, and university details accessible to the user.
- **Map:** Utilizes Google Maps Flutter plugin to display interactive maps with markers for universities. Users can see their live location and details about different educational centers.
- **Search:** A search bar that allows users to query university names stored in Firebase. Results are updated in real-time and displayed in a user-friendly list format.
- **University Details:** Shows detailed information fetched from Firebase about each university, such as application requirements and direct links to university websites.
- **Single Firebase Connection:** Streamlines data operations by using a single Firebase instance for both data storage and retrieval, enhancing performance and maintainability.
- **Chatbot:** A conversational UI component that interacts with users, providing answers to frequently asked questions and guidance on using the app, usian the GPT API.
- **Voice Search:** Integrates device microphone capabilities to accept voice input for searches, converting speech to text using speech recognition services.

### Sprint 3 Features
- **Caching User Data:** Stores user profiles locally in Flutter using the SharedPreferences plugin. This allows the app to load user data quickly, even when offline, and sync back to Firebase when online.
- **University Data Caching:** Caches detailed information about universities using local storage mechanisms in Flutter, which helps reduce data usage and improves load times.
- **Favorite Universities Caching:** Allows users to mark universities as favorites, which are then stored locally and can be accessed without an internet connection.
- **Asynchronous Processes:** Utilizes Dart's asynchronous features (like Futures and Streams) to manage data requests, ensuring the UI remains responsive.
- **PDF Document Storage and Upload:** This feature allows users to save PDF documents within the application and automatically uploads them to Firebase when a connection is available. It's designed to ensure document integrity and accessibility regardless of the user's internet connectivity.

### Sprint 4 Features

# 4. Business Questions

### Sprint 2 BQ's
Type 1 - App's Telemetry:
How frequently does our exchange program app experience crashes or slowdowns on the most commonly used student devices? (Santiago Vela)

Type 1 - App's Telemetry:
What is the average response time for the app when users access universities through home, and does it meet the predefined goal of providing a swift and seamless experience? - (Juan Lora)

Type 2 - Direct user experience improvement:
How many times the user has abandoned the exchange program search process before completion? (Completion is clicking on requirements) - (Luis Angel)

Type 2 - Direct user experience improvement:
How many universities has the user favorited within the app, and can we use this information to tailor recommendations or provide personalized updates?(Santiago Bernal)

Type 3 - Features analysis:
Which sections of the main page are the most used by users? (Juan Camilo)

Type 3 - Features analysis
Which specific functionalities related to the University view, such as university requirements, links, etc., are most utilized? (Juan Pacheco)
### Sprint 3 BQ's

Type 1 - App's Telemetry:
How long is the login response time to enter the main screen of the application? (Juan Lora)


Type 2 - Direct user experience improvement:
How many times has each university been favorited by users within the app, and can we use this data to tailor recommendations or provide personalized updates? (Angel Angarita)


Type 2 - Direct user experience improvement:

By analyzing the user's preferred filters and past interactions, can the app provide personalized notifications or reminders about upcoming application deadlines or relevant events for their chosen universities? (Santiago Vela)

Type 1 - App's Telemetry

What is the average daily crash rate of the app as reported by Firebase Crashlytics, and how does this rate compare to our predefined stability target?( Santiago Rodriguez Bernal)

Type 3 - Features analysis
What is the impact on user engagement frequency and retention rates of "Personalized Recommendation" feature compared to the current "Search" functionality ? (Juan Camilo Gonzales)

Type 4 - Benefits from Data:

How can the data collected through the chatbot interactions in the app be leveraged to provide valuable insights, particularly focusing on the most frequently asked questions, to support the internationalization department's objectives? ( Juan Camilo Pacheco)

### Sprint 4 BQ's

# 5. Eventual Connectivity Strategies

# 6. Local Storage

### Kotlin
### Sprint 3
- **University Information:** Within the `DefaultApp` class of the application, a Room database is initialized to manage the local storage of favorited university data. This ensures robust offline access and improved performance. By storing details such as university names, images, and IDs, the app allows users to access and interact with this data even without an internet connection. Changes made to the data, such as updating favorite statuses, are persisted locally, ensuring data integrity and consistency across app sessions. To keep the local data up-to-date with the backend, implementing a synchronization mechanism that aligns the local database with remote updates whenever the device is online could further optimize the user experience. This strategic use of Room as part of the local storage solution significantly contributes to the app’s functionality,

- **Forms and Comments per University:** The code leverages SharedPreferences to implement the strategy of local storage. SharedPreferences is an Android class that allows the persistent storage of primitive data in key-value pairs. In this case, it is used to store messages in the cache when there is no internet connection available to send them to the server. This technique optimizes user experience by ensuring that messages are not lost due to intermittent connectivity issues. Additionally, it improves app reliability and usability by allowing smooth operation even in environments with unreliable internet connections. The use of SharedPreferences is strategically limited to avoid excessive use of device resources, and cached messages are deleted once successfully sent to the server.

### Sprint 4

## Flutter
### Sprint 3
- University Favorites: To support offline access to favorited universities, the app utilizes sqflite, a SQLite plugin for Flutter. This approach offers robust, platform-independent local database storage, allowing structured data storage and retrieval:

The local database stores all text information of all universities, but Favorited Universities essential information such as university names, descriptions, images, and any pertinent details the user might need as the Fact Sheet are stored locally. This data is then available for instant retrieval within the app, enhancing the user experience by providing fast, reliable access to key information, regardless of connectivity status.

- Temporary Local Storage for PDF Documents: To support offline functionality, the app uses the device's local storage capabilities to temporarily store PDF files:
PDF documents are stored in a secure, isolated storage space on the device using Flutter's built-in file system libraries.
Metadata about each document (such as file name, size, and intended Firebase path) is also stored to facilitate efficient management and synchronization.
This local storage solution is essential for managing documents when the app is used in offline modes, ensuring users can work with their files without interruption.

### Sprint 4
# 7. Multithreading

## Kotlin
### Sprint 3
- Authentication/Register: For the authentication and registration functionalities, we decided to use a "thread" that runs these processes in a separate thread from the main UI thread. This is done to avoid blocking the main thread while performing heavier tasks such as authenticating with Firebase.
Thread operation:
Thread Start: When the user clicks the login button, a new Thread is started. This Thread is responsible for authenticating with Firebase.
Executing Authentication: Within the Thread, we call the authentication function with firebase, to log in with the email and password provided by the user. This operation may take some time, especially if the network is slow.
Result Handling: Once the authentication is completed (whether successful or failed), the result is handled in the Thread thread. If authentication is successful, the user is redirected to the main view. If authentication fails, an error message is displayed to the user.

### Sprint 4

## Flutter
### Sprint 3
- Authentication and Registration: To ensure a smooth and responsive user interface, the authentication and registration processes are executed on separate threads:
Using Flutter's asynchronous programming model, these processes are delegated to Dart's isolates (independent workers). This means the main UI thread remains unblocked while potentially time-consuming operations, such as network requests or data encryption for login and registration, are performed. Users experience no lag or freezing, contributing to a fluid, seamless interaction with the app.
- University and User Data Fetching: In a data-centric application like yours, fetching user-specific and university-related data from Firebase can be resource-intensive. To manage this efficiently without impacting user experience:
Asynchronous Data Fetching: The app utilizes Flutter’s powerful asynchronous features, such as Futures, Streams, and asynchronous await patterns. When a user accesses the app, requests to fetch user profiles or university data are sent asynchronously. This allows the main UI thread to remain responsive, letting users interact with other elements of the app while the data is being loaded.
- Background Processing for PDF Management: Handling of PDF files, especially their storage and synchronization, is performed on separate threads:
The saving and loading of PDF documents to and from local storage are executed in background threads, ensuring that these potentially time-consuming operations do not interfere with the user interface.
Similarly, the upload process to Firebase is handled asynchronously in a background thread, which checks for internet connectivity and completes the upload task without affecting the app's responsiveness.

### Sprint 4

# 8. Caching Strategies

## Kotlin
### Sprint 3 
- Authentication Feature: To manage the temporary cache during authentication, the shared preferences structure is used where we store the name, email and password of the user in question to maintain the session in case the internet connection is lost. Additionally, we use a function to verify when the network is available or not, to proceed with saving the data in the cache and also deleting it when the internet connection exists.
- Register Feature: Following the same logic applied with authentication, here we also use the shared preferences structure to save the values of the name, email and password fields of the form that the user sends. As soon as the registration button is pressed, the same function is activated to check the availability of the connection through the ConnectivityManager instance and the check is returned. If this network access capacity does not exist, the information is then saved in the temporary cache and the user is notified that it will be processed for registration as soon as the Internet connection is resumed.
- Sending Form Feature:The caching strategy technique used in the code is known as "Local Caching". In this strategy, messages are temporarily stored on the user's local device when the internet connection is not available. This helps the code by preserving the data the user is trying to send, even in situations of intermittent or no connectivity, thus improving the user experience by not throttling them due to a lack of connection. Additionally, it reduces data loss by ensuring that messages are temporarily cached locally, allowing them to be automatically sent to the server as soon as the connection is reestablished, providing effective management of intermittent connectivity and ensuring a smooth experience for the user.

### Sprint 4

## Flutter
### Sprint 3 

- Authentication Caching: Right after a successful login, user credentials along with session data are cached using SharedPreferences. This local cache acts as a fallback mechanism to authenticate the user on subsequent app starts without needing an immediate network check.
- Registration Caching: For registration, user data is temporarily held in local storage. The app uses a connectivity watcher to detect when the internet becomes available and then promptly syncs this data with Firebase. This ensures the user's registration progresses smoothly as soon as the network is available, optimizing the user experience during intermittent connectivity.

- Caching PDF Documents for Upload: In addition to storing PDFs locally, the app implements a caching strategy to manage uploads effectively:
A local cache is maintained that keeps track of all PDF documents that need to be uploaded.
This cache is regularly checked, and when the device connects to the internet, the documents are uploaded in the order they were saved.
Once a document is successfully uploaded, it is removed from the cache to free up storage and ensure data consistency.

### Sprint 4

# 9. Ethics



