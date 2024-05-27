# Repositories

- Kotlin repository: [Android-App](https://github.com/ISIS3510-202410-Team14/Kotlin)
- Kotlin Release: It was sent to the email of the tutors following the instructions.
- Flutter repository: [Flutter Android App](https://github.com/ISIS3510-202410-Team14/Flutter)
- Flutter Release: https://appdistribution.firebase.google.com/testerapps/1:531711512615:android:94bbf82fb035aab749be02/releases/5dlb1vl9t3kmo?utm_source=firebase-console - Also was sent to the email of the tutors.

# 1. Value Proposition

The current internationalization university platform faces significant challenges in providing a seamless user experience and sufficient information for students seeking exchange opportunities. Navigating through numerous tabs and extensive fact sheets is time-consuming and overwhelming, while the interactive map is laggy and not user-friendly. Moreover, the platform lacks cultural insights and real-life experiences from past exchange students, making it difficult for students to make well-informed decisions. Addressing these issues is crucial to enhancing the overall effectiveness and user satisfaction of the internationalization platform.

The application that we developed known as Move On offers a comprehensive solution by integrating several key features designed to streamline and enrich the user experience. User-friendly search tools facilitate a customized search experience, empowering students to tailor their preferences and find the best-fit universities efficiently. The experience forum provides invaluable insights through guides, videos, audio notes, and comments from past exchange students, offering cultural insights and real-life experiences. A robust feedback system encourages a collaborative environment, benefiting both students and universities by fostering continuous improvement.

In addition to these features, the application introduces a seamless document upload function, enabling students to upload essential documents directly through the app with progress tracking and secure storage. This feature supports offline document handling, ensuring that students can continue their application process without interruption. The app also includes a GPT-powered chatbot, providing quick answers to frequently asked questions and personalized recommendations, enhancing user engagement and satisfaction. Voice search capabilities further improve accessibility, allowing students to perform searches using speech-to-text functionality.

Advanced caching strategies ensure offline access to user profiles, university information, and favorite universities, reducing data usage and improving load times. Document caching temporarily stores PDF documents and syncs them to the cloud when connectivity is restored. Multithreading ensures a smooth and responsive user interface by managing data requests and document handling in the background, keeping the main UI thread free from performance bottlenecks. These enhancements collectively transform the platform into a more efficient, informative, and user-friendly tool, making the search for exchange opportunities more efficient, informed, and enjoyable for students.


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

### Flutter

#### Test Routine
1. Open the application
2. Register with a new account
4. Scroll the universites in the home menu
5. Go to the details for one university and display the information of each section
6. Access to the chatbot and send a message
7. Go to the voice search and search for one university
8. Go to the residence view and scroll
9. Enter to residence details
10. Go to document view and upload a doc
11. Remove a document
12. Go to the Map View and go to the live location 
13. Go to the profile view, edit the user information and save it
14. log off

#### Android Device for Flutter

- Device: Pixel 6 API 34
- RAM: 4 GB RAM
- Storage: 8 GB
- Processor: Dual-core 1.2 GHz
- O.S: Android 10.0


## Kotlin
### Initial Performance Evaluation
To analyze the performance of the application, the test routine will be executed repeatedly using various tools such as Time Profiler and Allocations, aiming to evaluate how the application behaves in different environments. Below are some images showing the results of these tests, along with the interpretation and analysis of the findings.

#### Threading (Time Profiler)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/bd9a3642-a7fd-4030-83cb-1aa774d854c3)
For this initial test, we utilized the native Time Profiler tool, which assists in analyzing CPU usage for each thread of the application according to an execution time scale. The image above shows the results obtained for the most critical threads. According to the tool, the main thread has a load of 58% and exhibits the highest peak CPU usage, along with some delays in specific cases that slightly hinder the user experience. It is common for the main thread to bear more load as it manages the views; however, the percentage is not very high, but it would be beneficial to delegate more tasks to other threads and implement more asynchrony to avoid some bottlenecks.

Using the Android Studio profiler, we identified that the application correctly utilizes multithreading and the suspension and resumption of threads with coroutines. Additionally, the CPU usage percentage does not exceed 35% for most of the application's functions, which is a positive aspect. Related to this, the function that exceeds this score and generate the peak of usage is the Map View with the live location.

Finally, after examining the code and the console outputs, it was evident that some slowdowns were also caused by bugs. For instance, when attempting to log in, several restrictions cannot be met in the view, causing a slight delay during this process.

#### Memory Usage and Allocations
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/dba53e60-a646-47f7-be2c-e0de0c443022)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/e09c18bd-5f6e-4be5-a386-ec3121beb483)


The Android Studio profiling tools are instrumental in observing and diagnosing memory usage and efficiency within applications. The following analysis focuses on specific time frames that represent significant memory usage, particularly during interactions that demand higher resource consumption, such as loading detailed views of universities and residences.

The memory usage data shows peaks reaching up to 272 MB, which is substantial but not necessarily problematic, depending on the complexity and functionality of the app. Notably, these peaks occur when the app performs data-intensive operations, such as retrieving and displaying detailed information from the university and residence databases.

**Memory Distribution: Java Heap and Native Memory**

- Java Heap: The Java heap memory usage is stable around 28.2 MB. This component of memory usage is largely influenced by routine operations within the app, involving object creation and manipulation.

- Native Memory: A significant amount of memory usage is attributed to native memory, peaking at 166.3 MB. This suggests that the app relies heavily on native libraries, possibly for image processing or handling complex data structures, which are common in apps dealing with media or extensive datasets.

**Analysis of Memory Peaks and Trends**

The profiling timeline points to specific periods where memory usage spikes:

- Initial Load and Main Activities: Memory usage escalates as the app initializes and loads the main interactive elements, such as the university and housing lists. This is expected as the app fetches, processes, and displays large amounts of data.

- Transition Between Activities: As users navigate between different parts of the app, such as moving from the list of universities to detailed views, there is a noticeable increase in memory usage. This could be due to the loading of high-resolution images and detailed information which are memory intensive.

**Memory Allocations Insights**

- Frequent Allocations: Classes such as byte[] and int[] are frequently allocated, reflecting the app's extensive data handling, possibly related to image processing or temporary data buffers.

- Potential Memory Leaks: The allocation patterns reveal that certain objects, like String and Object[], have higher allocations with fewer deallocations. This could indicate potential memory leaks where objects are not being properly released after use.

#### GPU Rendering
<img width="327" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/51fc35fa-a3b7-43d0-b10b-3ee45c6fa0c5">
<img width="325" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/a07b700e-5c50-4243-b2a0-a968f3824150">


<img width="334" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/5c309c11-2692-43b8-8fac-d63f59206a12"> 
<img width="329" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/75f6c015-3fcf-43b7-a35d-ab0f405831e8">

<img width="328" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/2bcd5212-42dd-4b80-a2e7-45919fa3859c">

#### 1. Login and Registration Screens:

**Overdraw:** These screens exhibit considerable overdraw where multiple layers are painted over each other. The use of solid color backgrounds along with overlaid text inputs contributes to this. Excessive overdraw can be observed particularly around the input fields and buttons, where multiple layers (background, input fields, buttons, and texts) overlap.

**GPU Rendering:** The login and registration forms involve rendering basic UI components, but the gradients and shadows might be putting unnecessary load on GPU rendering. Simplifying these elements could help reduce the workload on the GPU.

#### 2. Main Navigation Screen:

**Overdraw:** The primary navigation screen with icons for different sections (like 'Find your exchange') shows minimal overdraw, which is good. However, care should be taken with the use of transparency and overlapping elements in the UI design to keep this in check.

**GPU Rendering:** Given the simplistic design, the GPU load is expected to be low on this screen. However, animations or transitions between screens should be optimized to avoid spikes in GPU usage.

#### 3. Detail Screens (Universities and Housing):

**Overdraw:** The detailed view of universities and housing options shows images and overlaid texts. If these elements are not properly managed, they can cause significant overdraw, especially when text overlays on images which might have varying opacities.

**GPU Rendering:** Image rendering, especially if high-resolution images are used, can be demanding on the GPU. Efficient image loading and caching mechanisms should be implemented to optimize performance.

#### 4. User Profile:

**Overdraw:** The profile screen with user information and options to edit or upload documents might suffer from overdraw due to multiple text layers and buttons overlapping with the background. Using less layering or merging layers can reduce overdraw.

**GPU Rendering:** Similar to other text-heavy screens, the challenge lies in optimizing text rendering. Keeping font rendering sharp and minimizing the use of custom fonts or heavy text shadows can reduce GPU strain.

## Micro-optimization Implementations

### 1 Micro-optimization:


In the `ResidenceActivity` code, we can focus on the following areas: minimizing work on the main thread, reducing the number of unnecessary Firebase references, and improving listener management. Here are some specific adjustments and improvements you can make:

1. **Reducing Work on the Main Thread**
   - Avoid performing heavy or long-lasting operations on the main thread, such as Firebase queries. You can move some of these operations to a background thread if necessary.

2. **Optimizing Firebase Listener Usage**
   - Use `addListenerForSingleValueEvent` instead of `addValueEventListener` when you only need a one-time data update instead of listening for real-time changes.

