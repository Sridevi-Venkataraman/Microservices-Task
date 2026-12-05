# Microservices-Task

## Overview

This project demonstrates the containerization and orchestration of four Node.js microservices using Docker and Docker Compose.

### Services

| Service | Port | Description |
|----------|------|-------------|
| User Service | 3000 | Manages user data |
| Product Service | 3001 | Manages product data |
| Order Service | 3002 | Manages orders |
| Gateway Service | 3003 | Acts as API Gateway and routes requests to backend services |

---

# Project Structure

```text
Microservices/
├── user-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── product-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── order-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── gateway-service/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

# Prerequisites

Install:

- Docker Desktop
- Docker Compose

Verify installation:

```bash
docker --version
docker compose version
```

---

# Setup Instructions

## Step 1: Fork the Project from the given link

https://github.com/mohanDevOps-arch/Microservices-Task/tree/main

<img width="1752" height="651" alt="image" src="https://github.com/user-attachments/assets/b5a086a3-21da-41bc-a625-092da636975d" />


## Step 2: Clone the code

Clone the code by coping the link from the github
<img width="1436" height="817" alt="image" src="https://github.com/user-attachments/assets/1fd4c23d-c583-4847-9828-5e17bb3e8dce" />

Use command git clone <git link> as shown in the image

## Step 2: Build and Start Containers

```bash
docker compose up --build
```

<img width="1867" height="177" alt="image" src="https://github.com/user-attachments/assets/20d924c7-a653-4a2a-81cf-d2343b7e6136" />

Once build is completed, suppose to see a screen like below showing containers created

<img width="720" height="371" alt="image" src="https://github.com/user-attachments/assets/49a435c1-babc-45ce-be68-352934f898b7" />

---

# Verify Containers Are Running

Check running containers:

```bash
docker ps
```

Expected containers:

```text
user-service
product-service
order-service
gateway-service

<img width="1621" height="156" alt="image" src="https://github.com/user-attachments/assets/db8c6489-99e0-46c6-8ce3-94192888dcc7" />

```

---

# How to Test Each Service

## User Service

### Health Check

```bash
curl http://localhost:3000/health
```

Expected Response:

```json
{
  "status": "User Service is healthy"
}
```
#Screenshots
Below is the screenshot of testing service from powershell

<img width="940" height="399" alt="image" src="https://github.com/user-attachments/assets/93db4355-24cc-4faf-be81-39ebbe3f8dba" />

From browser

<img width="940" height="117" alt="image" src="https://github.com/user-attachments/assets/6cd4a71d-4207-4f1f-b125-f9000a40c27e" />



### Get Users

```bash
curl http://localhost:3000/users
```

Expected Response:

```json
[
  {
    "id": 1,
    "name": "John Doe"
  },
  {
    "id": 2,
    "name": "Jane Smith"
  }
]
```
#Screenshots

<img width="940" height="424" alt="image" src="https://github.com/user-attachments/assets/0fdd5f37-f0fa-497a-9c29-05752c484d30" />

<img width="850" height="208" alt="image" src="https://github.com/user-attachments/assets/53e890f5-dd80-4def-b60e-4396d51026dd" />


---

## Product Service

### Health Check

```bash
curl http://localhost:3001/health
```
#Screenshots

<img width="940" height="409" alt="image" src="https://github.com/user-attachments/assets/ba40f5a0-50a8-450e-a780-803c07f805e7" />

<img width="778" height="196" alt="image" src="https://github.com/user-attachments/assets/c6d45db4-70fa-47c3-a9f1-c8b1513b1068" />


### Get Products

```bash
curl http://localhost:3001/products
```
#Screenshots
<img width="940" height="379" alt="image" src="https://github.com/user-attachments/assets/5c60dfeb-5d60-42df-a010-bd065f1be5af" />


---

## Order Service

### Health Check

```bash
curl http://localhost:3002/health
```

Expected Response:

```json
{
  "status": "Order Service is healthy"
}
```

#Screenshot
<img width="940" height="421" alt="image" src="https://github.com/user-attachments/assets/8d0ec174-eb71-465b-8561-4cdc0ee77728" />

<img width="940" height="245" alt="image" src="https://github.com/user-attachments/assets/969bfeb3-1f96-4f3c-9119-1637cb463a65" />



### View Orders

```bash
curl http://localhost:3002/orders
```

#Screenshots

<img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/c0b06347-ca1c-4bb7-97d5-85877f8e8ada" />

<img width="940" height="205" alt="image" src="https://github.com/user-attachments/assets/299ffeb0-c8dc-4991-b37b-f601694c1e7b" />


### Create Order

```bash
Invoke-RestMethod `
  -Method POST `
  -Uri http://localhost:3002/orders `
  -ContentType "application/json" `
  -Body '{"userId":1,"productId":1}'

```
#Screenshot
<img width="940" height="231" alt="image" src="https://github.com/user-attachments/assets/eaab9fe6-4f53-41c9-b2cf-405ec19cd66a" />

