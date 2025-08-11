# java_chat_app
Java Chat Application
This is a socket-based chat application built in Java, enabling real-time text communication between multiple clients via a central server. The application uses Java Sockets for networking and supports both console-based and graphical user interface (GUI) clients.

Key Features:
Client-Server Architecture – A server listens for incoming connections and handles message broadcasting.
Multiple Clients Support – Many users can join the chat simultaneously.
GUI Client – A user-friendly interface for sending and receiving messages (implemented in ClientGui.java).
Console Client – An alternative command-line interface (Client.java).
Real-Time Messaging – Messages are sent instantly across all connected clients.

Technologies Used:
Java (Core + Networking)
Swing/AWT (for GUI)
Socket Programming (TCP protocol)

How It Works:
Start the Server.java file to listen on a specified port (e.g., 5500).
Run one or more ClientGui.java or Client.java instances to connect to the server.
Clients can send messages that are broadcast to all other connected users.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4c318cef-4edb-4041-ad94-390ce6b8f396" />