3. **Using `let` and Lambda Expressions**
   - Use `let` to make the code cleaner and safer regarding null values.

4. **Avoiding Code Repetition**
   - Reuse code whenever possible to avoid duplication and improve readability.

<img width="1084" alt="Captura de pantalla 2024-05-25 a la(s) 9 14 45 p  m" src="https://github.com/ISIS3510-202410-Team14/Android-Kotlin/assets/74679743/b5a18f81-9034-4cd8-9970-e85e77218f6b">

<img width="1070" alt="Captura de pantalla 2024-05-25 a la(s) 9 15 54 p  m" src="https://github.com/ISIS3510-202410-Team14/Android-Kotlin/assets/74679743/df5b603b-0440-467e-86f5-3e1e29685785">

### Explanations of Improvements:

### Reducing Work on the Main Thread:
- Firebase queries are handled with `addListenerForSingleValueEvent` to retrieve data only once.

### Using `let` and Lambda Expressions:
- `let` is used to load the residence image and set the URL in the `OnClickListener`.

### Avoiding Code Repetition:
- Button setup has been simplified using a `showInfoText` function to display specific information.

### Better Listener Management:
- Initialization and handling of favorites have been moved to specific methods to improve code clarity and organization.

### 2 Micro-optimization:

In the `ProfileActivity` we found code that can be optimized:

1. **Avoiding Repeated References to Firebase**
   Store Firebase references in local variables to avoid repetitive calls.

2. **Using Local Variables**
   Store the current user and their ID in local variables to avoid multiple accesses to Firebase Auth.

3. **Using Lambda Expressions**
   Utilize lambda expressions to avoid repetitions and improve readability.

4. **Optimizing Images with Picasso**
   Reduce the number of calls to Picasso by setting the default image outside the URL check.

<img width="758" alt="Captura de pantalla 2024-05-25 a la(s) 9 37 50 p  m" src="https://github.com/ISIS3510-202410-Team14/Android-Kotlin/assets/74679743/932ba57e-8df3-4bf5-869c-de971c9f4586">

<img width="569" alt="Captura de pantalla 2024-05-25 a la(s) 9 40 32 p  m" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/74679743/15b5b231-81ba-479a-b495-06bbca622c71">

### Explanations of Improvements:

- **Setting Click Listeners in a Separate Method:** To keep `onCreate` clean and organized, button listeners are set up in a separate method (`setupClickListeners`).

- **Using apply for Bundles and Intents:** `apply` is used to initialize the Bundle and Intent more concisely and readable.

- **Using Local Variables:** References to FirebaseAuth and FirebaseDatabase are stored in local variables to avoid multiple calls.

- **Picasso Optimization:** Default image setup in case the image URL is empty or null.

- **Local Functions for Reusability:** A local function `getValueOrFallback` is used to handle null or empty values more efficiently and reusable.

### 3 Micro-optimization:

In the `AdapterChat` we found several micro-optimization strategies that were implemented

1. **Proper ViewHolder Usage**
   The MyViewHolder class is already used correctly, but some improvements can be made.

2. **Avoid Repetitive Use of findViewById**
   Repetitive use of findViewById can be costly. It is recommended to do it only once in the ViewHolder.

3. **Improve Value Assignment in onBindViewHolder**
   Ensure that only the elements that have changed are reassigned.

4. **Use let for Safe Assignments**
   Use let to perform assignments only if the values are not null.

<img width="963" alt="Captura de pantalla 2024-05-25 a la(s) 9 44 30 p  m" src="https://github.com/ISIS3510-202410-Team14/Android-Kotlin/assets/74679743/bc0495be-20c6-410c-893b-55b521597f6e">

### Explanations of Improvements:

**Proper ViewHolder Usage:**

The MyViewHolder class now includes a bind method that encapsulates the logic of value assignment. This improves separation of concerns and readability.

**Avoid Repetitive Use of findViewById:**

References to TextViews are obtained only once in the ViewHolder constructor.

**Improve Value Assignment in onBindViewHolder:**

The logic of value assignment has been moved to the bind method inside the ViewHolder, making onBindViewHolder cleaner and focused only on passing the correct data to the ViewHolder.

**General Optimization:**

The getItemCount function is simplified using an expression instead of a block.

Unnecessary imports such as Intent and Picasso are removed, as they are not used in this specific code.

### 4 Micro-optimization:

In the `ChatActivity2` we found several micro-optimization strategies that were implemented

1. **Object Creation Reduction**
   Avoid repeated creation of objects that can be reused, such as SharedPreferences.Editor.

2. **SharedPreferences Usage**
   SharedPreferences management can be improved to avoid repetitive calls to edit and apply.

3. **Usage of Local Variables**
   Store the results of functions or properties that are used multiple times in local variables to avoid repeated calculations.

4. **Optimization of Send Button Listener**
   Minimize operations within the OnClickListener of the send message button.

5. **Usage of Coroutines**
   Using coroutines for network and database operations can improve performance and code readability.

6. **Optimization of isInternetAvailable Function**
   Reuse the ConnectivityManager object instead of fetching it every time the function is called.

<img width="879" alt="Captura de pantalla 2024-05-25 a la(s) 9 49 51 p  m" src="https://github.com/ISIS3510-202410-Team14/Android-Kotlin/assets/74679743/9ae80582-f753-4f67-87d3-60639639b0e0">

<img width="923" alt="Captura de pantalla 2024-05-25 a la(s) 9 50 21 p  m" src="https://github.com/ISIS3510-202410-Team14/Android-Kotlin/assets/74679743/f4cdacac-7037-40b3-823d-6b5f42857fc3">

<img width="743" alt="Captura de pantalla 2024-05-25 a la(s) 9 50 54 p  m" src="https://github.com/ISIS3510-202410-Team14/Android-Kotlin/assets/74679743/3b1b5f4e-26eb-48d6-912b-936fe2cd8bf1">

### Explanations of Improvements:

**Initialization of ConnectivityManager:**
   connectivityManager is initialized only once in onCreate and reused in isInternetAvailable.

**Usage of Coroutines:**
   Network and database operations are performed on a Dispatchers.IO to avoid blocking the main thread. lifecycleScope is used to safely launch coroutines.

**Optimization of Send Button Listener:**
   Operations within the OnClickListener are minimized, and network operations are handled asynchronously with coroutines.

**SharedPreferences Management:**
   SharedPreferences editing is optimized using apply() instead of commit(), which is more efficient.

### 5 Micro-optimization, Deleting code that is not been used:

The decision to delete unused code in our Kotlin application has been crucial for optimizing its performance and efficiency. During the cleanup process, we removed obsolete and redundant code fragments from various activities, including BúsquedaDeVozActivity, ChatActivity2, EditActivity, ListadoActivity2, MainActivity, and MapActivity. This deletion encompassed not only functional code but also associated imports that were no longer necessary. Additionally, we completely removed the classes UniversityActivity2, UniversityActivity3, and UniversityActivity4 due to the implementation of an adapter that consolidated their functionalities, resulting in a significant reduction of the total codebase.

Eliminating unnecessary code has multiple benefits in terms of performance and CPU usage. First, it reduces the size of the final APK file, which in turn decreases installation time and storage consumption on users' devices. A smaller file size also translates to lower RAM usage, enhancing the application's speed and reducing the likelihood of crashes due to memory shortages.

<img width="729" alt="Captura de pantalla 2024-05-25 a la(s) 7 29 43 p  m" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/74679743/54b9a46e-2567-4b37-aef5-9404a5b378ff">

<img width="592" alt="Captura de pantalla 2024-05-25 a la(s) 7 30 54 p  m" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/74679743/4bcde31b-d436-4c29-bec0-1e9436d9ba5a">

In terms of processing, reducing the amount of code means that the compiler and runtime have fewer instructions to handle. This results in faster compilation times and more efficient code execution, as the CPU does not need to process code paths that are never used. Moreover, cleaning up the codebase makes it easier to identify and optimize critical dependencies, allowing the CPU to focus its resources on executing only the necessary and optimized tasks.

From a maintenance perspective, removing dead code improves code readability and maintainability. Developers can work more efficiently with a clean and organized codebase, reducing the chance of errors and facilitating the implementation of new features. Additionally, cleaner and more concise code is easier to review and audit, enhancing the security and quality of the software.

<img width="749" alt="Captura de pantalla 2024-05-25 a la(s) 7 32 38 p  m" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/74679743/824ea0c2-22c2-40d4-abfe-a0606c63dee8">

<img width="1440" alt="Captura de pantalla 2024-05-25 a la(s) 7 35 22 p  m" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/74679743/a334eab3-d579-41f5-9f5c-3854b734fe52">

<img width="834" alt="Captura de pantalla 2024-05-25 a la(s) 7 36 37 p  m" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/74679743/ef15de3f-5d19-4c1a-ad83-d38b3fe37d70">

Lastly, eliminating redundant and unused code promotes best practices in software development, encouraging a minimalist and efficient approach to programming. This not only optimizes the current application but also sets a strong foundation for future development, ensuring that new features are integrated cleanly and efficiently without adding unnecessary complexity.

### Final Results with the Changes

The following are the results for the proposed test scenario. This section aims to reassess performance and determine the effectiveness of the applied micro-optimizations.