<img width="940" height="198" alt="image" src="https://github.com/user-attachments/assets/8c37af84-0444-495e-983b-0b2358b06778" />

---

## Gateway Service

### Health Check

```bash
curl http://localhost:3003/health
```

Expected Response:

```json
{
  "status": "Gateway Service is healthy"
}
```
#Screenshots
<img width="940" height="388" alt="image" src="https://github.com/user-attachments/assets/9df09962-395f-4c29-87e0-2c67c5146117" />

<img width="919" height="300" alt="image" src="https://github.com/user-attachments/assets/81be2a77-7be6-4f85-86fd-533380048ae7" />


### Get Users Through Gateway

```bash
curl http://localhost:3003/api/users
```
#Screenshots
<img width="940" height="425" alt="image" src="https://github.com/user-attachments/assets/d5c9f79e-19e8-401a-b93f-3353c783a283" />
<img width="934" height="213" alt="image" src="https://github.com/user-attachments/assets/4d2aafcf-bb07-4ffd-9c47-9a122a7bda6a" />



### Get Products Through Gateway

```bash
curl http://localhost:3003/api/products
```

#Screenshots
<img width="940" height="408" alt="image" src="https://github.com/user-attachments/assets/e8080baa-c9e0-49de-a025-84e920099df3" />

<img width="940" height="193" alt="image" src="https://github.com/user-attachments/assets/1ce01d5d-d914-492b-a897-1b93a9a9a894" />



### Get Orders Through Gateway

```bash
curl http://localhost:3003/api/orders
```
#Screenshots
<img width="940" height="387" alt="image" src="https://github.com/user-attachments/assets/2328cf31-1234-44e5-97f1-ba60f05635dd" />

<img width="940" height="104" alt="image" src="https://github.com/user-attachments/assets/1311499e-7d0c-4781-ae68-0976acf785a4" />

### Create Order Through Gateway

```bash
curl -X POST http://localhost:3003/api/orders \
-H "Content-Type: application/json" \
-d "{\"userId\":1,\"productId\":1}"
```

---

# Docker Network Verification

List available networks:

```bash
docker network ls
```
#Screenshots
<img width="907" height="117" alt="image" src="https://github.com/user-attachments/assets/80930ba1-f0f3-4073-a163-141ca8217e70" />

Inspect the network:

```bash
docker network inspect microservices_microservice-network
```

All four services should be visible in the network configuration.
#Screenshot
<img width="1042" height="612" alt="image" src="https://github.com/user-attachments/assets/8697efd0-a399-4527-abee-de5dc724acac" />

---

# Basic Troubleshooting

## Containers Not Starting

View logs:

```bash
docker logs user-service
docker logs product-service
docker logs order-service
docker logs gateway-service
```

---

## Rebuild Containers

If changes were made to source code or Dockerfiles:

```bash
docker compose down
docker compose up --build
```

---

## Port Already In Use

Check which process is using a port:

Windows:

```powershell
netstat -ano | findstr :3000
netstat -ano | findstr :3001
netstat -ano | findstr :3002
netstat -ano | findstr :3003
```

Stop the conflicting process or modify the port mapping.

---

## Cannot GET /

This occurs when a route for `/` is not defined in the Express application.

Use the specific API routes such as:

```text
/health
/users
/products
/orders
/api/users
/api/products
/api/orders
```

instead of the root URL.

---


# Stopping the Application

```bash
docker compose down
```
<img width="1762" height="186" alt="image" src="https://github.com/user-attachments/assets/05c50277-377f-4b3e-a67d-a5b711d69f22" />

---
# Added screenshot in a separate word file if not loading here
Screenshots for skilltest.docx
