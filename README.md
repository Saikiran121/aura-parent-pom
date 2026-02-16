# Aura E-commerce Microservices

A premium, high-performance e-commerce platform built with Java 21, Spring Boot 3.2, and Next.js.

## 🏗️ Architecture

The project follows a microservices architecture with the following components:

- **discovery-service**: Eureka Server for service registration.
- **api-gateway**: Spring Cloud Gateway for routing (Port: 8085).
- **product-service**: Product catalog management (Port: 8081).
- **order-service**: Order processing management (Port: 8082).
- **customer-service**: User profile management (Port: 8083).
- **frontend**: Next.js application with a premium UI (Port: 3000).

## � Service URLs

| Service | Port | URL | Description |
|---------|------|-----|-------------|
| **Frontend** | 3000 | [http://localhost:3000](http://localhost:3000) | Main E-commerce UI |
| **Eureka Server** | 8761 | [http://localhost:8761](http://localhost:8761) | Service Registry Dashboard |
| **API Gateway** | 8085 | [http://localhost:8085](http://localhost:8085) | Entry point for all APIs |
| **Product Service** | 8081 | [http://localhost:8085/api/products](http://localhost:8085/api/products) | Product Catalog API |
| **Order Service** | 8082 | [http://localhost:8085/api/orders](http://localhost:8085/api/orders) | Order Processing API |
| **Customer Service** | 8083 | [http://localhost:8085/api/customers](http://localhost:8085/api/customers) | Customer Profile API |

## �🛠️ Prerequisites

- **Java**: Dev-Kit 21
- **Maven**: 3.8.7
- **Node.js**: Latest LTS
- **MongoDB**: Atlas Connection (pre-configured)

## 🚀 Getting Started

### 1. Build the Microservices
From the root directory:
```bash
mvn clean install
```

### 2. Run the Back-end
Start the services in the following order:
1. **Discovery Service**: `cd discovery-service && mvn spring-boot:run`
2. **API Gateway**: `cd api-gateway && mvn spring-boot:run`
3. **Functional Services**: Run `mvn spring-boot:run` in `product-service`, `order-service`, and `customer-service`.

### 3. Run the Frontend
```bash
cd frontend
npm install
npm run dev
```

## 🧪 Testing and Coverage

### Unit Tests
Run tests for all microservices:
```bash
mvn test
```

### Test Coverage
JaCoCo is integrated into the build process. To generate reports:
```bash
mvn clean test jacoco:report
```
Reports will be available at `target/site/jacoco/index.html` in each service directory.

## 🎨 Frontend UI
The frontend is built with:
- **Next.js 14** (App Router)
- **Tailwind CSS** (Premium Dark Mode)
- **Framer Motion** (Micro-animations)
- **Lucide React** (Icons)

## 📦 Database Integration
Integrated with MongoDB Atlas using the provided URI. Each service (Product, Order, Customer) uses its own database within the cluster.
