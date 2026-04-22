# 🛒 E-Commerce Microservices Platform

A scalable and fault-tolerant **microservices-based e-commerce backend system** built using **Java, Spring Boot, and Spring Cloud**.

This project demonstrates real-world distributed system design using industry-standard architecture patterns.

## 🚀 Features

- Microservices architecture with independent services  
- Service Discovery using Eureka Server  
- API Gateway for request routing  
- Inter-service communication using OpenFeign  
- Fault tolerance using Resilience4j (Circuit Breaker, Retry, Rate Limiter)  
- Real-time inventory management  
- Order lifecycle management (Created → Payment → Success/Failure)  
- Event-driven architecture for scalability and decoupling  

---

## 🏗️ System Architecture

```

Client
↓
API Gateway
↓
-

| Microservices Layer |
| ------------------- |
| User Service        |
| Product Service     |
| Order Service       |
| Inventory Service   |
| Payment Service     |

---

↓
Database

```id="arch_full_001"

---

## 🧰 Tech Stack

- Java  
- Spring Boot  
- Spring Cloud (Eureka, API Gateway, OpenFeign)  
- Resilience4j  
- MySQL  
- Maven  

---

## 📂 Project Structure

```

ecommerce-microservices/
│
├── api-gateway/
├── user-service/
├── product-service/
├── order-service/
├── inventory-service/
├── payment-service/
└── README.md

````id="structure_full_001"

---

## ⚙️ How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/SkSubhani7/Ecommerce-Microservices.git
cd Ecommerce-Microservices
````

---

### 2️⃣ Start Services (in order)

1. Eureka Server
2. API Gateway
3. User Service
4. Product Service
5. Order Service
6. Inventory Service
7. Payment Service

---

### 3️⃣ Access Services

* API Gateway → [http://localhost:8080](http://localhost:8080)
* Eureka Dashboard → [http://localhost:8761](http://localhost:8761)

---

## 🔄 Workflow

1. User places an order
2. Order Service processes request
3. Inventory Service checks stock availability
4. Payment Service processes payment
5. Order status updated (Success / Failure)

---

## 🛡️ Resilience Features

* Circuit Breaker → Prevents cascading failures
* Retry → Handles temporary service failures
* Rate Limiter → Controls traffic spikes

---

## 📈 Future Enhancements

* Kafka for event-driven communication
* Docker containerization
* Kubernetes deployment
* Spring Security + JWT authentication
* Distributed tracing with Zipkin
* API monitoring with Prometheus & Grafana

---

## 👨‍💻 Author

**Your Name**
GitHub: [https://github.com/SkSubhani7](https://github.com/SkSubhani7)

---

## ⭐ Support

If you like this project, please give it a ⭐ on GitHub!

````

---

## 🔥 Important (Why this will NOT show JavaScript)

✔ No `javascript` or `js` code fences  
✔ Clean Markdown structure  
✔ Proper headings (`#`, `##`)  
✔ Only safe code blocks (`bash`, plain text)  
✔ No extra quotes or broken formatting  

---

## 🚀 After adding this

Run:

```bash
git add README.md
git commit -m "Add professional README"
git push
````

---
