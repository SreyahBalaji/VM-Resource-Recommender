# VM Resource Recommender

A workload-based Virtual Machine Resource Recommendation System built using **Java, Spring Boot, and Azure VM configurations**. The application analyzes workload requirements and recommends suitable CPU, RAM, and storage resources, along with corresponding Azure VM configurations.

<p align="center">
  <a href="https://vm-resource-recommender.onrender.com/">
    <strong>🚀 Live Demo</strong>
  </a>
</p>

---

## 📌 Project Overview

Choosing the right Virtual Machine (VM) configuration is important for balancing application performance and infrastructure costs.

The **VM Resource Recommender** simplifies this process by allowing users to provide their workload requirements and receive suitable VM resource recommendations.

The application collects workload information, processes it through a Spring Boot backend, and provides recommended CPU, RAM, storage, and corresponding Azure VM configurations.

## ✨ Features

- **Workload-Based Recommendations:** Analyze workload requirements to suggest suitable virtual machine resources.
- **CPU & RAM Estimation:** Recommend appropriate processor and memory configurations.
- **Storage Requirements:** Consider the storage capacity required by the workload.
- **Azure VM Mapping:** Map recommended resources to suitable Azure Virtual Machine configurations.
- **Cost Estimation:** Display estimated hourly and monthly compute costs.
- **Interactive Interface:** Simple web interface for entering workload details and viewing recommendations.
- **REST API Integration:** Communicate between the frontend and backend through REST APIs.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 4.1.1 |
| Build Tool | Apache Maven |
| API | REST API, JSON |
| Frontend | HTML5, CSS3, JavaScript |
| Cloud Platform | Microsoft Azure VM configurations |
| Deployment | Docker, Render |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

```text
              USER
                |
                v
       Web Application
       (HTML, CSS, JS)
                |
                v
          REST API
       POST /api/recommend
                |
                v
       Spring Boot Backend
                |
                v
      Workload Processing
                |
                v
       Resource Estimation
                |
                v
       Azure VM Mapping
                |
                v
       Recommendation Result
                |
                v
       Display to User
```

## 🔄 Application Workflow

1. The user opens the VM Resource Recommender web application.
2. The user enters workload requirements through the interface.
3. The frontend sends the information to the Spring Boot backend.
4. The backend processes the submitted workload.
5. Suitable CPU, RAM, and storage requirements are determined.
6. The recommended resources are mapped to Azure VM configurations.
7. The application displays the recommended configuration and estimated costs.

## 📥 Input Parameters

The application accepts the following workload details:

| Input | Description |
|---|---|
| Workload Type | Type of workload being deployed |
| Expected Number of Users | Expected workload user count |
| Workload Intensity | Selected workload intensity |
| Database Required | Whether database support is required |
| Required Storage | Storage capacity required |

## 📤 Recommendation Output

The application presents:

- Recommended CPU configuration
- Recommended RAM
- Storage requirements
- Azure VM recommendation
- Azure VM configuration
- Region information
- Estimated hourly compute cost
- Estimated monthly compute cost
- Recommendation details

## 📂 Project Structure

```text
VM-Resource-Recommender/
│
├── .mvn/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/sreyah/vmrecommender/
│   │   │       ├── dto/
│   │   │       ├── service/
│   │   │       └── VmRecommenderApplication.java
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── index.html
│   │       │   ├── script.js
│   │       │   └── style.css
│   │       │
│   │       └── application.properties
│   │
│   └── test/
│
├── Dockerfile
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following are installed:

- Java Development Kit (JDK) 17 or compatible build environment
- IntelliJ IDEA or another Java IDE
- Git
- Maven (optional, as the project includes Maven Wrapper)

### 1. Clone the Repository

```bash
git clone https://github.com/SreyahBalaji/VM-Resource-Recommender.git
```

### 2. Navigate to the Project Directory

```bash
cd VM-Resource-Recommender
```

### 3. Build the Application

**Windows:**

```powershell
.\mvnw.cmd clean package
```

**Linux / macOS:**

```bash
./mvnw clean package
```

### 4. Run the Application

**Windows:**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

### 5. Access the Application

Open your browser and navigate to:

```text
http://localhost:8082
```

## 🔌 API Endpoint

The application exposes a REST endpoint for workload recommendations.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/recommend` | Processes workload requirements and returns VM recommendations |

The frontend communicates with this endpoint using JSON.

## ☁️ Deployment

The application is deployed using **Docker and Render**.

Deployment architecture:

1. Source code is maintained in GitHub.
2. Render connects to the GitHub repository.
3. Docker builds the Spring Boot application using Maven.
4. The application runs using a Java 17 runtime.
5. Spring Boot serves the frontend and backend through the same web service.

**Live Application:**  
https://vm-resource-recommender.onrender.com/

## 🎯 Project Objective

The primary objective of this project is to simplify virtual machine resource selection by translating workload requirements into suitable infrastructure configurations.

It provides a convenient way to understand resource requirements and explore corresponding Azure VM options.

## 🔮 Future Enhancements

- Integration with live Azure pricing APIs for more up-to-date cost estimates.
- Support for additional cloud providers such as AWS and Google Cloud.
- Advanced workload analysis and resource optimization.
- Historical recommendation tracking and comparison.
- Improved recommendation accuracy using workload performance metrics.

## 👩‍💻 Author

**Sreyah Balaji**

GitHub: [@SreyahBalaji](https://github.com/SreyahBalaji)

---

⭐ If you find this project useful, consider giving the repository a star!
