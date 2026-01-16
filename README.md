# Spring Boot REST API – Setup & First API

This repository documents the **complete step-by-step setup** of a Spring Boot REST API using **Java 17, Maven, and IntelliJ IDEA**, up to creating the **first working API endpoint**.

---

## 1. Prerequisites

### Required software
- **Java JDK 17**
- **Apache Maven 3.9+**
- **IntelliJ IDEA (Community Edition is enough)**
- **Windows 10+**

---

## 2. Java Installation & Verification

### Verify Java
```bash
java -version
javac -version
```

Expected:
```text
java version "17.x"
javac 17.x
```

### Set `JAVA_HOME`
```
JAVA_HOME=C:\Program Files\Java\jdk-17
```

Verify:
```bash
echo %JAVA_HOME%
```

---

## 3. Maven Installation & Verification

### Verify Maven
```bash
mvn -version
```

Expected:
```text
Apache Maven 3.9.x
Java version: 17
```

---

## 4. IntelliJ IDEA Setup

- Install **IntelliJ IDEA Community Edition**
- Skip importing settings
- Ignore the **Ultimate Trial** (not required)

---

## 5. Create Spring Boot Project

### Steps
1. Open IntelliJ IDEA
2. Click **New Project**
3. Select **Spring Boot**
4. Use the following configuration:

| Setting | Value |
|------|------|
| Project Type | Maven |
| Language | Java |
| JDK | 17 |
| Java | 17 |
| Packaging | Jar |
| Group | com.example |
| Artifact | server |
| Package | com.example.server |

5. Click **Next**
6. Select **Spring Web** dependency only
7. Click **Create**

---

## 6. Project Structure (Initial)

```
server
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.example.server
│   │   │       └── ServerApplication.java
│   │   └── resources
│   │       └── application.properties
│   └── test
│       └── java
│           └── com.example.server
├── pom.xml
└── mvnw
```

---

## 7. Run Spring Boot Application

### Main Class
`ServerApplication.java`

```java
@SpringBootApplication
public class ServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ServerApplication.class, args);
    }
}
```

### Run
- Click ▶ **Run ServerApplication**

### Expected Log
```text
Tomcat started on port 8080
Started ServerApplication
```

---

## 8. Package Structure Rule (Important)

Spring Boot scans packages **starting from the main class package**:

```
com.example.server
```

Any controller **must be inside this package or below it**.

---

## 9. Create Controller Package

1. Switch Project view to **Packages**
2. Right-click `com.example.server`
3. Select **New → Package**
4. Name:
```
controller
```

---

## 10. Create First REST Controller

`HelloController.java`

```java
package com.example.server.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello Spring Boot";
    }
}
```

---

## 11. Restart Application
Stop and run the application again.

---

## 12. Test API

Open browser:
```
http://localhost:8080/hello
```

Expected:
```
Hello Spring Boot
```

---

## Status
Spring Boot environment successfully set up with first REST API working.
