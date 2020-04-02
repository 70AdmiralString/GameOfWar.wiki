This is mainly a client-side application, meaning that almost all the computations are done locally on the client machine. The server should only produce the pages and dispatch the messages between clients. This prevents the server from being overloaded with computations, reduces the amount of data that has to be sent across the net and (maybe) makes the app faster.

# Client
The engine is written in Python3 and embedded into the html page using the Brython JavaScript library (https://brython.info/). Each page is written in HTML and we are using the Bootstrap CSS library (https://getbootstrap.com/) for the page rendering. The Python3 python-socketio library (https://python-socketio.readthedocs.io/en/latest/) will be used for client-server communication (hopefully, we are still not sure it works with Brython).

### Engine (_Board_ class)
This is where all the game-related computations are done, where the status of the game is kept, and where moves are validated. The engine itself is a Python class, representing the board of the game.

### Frontend
This is the HTML/CSS page representing the game to the final user. It is produced by the server, and interacts with the engine via event calls. Brython scripts will be used in place of JavaScript to implement interactive features, react to events, and interact with the engine.

### Communication
This will be a Brython script in the game page. Hopefully, we will be able to use Socket.IO to keep track of the server events and to send the board status to the server for dispatch to the other player.

**A detail of the implementation:** Ideally, we should be able to send the whole instance of the _Board_ class (i.e. the engine object) with all attributes and methods as a JSON object through Socket.IO. This is quite surely not the most efficient way of accomplishing this task, but is definitely one of the easiest (if it works). We might need a method to swap the roles of the two players before sending the class to the server, so that the other user can immediately interact with the board as soon as she receives the object from the server.

# Server
The server will be developed in Python3 using the Django framework (https://www.djangoproject.com/). Server's tasks will be:
- managing rooms and user interactions,
- dispatching messages between users in the same room.

As the main work is to be done on the client's side, we will first develop the client code and then the server code (more details to follow).