# 🍔 Secure Food Delivery System - Microservices Architecture

## 📌 Project Overview

This project is a **Secure Food Delivery Backend System** built using **Spring Boot Microservices**.
It simulates platforms like **Swiggy / Zomato** with proper **service separation, security, and communication**.

The system follows:

* Microservices Architecture
* 1:1 Entity Relationships
* Service Discovery using Eureka
* API Gateway as a single entry point
* Inter-service communication using OpenFeign
* MySQL database per service

---

## 🏗️ Architecture

```
Client (Postman)
        ↓
API Gateway (Port: 8080)
        ↓
-----------------------------------------
| USER-SERVICE        (8081)             |
| RESTAURANT-SERVICE  (8082)             |
| ORDER-SERVICE       (8083)             |
| PAYMENT-SERVICE     (8084)             |
| DELIVERY-SERVICE    (8085)             |
| SHIPPING-SERVICE    (8086)             |
| NOTIFICATION-SERVICE(8087)             |
-----------------------------------------
        ↓
EUREKA SERVER (8761)
```

---

## 🧠 Microservices List

| Service              | Port | Description            |
| -------------------- | ---- | ---------------------- |
| USER-SERVICE         | 8081 | Manages users          |
| RESTAURANT-SERVICE   | 8082 | Manages restaurants    |
| ORDER-SERVICE        | 8083 | Handles order creation |
| PAYMENT-SERVICE      | 8084 | Processes payments     |
| DELIVERY-SERVICE     | 8085 | Handles delivery logic |
| SHIPPING-SERVICE     | 8086 | Manages shipping       |
| NOTIFICATION-SERVICE | 8087 | Sends notifications    |
| API-GATEWAY          | 8080 | Entry point            |
| EUREKA-SERVER        | 8761 | Service registry       |

---

## 🔗 Core Relationships (1:1)

* Order ↔ Payment (1:1)
* Order ↔ Delivery (1:1)
* Order ↔ Notification (1:1)
* Delivery ↔ Shipping (1:1)

---

## ⚙️ Technologies Used

* Java 17+
* Spring Boot
* Spring Cloud (Eureka, Gateway, OpenFeign)
* Spring Data JPA
* MySQL
* Lombok
* Maven

---

## 🗄️ Database Setup

Run the following SQL:

```sql
CREATE DATABASE IF NOT EXISTS microservice_user_database;
CREATE DATABASE IF NOT EXISTS microservice_restaurant_database;
CREATE DATABASE IF NOT EXISTS microservice_order_database;
CREATE DATABASE IF NOT EXISTS microservice_payment_database;
CREATE DATABASE IF NOT EXISTS microservice_delivery_database;
CREATE DATABASE IF NOT EXISTS microservice_shipping_database;
CREATE DATABASE IF NOT EXISTS microservice_notification_database;
```

---

## 🚀 How to Run the Project

### Step 1: Start Eureka Server

```
Run EurekaServerApplication
```

### Step 2: Start All Microservices

Run in order:

```
USER-SERVICE
RESTAURANT-SERVICE
ORDER-SERVICE
PAYMENT-SERVICE
DELIVERY-SERVICE
SHIPPING-SERVICE
NOTIFICATION-SERVICE
```

### Step 3: Start API Gateway

```
Run ApiGatewayApplication
```

---

## 🧪 API Testing (Use Gateway Only)

Base URL:

```
http://localhost:8080
```

### Create User

```
POST /users
```

### Create Restaurant

```
POST /restaurants
```

### Place Order

```
POST /orders/place
```

### Payment

```
POST /payments
```

### Delivery

```
POST /delivery
```

### Shipping

```
POST /shipping
```

### Notification

```
POST /notifications
```

---

## 🔄 Inter-Service Communication

* **OpenFeign used**
* Example:

  * Order → Payment
  * Delivery → Order





## 👨‍💻 Author

Gautam Saraswat
