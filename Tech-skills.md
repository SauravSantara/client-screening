# High-Level Design (HLD)
## Online Shopping Application

**Source repository:** [SauravSantara/online-shopping](https://github.com/SauravSantara/online-shopping)

## 1. Purpose and Scope

This document describes the high-level architecture of an online shopping web application built using Java and the Spring ecosystem.

The application supports core e-commerce workflows, including user registration and authentication, product browsing, shopping cart management, customer addresses and order processing. It also provides administrative functionality for product management.

The design focuses on the existing implementation in the source repository, rather than the proposed modernization roadmap.

## 2. Architecture Overview

The application follows a **layered, modular monolithic architecture**.

It is organised into two Maven modules:

- `onlineshopping`: The deployable web application, packaged as a WAR.
- `shoppingbackend`: A backend library, packaged as a JAR and consumed by the web application.

The backend JAR is not an independently deployed service. Both modules form part of one application deployment.

### High-Level Architecture Diagram

```mermaid
flowchart TB
    U["User / Browser"]
    T["Apache Tomcat"]
    
    subgraph APP["Online Shopping Web Application (WAR)"]
        SEC["Spring Security Filter Chain"]
        MVC["Spring MVC / DispatcherServlet"]
        CTRL["MVC Controllers"]
        VIEW["JSP Views"]
        WF["Spring Web Flow"]
        
        SEC --> MVC
        MVC --> CTRL
        CTRL --> WF
        CTRL --> VIEW
    end

    subgraph BACKEND["shoppingbackend (JAR dependency)"]
        SVC["Business / Service Logic"]
        DAO["DAO / Data Access Layer"]
        DOMAIN["Domain Models"]
        SVC --> DAO
        SVC --- DOMAIN
        DAO --- DOMAIN
    end

    ORM["Hibernate ORM / Spring ORM"]
    DB[("H2 Database")]

    U --> T
    T --> SEC
    CTRL --> SVC
    DAO --> ORM
    ORM --> DB
    VIEW --> U
```

The web application handles incoming requests, security, controller processing and presentation. Backend functionality handles business operations and persistence-related concerns. Hibernate provides object-relational mapping to the H2 database.

## 3. Technology Stack

| Layer | Technology |
|---|---|
| Programming language | Java 11 |
| Build and dependency management | Maven |
| Web framework | Spring MVC 5.2 |
| Security | Spring Security 5.2 |
| Workflow management | Spring Web Flow |
| ORM | Hibernate 5.4 |
| Persistence integration | Spring ORM |
| Database | H2 |
| Presentation | JSP, JSTL |
| Frontend interactions | JavaScript, jQuery, Bootstrap |
| Tabular presentation | DataTables |
| JSON processing | Jackson |

These versions represent the dependencies declared in the existing project configuration.

## 4. Major Components and Responsibilities

### 4.1 Web Application Module: `onlineshopping`

This module is the entry point for browser-based interactions.

Its responsibilities include:

- Receiving and mapping HTTP requests through Spring MVC.
- Handling application workflows through controllers.
- Applying authentication and access-control configuration through Spring Security.
- Managing multi-step registration and checkout interactions through Spring Web Flow.
- Rendering server-side views using JSP.
- Handling application-level exceptions and responses.

### 4.2 Backend Module: `shoppingbackend`

This module provides backend functionality consumed by the web application.

Its responsibilities include:

- Maintaining domain models representing application entities.
- Supporting business and service-layer operations.
- Handling database access through DAO components.
- Managing persistence-related configuration.
- Integrating with Hibernate for relational data operations.

### 4.3 Persistence Layer

Hibernate is used to map Java domain objects to relational database records.

Spring ORM integrates Hibernate with the application, while H2 provides the database.

The persistence layer is responsible for storing and retrieving application data and participating in transaction-managed operations.

### 4.4 Presentation Layer

The application uses JSP for server-side page rendering.

JavaScript and jQuery support browser-side interactions, while Bootstrap provides UI styling and layout components.

The browser communicates with Spring MVC endpoints. The application returns rendered views for the relevant user workflows, with some interactions also using asynchronous requests and JSON responses.

## 5. Request Processing Flow

A typical request follows this sequence:

1. A user performs an action in the browser.
2. The request reaches the application hosted on Apache Tomcat.
3. The Spring Security filter chain processes the request and applies the configured authentication and access-control rules.
4. The request is routed through Spring MVC to the appropriate controller.
5. The controller delegates the operation to the relevant business/service functionality.
6. Backend components interact with the DAO and persistence layer when database operations are required.
7. Hibernate performs the required database operations against H2.
8. The result travels back through the application layers.
9. Spring MVC returns the appropriate view or response to the browser.

### Example: Shopping Cart and Checkout

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Security as Spring Security
    participant Controller as Spring MVC Controller
    participant Service as Business / Service Layer
    participant DAO
    participant DB as H2 Database

    User->>Browser: Add product to cart
    Browser->>Security: Send HTTP request
    Security->>Security: Apply configured access rules
    Security->>Controller: Continue permitted request
    Controller->>Service: Add or update cart item
    Service->>DAO: Retrieve or persist cart data
    DAO->>DB: Database operation
    DB-->>DAO: Result
    DAO-->>Service: Retrieved / persisted data
    Service-->>Controller: Operation result
    Controller-->>Browser: View / response
    Browser-->>User: Display updated cart
```

The checkout workflow builds on the cart and customer information, using a multi-step interaction managed through Spring Web Flow.

## 6. Authentication and Authorization

The application uses Spring Security for authentication and role-based access control.

The two responsibilities are distinct:

- **Authentication:** Establishes the identity of the user.
- **Authorization:** Determines whether the authenticated user is permitted to access a particular resource or operation.

The Spring Security filter chain processes incoming requests before they reach the MVC controller layer. The configured security rules determine whether a request can proceed.

Application functionality also uses user roles to restrict access to relevant operations, including administrative functionality.

The existing implementation uses Spring Security configuration. It does not currently implement the proposed JWT-based authentication modernization.

## 7. Core Business Capabilities

| Capability | Description |
|---|---|
| User management | Registration and authentication |
| Access control | Role-based restrictions |
| Product catalogue | Browse products and categories |
| Product details | View individual product information |
| Shopping cart | Add, update and remove cart items |
| Customer addresses | Manage delivery-related addresses |
| Checkout | Multi-step purchasing workflow |
| Orders | Process and view order-related information |
| Administration | Add, update and deactivate products |

## 8. Important Design Decisions

### 8.1 Modular Monolith

The application separates web functionality and backend functionality into two Maven modules while retaining a single deployment model.

This provides separation of responsibilities without introducing the operational complexity of independently deployed services.

### 8.2 Layered Architecture

Controllers, business logic and persistence components have distinct responsibilities.

This separation helps keep request handling, business operations and database interactions organised and easier to maintain.

### 8.3 Server-Side Rendering

JSP was used for rendering application pages. This approach keeps presentation integrated with the Spring MVC application rather than requiring a separately deployed frontend application.

### 8.4 Spring Web Flow

Registration and checkout involve multiple steps. Spring Web Flow provides a mechanism to define and manage these stateful interactions.

### 8.5 ORM-Based Persistence

Hibernate provides object-relational mapping, allowing application domain objects to be persisted without placing database-specific operations directly in the presentation layer.

## 9. Current Implementation Boundaries

The following points describe the existing architecture and should be considered when evaluating its design:

- The application is a modular monolith, not a microservices architecture.
- The web application is deployed as a WAR on a compatible servlet container.
- The backend module is a JAR dependency, not an independently deployed service.
- The application uses Spring MVC and server-rendered JSP pages.
- H2 is the configured database in the existing implementation.
- The current implementation does not represent the planned JWT-based REST API modernization.
- Automated testing, deployment automation and production-scale infrastructure are areas for further improvement.

## 10. Potential Areas for Evolution

The existing architecture provides a baseline for incremental modernization.

Potential improvements include:

- Introducing a dedicated REST API layer and DTO-based contracts.
- Modernizing Spring configuration and application setup.
- Improving automated unit and integration test coverage.
- Strengthening database migration and schema management practices.
- Introducing containerized builds and automated CI/CD.
- Improving observability through structured logging, metrics and tracing.
- Reviewing transaction boundaries and concurrent access to shared resources, particularly during checkout and inventory updates.

The intended initial direction is to retain a modular monolith while improving internal boundaries and engineering practices. A move to microservices would only be considered if justified by actual business or scaling requirements.

---

**Source code:** [Online Shopping Application on GitHub](https://github.com/SauravSantara/online-shopping)
