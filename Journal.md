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

Create all the componenet of the project. We need to have : Products, Suppliers, 