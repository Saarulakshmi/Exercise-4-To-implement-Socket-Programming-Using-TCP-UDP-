# Exercise 4: To Implement Socket Programming Using TCP/UDP

## Aim

To implement socket programming using TCP and UDP protocols for communication between a client and a server.

## Algorithm

### TCP Socket Programming

**Server Side:**

1. Start the program.
2. Create a TCP socket using SOCK_STREAM.
3. Bind the socket to an IP address and port number.
4. Listen for incoming client connections.
5. Accept the client connection.
6. Receive data from the client.
7. Send a response to the client.
8. Close the connection and socket.
9. Stop the program.

**Client Side:**

1. Start the program.
2. Create a TCP socket.
3. Connect to the server using its IP address and port number.
4. Send data to the server.
5. Receive the server's response.
6. Display the received message.
7. Close the socket.
8. Stop the program.

### UDP Socket Programming

**Server Side:**

1. Start the program.
2. Create a UDP socket using SOCK_DGRAM.
3. Bind the socket to an IP address and port number.
4. Receive data from the client using recvfrom().
5. Send a response using sendto().
6. Close the socket.
7. Stop the program.

**Client Side:**

1. Start the program.
2. Create a UDP socket.
3. Send data to the server using sendto().
4. Receive the server's response using recvfrom().
5. Display the received message.
6. Close the socket.
7. Stop the program.

## Procedure for Executing the Program

1. Create a socket using Python's socket module.
2. For TCP, create a stream socket using SOCK_STREAM.
3. For UDP, create a datagram socket using SOCK_DGRAM.
4. Bind the server socket to an IP address and port.
5. Start the server and wait for client communication.
6. Run the client and send a message.
7. Receive the response from the server.
8. Close the socket after communication.

## Program

### TCP Program

**Server**

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

server.bind(("localhost", 5000))

server.listen(1)

print("Waiting for connection...")

conn, addr = server.accept()

print("Connected:", addr)

data = conn.recv(1024).decode()

print("Client:", data)

conn.send("Hello from TCP Server".encode())

conn.close()

server.close()
```

**Client**

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

client.connect(("localhost", 5000))

client.send("Hello from TCP Client".encode())

data = client.recv(1024).decode()

print("Server:", data)

client.close()
```

### UDP Program

**Server**

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

server.bind(("localhost", 5001))

print("Waiting for message...")

data, addr = server.recvfrom(1024)

print("Client:", data.decode())

server.sendto("Hello from UDP Server".encode(), addr)

server.close()
```

**Client**

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

client.sendto("Hello from UDP Client".encode(), ("localhost", 5001))

data, addr = client.recvfrom(1024)

print("Server:", data.decode())

client.close()
```

## Output

### TCP Server

<img width="552" height="113" alt="image" src="https://github.com/user-attachments/assets/ee43fac6-945e-4f22-9ff7-54c8a1c341ae" />


### TCP Client

<img width="532" height="52" alt="image" src="https://github.com/user-attachments/assets/40866db5-c1ac-4a58-8ed4-dbb0e273514c" />


### UDP Server

<img width="541" height="82" alt="image" src="https://github.com/user-attachments/assets/8979808f-9f06-454c-9152-102a5bfe0b89" />

### UDP Client

<img width="530" height="52" alt="image" src="https://github.com/user-attachments/assets/70901be7-d017-4c4a-a8bc-3de443c16c13" />


## Result

Thus, socket programming using TCP and UDP was successfully implemented, and communication between the client and server was established.
