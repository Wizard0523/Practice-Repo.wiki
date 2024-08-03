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
What does require() do? <br>
How is it different than import? <br>

![image](https://github.com/user-attachments/assets/9fa2cf7c-a9eb-426b-b491-9848ce5f3e46) <br>

so, require and import are different ways to do the same thing, with a couple differences: <br>
* They have different syntax
* Require imports the entire module, whereas import allows you to import select functions.
* 

## http.createServer()
https://www.w3schools.com/nodejs/met_http_createserver.asp <br>

this method creates a server object, which listens to ports and responds to requests. A function can be specified to run when a request is received.

## Basic Node Server: <br>
![image](https://github.com/user-attachments/assets/796fa6ad-7c59-4e4c-8bed-f8734546ac86)
1. the http module is required (imported)
2. server object is created using http.createServer() method.
3. server.listen() method is called to have the server start listening to a port for requests.


When I try to add my changes I get this warning: <br>
![image](https://github.com/user-attachments/assets/891623e3-fc2d-40c6-86a5-b5756033df82) <br>

What is LF and CRLF?

# Requests and Responses
https://frontendmasters.com/courses/api-design-nodejs-v4/requests-responses/

