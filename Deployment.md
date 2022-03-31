- [Architecture](# Architecture)
- [Demo-WebSite](# Demo)

##  Architecture
You have probably heard of MEAN (MongoDB, Express, AngularJS, Node.js) or MERN (just swap Angular with React). It is a common web development stack that covers most of the technology involved in building an application.


![image](https://user-images.githubusercontent.com/75055731/161111080-873ffbea-07b6-4b51-b883-f95ad2092e93.png)

The client is written in React and is downloaded onto your phone or computer when you visit the site. This is the code that causes the application UI to display in your browser and handles input from the user.
The server side code is written in Node.js and is running off in a datacenter somewhere. This code will respond to requests from the user initiated by the client side code and handle saving and retrieving data from the database.
The MongoDB database is also a server running in a data center. It might be on the same server (remote computer) as the Node.js code, or it might be on another one. This is where the data for the application will be stored.
This architecture is often referred to as a simple "monolith", as opposed to newer styles of either microservice architecture or serverless architecture. I'll go over those in upcoming blog posts.

## Demo
### Sign-in
![image](https://user-images.githubusercontent.com/75055731/161111291-8b971845-aa39-472a-9e93-463888f044c7.png)

### Login
![image](https://user-images.githubusercontent.com/75055731/161111396-1783bd1d-4b3d-47a1-beb6-bc281063cd6a.png)

### Home-Page
![image](https://user-images.githubusercontent.com/75055731/161111490-5803e99a-3cb5-44f2-ab41-080e35437a87.png)

### Add-Task
![image](https://user-images.githubusercontent.com/75055731/161111556-17042b92-8c79-4319-83ba-67272bd4a22c.png)

### Edit-Task
![image](https://user-images.githubusercontent.com/75055731/161111608-e550d1a1-5dcb-411d-9400-90156bcbf21c.png)

### Delete-Link_Herf
![image](https://user-images.githubusercontent.com/75055731/161111684-bc845e66-0438-4ee6-843e-4e99f8c95309.png)



