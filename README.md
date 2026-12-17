# Cloud-Based MERN E-Commerce Platform

## 1. Project Overview

The Cloud-Based MERN E-Commerce Platform is a full-stack online shopping application developed using the MERN (MongoDB, Express.js, React.js, and Node.js) technology stack and deployed using cloud infrastructure.

The project demonstrates how cloud computing services can be integrated to build, deploy, and operate an e-commerce application. It provides an online shopping environment where customers can browse products, manage shopping carts, and place orders, while merchants and administrators can manage products and store operations.

The primary objective is to demonstrate frontend-to-backend connectivity, cloud-based database integration, containerization, deployment, and the application of cloud architecture best practices.

### 1.1 Project Objectives

- Develop a functional cloud-based e-commerce application.
- Demonstrate frontend-to-backend connectivity.
- Integrate a cloud-hosted database.
- Implement containerization using Docker.
- Deploy application components using Microsoft Azure.
- Demonstrate secure authentication and data management.
- Evaluate cloud architecture, scalability, security, and reliability.

### 1.2 Main User Roles

The application supports three primary user roles:

1. **Customers:** Browse product categories, brands, and products, manage shopping carts, and complete purchases.
2. **Merchants:** Manage their brand-related products and associated store information.
3. **Administrators:** Manage and oversee the overall e-commerce platform, including users, products, categories, brands, and orders.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| MongoDB Atlas | Cloud-hosted NoSQL database |
| Express.js | Backend web application framework |
| React.js | Frontend user interface |
| Node.js | Backend runtime environment |
| Redux | Application state management |
| Redux Thunk | Handling asynchronous Redux actions |
| Mongoose | MongoDB object modelling |
| Docker | Application containerization |
| Docker Compose | Local multi-container development |
| Microsoft Azure | Cloud deployment infrastructure |
| GitHub | Source code management and collaboration |

---

## 3. System Architecture

The application follows a client-server architecture in which the React frontend communicates with the Node.js and Express backend through API requests.

The backend processes requests, applies business logic, manages authentication, and communicates with MongoDB Atlas through Mongoose.

### 3.1 Application Workflow

1. Customers access the React-based frontend.
2. The frontend sends API requests to the backend.
3. The Express server processes incoming requests through routes and middleware.
4. The backend interacts with MongoDB Atlas to retrieve or update information.
5. The database returns the requested information.
6. The backend sends a response to the frontend.
7. The frontend updates the interface to display the results.

### 3.2 Cloud Architecture Components

- **Frontend:** React application providing the customer and administrative interfaces.
- **Backend:** Node.js and Express application handling API requests and business logic.
- **Database:** MongoDB Atlas providing cloud-based data storage.
- **Containerization:** Docker packages application components into containers.
- **Cloud Hosting:** Microsoft Azure provides the infrastructure used to deploy the application.

---

## 4. Application Features

### 4.1 Customer Features

- User registration and authentication.
- Browse products, brands, and categories.
- View individual product information.
- Add and remove products from shopping carts.
- Complete the checkout process.
- Create and view orders.

### 4.2 Merchant Features

- Manage merchant-related brand information.
- Manage associated products.

### 4.3 Administrator Features

- Administrative dashboard.
- Manage customers and users.
- Manage products and categories.
- Manage brands and merchants.
- Monitor and manage orders.

---

## 5. Database Structure

The application uses MongoDB Atlas as its cloud database.

The database uses Mongoose schemas to define and manage application data.

The primary data models include:

- User
- Product
- Category
- Brand
- Merchant
- Cart
- Order
- Address
- Review
- Wishlist
- Contact

The database stores customer information, product details, shopping cart information, and order records.

MongoDB Atlas provides managed cloud database hosting, allowing the backend application to connect to the database through a configured connection URI.

---

## 6. Security Implementation

The application incorporates several security mechanisms:

- Password hashing using bcrypt.
- JSON Web Token (JWT) authentication.
- Role-based access for customers, merchants, and administrators.
- Environment variables for sensitive configuration.
- Express middleware for request processing and access control.
- Database authentication through MongoDB Atlas.

Sensitive credentials, including database connection strings and authentication secrets, must be stored as environment variables rather than committed to the source code repository.

---

## 7. Docker and Local Development

Docker is used to containerize the application and simplify local development.

