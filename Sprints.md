Overview of issues per sub-project and sprint can be found at our [Github Issue Boards](https://github.com/orgs/pokeclicker/projects)

## Sprint 1 (Feb 14-Feb 28) [Board](https://github.com/orgs/pokeclicker/projects/4)
In our first sprint meeting, we decided on the architecture and pipeline we were going to use for our web application. We decided together on using Kotlin for the backend, and React-Redux for the frontend. The project was split into backend, frontend and pipeline, to distinguish the issues and work. After this, we collected the issues we thought needed for our first sprint for each of the subparts of the project to reach our first milestone, and divided the issues among us. Our first sprint was aimed at setting everything up and creating a feeling of possible DevOps stacks and the architecture we would use.

### Report of sprint one:
In our first sprint, we had 11 issues planned and finished 10 of them. We are happy with how it went, and accept the fact that we have to take that one issue into our next sprint. Although the sprint planning resulted in many great tickets, some turned out to be not specific enough. For example: #8: Create the REST-API for the frontend was way to big and should have been split into multiple tickets from the start. We now had to do that during the sprint to keep the work overseeable and easier to separate. We learned from this to better inspect the tickets we made and really think about problems that could be caused by it.  

## Sprint 2 (Feb 28 - March 14) [Board](https://github.com/orgs/pokeclicker/projects/5)
In the planning for sprint 2 we decided on the issues we though were necessary to have a full working application running, however minimal. 

### Report of sprint two:
In this sprint we finished 19/20 issues, and we postponed that one issue since we determined that to not be part of the MVP. 

#### Backend:
For the backend we significantly improved the error logging to pinpoint where issues arised in our application and to be able to detect exceptions. We added websockets to asynchonrously communicate between the server and the frontend, for features such as retrieving the current balance and manually increases the balance when the Pokebal is clicked. We added a semaphore to prevent a user from opening multiple tabs to trick the server into incrementing their incomes. We finished the controllers for all the needed endpoints. We also made sure that the balance calculation of the user is done completely server side to prevent malicious intents of users trying to finagle funds. We increased the security of the system by making sure users are only detected by their tokens, so to authorize yourself you had to add a token to each request. This way, we achieved two advantages. Firstly, we made it possible to have a session-less application. Secondly, the only open attack vector is obtaining a token from another users.

#### Frontend:
We completed the authentication of the application, making use of cookies to avoid having to log in every time you open the application. We added the interface that made it possible to manually click the Pokeball to gain funds. Lastly, we massively the architecture of the frontend by making use of application wide state management. This way we avoid the usage of legacy frontend tools such as jQuery. 