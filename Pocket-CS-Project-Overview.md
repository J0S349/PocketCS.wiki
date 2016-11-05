## Project Description
Portable way to review important data structures, algorithms, and Software Design Patterns for Computer Science. Goal is to produce an easy to use yet scalable android application that would be available at the app store. 

## User Experience
* **Users would be able to view information about Algorithms and Data Structures**
  * Different Categories - Algorithms will be categorized by type such as sorting, graph, strings and data search.
  * Each algorithm/data structure will have a screen containing a description, run-time, pseudocode, an image and a link to an informational video.
* **User can search for algorithms they are looking for that they either added or were pre-installed**
  * Users would be able to search for algorithm or data structures based on their option.
* **User can Add, Edit, and Remove algorithms and data structures they want**
  * If they add a new data structure/algorithm, then the information that they put will be saved into the database stored in Amazon
* **Community Based support**
  * In order to be continuously improving the application, we will be relying on the community (a.k.a users) to contribute providing other users with algorithms and data structures. 
  * The community will also be able to “Like or Unlike” when someone post a data structure or algorithm. The more likes it given, the more likely it would be downloaded by other users. Also, if the number of dislikes reaches a certain percentage (e.g. > 50%), then we will will automatically remove it
      * We can also add the feature that would allow people to comment on a post and give their feedback on what somethings could be changed. (similar to how Stack Overflow works)
* **Quizzes**
  * Another add on to the app would be the ability to test your understanding of either algorithms or data structures by taking a quiz
  * There would be some preloaded quizzes, the community will also be able to create quizzes themselves for either specific data structures/algorithms or broad questions to test your understanding of different algorithms. 

## Tools and Technologies
* AWS Dynamo Database
* Java
  * Application logic will be implemented in Java for the mobile device.
* Android Studio
  * IDE will be used for mobile development and testing.
* Google and Facebook API
  * Both APIs will be utilized to authenticate user login.
* JUnit testing
* Phabricator (Code Review)
* Pivotal Tracker
* CircleCi (Continuous Integration)

## Risk
1. Having a slow HTTPS request between the AWS Dynamo DB to the phone and running the process within the main thread
2. Not being able to catch all the targeted audiences due to the limitations of the Facebook and Google Login. 
3. Application might not be scalable to support more than 100 users at a time 

## Midpoint Milestone Goals (10/27/2016)
1. Dynamo database schema will be complete and implemented in the AWS. The algorithms, data structure, and software design patterns tables will be populated with 10 different pieces of information for each.
2. User interface of the android application is complete.
  * User will be able to login into the application with either Google account or Facebook account
  * User will be able to search for a specific data structure, algorithm, or software design patters via a search bar
  * For algorithms, users will be able to view a description, runtime, image, pseudocode and an informational link to a video about the topic. 

**If running behind of schedule:** 
  * We will not be implementing the Google Login.
  * We will not implement the search bar within the app. 

**If running ahead of schedule:**
  * Start creating the tables in both Dynamo DB and internal phone DB needed to store information about Quizzes.
  * Draw out the wireframes for how the screens will look on the phone as well as with user interactions.

## Final Goals (12/01/2016)
1. Incorporate quizzes to test knowledge of data structures and algorithms. Each quiz will be respective to each topic.
2. Implement community aspect feature where the user can add, edit, and remove algorithms and data structures while also ranking them with a like-dislike ranking system.

Here is our System Diagram
![System Diagram](https://github.com/J0S349/PocketCS/blob/master/wikiResourcesFolder/SystemDiagram.png)

## LINK TO PIVOTATRACKER

https://www.pivotaltracker.com/n/projects/1864279
