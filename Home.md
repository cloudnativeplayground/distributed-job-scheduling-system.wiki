# Distributed Job Scheduling System Wiki

Welcome to the official wiki for the Distributed Job Scheduling System, a Spring Boot-based application for efficient job and task management.

## Overview
The Distributed Job Scheduling System provides a robust solution for managing and executing distributed jobs and tasks. Leveraging Spring Batch, RabbitMQ, and MySQL, it supports job scheduling, task management, execution tracking, and detailed logging.

---

## Features
- **Job Management:** Create, update, and manage jobs with customizable priorities and enablement status.
- **Task Management:** Define tasks linked to jobs, track their completion status, and manage retries.
- **Execution Tracking:** Monitor job execution statuses, retry counts, and timings.
- **Retry Mechanism:** Configurable retry logic for failed tasks with adjustable delays.
- **RabbitMQ Integration:** Supports asynchronous task execution through message-based queuing.
- **MySQL Integration:** Ensures persistent storage of jobs, tasks, and execution data.
- **Detailed Logging:** Customizable logging for efficient debugging and monitoring.

---

## Architecture
### Components:
1. **Controllers**: REST APIs for interacting with jobs, tasks, and executions.
2. **Services**: Core business logic for managing operations.
3. **Repositories**: Database access layers using Spring Data JPA.
4. **Utilities**: Helpers for retries, logging, and date management.
5. **Configuration**: Includes settings for Spring Batch, RabbitMQ, and data sources.

### Workflow:
1. Jobs and tasks are created via REST APIs.
2. Tasks are enqueued in RabbitMQ for execution.
3. Execution status is stored in MySQL and tracked in real-time.
4. Detailed logs are generated for each operation.

---

## API Endpoints

### Job API (`/api/jobs`)
- **POST** `/api/jobs`: Create or update a job.
- **GET** `/api/jobs/{id}`: Retrieve a job by its ID.
- **GET** `/api/jobs/name/{name}`: Retrieve a job by its name.
- **GET** `/api/jobs/enabled`: List all enabled jobs.
- **GET** `/api/jobs/priority/{priority}`: List jobs sorted by priority.
- **DELETE** `/api/jobs/{id}`: Delete a job by its ID.

### Job Execution API (`/api/jobexecutions`)
- **POST** `/api/jobexecutions`: Create or update a job execution.
- **GET** `/api/jobexecutions/job/{jobId}`: Retrieve executions for a job.
- **GET** `/api/jobexecutions/job/{jobId}/latest`: Retrieve the latest execution for a job.
- **GET** `/api/jobexecutions/status/{status}`: Retrieve executions by status.
- **GET** `/api/jobexecutions/retry/{retryCount}`: Retrieve executions exceeding a retry count.
- **DELETE** `/api/jobexecutions/{id}`: Delete a job execution.

### Task API (`/api/tasks`)
- **POST** `/api/tasks`: Create or update a task.
- **GET** `/api/tasks/job/{jobId}`: Retrieve tasks for a job.
- **GET** `/api/tasks/job/{jobId}/completed/{completed}`: Retrieve tasks by completion status.
- **GET** `/api/tasks/name/{taskName}/job/{jobId}`: Retrieve tasks by name and job ID.
- **DELETE** `/api/tasks/{id}`: Delete a task by its ID.

---

## Configuration

### Database Configuration
The application uses MySQL for data persistence. Configure database settings in `application.yml`:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/job_scheduler_db?useSSL=false&serverTimezone=UTC
    username: root
    password: password
    driver-class-name: com.mysql.cj.jdbc.Driver
```

### RabbitMQ Configuration
RabbitMQ properties are also defined in `application.yml`:
```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
    virtual-host: /
```

### Logging Configuration
Logging is managed via `logback.xml`. Logs are saved to `logs/application.log`. Adjust levels in `application.yml`:
```yaml
logging:
  level:
    root: INFO
    com.cloudnativeplayground.scheduler: DEBUG
```

---

## Prerequisites
- **Java 11** or higher
- **Maven 3.6+** or **Gradle 6+**
- **MySQL database**
- **RabbitMQ server**

---

## Build and Run

### Using Maven
1. Build the application:
   ```bash
   mvn clean install
   ```
2. Run the application:
   ```bash
   mvn spring-boot:run
   ```

### Using Gradle
1. Build the application:
   ```bash
   gradle clean build
   ```
2. Run the application:
   ```bash
   gradle bootRun
   ```

---

## License
This project is licensed under the GNU 3 Public License.

## Maintainer
Aditya Pratap Bhuyan  
Senior Architect, Developer, Instructor, and Author  
Profile: [https://linkedin.com/in/adityabhuyan](https://linkedin.com/in/adityabhuyan)

