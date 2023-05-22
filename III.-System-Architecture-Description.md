### 1. Overview of Modules/Components:

![overview-of-modules-components](uploads/bbbb6f3b43bcd13793f3357fb220351d/overview-of-modules-components.png)<span dir="">The Modules/Components diagram describe the communication between the client and server, and how the server is distributed in order to improve the performance and scalability for later on.</span>

<span dir="">The Server will handle request from Client thourgh **API endpoint.** In order to make sure the request not come to wrong people, the app will add a security layer, by using **OAuth 2.0** protocol (Open Authorization 2). The server will use the third party, which is **Google Oauth**, to verify the authorization. To access the data, the client must login using Google Account (the university account), then Google will authenticate the user and send the confirmation to the server to indicate which user has login.</span>

<span dir="">In terms of handling data, the Server will be the central component, which exchanging the **text data** (small memory) through **MongoDB Server**, and store Binary/File data (have large memory) on **Firebase Cloud Storage**.</span>

### 2. Structure and Relationship:

![structure-and-relationship](uploads/0160c4e9b16fafc372de98add3cac9cf/structure-and-relationship.png)

### 4. Deployment:

![image](uploads/b22cb7b037c15d6d7725f9421cd92fe5/image.png)

For deployment, we use gitlab runner to deploy our web application automatically on the cloud service. Docker is to create a secure minimized packaged version of the application to deploy to Fly.io - a free and user-friendly cloud service that is based on firecracker.