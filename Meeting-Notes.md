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

##Met on Saturday (10/19/16)
Jose and Gabriel are working on transferring from local dynamo database to AWS Dynamo DB
Both team members are also looking at ways to implement the REST Api.
Lastly, they are researching how to write and test Integration tests for the database.

Specifically, Gabe finished adding the catefory table to the database.

Steve has pushed the SQlite classes he created to Github along with writing up a unit test using mockito.

Joseph has changed the default colors of the application along with created the "Settings" screen.
In addition to this, he has fixed the bug of not getting transfered to the "Dashboard" screen even if the user was logged in