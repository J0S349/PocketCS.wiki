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