#### Threading (Time Profiler)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69692292/e552e636-6a18-4d65-9fff-d812462d4876)

According to the reevaluation of the application's performance using time profiling, the micro-optimizations applied have resulted in a substantial reduction in CPU usage and improved thread management. Specifically, the peak CPU usage decreased from 58% to 41%, and the overall CPU usage reduced from 35% to 28%. Additionally, the load on the main thread was reduced, indicating enhanced performance. The reduction in the number of active threads from 129 to 105 indicates better thread management and reduced concurrency overhead. The streamlined thread activities and fewer concurrency spikes contribute to a smoother and more responsive application. This analysis supports the conclusion that the micro-optimizations were successful, leading to improved performance metrics and a better overall user experience.

#### Memory Usage and Allocations

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/47d356a4-1418-4c16-a9b2-edda217ae673)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/16af8f31-4766-4bc0-a92c-b88877f7d02b)

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/42e52726-3773-4387-9272-87b8e0bb468c)

After applying micro-optimizations, the overall memory usage of the application shows a significant improvement. The total memory now peaks at approximately 184.8 MB, which is a decrease from the previous peak of 189.2 MB. This reduction suggests that the optimizations have effectively minimized the resources required by the application. Additionally, the Java Heap usage has decreased substantially from about 23 MB to 14.4 MB. This reduction is particularly important as it indicates a more efficient management of Java objects, possibly through better garbage collection strategies or by eliminating unnecessary object retention.

One noticeable change in the memory profile is the smoother transitions between different memory states. Previously, sharp spikes were evident during activity transitions, indicating abrupt changes in memory demand. Now, these transitions appear smoother, suggesting a more controlled and gradual allocation and deallocation of memory resources. This is beneficial for maintaining a stable application performance, especially during user interactions that involve switching between different activities.

However, there is a slight increase in Native memory usage, from 108.5 MB to about 123.6 MB. This increase might be worth investigating further. It could be necessary due to the optimization process itself, perhaps due to more extensive use of native libraries or frameworks that handle certain data or graphical elements more efficiently at the cost of higher native memory consumption.

**Heap Allocations Analysis**

The heap allocations show a more disciplined management of memory post-optimization. The allocation and deallocation patterns across various classes have become more balanced, suggesting that the application is handling object creation and destruction more efficiently. This is evident from the improved ratios of allocations to deallocations, particularly in classes such as String and char[], which previously hinted at potential memory leaks. Now, these show a healthier balance, indicating that memory leak issues might have been addressed.

Furthermore, the allocation details reflect a concerted effort to clean up resources effectively. The presence of classes like NativeAllocationRegistry$CleanerThunk and NativeAllocationRegistry$CleanerRunner in the allocations list points to mechanisms put in place to ensure thorough cleanup of native resources, which could explain the increase in native memory usage. These classes are typically involved in the cleanup of native code resources, ensuring that memory is not left allocated after it is no longer needed.

**Conclusion**
The optimizations have clearly had a positive impact on the memory management of the application. The reduction in Java Heap usage and the smoother memory usage profile are indicative of successful optimization efforts. However, the increase in Native memory usage should be monitored to ensure it does not lead to inefficiencies or potential new memory issues.

#### GPU Rendering
<img width="350" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/eb94cc88-f131-46e5-8f4e-f24bc832cd87">
<img width="350" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/f55c2714-4ccc-4329-8f9b-f2f3e1653fc9">

<img width="360" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/515c4e55-537a-4ad4-b21e-f902a91e171c">
<img width="349" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/f3e14d17-9a90-43e9-b899-44147e28467a">

<img width="353" alt="image" src="https://github.com/ISIS3510-202410-Team14/Flutter/assets/69637252/2085092c-688f-45ea-b3cc-f7abbf8bbf09">

Following the implementation of micro-optimization strategies in your app, the updated screenshots reflect significant improvements in both GPU rendering and overdraw issues. Here’s an analysis highlighting these enhancements:

#### GPU Rendering and Overdraw Optimization:

**Reduction in Overdraw:**

**Login and Registration Screens:** The previous versions of these screens showed significant overdraw, where elements such as background colors and overlays were redundantly rendered. With the optimizations, the visuals indicate a reduced level of overdraw. This is evident from the cleaner layering and more efficient use of background and overlay elements, which minimizes the rendering workload on the GPU.

**Detailed Views:** In the detailed views of universities and housing options, the overdraw has been notably decreased. The images and text overlays are now optimized to prevent unnecessary layer stacking, reducing the strain on the GPU and improving the performance on lower-end devices.

#### Enhanced GPU Rendering Performance:

**Main Interface and Navigation:** The main interface, including the navigation between different sections (like finding exchanges or housing), shows a smoother rendering experience. The optimizations seem to have streamlined the transitions and animations, making the user interactions more fluid.

**Image Loading and Display:** The rendering of images, particularly in the detailed view sections, has been optimized. This is likely due to improved image handling techniques such as better image compression and optimized loading processes, which help in reducing the memory footprint and GPU load.

**Conclusion**

The micro-optimizations implemented in our app have effectively addressed critical performance issues related to GPU rendering and overdraw. These enhancements help in delivering a more polished and performance-efficient application. 
## Flutter

### Initial Performance Evaluation
This report presents a comprehensive analysis of the Move On app, focusing on its performance, memory management, and rendering efficiency. The objective is to identify potential bottlenecks and optimize the app to ensure a smooth and responsive user experience. Through detailed testing and profiling, we will evaluate key aspects such as GPU rendering, memory usage, and asynchronous operations. This analysis aims to provide actionable insights and recommendations for improving the app's overall performance and stability, ultimately enhancing the user experience.

**Analysis for Sign-In View:**
#### GPU Rendering

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/42965795-b73f-430f-a3c4-78a6d69105c1)

The GPU rendering time analysis for the Sign-In view in the Move On app indicates several layers contributing to the overall rendering time, with varying levels of impact. The most significant contributor is Layer 23, which has a rendering time of 9.1 ms, accounting for 27.81% of the total rendering time. This suggests that this layer involves complex operations or heavy visual elements that require optimization to enhance performance.
Other notable layers include Layer 19 and Layer 17, each with a rendering time of 6.1 ms, contributing 18.67% and 18.46% respectively. These layers, while less impactful than Layer 23, still represent substantial portions of the rendering workload. Optimizing these layers can lead to improved overall performance, particularly by reducing the complexity of the visual elements or optimizing the drawing operations.
The remaining layers, such as Layer 32 (2.9 ms, 8.71%), Layer 25 (2.7 ms, 8.16%), Layer 41 (2.5 ms, 7.52%), Layer 34 (2.4 ms, 7.49%), and Layer 15 (1.1 ms, 3.20%), contribute less individually but collectively add up to a significant portion of the rendering time. These layers, while individually less impactful, should also be reviewed for potential optimizations. Reducing the rendering times across these layers can cumulatively enhance the performance of the Sign-In view, leading to a smoother and more responsive user experience.
Overall, the analysis indicates that while the Sign-In view is moderately optimized, there is room for improvement. Focusing on the high-impact layers, such as Layer 23, and addressing inefficiencies in the other contributing layers will help achieve a more efficient rendering process, ultimately improving the app's responsiveness and performance during the Sign-In operation.

**Overdrawing:**

It is important to note that the analysis shows no evidence of overdraw in the Sign-In view. Each pixel is drawn only once, ensuring efficient use of GPU resources. This absence of overdraw contributes to the overall rendering efficiency, as the GPU is not burdened with redundant drawing operations. By maintaining this efficient rendering process and further optimizing the significant layers, the app can achieve a smoother and more responsive user experience during the Sign-In operation.


**Analysis for Sign-Up View:**

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/ebfb3fba-8f9b-4a09-b564-fe1bf4ad7d92)

#### GPU Rendering
The GPU rendering time analysis for the Sign-Up view in the Move On app highlights several layers that contribute to the overall rendering performance. The most significant layer is Layer 192, which has a rendering time of 6.7 ms, accounting for 17.67% of the total rendering time. This indicates that this layer plays a critical role in the rendering process, potentially involving complex visual elements or operations that need optimization to improve performance.
Other notable layers include Layer 283 and Layer 202, with rendering times of 6.3 ms (16.56%) and 4.1 ms (10.87%) respectively. These layers, while less impactful than Layer 192, still represent substantial portions of the rendering workload. Optimizing these layers by simplifying visual elements or enhancing the efficiency of their drawing operations can lead to improved overall performance.
The remaining layers, such as Layer 195 (3.9 ms, 10.61%), Layer 193 (3.5 ms, 9.25%), and Layer 97 (3.5 ms, 9.13%), contribute less individually but collectively add up to a considerable portion of the rendering time. Additionally, layers like Layer 88 (3.2 ms, 8.51%), Layer 194 (2.7 ms, 7.11%), Layer 79 (2.7 ms, 7.06%), and Layer 218 (1.2 ms, 3.29%) also contribute to the overall performance. These layers, while individually less impactful, should also be reviewed for potential optimizations. Reducing rendering times across these layers can cumulatively enhance the performance of the Sign-Up view, leading to a smoother and more responsive user experience.
Overall, the analysis shows that while the Sign-Up view is relatively optimized, there is still room for improvement. Focusing on the high-impact layers and addressing inefficiencies in the other contributing layers will help achieve a more efficient rendering process, ultimately improving the app's responsiveness and performance during the Sign-Up operation. Importantly, the analysis indicates that there is no evidence of overdraw in this view, ensuring efficient use of GPU resources.

