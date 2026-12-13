
# API Gateway and Best Practices

## API Gateway

An API Gateway acts as a single entry point between 
the customer application and the microservices.

### Functions of an API Gateway

- Provides a single entry point for clients.
- Routes requests to the appropriate microservice.
- Supports user authentication.
- Supports rate limiting to control excessive requests.
- Simplifies communication between clients and services.

### Example

When a customer places a food order, the API Gateway 
receives the request and routes it to the Order Service.
The Order Service processes the order and returns 
the response through the API Gateway.

## Five Microservices Best Practices

### 1. Single Responsibility
Each service should perform a specific task.
For example, the Payment Service manages payments.

### 2. Loose Coupling
Services should have minimal dependency on each other.

### 3. Independent Deployment
Each service should be deployed and updated independently
without redeploying the entire application.

### 4. Fault Isolation
A failure in one service should be contained so that
other services can continue operating where possible.

### 5. Independent Scaling
Individual services should be scaled based on demand.
For example, the Order Service can be scaled during
peak food ordering hours.
