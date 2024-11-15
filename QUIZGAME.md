Quiz Game Project Description
This project is a client-server based quiz game written in Java. The user connects to the server through the client program and answers quiz questions provided by the server in real-time. After submitting an answer for each question, the server evaluates whether the answer is correct and provides feedback. Once all the questions are answered, the client can view the final score.

Project Structure
This project is divided into two parts: the server and the client, which communicate using Java Sockets. The server manages the quiz questions and handles communication with the client, while the client receives questions from the server, sends answers, and receives feedback.

Server:
The server starts communication when a client requests a connection.
The server manages a list of quiz questions and sends them to the client one by one.
The server compares the answer received from the client with the correct answer and sends feedback.
After all questions are answered, the server sends the final score to the client.
Client:
The client connects to the server to start the quiz.
The client receives questions from the server, enters the answer, and sends it to the server.
The client displays feedback provided by the server.
After all the quiz questions are finished, the client receives the final score from the server and displays it.
Features
1. Quiz Start
The quiz starts when the client connects to the server.
The server sends the first question to the client.
The client receives the question, takes input from the user, and sends the answer to the server.
2. Question Evaluation and Feedback
The server evaluates the client's answer by comparing it with the correct answer and sends feedback: "Correct!" or "Incorrect!"
The client receives and displays the feedback from the server.
3. Final Score
After all questions are answered, the server calculates and sends the final score to the client.
The client displays the final score.
4. Exception Handling
Proper exception handling is implemented to deal with issues such as client-server disconnection or other unexpected errors.
How to Use
1. Run the Server:
The QuizServer should be run first. The server waits for a client connection and, once a connection is established, starts sending quiz questions.
2. Run the Client:
The client connects to the server and starts the quiz. The client submits answers for each question and receives feedback from the server.
3. Quiz Progression:
The client receives questions from the server one by one and answers each question.
After submitting the answer, the server evaluates the answer and sends feedback back to the client.
4. View Final Score:
Once all the questions are answered, the server sends the final score to the client.
The client displays the final score, marking the end of the quiz.
Project Overview
Server Code Explanation
The server is implemented in the QuizServer.java file. It waits for client connections, sends quiz questions to connected clients, and evaluates the answers. The server supports multiple clients by allocating a new thread for each client, thus handling multiple connections concurrently.

Client Code Explanation
The client is implemented in the QuizClient.java file. After connecting to the server, the client receives the questions, takes input from the user, and sends the answers to the server. The client then displays feedback for each answer and shows the final score when the quiz ends.

You can find the source codes you need in my quiz-game code page.