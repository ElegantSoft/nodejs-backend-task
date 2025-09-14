# Senior Backend Developer Assessment Task

## Overview

This is a practical assessment designed to evaluate senior backend development skills using Node.js, TypeScript, NestJS, Prisma, and PostgreSQL. The task should be completed within **1 day (8 hours)**.

## What We're Testing

- **Clean Code & Architecture**: Code organization, SOLID principles, design patterns
- **Problem Solving**: Logical thinking, edge case handling, performance considerations
- **Database Design**: Schema design, relationships, indexing, query optimization
- **Best Practices**: Error handling, validation, security, testing, documentation

## The Task: E-Commerce Order Management System

Build a simplified e-commerce order management API with the following features:

### Core Requirements (Must Have)

#### 1. User Management

- User registration and authentication (JWT)
- User roles: `CUSTOMER`, `ADMIN`
- User profile management

#### 2. Product Catalog

- CRUD operations for products (Admin only)
- Product categories and inventory management
- Product search and filtering

#### 3. Order Management

- Create orders (Customers)
- Order status tracking: `PENDING`, `CONFIRMED`, `SHIPPED`, `DELIVERED`, `CANCELLED`
- Order history and details
- Admin can update order status

#### 4. Business Logic

- Inventory validation (prevent overselling)
- Order total calculation with tax
- Order cancellation rules (only pending orders)
- Stock updates when orders are placed/cancelled

#### 5. Problem Solving Challenge (Required)

- **Product Recommendation Engine**: `GET /products/recommendations/:userId`
- Build a simple recommendation system that suggests products to users based on their order history
- **Logic**: Recommend products frequently bought by users who purchased similar items
- **Input**: User ID
- **Output**: List of recommended products with confidence scores
- **Requirements**:
  - Find users with similar purchase patterns (at least 2 common products)
  - Recommend products the target user hasn't bought yet
  - Sort by popularity among similar users
  - Handle edge cases (new users, users with no orders, etc.)
- This tests data analysis, algorithm design, and business logic implementation

### Technical Requirements

#### Database Design

- Design efficient database schema using Prisma
- Implement proper relationships and constraints
- Add appropriate indexes for performance
- Include database migrations

#### API Design

- RESTful API endpoints
- Proper HTTP status codes
- Request/response validation using DTOs
- Comprehensive error handling
- **API documentation using Swagger/OpenAPI (Required)**
- Swagger UI must be accessible at `/api/docs`

#### Architecture & Code Quality

- Clean, modular code structure
- Dependency injection
- Service layer separation
- Repository pattern (optional but preferred)
- Input validation and sanitization
- Proper logging

#### Security

- JWT authentication and authorization
- Input validation to prevent SQL injection
- Rate limiting (bonus)
- CORS configuration

### Deliverables

1. **Complete NestJS application** with all required features
2. **Database schema** with Prisma models and migrations
3. **Swagger API documentation** accessible at `/api/docs` endpoint
4. **Unit tests** for critical business logic (at least 70% coverage)
5. **Setup README** with installation and running instructions
6. **Docker configuration** (bonus)

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- npm/yarn

### Project Structure (Suggested)

```
src/
├── auth/
├── users/
├── products/
├── orders/
├── common/
│   ├── decorators/
│   ├── filters/
│   ├── guards/
│   └── interceptors/
├── database/
└── main.ts
prisma/
├── schema.prisma
└── migrations/
test/
docker-compose.yml (bonus)
```

## Evaluation Criteria

### Code Quality (25%)

- Clean, readable, and maintainable code
- Proper TypeScript usage
- Consistent naming conventions
- Code organization and structure

### Architecture (25%)

- Proper separation of concerns
- Dependency injection usage
- Error handling strategy
- Design patterns implementation

### Database Design (20%)

- Efficient schema design
- Proper relationships and constraints
- Query optimization
- Migration quality

### Functionality (20%)

- All core features working correctly
- Edge case handling
- Business logic implementation
- API completeness

### Best Practices (10%)

- Security considerations
- Testing coverage
- Documentation quality
- Performance considerations

## Bonus Points

- Docker containerization
- Rate limiting implementation
- Caching strategy (Redis)
- Advanced search with full-text search
- Order analytics endpoints
- Email notifications (mock)
- API versioning
- Comprehensive logging with correlation IDs

