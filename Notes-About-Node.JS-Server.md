# Intro
## What is Node.JS?

It is a **runtime environment** for JavaScript. A runtime environment is the hardware and software that allows code to be executed. In other words, Node allows java script code to execute. Java Scripts' most common environment is in the browser. 

Q. What examples of runtime environments are there for other programming languages? <br>
A. C and C++ don't have runtime environments. Now I'm more confused, I've got to backtrack..

I'm following this course: <br>
https://frontendmasters.com/courses/api-design-nodejs-v4/tooling-overview/

and here is a link to Node's docs: <br>
https://nodejs.org/en/learn/getting-started/introduction-to-nodejs

## Tools:
* Node.JS -- JS runtime environment
* Express -- an API **framework** for Node. What is a framework? Express builds on the HTTP module; in other words, it abstracts the http module for ease of use.
* Postgres -- a **database** (DB)
* Prisma -- object oriented approach to interacting with DB
* Render -- used for **hosting**? What is hosting?

# Creating an HTTP Server
## http.createServer()
https://www.w3schools.com/nodejs/met_http_createserver.asp <br>

this method creates a server object, which listens to ports and responds to requests. A function can be specified to run when a request is received.

## Basic Node Server: <br>
![image](https://github.com/user-attachments/assets/796fa6ad-7c59-4e4c-8bed-f8734546ac86)
1. the http module is required (imported)
2. server object is created using http.createServer() method.
3. server.listen() method is called to have the server start listening to a port for requests.

What does require() do? <br>
How is it different than import? <br>

![image](https://github.com/user-attachments/assets/9fa2cf7c-a9eb-426b-b491-9848ce5f3e46) <br>

so, require and import are different ways to do the same thing, with a couple differences: <br>
* They have different syntax
* Require imports the entire module, whereas import allows you to import select functions.
* 

When I try to add my changes I get this warning: <br>
![image](https://github.com/user-attachments/assets/891623e3-fc2d-40c6-86a5-b5756033df82) <br>

What is LF and CRLF?

# Requests and Responses
https://frontendmasters.com/courses/api-design-nodejs-v4/requests-responses/

## req and res

req is an object that holds information about the request that triggered the event.

Q. What is an event? <br>
A. An event occurs when a user interacts with the webpage html. For example, a user clicks a button, or inputs in a form. There are also other types of events beside html events.

res is an object that holds information about in response to the request. The res object is tied to the specific req instance that triggered the event. 

Does the order of these arguments matter? <br>
Yes, they are positional arguments. I.e. you can name them anything as long as they are in the order of request, response.

## HTTP requests
https://arjunaravind.in/blog/how-does-http-work/

HTTP is a protocol for transporting data. It happens in the application layer.

![image](https://github.com/user-attachments/assets/1fadf306-55b7-41a4-a721-7b25d773750c)

# Anatomy of an API
### Server
A server is a computer that stores and serves files when requested by a client. To reach the server, a client must know the servers IP address. Clients can request a server's IP address by contacting a DNS server, which is basically a map: URL --> IP address. When the client receives the IP address, it can request files from the server.

### IP
Each machine has a unique IP address. Each machine can have many ports.

### Port
A server operates through a port. For the most part, there can only be one server, on a machine, per port. A request comes in through the port, the server operates on the request, and sends a response back out through the port, like a ship loading and unloading supplies at the dock.

The combination of IP and port is the address to the server. Example address: 192.14.126.37:5000, where 5000 is the port.

### Route
A route is a combination of an HTTP method and a URL path.

Example: GET /api/user/john

The API has functions that respond to different routes. 

Q. When is a POST method used? <br>
A. example: a user inputs their name into a form, and presses submit. A POST method could be used to send the input to the server.

A route handler responds to routes and performs some function.

# Creating An Express Server
![image](https://github.com/user-attachments/assets/9e0ded1a-a97e-4ce6-acb4-b568d7436439)

![image](https://github.com/user-attachments/assets/28e37f27-4895-4faa-9800-fc6bf367ca90)


