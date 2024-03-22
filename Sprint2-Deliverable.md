# Repositories
- Kotlin repository: [Android-App]

- Flutter

- Backend repository [Backend]
# Business Questions

Business Questions A Implementar:

- How frequently does our exchange program app experience crashes or slowdowns on the most commonly used student devices? - Santiago Vela

This question aims to identify and address any technical issues impacting user experience. By understanding the frequency and conditions of crashes or slowdowns, we can prioritize bug fixes and performance improvements. This is crucial for ensuring a smooth and reliable experience for students, fostering trust and satisfaction with our app.

- What is the average response time for the app when users access universities through home, and does it meet the predefined goal of providing a swift and seamless experience? - Juan Lora 

Measuring the average response time helps assess the app's efficiency. The goal is to ensure that the app provides quick access to university information, which is essential for a good user experience. If response times are longer than desired, we might need to optimize our server or app performance to meet our speed goals.

- How many times the user has abandoned the exchange program search process before completion? (Completion is clicking on requirements) - Luis Angel

This metric is vital for understanding user engagement and pinpointing potential issues in the search process. A high abandonment rate could indicate problems with app design, usability, or content. Insights from this data can guide improvements in the app's interface and functionality to enhance user retention and satisfaction.

- How many universities has the user favorited within the app, and can we use this information to tailor recommendations or provide personalized updates? - Santiago Rodriguez

Tracking the number of universities users favor helps understand their preferences. This data can be used to personalize the app experience by providing tailored recommendations and updates, thereby making the app more engaging and useful for the user.

- Which sections of the main page are the most used by users? - Juan Camilo

Knowing which sections of the main page are most popular with users helps in understanding their needs and preferences. This information can guide decisions about which features to enhance or promote more prominently, ultimately improving the overall user experience and app efficiency.

- Which specific functionalities related to the University view, such as university requirements, links, etc., are most utilized? - Pacheco

This question aims to identify the most valued aspects of the University view. Understanding what functionalities (requirements, links, etc.) users engage with the most can help prioritize feature development and improvements, ensuring that the app remains relevant and valuable to the users.



# Analytics Pipeline

# Architectural Design (AD)

<img width="1017" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/9b0f0bfb-f7d2-43f3-ad9b-0361c53b45ad">

Diagrama en proceso....

**Client-server** architecture is fundamental to this application, as it provides a clear separation between the frontend (client) that students use to search and compare exchange programs, and the backend (server) which manages the data of universities and programs. This not only makes the application more scalable and easier to maintain, but it also ensures that students have real-time access to the most up-to-date information without the burden of processing or storing large volumes of data on their devices.

**MVVM** architecture (Model-View-ViewModel) is ideally suited for developing the client side of the application. Within MVVM, the Model represents the exchange programs and university data, the View is the interface where students interact with the application, and the ViewModel acts as a bridge between the Model and View, handling presentation logic. This separation facilitates state management and data presentation, which is crucial for showing students a simple and clear comparison of the exchange program requirements.

**Factory pattern** for the Requirement class is justified by the need to create instances of requirements that can vary greatly between different programs and universities. This factory encapsulates the complexity of instantiating Requirement objects with their specific dependencies and business rules. For example, some programs might require a certain language level or academic credits that others do not. Using a factory allows handling this complexity gracefully, keeping the code clean, modular, and easy to extend.

# List of implemented features

**Context-Aware Functionality:**

The app can feature a context-aware dark mode, which switches the app's theme to dark or light based on the local time of the device. This ensures that late-night browsing is comfortable on the eyes, which is particularly beneficial for students who might be searching for exchange program information during various hours, especially in different time zones.

**Smart Features Functionality:**

Utilizing predictive analytics, the app can analyze a student's browsing history, preferred university choices, and program requirements to suggest personalized exchange opportunities. This machine learning-driven recommendation engine can help students find programs they are more likely to qualify for and be interested in, streamlining the decision-making process.

**User Authentication Functionality:**

For enhanced security and convenience, the app uses Firebase Authentication on Android to seamlessly integrate with Google accounts. For iOS, a secure and unstructured Mongo database is employed to manage user credentials, offering a robust authentication system while catering to the nuances of each platform.

**Functionality Using External Services:**

By connecting to an external API, the app can offer students a 'match predictor' functionality. This service could take into account a student’s academic credentials, language proficiency, and desired destinations, then run it against a database of exchange programs to predict matches with high acceptance probabilities. This not only utilizes powerful backend computation but also offers a valuable tool for students planning their exchange journey.

