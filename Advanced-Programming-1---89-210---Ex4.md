# 1 Intro
In this exercise, you will be adding a client and a server to your program using sockets. The client
represents a driver, which registers to the 'Taxi Center', and gets trips based on its location. The server
is left with the rest of the logic from the previous exercise. This exercise you will use UDP connection
we studied in class. Please make sure you understand this concept. In the following exercise we will
switch to TCP connection as it is more appropriate to this scenario (why?). We want you to experience
both connections and for this reason we will use both.

# 2 Implementation
## 2.1 Client
The client here will be a driver. Every client will run in a dierent process. First, it needs to receive
the driver's information from the console, exactly as in last exercise - except one change (explained
in the next section). It will then create a driver object, and send it to the server via the socket you
created. The server will respond with the corresponding vehicle. Afterwards, the client will wait for a
trip. Then, every time he gets a 'go', he will move one step on the grid, and wait for next 'go'. This
is opposed to previous exercise. The general interaction between the client and the server is displayed
in the diagram below.

## 2.2 Server
Most of the server code is already implemented from last exercise. You need to remove the reception
of drivers inside the server, and instead, having a new operation - which will get the number of drivers
it's expecting to get, and register them inside its lists. The process of receiving a driver, will follow a
response in the form of a vehicle. The rest of the operations should stay the same.

