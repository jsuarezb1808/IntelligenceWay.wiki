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

# Improvement of the business plan.
### DANIEL GARCIA HACER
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


