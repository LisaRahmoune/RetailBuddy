# RetailBuddy

This file explains how to launch and use the app including all the packages that need to be downloaded for it use

## Description

Retail Buddy is an app designed for business owners. It allows them to track their stock, suppliers, client, budget and orders. 

## Technical stack 

- Java 21
- Spring boot
- Spring Data JPA
- PostgreSQL
- Spring Security
- JUnit5
- Mockito
- Docker

## Run the app

### Step 1: Start de database

```bash
docker start retailbuddy-db
```

### Step 2: Start the application

```bash
./mvnw spring-boot:run
```

### Step 3: Launch on browser

In you browser, insert:

```bash
http://localhost:8080
```


