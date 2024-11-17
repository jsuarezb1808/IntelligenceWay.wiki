# Objective for today:
Refine functionality details, finalize improvements to the code, conduct real user testing, and see if the project is viable in the future.

# Canva:
https://www.canva.com/design/DAGWYRjeVk4/XuvuJhelVEEIZNii4wPVTw/edit?utm_content=DAGWYRjeVk4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

# User's Manual
[PDF](https://github.com/jsuarezb1808/IntelligenceWay/blob/main/multimedia/User's%20Manual.pdf)

# Formal Document SoftServe

# Backlog
We continued developing user stories as per usual. 
Our product owner gave us some feedback a requested some changes to the report form and the completion marks.
We added a new user story: Rating educational material.
We changed some acceptance criteria in Educational content verification: the form must provide choices instead of a text area.
# Bug reports
## October 16th
While we were trying to implement a paginator feature for the list of favorites, the view stopped showing the favorites list.
### Fix
We had to change some of the logic in the view to fix the problem, implementing a built-in Django paginator.
## October 30th
We noticed the favorite list wasn't the current user's list, the app showed all routes instead of the ones added by the user.
### Fix
We modified the query to only send data from user's own favorite list.
## October 30th
When a user tried to mark a content as completed, it was shared along with all the other users, instead of being a unique completion list for each user.
### Fix
We created a new auxiliar model that allowed the connection between the route, the completion list and the content, that way, allowing the user to track only their own progress.
## October 31st
Instead of adding only contents that met both the user's time and type criteria, it was adding all contents as long as they met the type criteria.
### Fix
We had a little typo in the algorithm, so we were always passing a True boolean value in the time criteria conditional. We also noticed it was a little redundant, so we changed the code a little to avoid verbose.
## October 31st
The report form was broken because of some changes in variables names, which generated an error, sending the user to a broken view.
### Fix
We just changed the variable name in the report view and it started working again.
# Business Plan
## Risk Analysis and Contingency Strategies
1. Technical Challenges in Adaptive Algorithm Development
**Risk:** Developing a reliable adaptive learning algorithm may be more complex than anticipated, leading to delays or issues with accuracy in content recommendations.
**Contingency:**For this first version, we created a relatively basic algorithm with simple user selections and progress metrics. Ideally, in the future, we would implement an AI model to support or replace the algorithm.
2. Low User Engagement or Retention
**Risk:** Users may not find the platform engaging enough, leading to low retention rates and high churn, particularly among freemium users who may not upgrade to premium.
**Contingency:** Implement regular user engagement surveys and A/B testing to identify areas for improvement in user experience.
3. Competition from Established E-Learning Platforms
**Risk:** Competitors like Coursera, Udemy, or LinkedIn Learning may implement similar personalization features, making it difficult for your platform to stand out.
**Contingency:** Focus on niche areas where deep personalization offers a unique advantage, such as specific learning styles or highly interactive pathways.

## Conclusions on the project's viability:

After reviewing all possible options, feedback, and monetization strategies for the project's scope, we believe that in the short term, it is challenging for the project to be viable. With the current freemium model, we expect returns over a longer period. Additionally, with current AI models, updating course lists is becoming faster and more efficient. As a result, our algorithm may become obsolete.

The way we see the project becoming viable is by providing long-term maintenance, incorporating AI to enhance its functionality, and refining details such as UX, profile interfaces, colors, design, etc.
4. Data Privacy and Security Risks
**Risk:** Handling user data, especially personal preferences and learning progress, requires strong data protection measures. Any breach could harm the platform’s reputation and user trust.
**Contingency:** Prioritize security by implementing industry-standard encryption and regular security audits.
# User Usability Tests

As we mentioned in the last sprint, these tests would be more personalized and measured to observe the path each user takes to complete each action.
After measuring each action, rating, and reviewing questions, three conclusions were drawn.

![image](https://github.com/user-attachments/assets/419a8f71-d571-43da-95da-d828260cc47b)
### Conclusion
1. All users rated satisfaction and intuitiveness with a score of 4 or 5, indicating an overall positive experience. This suggests that the application is user-friendly and meets users' expectations for basic functionality.

2. Some users suggested adjustments for secondary features, like reporting issues and deleting paths. For example, Laura R. mentioned that it would be better to send reports differently, while Carlos suggested adding an "undo" button for deleting.

3. Mariana, who gave a lower score in comfort (3) and commented "potential but change design," indicates that less experienced users may find visual or design-related challenges in the interface. This suggests that visual adjustments could enhance clarity and accessibility, particularly for users with less experience or familiarity with the platform.

## App deployment

For the deployment of our app, IntelligenceWay, we decided to use the Google Cloud Platform (GCP) service, utilizing a Docker container for the service. The app can be accessed via the following IP address: http://34.136.63.41:8000/

The app is running in a containerized environment, which provides isolation and portability, allowing for easy scaling and deployment across various cloud services. Docker enables us to package the application along with its dependencies, ensuring a consistent and reproducible environment regardless of the underlying infrastructure.


![image](https://github.com/user-attachments/assets/fe505729-40ea-4557-aa67-739c8a5e663e)