**Overdrawing:**

It is important to note that the analysis shows no evidence of overdraw in the Sign-In view. Each pixel is drawn only once, ensuring efficient use of GPU resources. This absence of overdraw contributes to the overall rendering efficiency, as the GPU is not burdened with redundant drawing operations. By maintaining this efficient rendering process and further optimizing the significant layers, the app can achieve a smoother and more responsive user experience during the Sign-In operation.

**Analysis for Home View:**

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/c18d87cb-edbb-47dc-8639-793175b2423b)

#### GPU Rendering

The GPU rendering time analysis for the Home view in the Move On app highlights several layers contributing to the overall rendering performance. The most significant layer is Layer 3880, with a rendering time of 5.8 ms, accounting for 12.56% of the total rendering time. This suggests that this layer involves complex visual elements or operations that need optimization to improve performance.
Other notable layers include Layer 3878 and Layer 3866, each with rendering times of 3.8 ms, contributing 9.59% and 9.52% respectively. These layers, while less impactful than Layer 3880, still represent substantial portions of the rendering workload. Optimizing these layers by simplifying visual elements or enhancing the efficiency of their drawing operations can lead to improved overall performance.
The remaining layers, such as Layer 3884 (3.8 ms, 9.48%), Layer 3854 (3.4 ms, 8.41%), and Layer 3882 (3.2 ms, 8.07%), contribute less individually but collectively add up to a considerable portion of the rendering time. Additionally, layers like Layer 3864 (3.0 ms, 6.94%), Layer 3926 (2.8 ms, 6.94%), Layer 3868 (2.7 ms, 6.83%), and Layer 3925 (2.7 ms, 6.59%) also contribute to the overall performance. These layers, while individually less impactful, should also be reviewed for potential optimizations. Reducing rendering times across these layers can cumulatively enhance the performance of the Home view, leading to a smoother and more responsive user experience.

Overall, the analysis shows that while the Home view is moderately optimized, there is still room for improvement. Focusing on the high-impact layers and addressing inefficiencies in the other contributing layers will help achieve a more efficient rendering process, ultimately improving the app's responsiveness and performance during the Home view operation. Importantly, the analysis indicates that there is no evidence of overdraw in this view, ensuring efficient use of GPU resources.

**Overdrawing:**

There is moderate overdrawing as we paint some blank pixels more than once as show in the images

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/f674a957-4c8d-4377-92d2-4dfa4a608599)

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/e8f17cae-b231-4894-8933-606744738c2d)

**University Detail Analysis**

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/ef4d39b4-a8a3-495b-9939-2637982c7832)

#### GPU Rendering Time

The GPU rendering time analysis for the University Detail view in the Move On app identifies several layers contributing to the rendering performance. The most significant layer is Layer 4061, which has a rendering time of 7.2 ms, accounting for 25.57% of the total rendering time. This substantial impact suggests that this layer involves complex visual elements or operations, which may require optimization to enhance the overall performance of the view.
Other notable layers include Layer 4065 and Layer 4063, with rendering times of 5.4 ms (18.95%) and 4.9 ms (17.33%), respectively. These layers, while less impactful than Layer 4061, still represent significant portions of the rendering workload. Optimizing these layers by reducing the complexity of the visual elements or improving the efficiency of their drawing operations can lead to noticeable performance improvements in the University Detail view.
Additional layers, such as Layer 4067 (3.9 ms, 13.94%), Layer 4068 (2.8 ms, 9.99%), Layer 4057 (1.3 ms, 4.56%), and Layer 4053 (0.6 ms, 2.22%), contribute less individually but collectively add up to a considerable portion of the rendering time. These layers, while having a lower individual impact, should also be reviewed for potential optimizations. By reducing rendering times across these layers, the overall performance of the University Detail view can be enhanced, leading to a smoother and more responsive user experience.

Overall, the analysis indicates that the University Detail view has several layers with moderate to high impact on the rendering performance. By focusing on optimizing the high-impact layers and addressing inefficiencies in the lower-impact layers, the app can achieve a more efficient rendering process, ultimately improving responsiveness and performance during the University Detail view operation. Additionally, it is important to note that there is no evidence of overdraw in this view, ensuring efficient use of GPU resources.

**Overdrawing:**

There is no visible overdraw in the University Detail view. Each pixel is rendered only once, which ensures efficient use of GPU resources and contributes to the overall rendering efficiency. This absence of overdraw, combined with targeted optimizations of the high-impact layers, will help achieve a smoother and more responsive user experience during the University Detail view operation.

**University Requirements View Analysis**
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/1e530fd1-3d02-498c-b08b-29637bf6b3e1)

#### GPU Rendering Time

The GPU rendering time analysis for the University Requirements view in the Move On app highlights several layers that contribute to the rendering performance. The most significant layer is Layer 4061, with a rendering time of 7.2 ms, accounting for 25.57% of the total rendering time. This substantial impact suggests that this layer involves complex visual elements or operations, which may require optimization to enhance the overall performance of the view.

Other notable layers include Layer 4065 and Layer 4063, with rendering times of 5.4 ms (18.95%) and 4.9 ms (17.33%), respectively. These layers, while less impactful than Layer 4061, still represent significant portions of the rendering workload. Optimizing these layers by reducing the complexity of the visual elements or improving the efficiency of their drawing operations can lead to noticeable performance improvements in the University Requirements view.
Additional layers, such as Layer 4067 (3.9 ms, 13.94%), Layer 4069 (2.8 ms, 9.99%), Layer 4068 (2.1 ms, 7.44%), Layer 4057 (1.3 ms, 4.56%), and Layer 4053 (0.6 ms, 2.22%), contribute less individually but collectively add up to a considerable portion of the rendering time. These layers, while having a lower individual impact, should also be reviewed for potential optimizations. By reducing rendering times across these layers, the overall performance of the University Requirements view can be enhanced, leading to a smoother and more responsive user experience.
Overall, the analysis indicates that the University Requirements view has several layers with moderate to high impact on the rendering performance. By focusing on optimizing the high-impact layers and addressing inefficiencies in the lower-impact layers, the app can achieve a more efficient rendering process, ultimately improving responsiveness and performance during the University Requirements view operation. Importantly, the analysis shows no visible overdraw in this view, ensuring efficient use of GPU resources.

**Overdrawing:**

There is no overdrawing present on this view

**University Search View Analysis:**
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/a8d03d8e-68ef-4604-b968-87371ff44307)

#### GPU Rendering Time

The GPU rendering time analysis for the University Search view in the Move On app reveals several key layers contributing to the overall rendering performance. The most significant layer is Layer 6414, with a rendering time of 6.1 ms, accounting for 12.67% of the total rendering time. This indicates that this layer involves complex operations or visual elements that require optimization to improve performance. Addressing the inefficiencies in this layer can significantly enhance the rendering efficiency of the University Search view.
Other notable layers include Layer 6143 and Layer 6486, with rendering times of 5.3 ms (10.96%) and 5.2 ms (10.88%), respectively. These layers also represent substantial portions of the rendering workload. Optimizing these layers by simplifying the visual elements or improving the efficiency of their drawing operations can lead to noticeable performance improvements. Additionally, Layer 6420 and Layer 6412 contribute 4.8 ms (8.24%) and 3.7 ms (7.73%), respectively, to the rendering time, highlighting the need for further optimization in these areas.
The remaining layers, such as Layer 6142 (3.6 ms, 7.44%) and Layer 6418 (3.1 ms, 6.72%), contribute less individually but collectively add up to a significant portion of the rendering time. These layers, while having a lower individual impact, should also be reviewed for potential optimizations. By reducing rendering times across these layers, the overall performance of the University Search view can be enhanced, leading to a smoother and more responsive user experience. Importantly, the analysis shows no visible overdraw in this view, ensuring efficient use of GPU resources and contributing to an overall optimized rendering process.

**ChatBot View Analysis:**
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/f0498a63-50a8-4d7b-b160-3a80cdfa07eb)

#### GPU Rendering Time

The GPU rendering time analysis for the Chatbot view in the Move On app indicates several key layers contributing to the overall rendering performance. The most significant layer is Layer 7081, with a rendering time of 3.6 ms, accounting for 15.93% of the total rendering time. This suggests that this layer involves critical visual elements or operations that require optimization to enhance performance. Addressing inefficiencies in this layer can lead to significant improvements in the rendering efficiency of the Chatbot view.
Other notable layers include Layer 7111 and Layer 7083, with rendering times of 2.6 ms (13.89%) and 2.2 ms (11.65%), respectively. These layers, while less impactful than Layer 7081, still represent substantial portions of the rendering workload. Optimizing these layers by simplifying visual elements or enhancing the efficiency of their drawing operations can result in noticeable performance gains. Additionally, layers such as Layer 7189 (2.2 ms, 11.43%) and Layer 7186 (2.1 ms, 11.15%) further contribute to the rendering time, highlighting areas for potential optimization.
The FPS (frames per second) graph indicates significant variability in the frame times, with several frames exceeding the 16.67 ms mark, which corresponds to the ideal 60 FPS target. The average frame rate is 23 FPS, which is well below the optimal level for smooth performance. The presence of numerous frames marked in red indicates instances of jank, where frames take longer than 16.67 ms to render, resulting in noticeable lag and stuttering in the user interface. High shader compilation times further exacerbate the performance issues, leading to delays in rendering complex visual effects.
Overall, the analysis shows that while the Chatbot view has some optimization, there is still considerable room for improvement. By focusing on optimizing the high-impact layers and addressing the causes of jank and slow frames, the app can achieve a more efficient rendering process. This will lead to improved FPS and a smoother, more responsive user experience during the Chatbot view operation. Importantly, the analysis shows no visible overdraw in this view, ensuring efficient use of GPU resources.

