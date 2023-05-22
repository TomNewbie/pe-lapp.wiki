# Implementation Details of Front-End:

### Dependencies

The front-end project is built using the following technologies and dependencies:

* **React**: React is a JavaScript library for building user interfaces. It's a key technology in  front-end project, providing a component-based approach to building UIs and managing state.
* **Tailwind CSS**: Tailwind CSS is a utility-first CSS framework. It allows rapidly build custom user interfaces by composing pre-defined utility classes. It offers a highly customizable and responsive design system.
* **Ant Design**: Ant Design is a popular UI library for React. It provides a set of ready-to-use components with a consistent design language. We specifically using Ant Design for search functionality.
* **Chart JS**: Chart JS is an open-source JavaScript library that allows to create interactive and visually appealing charts and graphs on web pages. It provides simple and flexible API for creating a wide range of chart types, including line charts, bar charts, pie charts, doughnut charts, radar charts, and more.

### Folder structure

```plaintext
client
├── public
│   └── <front-end's asset>
├── src
│   ├── components
│   │   └── <reusable UI components>
│   ├── hooks
│   │   └── <custom hooks>
│   ├── pages
│   │   └── <individual page components or route handlers>
│   ├── services
│   │   └── <service modules>
│   ├── utils
│   │   └── <utilities code for the server>
└── <project config files>
```

- **client**: This is the root directory for the client-side code of our application.
  * **public**: This directory typically contains static assets such as HTML files, images, and other resources that are publicly accessible by the client.
  * **src**: This directory contains the source code for client-side application.
    * **components**: This directory holds reusable and modular components that are used to build the user interface.
    * **hooks**: This directory contains custom hooks, which are reusable functions that provide common functionality or state management logic. <span dir="">These hooks can be used throughout our application to manage state, handle side effects, or encapsulate complex behavior.</span>
    * **pages**: This directory typically includes individual page components or route handlers. <span dir="">These pages include components from the </span>**`components`**<span dir=""> directory to compose the user interface for each route.</span> Each page represents a specific route or view in our application. Here we divide into 3 folder and one file:
      * lecturer (pages in lecturer view), student (pages in student view), common (pages for guest view)
      * App.js : a container that renders all the components, pages, manages the routing and navigation between different pages and defines the overall behaviour of the application
    * **services**: This directory may contain service modules that handle communication with the server, API requests, or other external services. <span dir="">These services help abstract away the details of server communication and provide a clean interface for interacting with back-end.</span>
    * **utils**: This directory includes utility functions or helper modules that provide commonly used functionality across your application.
  * **config**: This refers to configuration files specific to your project. These files might include build configurations, environment variables, or other project-specific settings. The exact files present in this section would depend on the specific tools and frameworks used in our project.

# Implementation Details of Back-End:

### Dependencies

The back-end project is built using the following technologies and dependencies:

- **Node.js + Nodemon:** Node.js is used as the runtime environment for executing server-side JavaScript code. It provides a non-blocking, event-driven architecture, making it ideal for building scalable and efficient web applications. Nodemon is a development dependency used to monitor file changes and automatically restart the server during development (known as "hot reloading"), improving the development workflow and productivity.
- **Express.js:** a popular web framework for Node.js. It is used to create the API endpoints, handle HTTP requests and responses, and manage routing. Express.js simplifies the development process by providing a minimalistic and flexible approach to building web applications.
- **TypeScript:** a superset of JavaScript that introduces static typing, enhancing code maintainability and catching potential errors at compile-time. By using TypeScript, the project benefits from improved code quality, better IDE support, and enhanced productivity due to features like type inference and autocompletion.
- **Google OAuth 2:** used for authentication within the application. It leverages our university's email system to ensure that only users with university emails can access the platform. By utilizing Google OAuth 2, the project achieves a secure and reliable authentication mechanism while maintaining a clear separation between student and lecturer roles based on their university email accounts.
- **JSON Web Tokens (JWT):** a compact and self-contained mechanism used for securely transmitting information between parties as a JSON object. In the project, JWT is utilized to generate access tokens for authenticated users. JWT provides a stateless authentication mechanism, enabling the server to validate and authorize requests efficiently, without the need to store session tokens in a database.
- **MongoDB:** a flexible and scalable NoSQL database used in the project. It provides a document-oriented data model, allowing for easy representation and storage of complex data structures. MongoDB's flexibility allows for rapid development and iteration, making it an excellent choice for projects with evolving data requirements. Our project utilizes Mongoose, a JavaScript/TypeScript Object Document Mapper (ODM) for MongoDB.
- **Firebase:** a cloud-based platform provided by Google that offers various services, including file storage. In the project, Firebase is used for storing files, such as user uploads or course materials. Leveraging Firebase simplifies the management of file storage, provides scalability, and offers features like security rules and easy access control.
- **Testing Frameworks:** The project utilizes the following testing frameworks and dependencies:
  - **Mocha:** a widely-used JavaScript test framework that provides a simple and flexible structure for writing tests. It allows developers to create test suites and test cases, making it easier to perform unit and integration testing on the server-side code.
  - **Chai:** an assertion library that works seamlessly with Mocha and enables expressive and readable assertions in test cases. It provides a variety of assertion styles to suit different preferences and testing requirements.
  - **Supertest:** a library used for testing HTTP endpoints. It simplifies the process of making HTTP requests and allows for assertions to be made on the response. Supertest, in combination with Mocha and Chai, enables the testing of API routes and ensures their proper functionality.
  - **mongodb-memory-server:** provides an in-memory MongoDB server for testing purposes. It allows for the creation of a lightweight and isolated MongoDB instance during tests, avoiding the need for a dedicated external database.

