# Chess.in -A multiplayer chess game
## Introduction
Chess.in is a multiplayer chess game which allows user to play chess with their friends connected over a local area network. The user can also chat with his/her opponent making it as one of the key feature of this game.
## About
This game includes a chess engine that can generate all possible valid moves of every piece. It uses an in-house developed networking framework for communicating with the server and the framework uses TCP/IP protocol. Tkinter module is used for GUI requirements along with some in-house developed GUI components. The game GUI consists of a chessboard in the center and a panel on the left side of the game window. The panel has buttons to show the main feed, active users, invitations, and chatbox. The chatbox option is disabled initially and gets enabled once 2 users are connected. In the main feed, there is a notification window that shows all the notifications to the user. When a user receives an invitation or chat, a small red dot appears on the invitation or chat icon. A notification stating the same is also shown in the notification window. The user has the option to either accept or decline an invite from other users. The user which sends an invitation is allotted with white pieces and the user which receives an invitation is allotted black pieces. The bottom of the panel shows who's turn it is to play. When a user receives a check or performs an illegal move a text in red color appears in the panel.
* For a video demo please refer to [Chess.in demo vedio](https://github.com/utsavvjain/Chess.in---python/raw/main/demo.mp4)
## GUI of game
* The authentication window

![Authentication window](https://github.com/utsavvjain/Chess.in---python/blob/main/image/authentication_window.png)

* The UI after the user login 

![Ui after login](https://github.com/utsavvjain/Chess.in---python/raw/main/image/ui_after_loggin.png)

* Two users connected to server 

![two_users](https://github.com/utsavvjain/Chess.in---python/raw/main/image/sending_invite.png)

* When two players are playing

![Two players playing](https://github.com/utsavvjain/Chess.in---python/raw/main/image/main_ui.png)

## Installation
`git clone https://github.com/utsavvjain/Chess.in---python.git`<br/>
`cd Chess.in---python`

## Commands
###  Server
To start the server, run `python server/server.py`<br/> 
**Dependencies** 
* The working folder should contain a file named server.cfg having a JSON string which contains fields host and port, a sample has been shown.  
`{  
"host" : "localhost",  
"port" : 5500  
}`  
* The working folder should contain a file name users.txt having JSON string with username as key and password as value, a sample has been shown.<br/>
`{"amit": "amit","rohan" : "rohan"}`

### Client
To start the game, run `python client/chess.py`<br/>
**Dependencies** 
* The working folder should contain a file named server_conf.cfg having a JSON string which contains field port, a sample has been shown.  
`{  
"port" : 5500  
}`  
