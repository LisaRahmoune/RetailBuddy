# Hournal

This files allows me to track the steps of my work and shows the organisations of how it was done 

## Step 1: Setting up the project

Since this project is using spring boot, we need to create a spring boot friendly architecture

```bash
curl https://start.spring.io/starter.zip \
  -d type=maven-project \
  -d language=java \
  -d javaVersion=21 \
  -d groupId=com.retailbuddy \
  -d artifactId=retailbuddy \
  -d name=RetailBuddy \
  -d packageName=com.retailbuddy \
  -d dependencies=web,data-jpa,postgresql,security,validation \
  -o retailbuddy.zip
```

```bash
unzip -n retailbuddy.zip
```

```bash
rm retailbuddy.zip
```
## Step 2: Define the components

Create all the componenet of the project. We need to have : Products, Suppliers, Clients, Orders and a Main Page 

## Step 3: Authentification

Depnding on the rôle, each person logging into the app will have access to a certain type of information