**Upload Documents View:**
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/5de3e8b4-372e-4016-b1a4-0b58bfa5c458)

The GPU rendering time analysis for the Documents view in the Move On app indicates a few key layers that significantly impact the overall rendering performance. The most significant layer is Layer 7214, with a rendering time of 4.1 ms, accounting for a substantial 48.71% of the total rendering time. This layer's high impact suggests that it involves complex visual elements or operations, which require optimization to improve the overall performance of the Documents view.
Other notable layers include Layer 7169 and Layer 7171, with rendering times of 2.3 ms (27.29%) and 2.0 ms (23.07%), respectively. These layers, while less impactful than Layer 7214, still represent significant portions of the rendering workload. Optimizing these layers by simplifying the visual elements or improving the efficiency of their drawing operations can lead to noticeable performance improvements in the Documents view. Addressing inefficiencies in these layers will contribute to a smoother and more responsive user experience.

The FPS (frames per second) graph shows variability in frame times, with several frames exceeding the 16.67 ms mark, corresponding to the ideal 60 FPS target. The average frame rate is 23 FPS, which is below the optimal level for smooth performance. The presence of numerous frames marked in red indicates instances of jank, where frames take longer than 16.67 ms to render, resulting in noticeable lag and stuttering in the user interface. High shader compilation times further contribute to the performance issues, leading to delays in rendering complex visual effects. Optimizing the high-impact layers and addressing the causes of jank and slow frames will help achieve a more efficient rendering process, ultimately improving the Documents view's responsiveness and performance. Importantly, the analysis shows no visible overdraw in this view, ensuring efficient use of GPU resources.

**Overdrawing:**

There is no overdrawing as there are few layers as its visible on the depicted picture

**Map View Analysis:**
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/f5f445fc-9b29-48a8-b7c8-e48dbf90664c)

#### GPU Rendering time

The GPU rendering time analysis for the Map view in the Move On app reveals a few critical layers significantly impacting the overall rendering performance. The most substantial layer is Layer 7324, with a rendering time of 3.2 ms, accounting for 55.79% of the total rendering time. This high impact suggests that this layer involves complex visual elements or operations, which require optimization to enhance the performance of the Map view.
Other notable layers include Layer 7317 and Layer 7321, with rendering times of 1.4 ms (25.13%) and 1.1 ms (19.89%), respectively. These layers, while less impactful than Layer 7324, still represent significant portions of the rendering workload. Optimizing these layers by simplifying the visual elements or improving the efficiency of their drawing operations can result in noticeable performance gains. Addressing inefficiencies in these layers will contribute to a smoother and more responsive user experience.
The FPS (frames per second) graph shows variability in frame times, with several frames exceeding the 16.67 ms mark, which corresponds to the ideal 60 FPS target. The average frame rate is 23 FPS, which is below the optimal level for smooth performance. The presence of frames marked in red indicates instances of jank, where frames take longer than 16.67 ms to render, resulting in noticeable lag and stuttering in the user interface. High shader compilation times further contribute to the performance issues, leading to delays in rendering complex visual effects. Optimizing the high-impact layers and addressing the causes of jank and slow frames will help achieve a more efficient rendering process, ultimately improving the Map view's responsiveness and performance. Importantly, the analysis shows no visible overdraw in this view, ensuring efficient use of GPU resources.

**Profile View Analysis:**
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/b019ac12-6b63-4454-a4e0-2e2ba4c11b7f)

#### GPU Rendering Time
The GPU rendering time analysis for the Profile view in the Move On app identifies several layers that significantly impact the overall rendering performance. The most substantial layer is Layer 9465, with a rendering time of 5.4 ms, accounting for 34.66% of the total rendering time. This layer's high impact suggests that it involves complex visual elements or operations, which require optimization to enhance the performance of the Profile view.
Other notable layers include Layer 9473 and Layer 9471, with rendering times of 3.5 ms (22.66%) and 2.3 ms (14.71%), respectively. These layers, while less impactful than Layer 9465, still represent significant portions of the rendering workload. Optimizing these layers by simplifying the visual elements or improving the efficiency of their drawing operations can result in noticeable performance gains. Addressing inefficiencies in these layers will contribute to a smoother and more responsive user experience.
Additional layers such as Layer 9472 (2.2 ms, 14.33%) and Layer 9469 (2.1 ms, 13.78%) also contribute to the rendering time. Although these layers have a lower individual impact, they collectively add up to a considerable portion of the rendering time. By reducing rendering times across these layers, the overall performance of the Profile view can be enhanced. The FPS (frames per second) graph shows variability in frame times, with several frames marked in red, indicating instances of jank where frames take longer than 16.67 ms to render, resulting in noticeable lag and stuttering. Optimizing the high-impact layers and addressing the causes of jank will help achieve a more efficient rendering process, ultimately improving the Profile view's responsiveness and performance. Importantly, the analysis shows no visible overdraw in this view, ensuring efficient use of GPU resources.

**Residence View Analysis:**

![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/d2193471-1059-4710-8dde-e242eed2200e)

#### GPU Rendering Time:

The GPU rendering time analysis for the Residence view in the Move On app highlights several layers that significantly impact the overall rendering performance. The most substantial layer is Layer 10729, with a rendering time of 3.5 ms, accounting for 34.67% of the total rendering time. This layer's high impact suggests that it involves complex visual elements or operations, which require optimization to enhance the performance of the Residence view.
Other notable layers include Layer 10730 and Layer 10715, with rendering times of 2.2 ms (21.68%) and 2.0 ms (20.08%), respectively. These layers, while less impactful than Layer 10729, still represent significant portions of the rendering workload. Optimizing these layers by simplifying the visual elements or improving the efficiency of their drawing operations can result in noticeable performance gains. Addressing inefficiencies in these layers will contribute to a smoother and more responsive user experience.
Additional layers such as Layer 10717 (1.5 ms, 15.02%) and Layer 10726 (0.9 ms, 8.64%) also contribute to the rendering time. Although these layers have a lower individual impact, they collectively add up to a considerable portion of the rendering time. By reducing rendering times across these layers, the overall performance of the Residence view can be enhanced. The FPS (frames per second) graph shows variability in frame times, with several frames marked in red, indicating instances of jank where frames take longer than 16.67 ms to render, resulting in noticeable lag and stuttering. Optimizing the high-impact layers and addressing the causes of jank will help achieve a more efficient rendering process, ultimately improving the Residence view's responsiveness and performance. 

**Overdrawing:**
There are many blank layers that are being overdrawn on this screen

