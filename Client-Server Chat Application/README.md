# Java Client-Server Chat Application

## Project Overview

The Java Client-Server Chat Application is a console-based messaging system that enables communication between a client and a server over a TCP connection.

The application uses Java Socket Programming to establish a connection and exchange messages between two applications. The server listens for incoming client connections, receives messages, and sends responses back to the client.

## Features

- TCP-based client-server communication.
- Socket programming using Java.
- Real-time request and response messaging.
- Server listens on port `2100`.
- Console-based user interaction.
- Message exchange using input and output streams.
- Connection termination when the client enters `end`.

## Technologies Used

- Java
- Core Java
- Java Networking (Socket Programming)
- TCP/IP
- Input/Output Streams

## Project Architecture

The application consists of two Java programs:

### 1. ChatServer.java

- Creates a server using `ServerSocket`.
- Listens for client connections on port `2100`.
- Accepts an incoming client connection.
- Receives messages from the client.
- Sends responses back to the client.

### 2. ChatClient.java

- Establishes a connection with the server using `Socket`.
- Connects to `localhost` on port `2100`.
- Sends messages to the server.
- Receives and displays server responses.
- Ends communication when the user enters `end`.

## Project Structure

```text
Client-Server Chat Application/
│
├── ChatServer.java
├── ChatClient.java
└── README.md
```

## How to Run the Project

### Prerequisites

- Java JDK installed.
- Terminal or command-line interface.
- Two terminal windows for running the server and client.

### Step 1: Compile the Java Files

Open the project directory and execute:

```bash
javac ChatServer.java ChatClient.java
```

### Step 2: Start the Server

Open the first terminal and execute:

```bash
java ChatServer
```

The server will start listening on port `2100` and wait for a client connection.

### Step 3: Start the Client

Open a second terminal and execute:

```bash
java ChatClient
```

The client will connect to the server running on localhost.

### Step 4: Exchange Messages

- Enter a message in the client terminal.
- The server receives and displays the message.
- Enter a response in the server terminal.
- The client receives and displays the response.
- Enter `end` in the client to terminate the connection.

## Java Concepts Demonstrated

- TCP Socket Programming
- Client-Server Architecture
- Java Networking API
- InputStream and OutputStream
- BufferedReader
- PrintStream
- Exception Handling
- Resource Management

## Future Enhancements

- Support multiple clients simultaneously.
- Implement multithreaded client handling.
- Add a graphical user interface.
- Introduce username-based communication.
- Improve connection handling and error management.

## Author

**Manmath Vyankatkar**

Computer Science Graduate | Java Developer

GitHub: https://github.com/Manmathvyankatkar
