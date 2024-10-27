## Overview
The Fleet Assistant Web System follows a three-tier architecture:

1. **Frontend**: Built with Angular, it handles the user interface and interactions.
2. **Backend**: Developed using Java and Spring Boot, the backend manages the business logic and exposes REST APIs.
3. **Database**: PostgreSQL is used for data storage.

---

## Architecture Components

### 1. Frontend (Angular)
The frontend is responsible for:
- User interface and experience
- Fetching data from the backend via RESTful APIs
- Presenting fleet data, trips, and analytics

Key technologies:
- **Angular**: Framework for building dynamic web applications
- **HTTPClient**: For making REST API calls to the backend

#### **Reasons for Choosing Angular**
- **Component-based architecture**: Angular allows for a modular, maintainable structure, which is essential for large applications.
- **Two-way data binding**: Angular simplifies syncing the data between the UI and model, leading to better user experience.
- **Strong community and support**: As a mature framework, Angular has excellent documentation and a vast ecosystem of libraries.

---

### 2. Backend (Java/Spring Boot)
The backend handles the business logic and connects the frontend to the database. Its main responsibilities include:
- Processing incoming API requests
- Interacting with the database to fetch and store data
- Managing user authentication and authorization

Key technologies:
- **Spring Boot**: Framework for building Java-based web applications
- **Spring Security**: For securing endpoints and handling authentication
- **JPA/Hibernate**: ORM tool for interacting with PostgreSQL

#### **Reasons for Choosing Spring Boot**
- **Rapid development**: Spring Boot simplifies the configuration process, enabling faster development with built-in features like dependency injection.
- **Integration with Java ecosystem**: Given that Java is widely used, choosing Spring Boot offers strong support for enterprise-grade applications.

---

### 3. Database (PostgreSQL)
The PostgreSQL database stores all the application data, including:
- Fleet data (vehicles, drivers)
- Trip logs and schedules
- User data and roles
- Any metadata required by the system

Key concepts:
- **Relational Database**: Structured storage of data with tables and relationships
- **JPA Entities**: Java classes mapped to database tables

#### **Reasons for Choosing PostgreSQL**
- **ACID compliance**: PostgreSQL ensures data integrity through its support for atomicity, consistency, isolation, and durability.
- **Extensibility**: PostgreSQL allows for advanced features such as custom data types and indexing, which may be useful as the fleet system grows.
- **Open source and cost-effective**: Being open source makes PostgreSQL a cost-effective option for reliable, enterprise-level data management.

---

## Third-Party Integrations
Any third-party services integrated into the system, such as:
- **Google Maps API**: For displaying locations and tracking vehicle positions on the map
- **Email Services**: For sending notifications to fleet managers or drivers
- **ChatGPT**: For user support

#### **Reasons for Integrations**
- **Google Maps API**: Widely used and trusted for accurate geolocation and mapping features.
- **Notification Services (Email/SMS)**: Provides real-time communication capabilities, which are crucial for fleet management systems in sending alerts and updates.

---

## Deployment Architecture

For our infrastructure setup, we’ve selected a set of cloud services tailored to scalability, reliability, and ease of management—all with free tier options, making them both affordable and robust for initial deployment:

### Frontend
**AWS S3 Static Hosting**: S3 provides a scalable and reliable static hosting solution for our frontend, with built-in capabilities to serve static assets globally with minimal latency. Its free tier includes ample storage and bandwidth, making it an ideal choice for hosting static websites or single-page applications (SPAs) efficiently.

### Backend
**AWS EC2**: We’ve chosen AWS EC2 for our backend due to its flexible virtual computing environments, which can be tailored to meet specific resource requirements as our application scales. The free tier offers a micro instance, ideal for development and low-traffic applications, with the option to scale up as traffic grows.

### Database
**AWS RDS (PostgreSQL)**: AWS RDS simplifies database management by handling routine administrative tasks, allowing us to focus on development. PostgreSQL on RDS provides robust performance and flexibility, with a free tier offering up to 750 hours per month, making it a cost-effective option for development and initial production databases.

### AI Integration
**Azure OpenAI**: For AI-driven features, Azure OpenAI provides access to state-of-the-art language models with enterprise-grade security and compliance. Azure’s free tier enables experimentation with model deployment, making it a cost-efficient choice for testing AI integration without upfront costs.

### Continuous Deployment (CD)
**GitHub Actions + Terraform**: Our CI/CD pipeline leverages GitHub Actions for seamless automation and Terraform for infrastructure-as-code. This combination provides an efficient and transparent way to manage deployments, with GitHub Actions offering free usage for public repositories and a free tier for private ones, and Terraform offering free tier capabilities for managing infrastructure configuration.

By leveraging these free tier options, we can build a robust and scalable application without incurring significant initial costs, allowing us to focus on development and growth.