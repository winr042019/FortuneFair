# Architecture
## Client: layers
### Presentation (MVC)
* Model represents input state  
* View is view  
* Controller changes model depending on user's actions  
### Application
Determines user actions
### Business logic
Plays a game, invokes communicator
### Infrastructure
Handles comminication to server, wallets and probably files
## Server
May serve as a mediator between multiple players

Server uses commands to log and process games and financial operations