The combination of these technologies and dependencies provides a robust foundation for the back-end project, enabling efficient development, secure authentication, flexible data storage, and reliable testing capabilities.

### Folder structure

The back-end code follows a well-organized folder structure that promotes modularity and separation of concerns. The structure is outlined as follows:

```plaintext
server  
├── docs
│   └── <back-end's documentation>
├── src
│   ├── api
│   │   ├── controller
│   │   │   └── <request handlers code for each API routes>
│   │   ├── model
│   │   │   └── <mongodb schemas>
│   │   ├── route
│   │   │   └── <API routes definition connected to their respective request handlers>
│   │   └── service
│   │       └── <different services code (e.g., database access)>
│   ├── client
│   │   └── route.ts
│   ├── config
│   │   └── <configurations for services used>
│   ├── tests
│   │   └── <API tests>
│   ├── utils
│   │   └── <utilities code for the server>
│   └── <entry point code>
└── <project config files>
```

- **docs:** This directory contains documentation related to the back-end implementation. Inside the docs directory, you can find detailed documentation covering various aspects of the back-end, including API routes and guidelines for deployment.
- **src:** The src directory contains the source code of the server application.
  - **api:** This directory houses the core API-related code responsible for handling incoming requests and generating appropriate responses.
    - **controller:** The controller directory contains the request handler code for each API route. These controllers handle the business logic by processing incoming requests, calling other services, and generating appropriate responses.
    - **model:** The model directory holds the MongoDB schemas or models used to define the data structure and interact with the database. Each schema represents a specific data entity within the application.
    - **route:** The route directory defines the API routes and connects them to their respective request handlers (controllers). Here, you can find the code responsible for mapping incoming requests to the appropriate controller functions.
    - **service:** The service directory contains various service-related code. These services encapsulate core functionality and handle tasks such as database access, authentication, file handling, and other related operations.
  - **client:** The client directory contains code for serving the front-end client.
  - **config:** The config directory holds configuration files for various services used within the back-end application. These configuration files specify settings for services like the database connection, Firebase integration, OAuth authentication, and file uploads.
  - **tests:** The tests directory contains test files for the back-end. These tests ensure the correctness and reliability of the implemented API endpoints and associated functionality. Test files may include API tests that verify the behavior of different routes and utility files for supporting the testing process.
  - **utils:** The utils directory consists of utility code that supports the server application. It contains functions and modules that are used throughout the back-end for tasks such as data generation, type definitions, faking a log in to develop functionalities for different user roles, and other common utility operations.
  - _Main entry point file_ of the server application, which calls configuration codes to set up the server and initialize necessary components, attaches needed middlewares, uses defined API routes in sub-folders, and starts listening for incoming requests.
- _Files for project-level configuration_ that are used to manage dependencies, build instructions, and other project-specific settings. They can include files like package.json for npm project settings, tsconfig.json for Typescript language settings, Dockerfile and docker-compose.yml for the creation and deployment of the server in isolated and reproducible contained environments.

This folder structure fosters code organization, modularity, and ease of maintenance. It separates different components of the back-end application into distinct directories, allowing developers to navigate and modify the codebase efficiently.