### Memory Management Through the app
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/9e7fde2f-657c-4d55-8e53-2965ebfa3c12)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/b9cc9387-fac0-41de-9e66-c574565d9ede)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/8eda93a3-e739-4a4b-a788-2f6e26e2e664)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/12200096-f830-4890-992d-5a52f62b9699)
![image](https://github.com/ISIS3510-202410-Team14/Flutter/assets/88688136/433b976f-8a72-4878-bf9e-585c174cd909)

The memory management analysis demonstrates excellent memory management capabilities. The memory usage graphs consistently show stable and efficient memory allocation, with no significant spikes or erratic behavior. The blue circles representing automatic garbage collection (GC) events and the purple triangles for manual GC events are regularly spaced, indicating a well-functioning GC system that efficiently reclaims unused memory and prevents memory leaks.

Throughout the analysis period, the Resident Set Size (RSS) remains stable, suggesting that the app maintains a balanced and efficient memory footprint. The absence of significant memory spikes or drops further reinforces the idea that the app handles memory allocation and deallocation smoothly. This stability in memory usage is critical for ensuring the app's performance and reliability, particularly during intensive operations or prolonged usage.

The regular occurrence of GC events, both automatic and manual, is a strong indicator of the app's proactive approach to memory management. The automatic GC events ensure that the app can reclaim memory as needed, preventing the accumulation of unused objects that could lead to memory bloat. The manual GC events, likely triggered by the developers during specific operations, help maintain optimal memory usage and contribute to the app's overall efficiency.

In conclusion, the Move On app exhibits exceptional memory management, as evidenced by the absence of memory leaks and the consistent presence of garbage collection events. This efficient memory handling ensures that the app remains responsive and performs well under various usage scenarios. By maintaining a stable memory footprint and proactively managing memory allocation, the app delivers a smooth and reliable user experience, highlighting the effectiveness of its memory management strategies.


### Micro-optimization Implementations

In the development of our Flutter application, we have implemented a series of micro-optimizations that have resulted in significant improvements in code performance and efficiency. These optimizations focus on resource management, user interface, and data handling.

#### Image Service Optimization
![WhatsApp Image 2024-05-26 at 23 17 17_b7a6cab6](https://github.com/ISIS3510-202410-Team14/Flutter/assets/78224632/38e1ea60-1234-4490-aab1-798dbdfe4ecc)

In our image management service, we've optimized the handling of image downloads and storage to reduce the load on the main thread and enhance image caching:

- Image Caching: We implemented a dictionary to cache already downloaded images, reducing unnecessary HTTP requests and improving image loading speed in the application.

- Asynchronous Download and Storage: Network operations are performed on a thread different from the main one, avoiding interruptions in the user interface and enhancing the user experience.

#### University Search Improvement
![WhatsApp Image 2024-05-26 at 23 19 23_d8fde38b](https://github.com/ISIS3510-202410-Team14/Flutter/assets/78224632/f10d51fa-6010-4bfb-ac61-e31cf5e1bd38)

We have optimized the search function to avoid unnecessary processing and improve response to user queries:

- Input Validation: Before performing a search, we validate that the input field is not empty, preventing unnecessary executions of the search algorithm.

- Efficient Filtering: We use modern filtering techniques to ensure that only relevant entries are processed, thus improving response time.

#### Favorites Management with SharedPreferences
![WhatsApp Image 2024-05-26 at 23 20 22_05834799](https://github.com/ISIS3510-202410-Team14/Flutter/assets/78224632/16fd7696-4143-436b-989a-c2b967b9aa2a)
For managing favorite universities, we have implemented significant improvements to ensure efficient and secure data management:

- Duplicate Detection: Before adding a university to favorites, we check if it already exists, avoiding duplicates and optimizing storage space use.

- Efficient Serialization: University objects are serialized into JSON for storage, simplifying the process of retrieving and managing these objects.

#### Code and Unused File Cleanup

We have conducted an extensive cleanup of the code and removed unused files, resulting in a lighter and more manageable codebase:

- Dead Code Removal: Lines of code and files that did not contribute functionality to the project were eliminated, thus reducing code size and improving compilation times.

- Optimization of Imports: Unnecessary imports were reviewed and removed, ensuring that only those necessary for the application's functionality are maintained.

These micro-optimizations have not only improved the performance of the application but also contributed to a more sustainable and efficient codebase, facilitating maintenance and future scalability of the project.

# 3. List of Implemented Features 

## Kotlin

### Sprint 2 Features
- **Authentication:** The application implements an authentication system using Firebase Authentication on Android, providing security and convenience for users. This integration guarantees a robust login process adapted to different platforms. By using Firebase Authentication, the app ensures the protection of sensitive user data and simplifies the login flow, thereby improving the overall user experience.

- **Register:** The registration activity allows users to create new accounts in the application. By filling out the form with their name, email address, and password, users can register a personalized account that is uploaded to the Firebase database.

- **Map with Live Location:** The map shows markers for various relevant locations, such as universities and educational centers in different parts of the world. In addition, the map activity incorporates functionalities related to the user's location. By activating the location option, users can see their current position on the map.

- **Microphone - Voice Search:** The voice search activity allows users to search using voice commands instead of manually entering text. By accessing this functionality, users can activate their device's microphone to dictate the search they want to perform.

- **University Information:** This function allows you to enter the details of each university, observing information such as the requirements to apply for the exchange and the possibility of accessing its website.

### Sprint 3 Features
- **University Review:** The forms/opinion activity allows students to place comments about the universities they are interested in. With a login, this activity can be accessed by anyone. This feature is combined with caching and local storage, keeping the messages that the user is sending even without internet .

- **User Favorites:** For the information related to universities, a favorites feature was implemented. This feature allows users to mark a university as a favorite, which saves all related information locally. This way, users can access this information at any time, even without an internet connection.

- **Multithreading:** A thread was added to the authentication and registration activities to prevent the main thread from being blocked while verifying user information with Firebase and loading new data into the database. This keeps the application fast and responsive, informing the user of the loading process at all times with a loading icon.

### Sprint 4 Features
- **Residence/Housing Information:** This functionality allows you to browse the various student housing options, enter the details of each one, and view their general description, services offered, price, location, and distance from the university. It also provides access to the official website to start the process if the student is interested in renting it.
- **User Profile:** This functionality allows the registered user to enter more personal information, including their field of study, the university they are currently attending, the university they aspire to for the exchange, the languages they speak, and a profile photo.
- **Document Upload:** This functionality allows the user to access the files on their phone and upload them to the application, making it easier to send these documents according to the requirements of the university they are interested in for the exchange.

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
- **Residence/Housing Information:** This functionality allows you to browse the various student housing options, enter the details of each one, and view their general description, services offered, price, location, and distance from the university. It also provides access to the official website to start the process if the student is interested in renting it.
- **User Profile:** This functionality allows the registered user to enter more personal information, including their field of study, the university they are currently attending, the university they aspire to for the exchange, the languages they speak, and a profile photo.
- **Document Upload:** This functionality allows the user to access the files on their phone and upload them to the application, making it easier to send these documents according to the requirements of the university they are interested in for the exchange.

# 4. Business Questions

### Sprint 2 BQ's
Type 1 - App's Telemetry: How frequently does our exchange program app experience crashes or slowdowns on the most commonly used student devices? (Santiago Vela)

Type 1 - App's Telemetry: What is the average response time for the app when users access universities through home, and does it meet the predefined goal of providing a swift and seamless experience? - (Juan Lora)

Type 2 - Direct user experience improvement: How many times the user has abandoned the exchange program search process before completion? (Completion is clicking on requirements) - (Luis Angel)

Type 2 - Direct user experience improvement: How many universities has the user favorited within the app, and can we use this information to tailor recommendations or provide personalized updates?(Santiago Bernal)

Type 3 - Features analysis: Which sections of the main page are the most used by users? (Juan Camilo)

Type 3 - Features analysis: Which specific functionalities related to the University view, such as university requirements, links, etc., are most utilized? (Juan Pacheco)

### Sprint 3 BQ's

Type 1 - App's Telemetry: How long is the login response time to enter the main screen of the application? (Juan Lora)

Type 2 - Direct user experience improvement: How many times has each university been favorited by users within the app, and can we use this data to tailor recommendations or provide personalized updates? (Angel Angarita)

Type 2 - Direct user experience improvement: By analyzing the user's preferred filters and past interactions, can the app provide personalized notifications or reminders about upcoming application deadlines or relevant events for their chosen universities? (Santiago Vela)

Type 1 - App's Telemetry: What is the average daily crash rate of the app as reported by Firebase Crashlytics, and how does this rate compare to our predefined stability target? (Santiago Rodriguez Bernal)

Type 3 - Features analysis: What is the impact on user engagement frequency and retention rates of "Personalized Recommendation" feature compared to the current "Search" functionality? (Juan Camilo Gonzales)

Type 4 - Benefits from Data: How can the data collected through the chatbot interactions in the app be leveraged to provide valuable insights, particularly focusing on the most frequently asked questions, to support the internationalization department's objectives? (Juan Camilo Pacheco)

### Sprint 4 BQ's

Type 3 - Features analysis: How often do users update their profile information, and what specific sections of the profile are updated most frequently? (Angel Angarita)

Type 4 - Benefits from Data: Which universities have the highest number of positive interactions (favorites, positive comments), and how can we use this information to recommend nearby residences? (Juan Lora)

Type 5 - Direct user experience improvement: What is the average time a user spends in the chat or forum in each session and how is the impact to the university reviews? (Santiago Vela)

Type 4 - How can the data on the number of students with an English certificate be utilized to create valuable partnerships with language certification providers? ( Santiago Rodriguez )

Type 4 - How can user interaction data with the experience forum be utilized to enhance content partnerships with educational content providers? (Juan Camilo Pacheco)

Type 5 - How can data on the most frequently consulted residences (Type 4) be leveraged to inform partnerships with housing providers (Type 3) and the implementation of a favorites feature ( Juan Camilo Gonzales)

# 5. Eventual Connectivity Strategies
## Kotlin
### Sprint 3

- Authenticaction Feature: For login, an online first strategy is implemented, followed by a cache implementation based on the shared preferences structure. Basically, when you start the application and log in with an internet connection, this user session is saved in the cache. When the connection is lost, the user can continue browsing their session without having to log in again thanks to the information being temporarily stored in the cache. Once the connection is recovered, the user's login information is removed from the cache with the same shared preferences model.
In the event that from the beginning of the application the user does not have an internet connection, if he tries to log in he will see a "network error" message but will have the possibility of using the next time button to navigate the application without problem.

- Register Feature: For registration, the same strategy is followed as for authentication, in this case, if the user does not have an internet connection and tries to register in the application, when they finish completing the form and click the register button they will see a message that tells them notifies that your information was collected and that it will be processed as soon as you regain your internet connection. The registration information of the user form is saved thanks to the shared preferences structure in the temporary cache. Subsequently, as soon as the connection is recovered, the user will see a loading symbol that will indicate the processing of the information and will take them to the login so they can log in with the credentials they just entered. When this occurs, the information is automatically removed from the cache by clearing it.

- University Information: This functionality follows an always online strategy because the information about the universities and their images are brought from the database to the home of the application and to the detailed view of each university. Taking this into account, we decided to add a favorites list associated with the registered user, in which when the user marks a university as a favorite, the related information is saved locally on the device, in such a way that, if the user loses the connection at any time You will be able to access the information of the universities that you have marked as favorites without any problem and when you recover the connection all the universities available for the exchange will be reloaded.

- Map: In the case of the map, this is a functionality that uses the Google Maps API, therefore, the strategy in this case is that once the user enters the application with an internet connection and accesses the map, the locations of The universities are saved in the temporary cache and likewise with the current location, the last one that was when the user had a connection was recorded. By losing the internet then, the user can access the map again and view the locations without any problem. Once the connection is restored, all the information in the temporary cache is deleted. In this case there is no particular cache structure, since being the Google Maps API there is an integration that allows the data to be saved.

- Microphone Search: For voice search with the activation of the device's microphone sensor, this use is done through integration with Google services, therefore when the user does not have a connection they can see on the screen that this condition is marked and therefore so you can't use the same one. In this way, to address the eventual connectivity scenario, in this case it goes hand in hand with the list offered of universities to go on exchange, which is displayed in the same search bar of the microphone. This information remains loaded despite not having an internet connection because these university names are saved locally thanks to the Android API used to activate this sensor.

### Sprint 4

- Profile Update Feature: For updating the user profile, an "offline-first" strategy is implemented, backed by a caching mechanism using Shared Preferences. When users attempt to update their profile without an internet connection, their modified data is cached locally. This cached data includes text fields like area of study and university details, as well as the URI of a selected profile image. Upon re-establishing an internet connection, the application automatically syncs this cached data with Firebase, updating the database and ensuring the user's changes are preserved. During this process, visual feedback via a progress dialog and Toast messages keeps the user informed about the status of their data synchronization. If initial attempts to update the profile fail due to network issues, the application provides an option to retry the submission, enhancing user experience by managing intermittent connectivity effectively.

- Residences Information Feature: This functionality adopts an always-online approach, as the information about residences and their images is retrieved from the database for the application's home screen and each residence's detailed view. Considering this, we've decided to add a favorites list linked to the registered user. When a user marks a residence as a favorite, the related information is stored locally on the device. This ensures that if the user loses connection at any point, they can still access the information of the residences they've marked as favorites without any issues. Once the connection is restored, all available residences for the exchange will be reloaded.

- PDF upload feature: The eventual connectivity strategy is reinforced by the caching system implemented for file uploads to Firebase Storage. When the user attempts to upload a file and there is no Internet connection available, instead of aborting the operation, the file is saved locally in the device's memory along with any associated messages. This tactic allows the application to remain functional even in fluctuating or intermittent network conditions. When internet connectivity is restored, the app automatically checks for files in the cache and uploads them to Firebase Storage asynchronously. This ensures that user data is processed and uploaded as soon as the connection is available again, minimizing the possibility of data loss and delivering a more robust and reliable user experience. Additionally, maintaining a local copy of the selected files improves the efficiency and speed of the application as there is no need to reselect files in the event of an initial upload failure. In summary, the implemented caching system reinforces the eventual connectivity strategy by allowing the application to maintain its functionality and efficiency even in environments with variable connectivity.

## Flutter
### Sprint 3 
- Authentication and Registration: The application adopts a resilient design to ensure usability even in offline conditions. By employing a Cache, falling back to network strategy using SharedPreferences, the app enables users to access it and complete registration processes without an immediate internet connection. Here's how it works:

- Authentication: Upon logging in with an internet connection, the user's session data (such as tokens and user preferences) is cached locally. In subsequent app launches, the app checks for this cached data before attempting to connect to Firebase. If the data is present, the user can continue to navigate within the app without needing an immediate connection. This strategy is particularly useful in scenarios with spotty connectivity.
- Registration: When a new user registers, the input data (name, email, and password) is first stored locally if there's no internet connection. The app then monitors for network availability. As soon as connectivity is restored, it automatically syncs the new registration information with Firebase. This Cache then network strategy ensures that user registration is seamless and resilient, mitigating the frustration of having to re-enter data or delay account creation due to connectivity issues.
- University Information: While general browsing of university information requires an internet connection to fetch the latest data from Firebase, the app enhances user experience by enabling offline access to favorited universities. When a user marks a university as a favorite, detailed information about the university (including images, requirements, and other critical data) is saved locally. This Network falling back to cache strategy allows users to access and review their favorite universities anytime, without needing an active internet connection. The app periodically updates this local data when the device connects to the internet to ensure it remains accurate and current.

- PDF Document Handling: The app intelligently manages the storage and upload of PDF documents by leveraging local storage and network awareness. When users choose to save a PDF document, the app first checks for an active internet connection. If online, the document is uploaded directly to Firebase. If offline, the document is saved locally and queued for upload. The app continuously monitors the network status, and as soon as connectivity is restored, it automatically uploads the document to Firebase. This Cache then network strategy ensures that no data is lost and that all documents are securely stored in the cloud once a connection becomes available, thus providing a seamless user experience.

- Map and Chatbot: As these services depend on requests to external providers such as Google and OpenAI, rendering them unable to function offline, we implement a Network only strategy to ensure they operate correctly. To avoid anti-patterns such as blocked app behavior or non-informative error messages, when users attempt to access these features without an internet connection, we provide a Generic fallback strategy. This approach involves displaying a specific fallback message, thereby preventing users from encountering frustrating dead ends. This fallback message clearly communicates the need for an internet connection to access these features, ensuring transparency and maintaining a positive user experience even in the absence of connectivity.

### Sprint 4

- Upload Documents View: The "Upload Documents" view employs a robust connectivity strategy to ensure seamless document handling, even when users experience intermittent or no internet connectivity. When a user attempts to upload a document, the app first checks for an active internet connection. If no connection is available, the document is temporarily saved in the device’s local storage using the path_provider and shared_preferences packages. This ensures that the user's upload progress is not lost and can be resumed once connectivity is restored. The app uses the connectivity_plus package to continuously monitor the network status and automatically initiates the upload of any pending documents stored locally when the device regains internet access.

- Profile Update: The profile update feature in our application ensures that user changes are reliably handled, even in the event of intermittent or no internet connectivity. When a user updates their profile information, such as email, GPA, or English certificate, these changes are immediately saved in the local cache using shared_preferences. This ensures that the updated information is quickly accessible and provides a seamless user experience, regardless of the current network status.

The app continuously monitors the network connection using the connectivity_plus package. When connectivity is restored, any changes made to the user's profile while offline are automatically synchronized with Firebase. This synchronization process occurs in the background, ensuring that the main UI thread remains responsive and the user experience is not disrupted. By caching profile updates locally and syncing with Firebase when the internet is available, the app ensures data consistency and reliability, providing a smooth and uninterrupted user experience.

- Residence View: The residence view feature in our application ensures that residence information is reliably accessible, even in the event of intermittent or no internet connectivity. When a user views the details of a residence, this information is immediately saved in cache. This ensures that the residence details are quickly accessible and provides a seamless user experience, regardless of the current network status.

# 6. Local Storage
### Kotlin
### Sprint 3
- **University Information:** Within the `DefaultApp` class of the application, a Room database is initialized to manage the local storage of favorited university data. This ensures robust offline access and improved performance. By storing details such as university names, images, and IDs, the app allows users to access and interact with this data even without an internet connection. Changes made to the data, such as updating favorite statuses, are persisted locally, ensuring data integrity and consistency across app sessions. To keep the local data up-to-date with the backend, implementing a synchronization mechanism that aligns the local database with remote updates whenever the device is online could further optimize the user experience. This strategic use of Room as part of the local storage solution significantly contributes to the app’s functionality,

- **Forms and Comments per University:** The code leverages SharedPreferences to implement the strategy of local storage. SharedPreferences is an Android class that allows the persistent storage of primitive data in key-value pairs. In this case, it is used to store messages in the cache when there is no internet connection available to send them to the server. This technique optimizes user experience by ensuring that messages are not lost due to intermittent connectivity issues. Additionally, it improves app reliability and usability by allowing smooth operation even in environments with unreliable internet connections. The use of SharedPreferences is strategically limited to avoid excessive use of device resources, and cached messages are deleted once successfully sent to the server.

### Sprint 4

- **Residence Information:** In the DefaultApp class of the application, a Room database is set up to manage the local storage of favorited residence data, ensuring reliable offline access and enhanced performance. By storing details such as residence names, images, and IDs, the app allows users to access and interact with this data even without an internet connection. Any changes made to the data, like updating favorite statuses, are saved locally, ensuring data integrity and consistency across app sessions. To keep the local data synchronized with the backend, implementing a mechanism that updates the local database with remote changes whenever the device is online could further enhance the user experience. This strategic use of Room as part of the local storage solution significantly contributes to the app’s functionality.

## Flutter
### Sprint 3
- University Favorites: To support offline access to favorited universities, the app utilizes sqflite, a SQLite plugin for Flutter. This approach offers robust, platform-independent local database storage, allowing structured data storage and retrieval: The local database stores all text information of all universities, but Favorited Universities essential information such as university names, descriptions, images, and any pertinent details the user might need as the Fact Sheet are stored locally. This data is then available for instant retrieval within the app, enhancing the user experience by providing fast, reliable access to key information, regardless of connectivity status.

- Temporary Local Storage for PDF Documents: To support offline functionality, the app uses the device's local storage capabilities to temporarily store PDF files: PDF documents are stored in a secure, isolated storage space on the device using Flutter's built-in file system libraries.
Metadata about each document (such as file name, size, and intended Firebase path) is also stored to facilitate efficient management and synchronization.
This local storage solution is essential for managing documents when the app is used in offline modes, ensuring users can work with their files without interruption.

### Sprint 4

- Upload Documents: Local storage is used to save the URLs of the uploaded documents. This design choice ensures that the app can provide a consistent and seamless user experience, even when the user navigates away from the screen or the app is closed and reopened. By storing the document URLs locally using the shared_preferences package, the app can quickly retrieve and display the status of each uploaded document without needing to re-fetch the information from the server. This approach not only improves the app's responsiveness and performance but also ensures that users have immediate access to the status of their uploaded documents, fostering reliability and trust in the upload process.

- Profile Information: Local storage is used to store user information such as email, GPA, and English certificate in shared preferences. This ensures that the profile information can be quickly accessed without the need for continuous network requests. When the user edits their profile, the changes are immediately saved to the local cache, providing a seamless user experience. Additionally, these changes are synchronized with Firebase, leveraging Firebase's built-in caching capabilities to ensure data consistency and availability even when offline. This dual-layer caching strategy ensures that users experience minimal delays and have access to their most recent profile data at all times.

# 7. Multithreading

## Kotlin
### Sprint 3
- Authentication/Register: For the authentication and registration functionalities, we decided to use a "thread" that runs these processes in a separate thread from the main UI thread. This is done to avoid blocking the main thread while performing heavier tasks such as authenticating with Firebase.
Thread operation:
Thread Start: When the user clicks the login button, a new Thread is started. This Thread is responsible for authenticating with Firebase.
Executing Authentication: Within the Thread, we call the authentication function with firebase, to log in with the email and password provided by the user. This operation may take some time, especially if the network is slow.
Result Handling: Once the authentication is completed (whether successful or failed), the result is handled in the Thread thread. If authentication is successful, the user is redirected to the main view. If authentication fails, an error message is displayed to the user.

### Sprint 4

- Upload Document: This functionality allows resource-intensive operations, such as file uploads, to run in background threads, avoiding blocking the main UI thread and ensuring a smooth and uninterrupted user experience. Using lifecycleScope and Dispatchers.IO, coroutines automatically manage background execution and integration with the activity's lifecycle, ensuring that ongoing tasks are properly terminated if the activity is destroyed, preventing memory leaks. and other unexpected behaviors. Additionally, the implementation of file caching and network connectivity change detection allows files selected while offline to be stored locally and automatically uploaded once the Internet connection is reestablished. This capability not only improves the robustness and resilience of the application to network issues, but also improves user satisfaction by ensuring that actions taken in the absence of connectivity are not lost. Using multithreading through coroutines is beneficial because it provides a modern and efficient approach to handling asynchronous and parallel operations, simplifying the code and reducing the possibility of errors compared to traditional thread management methods.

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

- Upload Document: Asynchronous features are utilized to ensure that the main thread remains unblocked during document uploads, providing a smooth and responsive user experience. When a user uploads a document, the file handling and upload processes are managed asynchronously using Dart's Future and async/await patterns. This allows the app to perform potentially time-consuming operations, such as file reading and network requests, in the background without freezing the user interface.
Moreover, the implementation of a progress bar further enhances the user experience by providing real-time feedback on the upload status. As the document upload progresses, the progress bar dynamically updates to reflect the percentage of completion. This visual indicator helps users understand that their upload is in progress and reassures them that the app is functioning correctly. The combination of asynchronous processing and a progress bar ensures that the document upload process is both efficient and user-friendly, maintaining a responsive interface and providing clear feedback on the upload status.

- Residence View: Multithreading is implemented through Futures and async functions to avoid blocking the main thread while loading residence images and information. This approach ensures that data fetching and processing occur in the background, allowing the user interface to remain responsive. By using asynchronous programming, the residence view efficiently handles large amounts of data and images, providing a smooth and seamless browsing experience for users even when navigating through multiple residence options.


# 8. Caching Strategies

## Kotlin
### Sprint 3 
- Authentication Feature: To manage the temporary cache during authentication, the shared preferences structure is used where we store the name, email and password of the user in question to maintain the session in case the internet connection is lost. Additionally, we use a function to verify when the network is available or not, to proceed with saving the data in the cache and also deleting it when the internet connection exists.
- Register Feature: Following the same logic applied with authentication, here we also use the shared preferences structure to save the values of the name, email and password fields of the form that the user sends. As soon as the registration button is pressed, the same function is activated to check the availability of the connection through the ConnectivityManager instance and the check is returned. If this network access capacity does not exist, the information is then saved in the temporary cache and the user is notified that it will be processed for registration as soon as the Internet connection is resumed.
- Sending Form Feature:The caching strategy technique used in the code is known as "Local Caching". In this strategy, messages are temporarily stored on the user's local device when the internet connection is not available. This helps the code by preserving the data the user is trying to send, even in situations of intermittent or no connectivity, thus improving the user experience by not throttling them due to a lack of connection. Additionally, it reduces data loss by ensuring that messages are temporarily cached locally, allowing them to be automatically sent to the server as soon as the connection is reestablished, providing effective management of intermittent connectivity and ensuring a smooth experience for the user.

### Sprint 4

- Profile Update Feature: For the profile update functionality, we employ a caching strategy using the Shared Preferences framework to enhance the application's resilience to connectivity issues. This approach ensures that users can update their profile information even when offline. Key data such as the user's area of study, home university, target university, and languages are temporarily stored in Shared Preferences if an internet connection is unavailable at the time of the update attempt. This cached data is securely held until network connectivity is restored. Upon re-establishing a network connection, a BroadcastReceiver, which actively monitors network changes, triggers the synchronization process. The cached data is then automatically uploaded to the Firebase database, ensuring that no user modifications are lost due to connectivity issues. In addition to textual data, the strategy encompasses handling image uploads. While image files are not directly stored in Shared Preferences due to their size, the URI of the selected image is managed locally and uploaded to Firebase Storage once the user is back online. This comprehensive caching strategy not only safeguards user data but also enhances the overall user experience by providing seamless data synchronization and ensuring that updates made during offline periods are reflected in the cloud database without user intervention.
- Saving Document: We implement a caching system to store files locally on the device when no internet connection is available during file uploads to Firebase Storage. This caching mechanism allows user-selected files to be saved locally on the device instead of being lost in the event of an intermittent or non-existent connection. When the user attempts to upload a file and there is no Internet connection, instead of aborting the operation, the file is saved to the local cache along with any associated messages. This functionality is implemented by storing file URIs in a list, which is then saved to the device's shared preferences. When internet connectivity is restored, the app automatically checks for files in the cache and uploads them to Firebase Storage asynchronously. This caching approach ensures that files selected by the user are processed and uploaded as soon as the Internet connection is available again, without requiring additional user interaction. This improves the user experience by reducing frustration caused by data loss due to intermittent connectivity issues and ensures that the application remains functional even under adverse network conditions. Additionally, maintaining a local copy of selected files improves the efficiency and speed of the application by avoiding the need to reselect files in the event of an initial upload failure.

## Flutter

### Sprint 3 

- Authentication Caching: Right after a successful login, user credentials along with session data are cached using SharedPreferences. This local cache acts as a fallback mechanism to authenticate the user on subsequent app starts without needing an immediate network check.
- Registration Caching: For registration, user data is temporarily held in local storage. The app uses a connectivity watcher to detect when the internet becomes available and then promptly syncs this data with Firebase. This ensures the user's registration progresses smoothly as soon as the network is available, optimizing the user experience during intermittent connectivity.

- Caching PDF Documents for Upload: In addition to storing PDFs locally, the app implements a caching strategy to manage uploads effectively:
A local cache is maintained that keeps track of all PDF documents that need to be uploaded.
This cache is regularly checked, and when the device connects to the internet, the documents are uploaded in the order they were saved.
Once a document is successfully uploaded, it is removed from the cache to free up storage and ensure data consistency.

### Sprint 4

- Profile View: The caching strategy for the profile view involves saving the user's data in the local cache. This ensures that the profile information can be quickly accessed without the need for continuous network requests. When the user edits their profile, the changes are immediately saved to the local cache, providing a seamless user experience. Additionally, these changes are synchronized with Firebase, leveraging Firebase's built-in caching capabilities to ensure data consistency and availability even when offline. This dual-layer caching strategy ensures that users experience minimal delays and have access to their most recent profile data at all times.

- Residence View: In the residence view, the caching strategy is designed to store detailed information about each residence in the local cache. This approach ensures that users can browse residence details quickly and efficiently, even without an active internet connection. Firebase caching is also utilized to keep the local cache updated with the latest information from the server. By caching the details of each residence, the app reduces the need for repeated network requests, thus enhancing performance and providing a smoother user experience when navigating through the residence options.

# 9. Ethics

https://youtu.be/gseufpBDZgk