## Submission Guidelines

### What to Submit

1. Complete source code in a Git repository
2. Database dump or seed data
3. **Working Swagger documentation** at `/api/docs`
4. Brief technical documentation explaining your design decisions

### Time Limit

- **Maximum 8 hours** (1 working day)
- Track your time and mention it in your submission

### Setup Instructions Should Include

1. How to install dependencies
2. How to set up the database
3. How to run migrations
4. How to start the application
5. How to run tests
6. How to access Swagger documentation at `/api/docs`
7. Environment variables needed

## Sample API Endpoints

```
# Authentication
POST /auth/login
POST /auth/register

# Users
GET /users/profile
PUT /users/profile

# Products
GET /products
GET /products/:id
POST /products (Admin)
PUT /products/:id (Admin)
DELETE /products/:id (Admin)

# Orders
GET /orders (own orders for customers, all for admin)
GET /orders/:id
POST /orders
PUT /orders/:id/status (Admin)
DELETE /orders/:id (Cancel - own orders only)

# Problem Solving Challenge
GET /products/recommendations/:userId
```

## Problem Solving Challenge Details

### Product Recommendation Engine

**Endpoint**: `GET /products/recommendations/:userId`  
**Authentication**: Required (users can only get their own recommendations, admins can get any user's)  
**Purpose**: Build a simple collaborative filtering recommendation system

#### Problem Description

Create a recommendation algorithm that suggests products to users based on purchase patterns of similar users. This is a common e-commerce feature that tests your ability to work with data relationships and implement business logic.

#### Algorithm Logic (Step by Step)

1. **Find the target user's purchase history** (products they've bought)
2. **Find similar users** who have bought at least 2 of the same products
3. **Collect products** that similar users bought but target user hasn't
4. **Calculate recommendation scores** based on how many similar users bought each product
5. **Return top recommendations** sorted by score

#### Example Scenario

```
User A bought: [Product1, Product2, Product3]
User B bought: [Product1, Product2, Product4, Product5]  // Similar (2 common products)
User C bought: [Product1, Product2, Product6]           // Similar (2 common products)
User D bought: [Product7, Product8]                     // Not similar (0 common products)

Recommendations for User A:
- Product4 (score: 1, bought by 1 similar user)
- Product5 (score: 1, bought by 1 similar user)
- Product6 (score: 1, bought by 1 similar user)
```

#### Expected Output Format

```json
{
  "userId": "user-123",
  "recommendations": [
    {
      "productId": "product-456",
      "productName": "Wireless Headphones",
      "score": 3,
      "reason": "3 users with similar purchases also bought this"
    },
    {
      "productId": "product-789",
      "productName": "Phone Case",
      "score": 2,
      "reason": "2 users with similar purchases also bought this"
    }
  ],
  "metadata": {
    "totalRecommendations": 2,
    "similarUsersFound": 5,
    "userPurchaseHistory": 8
  }
}
```

#### Requirements & Edge Cases

1. **Minimum Similarity**: Users need at least 2 common products to be considered "similar"
2. **No Self-Recommendations**: Don't recommend products the user already bought
3. **Active Products Only**: Only recommend products that are currently active and in stock
4. **Handle Edge Cases**:
   - New users with no purchase history → return popular products
   - Users with no similar users found → return trending products
   - No recommendations available → return empty array with explanation

#### Evaluation Criteria

- **Algorithm Logic**: Correct implementation of collaborative filtering
- **Database Queries**: Efficient queries to find similar users and products
- **Code Organization**: Clean, readable code with proper separation of concerns
- **Edge Case Handling**: Robust handling of various scenarios
- **Performance**: Reasonable performance for typical e-commerce data sizes

This challenge tests your ability to:

- Work with complex data relationships
- Implement recommendation algorithms
- Handle real-world edge cases
- Write efficient database queries

## Environment Setup

Create a `.env` file with:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/ecommerce_db"
JWT_SECRET="your-jwt-secret"
JWT_EXPIRES_IN="24h"
PORT=3000
```

## Questions?

If you have any questions about the requirements, please ask for clarification. Good luck!

---

**Note**: This assessment is designed to be challenging but achievable within the time limit. Focus on delivering working features with clean code rather than trying to implement every bonus feature.