Docker Compose provides a configuration for running the frontend, backend, and local MongoDB services together.

### 7.1 Clone the Repository

```bash
git clone https://github.com/Janespot/mern-ecommerce.git

cd mern-ecommerce
```

### 7.2 Configure Environment Variables

Create the required environment files and configure the application settings.

Refer to:

- Frontend: `client/.env.example`
- Backend: `server/.env.example`

Configure the required database connection URI, JWT secret, and other application settings.

### 7.3 Build and Start Docker Containers

```bash
docker-compose build
docker-compose up
```

This starts the application using the local Docker Compose configuration.

---

## 8. Database Seeding

The project includes a database seeding utility that creates an administrator account and populates the database with sample categories, brands, and products.

The seed script is located at:

`server/utils/seed.js`

To run the database seed command:

```bash
cd server

npm install

npm run seed:db -- admin@example.com YourPassword
```

Replace the example email and password with the intended administrator credentials.

The seeding process creates sample data for application testing and demonstration.

---

## 9. Cloud Deployment

The project has been deployed using Microsoft Azure and MongoDB Atlas.

The deployment demonstrates the use of cloud infrastructure to host the application while maintaining a connection to a managed cloud database.

### 9.1 Deployment Components

- **Microsoft Azure:** Cloud application hosting.
- **Azure Container Registry:** Container image storage.
- **Docker:** Application containerization.
- **MongoDB Atlas:** Managed cloud database.
- **GitHub:** Source code repository.

### 9.2 Application Connectivity

The deployed application communicates through the following architecture:

**React Frontend → Backend API → Express Routes and Middleware → Mongoose → MongoDB Atlas**

Environment variables configure the application URLs, database connection, authentication secrets, and other deployment settings.

Actual Azure resource names and deployment configurations have been documented separately using deployment screenshots and architecture diagrams. Check `CLOUD.md`

---

## 10. Testing and Proof of Concept

The application was tested to demonstrate that its main e-commerce workflows operate successfully.

The proof of concept includes:

- Customer registration and login.
- Product browsing.
- Shopping cart functionality.
- Checkout and order creation.
- Administrator login.
- Product and category management.
- Order persistence in MongoDB Atlas.
- Frontend-to-backend communication.
- Successful cloud deployment.

Successful customer and administrator workflows demonstrate the integration of the application's frontend, backend, and database components.

---

## 11. Evaluation and Future Improvements

Although the application demonstrates a functional cloud-based e-commerce solution, several areas could be improved in future development:

- Automated CI/CD deployment pipelines.
- Improved monitoring and centralized logging.
- Automated database backups and recovery testing.
- Enhanced security and access management.
- Load balancing and horizontal scaling.
- Performance optimization and caching.
- Automated application testing.
- Payment gateway integration.

These improvements would further strengthen the application's reliability, scalability, security, and production readiness.

---

## 12. Conclusion

The Cloud-Based MERN E-Commerce Platform demonstrates how modern web technologies and cloud computing services can be integrated to develop and deploy a functional online shopping application.

By combining React, Node.js, Express, MongoDB Atlas, Docker, and Microsoft Azure, the project demonstrates frontend-to-backend connectivity, cloud database integration, containerization, and cloud application deployment.

The project provides a practical proof of concept for understanding cloud architecture, application integration, deployment strategies, and cloud computing best practices.

---

## 13. References and Documentation

- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [Microsoft Azure Documentation](https://learn.microsoft.com/en-us/azure/)
- [Docker Documentation](https://docs.docker.com/)
- [React Documentation](https://react.dev/)
- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Express.js Documentation](https://expressjs.com/)
- [Mongoose Documentation](https://mongoosejs.com/docs/guide.html)

## 13. Acknowledgements

This project is based on the open-source MERN E-Commerce application originally developed by [Mohamed Samara](https://github.com/mohamedsamara).

The original repository provided the foundation for the project. The application was extended and adapted for Cloud Computing Project, focusing on cloud deployment, Docker containerization, Azure infrastructure, and MongoDB Atlas integration.

Original source repository:
[GitHub – Mohamed Samara: MERN E-Commerce](https://github.com/mohamedsamara/mern-ecommerce)

I acknowledge and appreciate the original developer's work and contributions to the open-source community.