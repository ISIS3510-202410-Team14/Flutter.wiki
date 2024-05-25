# Repositories

- Kotlin repository: [Android-App](https://github.com/ISIS3510-202410-Team14/Kotlin)

- Flutter repository: [Flutter Android App](https://github.com/ISIS3510-202410-Team14/Flutter)

# 1. Value Proposition


# 2. Micro-optimization 

## Kotlin


## Flutter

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

### Sprint 3 Additions
- **Caching User Data:** Stores user profiles locally in Flutter using the SharedPreferences plugin. This allows the app to load user data quickly, even when offline, and sync back to Firebase when online.
- **University Data Caching:** Caches detailed information about universities using local storage mechanisms in Flutter, which helps reduce data usage and improves load times.
- **Favorite Universities Caching:** Allows users to mark universities as favorites, which are then stored locally and can be accessed without an internet connection.
- **Asynchronous Processes:** Utilizes Dart's asynchronous features (like Futures and Streams) to manage data requests, ensuring the UI remains responsive.
- **PDF Document Storage and Upload:** This feature allows users to save PDF documents within the application and automatically uploads them to Firebase when a connection is available. It's designed to ensure document integrity and accessibility regardless of the user's internet connectivity.

### Sprint 4 Features
