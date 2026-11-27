# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
## Server:
```

import socket

# Create a TCP socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define host and port
host = '127.0.0.1'
port = 12345

# Bind the socket to the address
server_socket.bind((host, port))

# Listen for client connections
server_socket.listen(1)

print("Server is waiting for client connection...")

# Accept client connection
client_socket, address = server_socket.accept()

print("Connected to:", address)

# Receive message from client
message = client_socket.recv(1024).decode()

print("Message received from client:", message)

# Send the same message back
client_socket.send(message.encode())

print("Echo message sent to client.")

# Close connections
client_socket.close()
server_socket.close()
```
## client :
```

import socket

# Create a TCP socket
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define server address
host = '127.0.0.1'
port = 12345

# Connect to the server
client_socket.connect((host, port))

print("Connected to Echo Server.")

# Get message from user
message = input("Enter a message: ")

# Send message to server
client_socket.send(message.encode())

# Receive echoed message
response = client_socket.recv(1024).decode()

print("Message received from server:", response)

# Close connection
client_socket.close()
```
## OUPUT
<img width="1917" height="1110" alt="image" src="https://github.com/user-attachments/assets/d6575069-f6c3-493b-b939-4d82800bef2d" />
<img width="1917" height="952" alt="image" src="https://github.com/user-attachments/assets/7235456e-668e-40df-ab2d-4474ca3cc941" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
