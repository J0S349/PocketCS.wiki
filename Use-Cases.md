## Requirements Table
### Stakeholders: Computer science students, developers, professors.
### Actors: Computer Science students
Identifier | Priority | Requirements
------------ | ------------- | -------------
REQ-1 | 5 | The system must allow the user to register and login. 
REQ-2 | 5 | The system should display to the user, who’s already logged in, the main data components such as an algorithm they had chosen to analyze.
REQ-3 | 5 | The system should be deployed with pre-installed data structures, algorithms, software designs
REQ-4 | 4 | The system should display a search bar in which the users can search for data structures, algorithms, or software designs, created by other users, or the predefined items. 
REQ-5 | 2 | The application opens with a splash screen while loading data in the background.
REQ-6 | 3 | The system should be able to allow users to take quizzes with regards to data structures, algorithms, software design patterns
REQ-7 | 3 | The system should allow users to be able to access a community platform

## Use Case Table
Actors | Actor's Goals | Use Case Name
------------ | ------------- | -------------
User | Take DS, Alg,Software Design quiz | TakeQuiz (UC-1)
User | User add self-created quiz | CreateQuiz(UC-2)
User | View elements entered by community | ViewItems(UC-3)
User | User selects an item to be downloaded into their personal profile | DownloadItem(UC-4)
User | Once taken to DS screen, clicks on search bar to search for specific DS. | Search (UC-5)
User | User adds item(DS, SD, or algo.)  from the app | AddItem(UC-6)
User | Edits item( DS, SDP, Algo) from the app | EditItem(UC-7)
User | User deletes (DS, SDP, algo) from the app | RemoveItem(UC-8)
User | Provides a ranking to item found within community | RankItem(UC-9)

## Use Case Diagram
![Use Diagram ](https://github.com/J0S349/PocketCS/blob/master/wikiResourcesFolder/UseCaseDiagramPocketCS.png)

3) Use Case
//Item: data structure, software design, and/or algorithm 
***
### ViewItems UC-#5:  Once taken to a specific items’ screen, clicks on search bar to search for a specific item.
**Related Requirement:** List of the requirements that are addressed by this use case
Must be a valid user (logged into app)
Must know what kind of specific item they want to search for in the database.


**Initiating Actor:** User


**Actor’s Goal:**
 User wants to search for a specific item in the database that others have created through the community part of it.  


**Participating Actors:** Actors that will help achieve the goal or need to know about the outcome
System
user


**Preconditions:** What is assumed about the state of the system before the interaction starts
A user has logged in
Has clicked on the search bar and selected which type of item(data structure, software design, or algorithm) they want to search for in the database.


**Postconditions:** What are the results after the goal is achieved or abandoned; i.e., what must be true about the system at the time the execution of this use case is completed
Queries the database in such a way it brings back all specific items the user has entered into the search bar and displays the item so that the user can click on them individually. 


**Flow of Events for Main Success Scenario:** <br>
→ 1. User types into search bar what specific item they would like to search for in the database after selecting which type of item they want via drop-down panel. After that they click enter.


← 2. The system enters the query into the database and retrieves the appropriate item according to the query’s input. 
← 3. The system then displays the name, as a clickable button of all relevant items in association to the query. 


**Flow of Events for Extensions (Alternate Scenarios):** <br>
What could go wrong? List the exceptions to the routine and describe how they are handled <br>
→  1a. User enters a specific item that does not exist in the database. 
←  2a. Displays that the requested data is unavailable. 


**Analyst:  Gabriel Zapata** 
***



***
### Use Case UC-#6:    AddItem
**Related Requirement:** REQ-1, REQ-3, REQ-4, and REQ-5


**Initiating Actor:** Customer


**Actor’s Goal:** To add a new algorithm or data structure to the local database.


**Participating Actors:** System Database


**Preconditions:** 
The Customer is logged in and selects from the main menu a category such as Algorithms or Data Structures and sees a list of the content pertaining to the category displayed. The button to add new content in that category is also displayed.


**Postconditions:** 
Once the button to add new content is pressed, prompts for user input shall be displayed, such as asking for the name of the algorithm, the description, the runtime, and the pseudocode. Once submitted, the new content is added to the list and the database. The Customer would see the list with the added content.


**Flow of Events for Main Success Scenario:** <br>
--> 1. The Customer presses the AddItem button <br>
<-- 2. Prompts are displayed by the System asking for the name of content, description, Runtime, and Pseudocode.<br> 
--> 3. The Customer enters the new content in the text fields and submits.<br>
←  4. The System stores the new data in the System Database and in the list of contents.<br>


**Flow of Events for Extensions (Alternate Scenarios):** <br>
Customer submits empty prompt <br>
      <--  a. System catches error and prompts the Customer in red to fill in the empty fields or exit<br>
      -->  b. The Customer fills each text field and submits or exits the prompt.<br>
**Analyst: Stephen Negron**
***
MIDPOINT MILESTONE GOALS MET:
Dynamo database schema will be complete and implemented in the AWS: 100%
Item tables will be populated with 10 different pieces of information for each: 100%
User will be able to login and out of the app through google or facebook: 100%
User will be able to search for a specific data structure, algorithm, or software design pattern via a search bar: 0%
For algorithms, users will be able to view a description, runtime, image, pseudocode and an informational link to a video about the topic: 50% 

