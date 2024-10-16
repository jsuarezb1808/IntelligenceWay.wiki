# Software product with functionalities.
# Architecture update.
## Previous
![image](https://github.com/user-attachments/assets/36c4fcde-1246-48a0-bb0f-bac94a35ff4e)

We had a small monolith regarding the entire project itself, so we decided to organize and drastically change how the application was designed.

### BEFORE=
![image](https://github.com/user-attachments/assets/fe707a13-274b-4d7b-880e-461a4cd0a234)
### AFTER=
![image](https://github.com/user-attachments/assets/970b1833-2045-4910-834f-572f54d3225e)


With the decision to organize everything, we realized that we would also need to change some functionalities. In summary, the architecture now looks like this:

## Current
![image](https://github.com/user-attachments/assets/2b9fabcf-8666-499c-8dfd-31d6bfe18fb2)

# Backlog update.
Due to the challenges we faced in the previous sprint, many of the prior requirements had to be carried over to this sprint. At times, this resulted in an overwhelming number of requirements in progress, which reflects poor practice on our part. However, we managed to develop these requirements in a more organized manner and made progress. Nonetheless, we still have two outstanding requirements: one due to its complexity and the other because a final functionality was not implemented.

### Before
![image](https://github.com/user-attachments/assets/92dfd5d2-20c8-497e-8fc5-b8baa0742e45)
### After
![image](https://github.com/user-attachments/assets/5bdec5db-0743-4347-89bf-25c1163c0161)

# Evidence of ceremonies.
As we mentioned in the previous meeting, all meetings are stored on a specific page to avoid conflicts (too many images and text). Therefore, on the ceremony evidence page, you will find everything.

# Designed test cases.
### Create LogIn and SignUp #4 & #5
![image](https://github.com/user-attachments/assets/5466726a-27a3-4582-9a59-eef758750796)
![image](https://github.com/user-attachments/assets/2e237db5-e4f6-43b8-98de-4819fca28099)

### Delete Learning Route #8 & # 19
![image](https://github.com/user-attachments/assets/941ee586-bfbc-427f-860f-fda8a2fc85d0)
![image](https://github.com/user-attachments/assets/144d0e40-d8d6-4001-b5f6-101dc2fca931)

### Learning Preferences #13
![image](https://github.com/user-attachments/assets/d02b1a6e-f316-42e8-96fd-b971874f517d)
![image](https://github.com/user-attachments/assets/06090d1d-6ac2-4a1c-a09f-e2d10ac31509)

### New educational Material #14
![image](https://github.com/user-attachments/assets/87cc4359-c3d8-45dc-9a1c-b04f37e9bfb2)
![image](https://github.com/user-attachments/assets/5e266422-c138-4971-8d05-2d851551d650)

### LearningPath #15
![image](https://github.com/user-attachments/assets/3559a3aa-8fea-4195-8356-2863c1e701db)
![image](https://github.com/user-attachments/assets/349abc04-c252-43ab-9177-d224c8aff330)

### Create new route #17
![image](https://github.com/user-attachments/assets/19774ef7-a958-4840-9cb6-705117b0705e)
![image](https://github.com/user-attachments/assets/4b658976-ac38-447b-8293-28dc48fd3740)

### Form processing and creation #18 & #20
![image](https://github.com/user-attachments/assets/d1607d78-4743-40f8-8c1d-20c9d4b2df75)
![image](https://github.com/user-attachments/assets/89a70872-57cb-465b-b8b6-ec7d233a55e6)
![image](https://github.com/user-attachments/assets/7982876e-b6db-4cf8-9728-7856856c6362)



 






# Error report.
## SEPT 14
**BUG:**
Apparently, the Auth0 we initially tried to use to create users was causing compatibility issues, and we do not know why.

**FIX:**
We decided to remove Auth0 and instead create a custom user model.

## SEPT 23
**BUG:**
In the front-end, there was an incompatibility issue that prevented access to the user profile section.

**FIX:**
We changed the front-end and better organized the routes to define and separate them properly.

## OCT 4
**BUG:**
The `models.py` file was not directly related to the user, which made it impossible to create a custom user model and, as a result, new columns could not be added to it.

**FIX:**
Once we managed to change the models, we realized that the incompatibility was in `settings.py`. We deleted the database, recreated the custom model, and applied the migrations.

## OCT 8
**BUG:**
When trying to create values in the `user` table, the "content" column was giving compatibility errors, making it impossible to create a new route.

**FIX:**
The incompatibility was due to using "integers" when we should have been using "reals" in the table. After making this change, it became possible to save the values, and the route was generated correctly.

## OCT 13
**BUG:**
During the creation of the learning path, it was not being saved as the name of the path for the user, but instead, it was taking the user’s ID and replacing it with the name of the path.

**FIX:**
We reversed a line of code so that the ID is now related to the actual path name, which ensures that the name is displayed correctly.


# Automated tests.
 ### test_create_user_with_valid_data:
 Verifies that a user can be successfully created with valid data, and ensures that the password is correctly set and can be checked.
![image](https://github.com/user-attachments/assets/3b82b48b-becc-4aca-878a-9831b1549542)

### test_user_login_with_correct_credentials:
Confirms that a user can successfully log in when using correct email and password credentials.
![image](https://github.com/user-attachments/assets/8a496854-2993-4432-ab4c-d94d5e0285c8)

### test_user_login_with_incorrect_credentials:
Ensures that a user cannot log in with incorrect credentials, verifying the login process rejects wrong passwords.
![image](https://github.com/user-attachments/assets/d5d4a233-f366-4bd2-a2f7-b329c77c9ce4)

### test_create_route_with_valid_data:
Verifies that a learning route can be successfully created with valid data, including assigning an author, content, and tags. Confirms that the route and its related content are saved correctly.
![image](https://github.com/user-attachments/assets/5f344510-6a95-4861-80b9-625bf481f716)

### test_mark_route_as_completed:
Ensures that a learning route can be marked as completed, and verifies that the completion status is updated correctly in the database.
![image](https://github.com/user-attachments/assets/b4ce99e6-5f0a-4347-bd6e-ca9cdcd10c3e)

### test_create_valid_preferences:
Verifies that user learning preferences can be successfully created with valid data, ensuring that all preference values are correctly stored in the database. (ModeloAprendizajeUsuario.objects start in 1 when you create an user)
![image](https://github.com/user-attachments/assets/7cbb59de-0545-4b60-af91-fb22d5d37433)

### test_invalid_preferences_values:
Ensures that user learning preferences cannot be created with invalid values outside the allowed range. The system raises a validation error when invalid values are provided.
![image](https://github.com/user-attachments/assets/0cde195a-9c2b-4aa1-b007-c0dee47160ba)

All test got succeed
![image](https://github.com/user-attachments/assets/8194606f-7614-4162-915f-e92605efb8b3)



# Improvements to software quality elements.
## Naming Conventions in the Django Project

In our Django project, we have decided to adopt the following naming conventions to ensure clarity and consistency in our code:

- Functions and Classes: We will use Pascal Case for naming all functions and classes. This naming style helps to quickly differentiate between the types of elements in our code.

- Variables: For variables, we will employ Camel Case. This choice is based on readability and common practice in many programming languages.

It is important to note that, on certain occasions, Django requires the use of Snake Case, especially in model field names and variables in forms. In these cases, we will adhere to the framework's restrictions to ensure compatibility and proper functionality of the project.

We also decided to utilize Codecy, an online static program analyzer, instead of the original proposition of using SonarQube. Here we have a screenshot of the platform:
![Codacy error report](https://github.com/jsuarezb1808/IntelligenceWay/blob/main/multimedia/codacy_screenshot%2010-16-24.png)
in this case, except for the issue highlighted in blue these critical issues can be resolved by packing the the data to be passed to the function in an object and then unpacking them inside of the function, in this case outside of the issue highlighted in blue due to the constraints in time we will not be working on these issues       

#  business plan.

# 1. Backlog and architecture updates
As of the changes made to backlog, the main changes are:
- 4 new requirements added: #17, #18, #19, and #20. They surround other existing requirements, and they were necessary for the project because we planned to include features that weren't previously documented.  
- 1 deleted requirement: #7. It was redundant to another requirement, so it didn't add any extra value to our project.
- We changed the language of the requirements to English, as it's necessary for our delivery.

On the other hand, we made some changes to the architecture. As a team, we held a meeting where we refined our existing project diagrams, more specifically the class diagram and DB diagram.
![image](https://github.com/user-attachments/assets/f00af938-c233-4b23-9cbd-cf977dbb8a8b)
![image](https://github.com/user-attachments/assets/e27c1c60-3d11-4302-9903-6966ebc79dc7)

# 2. Meetings evidence
We decided to create a separate wiki to post all the evidence of our team meetings, as well as the meetings with our product owner.
This decision was made because the different images and dates can be difficult to read in a single wiki, along with all the other content belonging to this sprint.
You can find the wiki here: [Meetings evidence](https://github.com/jsuarezb1808/IntelligenceWay/wiki/Meetings-evidence)

# 3. Business Plan

## Business Description
The proposed platform is a personalized learning system designed to optimize users' knowledge acquisition processes by adapting to their individual styles and preferences. Its value proposition lies in offering adaptive learning paths that dynamically adjust to users' progress and preferences, providing a unique and effective educational experience. This personalized approach solves the problem of traditional teaching methods that do not account for differences in learning styles, offering a solution that significantly improves efficiency and effectiveness in the educational process.

### Founders/Management Team
The group consists of the 4 systems engineering students from EAFIT University, who will be the founders and the future managers of this project. We expect the platform to be launched by the end of the 2024-2 semester.

### Products/Services
The main product is an educational platform that differentiates itself by its ability to personalize educational content through adaptive learning paths. The key innovation lies in using learning paths to automatically adjust content to users' needs, based on their progress and preferred learning style (visual, auditory, text-based, etc.). This represents a unique approach in the market, offering a more dynamic and flexible solution compared to other platforms that provide static, non-adaptive content. Additionally, this approach aligns with current demands for personalization in education.

### Target Market
The target market for this platform includes students, educational institutions, professional training organizations, and educational content creators. These users seek a learning experience that fits their individual needs, a niche that this platform efficiently addresses. The typical profile includes higher education students and adults in continuous education, as well as companies seeking to train their employees more effectively. The product also has the potential to attract educators who want to offer more personalized and flexible teaching.
Competitors
We face competition from significant players in the online learning space, such as Coursera, Udemy, Khan Academy, and EdX. However, the platform's differentiating factor is its ability to adapt educational content to users' individual preferences, something that traditional competitors do not offer in such depth.

### Short- and Long-Term Goals
In the short term, the primary goal is to develop and implement the personalization algorithms that will allow the platform to adapt to each user's needs. This includes pilot tests to ensure that the recommendation and adaptation system works correctly. In the long term, the vision is to expand the platform to a broader audience.

## Business Description
History and Background
The platform emerged in response to SoftServe due to the growing demand for personalization in education, driven by technological evolution and the recognition that traditional methods do not adapt to individuals' diverse learning styles.

### Mission and Vision
The mission of this platform is to transform the knowledge acquisition process by offering a fully personalized learning experience adapted to each user's individual styles. By using adaptive learning paths, the platform seeks to optimize learning, allowing users to learn at their own pace and more efficiently.  
The long-term vision is to become the global standard in personalized learning platforms, integrating advanced technologies such as artificial intelligence to continuously adapt to the changing needs of students and organizations. The goal is for this platform to not only be an educational product but a system that evolves with each user and guides them throughout their learning journey, regardless of their educational or professional context.

### Values
The values guiding the development and operation of this business are centered around personalization, innovation, and adaptability.

## Market Analysis

### Market Research
The market research conducted for this platform focused on exploring the growing demand for personalized and adaptive learning solutions at EAFIT University, surveying 50 students, of which 39 stated they would continuously use the platform if it were launched.

### Market Segmentation
The market segmentation identified two main segments: higher education students seeking platforms that adapt to their individual learning paces, and professionals who require continuous training throughout their careers.

### Target Customers
The platform's target customers value personalization and flexibility over traditional learning solutions. Students and professionals seek platforms that can offer learning paths tailored to their pace, preferences, and individual styles. Data shows that these users especially value platforms that provide content adapted to their progress and learning.

### Competitor Analysis
The online learning sector has expanded considerably over the last decade, with the emergence of multiple platforms offering various approaches to digital learning. Each has strengths and weaknesses that reflect unique strategies for attracting different market segments, from students in academic training to professionals seeking continuous development.  
Platforms such as Coursera, Udemy, Khan Academy, LinkedIn Learning, Pluralsight, and edX are some of the most influential players in the online learning ecosystem. Generally, these platforms share key strengths, such as offering a wide range of content across various disciplines and the possibility of certification, making them attractive options for professionals looking to improve their skills and increase job opportunities. They also offer a high degree of flexibility in accessing content, allowing users to learn at their own pace. However, from a personalization and user-adaptation perspective, several opportunities for improvement become evident.  
Most of these platforms offer a standardized learning experience. Although some, like LinkedIn Learning or Coursera, present recommendations based on the user's profile, these suggestions do not reach the deep level of personalization necessary to adapt content to the learning style, pace, or individual preferences of each student. In particular, users who require dynamic and adaptive learning paths, where content changes according to their progress and abilities, find few solutions. The learning paths offered by these platforms are predefined and static, limiting the possibility of improving knowledge retention and user motivation through a more flexible approach.  
On the other hand, content quality varies considerably across these platforms. Udemy, for example, while offering a vast range of courses, allows anyone to create and sell content, leading to inconsistency in educational quality. In contrast, platforms like Pluralsight and Coursera offer much more controlled content designed by experts in their respective fields, but they lack robust mechanisms to adapt the experience to individual needs beyond selecting courses by difficulty level or topic.  
The proposed platform clearly differentiates itself from existing competitors by focusing on deep personalization and adaptability of learning paths, adjusting to individual learning styles and preferences. While platforms like Coursera, Udemy, and LinkedIn Learning offer vast amounts of content, they do not provide a level of personalization that adapts learning to each student's pace and style.  
The key opportunity lies in offering a more personalized and adaptive experience using artificial intelligence to adjust content according to each user's progress and learning style.

## Product or Service
Product/Service Description
The proposed platform is a personalized learning system that adjusts users' learning paths based on their learning style, preferences, and progress pace, ensuring they can learn in the way that best suits their needs. Key benefits include greater knowledge retention, total flexibility in accessing content, and the ability to learn at their own pace, providing a more effective and user-centered educational experience.

### Value Proposition
The platform's value proposition is its ability to solve the lack of personalization in current learning platforms. By offering an adaptive approach, the platform not only improves the efficiency of the learning process but also ensures that each user can learn in a way that is most effective for them, significantly increasing their success.

### Product Life Cycle
The product life cycle begins with conception and ideation, where a problem is identified, and the value proposition is defined. Then, in the development phase, the backend (Django) and frontend (React) are designed and programmed, configuring necessary dependencies, and creating databases and APIs.  
In the testing and validation phase, unit and integration tests are conducted to ensure the product functions correctly. Static analysis tools are also used to detect errors, and the product is validated with users or peers.

## Marketing and Sales Strategy
### Marketing Plan:
Our strategy will be highly focused and specific, starting with a campaign targeting a key audience: universities. We will begin at EAFIT, where we will host a series of in-person events and dynamic live demonstrations. In these spaces, students will experience firsthand the distinctive advantages of the platform. It won’t be just a presentation; these activities will be accompanied by exclusive promotions. What student could resist a free trial period? That’s exactly what we’ll offer – a clear incentive for them to register immediately. Additionally, we will foster partnerships with key professors, inviting them to integrate the platform as an additional resource for their classes. Of course, we won’t forget advertising. We’ll strategically use university spaces: posters, internal network posts, all aimed at strengthening our presence. The ultimate goal is clear and direct: to establish a strong base on campus that will allow us to naturally expand to other universities.

At the same time, we will not stand still. We will launch workshops and webinar campaigns aimed at both students and professionals. Universities like UPB and Universidad Nacional will be our next targets. Here, we won’t just talk, we’ll show. We will demonstrate how the platform, with its personalized focus, can transform users' learning experiences. Additionally, the free webinars we offer will focus on key topics about personalized learning.

Now, digital presence is crucial. For this, we will create Instagram and TikTok accounts, where we will produce engaging, relevant, and clever content. We know how powerful it can be to leverage virality and current trends, and that will be our focus. This way, we will naturally capture the attention of our audience, showcasing the advantages of personalized learning while maximizing interaction and audience reach.

### Sales and Distribution:
The platform will be exclusively accessible through a website. Here, users will be able to register easily and start using the service right away. And, very importantly: we will not develop a mobile app. We will focus on ensuring that the web experience is flawless and minimalistic. We will also seek collaboration opportunities with educational institutions, offering group licenses at preferential rates so they can integrate the platform into their teaching resources.

### Pricing Strategy:

We will adopt a freemium model. In the free version, users will have access to 3 learning paths simultaneously, although with integrated ads. On the other hand, the premium version, which will cost just $4.99 every 3 months, will allow access to 10 simultaneous learning paths without ad interruptions, providing a smoother, more flexible, and personalized experience. An offer that will surely make many users consider upgrading to the premium plan.


## Finance
### Whats in the sheets

User Growth: The platform anticipates steady growth, with a user base split into 90% freemium users and 10% premium subscribers. This growth is critical in driving both revenue and increasing operational costs over time.

Revenue Streams: The platform leverages a freemium model, generating income through a combination of low-cost freemium users and higher-paying premium subscribers. Early revenues are bolstered by an initial budget, but over time, user subscription growth is essential to sustain and scale operations.

Cost Structure: The financial model includes both fixed and variable costs. Fixed costs, such as hosting, maintenance, and advertising, remain constant, while variable costs, including server usage and additional advertising, scale with user numbers. Managing these costs will be critical to achieving profitability.

Profitability: Initially, the business benefits from a substantial starting budget, leading to early profits. However, as user numbers grow and variable costs increase, the projection shows a negative profit trend. To achieve sustained profitability, the platform must scale its premium user base and carefully manage rising costs.


[plan_negocios_simulacion.xlsx](https://github.com/user-attachments/files/17400896/plan_negocios_simulacion.xlsx)




## Implementation
### Timeline
The timeline we’ve designed is realistic and aligned with our capabilities and limitations as students. We have identified key milestones and assigned deadlines that, while tight, are achievable within our academic and personal responsibilities. To ensure everything is within reach for our team, we have simplified several phases of the project, focusing on the most critical functionalities for the platform's success, allowing us to meet deadlines without compromising product quality. Although the timeline for full development could be longer in a professional environment, we have reduced complexity to make it manageable in a student context.

### Key Milestones
The key milestones of the project are well defined and achievable within the timeframe we’ve set. These milestones include the initial platform design, the implementation of basic functionalities, the creation of personalized learning paths, and a final testing phase. Each of these milestones is measurable and has a clear impact on the project's progress. Since we are simplifying the project's









# Final user testing protocol.

## Main Objective
Evaluate the usability of the web application to ensure an effective, efficient, and satisfactory experience for end users. Additionally, to correctly provide a learning path for the user.

## Test Logistics
The tests we want to conduct are to ensure the user can effectively answer the questionnaire. When the user is able to respond, they will be redirected to the appropriate learning path from the main page. After creating the path, the user should be able to enter the path, view all available resources, click the link, and be redirected to the resource in question. Additionally, the user should intuitively be able to delete a path, add a path to favorites, and send a report about a resource.

After this operational test, logistical questions will be asked to find out if the user felt comfortable, if they found it intuitive, and overall how the experience of using the application was.

### Location:
Universidad EAFIT and Aldea de Riobamba
### Date:
Monday, October 21, 2024
### Duration:
15 minutes per person
## People:
### Test personnel:
- **End users**: For the end users, we plan to test students and professors from EAFIT University, as well as some family members close to us.
- **Moderator**: A person responsible for guiding users through the test to avoid conflicts and delays (this will not affect the final result of the route creation and the user's natural progression).
### Technical personnel:
- **Data analyst**: A person responsible for reviewing the final user results and providing a final conclusion.
- **Observer**: A person in charge of watching the user's behavior during the test.
### Equipment:
- **Devices**: We will use the webpage with computers.
- **Surveys**: After the test, we will survey the user to assess their satisfaction and the usability of the application.
- **Timer**: To measure how long the user takes to perform specific tasks and the total time.

## Hypotheses, tasks, and questions

**Hypothesis 1**  
Users will be able to complete the contact form without assistance.  
**Task**: Complete the contact form on the main page.  
**Question**: Did you clearly understand what information was being asked for in each form field?

**Hypothesis 2**  
Users will easily identify the navigation menu to access different sections of the website.  
**Task**: Navigate to the "Resources" section using the main menu.  
**Question**: Was it easy to identify where you needed to click to access the desired section?

**Hypothesis 3**  
Users will know how to add a path to their favorites without additional instructions.  
**Task**: Add a path from the "Resources" section to favorites.  
**Question**: Did you find the process of adding a path to your favorites intuitive? Where did you expect to find this option?

**Hypothesis 4**  
Users will know how to send a report about a problematic resource without additional instructions.  
**Task**: Send a report about a resource you believe has an error or is misrepresented.  
**Question**: Did you know where to go to report an issue? Was it easy for you to complete the report?

**Hypothesis 5**  
Users will be able to delete a path or resource without assistance.  
**Task**: Delete a previously saved path from your list of resources.  
**Question**: Was it easy to delete a path? Did you find the process intuitive?


