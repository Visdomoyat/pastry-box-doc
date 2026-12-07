# System Architecture

## 1. Project Overview

MyPastryBox is an e-commerce application that allows customers to browse pastry products, customize their selections. and place orders through Paypal.
The application also provides an administrative interface for managing products and customer orders.

## 2. Technology Stack
| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Node.js, Express |
| Database ORM | Prisma |
| Database | PostgreSQL |
| Payment Integration | PayPal Checkout |
| Containerization | Docker Compose |

## 3. High-Level System Architecture

The application consists of two main applications:

1. Next.js frontend
2. Express backend API

The frontend communicates with the backend through HTTP requests using JSON. The backend handles application logic and communicates with postgreSQL through Prisma

### Architecture Diagram

```mermaid
flowchart TD
A[Customer / Administrator] --> B[Next.js Frontend]
B --> |HTTP / JSON| C[Express BackendAPI]
C --> D[Routes and Controllers]
D --> E[Services]
E --> F[Prisma ORM]
F --> G[(PostgreSQL Database)]
B <-->|payment Approval| H[Paypal]
C <-->|Create and Capture Payment| H
```

## 4. Frontend Architecture

The Frontend is responsible for:

- Displaying products.
- Managing the shopping cart.
- Collecting customer information.
- Providing the checkout interface.
- Providing administrative interfaces.

The shopping cart uses browser localStorage to persist cart data.

## 5. Backend Architecture

The Backend is responsible for:

- Exposing REST API endpoints.
- Processing incoming requests
- Enforcing application business rules.
- Managing product and order operations.
- Handling administrator authentication.
- Integrating with Paypal.
- Communicating with PostgreSQL through Prisma.

The backend uses a route, controller, and service organization.

## 6. Database Architecture

PostgreSQL stores the application's persistent data.

Prisma provides the database access layer between the Express backend and postgreSQL.

The database includes models for products, toppings, fillings, orders, order items, checkout records, and administrative accounts.

## 7. External Intergations

### Paypal

Paypal Checkout is used to process customer payments.

The backend creates and captures Paypal orders, while the frontend handles the customer's payment approval interaction.

## 8. Architecture Notes

- The frontend and backend are seperate applications.
- The backend is the application layer responsible for database writes.
- The frontend communicates with the backend through HTTP and JSON.
- PostgreSQL stores persistent application data.
- Paypal handles payment processing.

## 9. Future Architecture Improvements

Potential improvements will be evaluated and socumented as the application is studied, tested and maintained