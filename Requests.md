# Requests
## Client
name|function|comment
:-|:-|:-
joinGame|ask to join a free game or to create one and start waiting|
## Server
name|function|comment
:-|:-|:-
joinConfirmation|reply to join game by sending the game the player was put in
reloadGame|ask the client to reload the state of their game by sending them a new game state
startGame|ask the client to stop waiting and start the game
