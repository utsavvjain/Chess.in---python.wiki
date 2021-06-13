# What is Chess.in?
Chess.in is a multiplayer desktop chess game that allows users to play chess with their friends connected over a local area network. The thing that makes it different from other chess applications is it can be played by multiple users, two users per game.
Chess.in uses a move generator that is capable of generating all possible valid moves of every chess piece. With network programming as its backbone, it uses an in-house developed networking framework for communicating with the server. Tkinter module is used for completing GUI requirements along with some in-house developed GUI components.

## About application
The server-side and client-side scripts are both developed in python, without using any third-party external libraries. Client pull style of network communication is implemented in this project, the client (chess application) makes a request at regular intervals for various resources which are responded to by the server. The game server is a multithreaded server which means when a client sends a request, a thread is generated through which the client can communicate with the server, making server capable of handling copious amounts of requests at a particular time.

## Playing instruction and game rules
The user has to first log in with his username and password. If the user is not registered then the username and password should be added as key-value pair in a file named users.txt (a server-side dependency).
Once logged in following is the general flow of the game.
* Each player can send invitations to other players inviting them to play 
* Each player can respond to an invite by either accepting or rejecting the invite.
* Once an invite is accepted by the recipient the game starts.
* The player who sent the invitation is awarded white pieces and hence makes the first move.
* The recipient is awarded black pieces.
* Each player can play a valid move and then wait for the other player.
* While in the game the player will not be visible to other non-playing players and he/she is forbidden to send or accept invitations.
* The option to chat is only available when two players are in-game with each other.
* When the game is over the users are again allowed to send or accept invitations thus starting a new game. 
* If either of the players leaves the game, the other player is automatically declared as the winner.
* Player can see his opponent moves at any point of time in notification window along with a timestamp.

## GUI Description
The game GUI consists of a chessboard in the center and a panel on the left side of the game window. The panel has buttons to show the main feed, active users, invitations, and chatbox. In the main feed, there is a notification window that shows all the notifications to the user. When a user receives an invitation or chat, a small red dot appears on the invitation or chat icon. A notification stating the same is also shown in the notification window. The bottom of the panel shows who's turn it is to play. When a user receives a check or performs an illegal move a text in red color appears in the panel.

* For a video demo please refer to [Chess.in demo vedio](https://github.com/utsavvjain/Chess.in---python/raw/main/demo.mp4)
## Game Screenshots

![Authentication window](https://github.com/utsavvjain/Chess.in---python/blob/main/image/authentication_window.png)


![Ui after login](https://github.com/utsavvjain/Chess.in---python/raw/main/image/ui_after_loggin.png)


![active_users](https://github.com/utsavvjain/Chess.in---python/blob/main/image/active_users.jpg)


![invitations](https://github.com/utsavvjain/Chess.in---python/blob/main/image/invitations_.jpg)


![chat_recv](https://github.com/utsavvjain/Chess.in---python/blob/main/image/chat_recv.jpg)


![Two players playing](https://github.com/utsavvjain/Chess.in---python/raw/main/image/main_ui.png)

## Code structure and files description
* network_server > This folder contains the server-side part of network framework.
* network_client> This folder contains the client-side part of network framework.
* network_client> This folder contains common files required by both client-side and server-side part of network framework.
* server> This folder contains the server-side script of the game.
* client> This folder contains the file chess.py along with some other files for GUI, chess.py is the entry point of the game.
* common> This folder contains files that are needed by both client-side and server-side scripts.
* image> This folder contains all the image assets required by the game.

## Installation Instructions
`git clone https://github.com/utsavvjain/Chess.in---python.git`<br/>
### Prerequisites
* Python 3.7 and above.  

## Steps to run 
###  Server
To start the server, run `python server/server.py`<br/> 
**Dependencies** 
* The working folder should contain a file named server_conf.cfg having a JSON string that contains fields host and port, a sample has been shown.  
`{  
"host" : "localhost",  
"port" : 5500  
}`  
* The working folder should contain a file name users.txt having JSON string with username as key and password as value, a sample has been shown.<br/>
`{"amit": "amit","rohan" : "rohan"}`

### Client
To start the game, run `python client/chess.py`<br/>
**Dependencies** 
* The working folder should contain a file named server.cfg having a JSON string that contains fields host and port, a sample has been shown.  
```{
"host" : "localhost",    
"port" : 5500  
}```
  
## Bibliography
1. www.icons8.com