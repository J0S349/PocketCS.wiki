## Met on Sat (9/24/2016)
* Made sure that everyone knew what they were going to be working on for the following week
* Everyone should remember to keep Pivotal Tracker up-to-date with what they are doing
* Look into implementing Jenkins in AWS as well as setting up an API to manage the request from user to AWS DB

## Met on Sun (10/2/2016)
* Gabriel - made logo (will continue to improve time to time)
* stephen - made the splashscreen
* pepe - create in virtual environment
       - planning on running it on a virtualized environment
* joe - facebook login good to go
* button works
* sprint 2 - skeleton tests for integrations/unit tests
           - finish AWS setup (including database)

##Met on Saturday (10/8/16)
Stephen has completed the SQlite classes for the internal database that will be used to store the 
user's profile information and items such as data structures, algorithms and software design patterns.

Gabriel working on improving the application logo by adding color and creating a transparent image of icon.
Having issues setting up local dynamo database with Jose.

Joseph has completed the functionality to retrieve the information from the user's profile such as the full name, id and profile image.

##Met on Saturday (10/15/16)
Joseph has completed the Navigation drawer and the buttons for the dashboard. Removed the title bar form the splash screen and reconfigured the settings to navigate to settings screen.

Jose set up the database, and is currently working on the REST endpoints and the unit tests for accessing the database correctly. 

Gabriel made the database schema in Dynamo DB and placed at least one entry for each category. Also improved the PocketCS logo design for both the splash screen and app icon.

##Met on Tuesday (10/18/16)
###This is our board that we made on Fun Retro
To improve
- Need to use pivotal tracker more frequently such as updating and removing the tasks. (2 votes) 
- Be able to evenly distribute the work amongst team members working on specific part of the application (1 votes) 
- More time to meet up and work together on weekly goals. (1 votes) 
- More communication between members within FB to know what each member is up too and or if they are running into problems. (1 votes) 

Action items
- If one task is taking too long a group member can assist the other by researching or working alongside with them. (1 votes) 
- Research more on the backend side for AWS. as well as creating more time by destroying our other classes. (1 votes) 
- After each meeting, update the pivotal tracker along with after each class meeting catch up on how our sprint is doing. (1 votes) 

Went Well
- We had gotten far when it comes to the android side of the project when it comes to setting up Facebook Login and Database on phone. (3 votes) 
- The result of each meeting is always productive. (2 votes) 
- when we worked together as a team on certain things, we accomplished a lot within a well mannered time. (1 votes) 

##Met on Wednesday (10/19/16)
Jose and Gabriel are working on transferring from local dynamo database to AWS Dynamo DB and are also looking at ways to implement the REST Api.
Lastly, they are researching how to write and test Integration tests for the database.

Specifically, Gabe finished adding the categories table to the AWS database.

Steve has pushed the SQlite classes he created to Github along with writing up a unit test using Mockito.

Joseph has changed the default colors of the application along with created the "Settings" screen.
In addition to this, he has fixed the bug of not getting transferred to the "Dashboard" screen even if the user was logged in

##Met on Saturday (10/29/16)

- Gabriel & Jose finally connected to AWS and were able to successfully get the access and secret keys to contact to circleci with AWS. 

- Stephen created dropboxes for items in the Algorithm, Data Structures, and Software Design Patterns. 

- Joseph added tests to the frontend.

##Met on Saturday(11/5/16)
* Gabriel finished setting up all the able classes for all categories.
 Finishing up integrations tests.
* Jose is nearly done setting up rest endpoints.
* Steve wrote unit tests but having trouble seeing the test pass on CircleCi.
* Joseph working on writing integration tests for the Facebook SDK and writing additional tests using mockito.

##Met on Saturday(11/11/16)
* Gabe finished writing integration tests for the category classes and main classes for AWS tables. 
* Pepe finished up some rest endpoints and now working on finishing deploying the rest endpoints to the beanstalk instance. 
* Joe and Stephen wrote IT for FB API. now trying to add, delete, update with the endpoints. Need to also use actual data and not test/mock data.
* Stephen got the scroll view to work and added the 'add' and 'edit' buttons on the category screen. Next he will implement the actual 'data' screen so that the data is displayed and connected to the actual DB(AWS).

##Met on Monday(11/21/16)
* Gabe updated user schema and User java class.
* Joseph worked on displaying Facebook photo on navigation drawer with little success, currently working on quizzes.
* Stephen worked on making Category Data screen look user friendly, continuing to work on making helpful links linkable dynamically.
* Jose fixed error of finding REST endpoints, continues to work on other errors on backend. 