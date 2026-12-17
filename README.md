# Go Docker CI/CD Pipeline Demo

A practice project demonstrating Go REST API development, automated testing, Docker containerization, and Continuous Integration using GitHub Actions.

**Repository:** https://github.com/siyaa10/go-docker-cicd-demo

---

## 1. Project Overview

This project demonstrates how an application can be tested automatically and packaged into a Docker image through a CI/CD pipeline.

The application is developed using Go and provides a simple web dashboard and REST API endpoints.

The GitHub Actions workflow automatically executes tests whenever code is pushed to the `main` branch. The Docker image is built only when all tests pass.

## 2. Technologies Used

- Go
- HTML and CSS
- Docker
- Git and GitHub
- GitHub Actions
- Go testing package

## 3. Application Features

The application provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Displays the application dashboard |
| GET | `/health` | Checks application health |
| GET | `/api/status` | Returns application status |

## 4. Automated Testing

Five automated tests are implemented using Go's built-in testing package.

| Test | Purpose |
|---|---|
| TestHealthEndpoint | Verifies the health endpoint response |
| TestStatusEndpoint | Verifies the application status response |
| TestHomeEndpoint | Checks the dashboard response |
| TestInvalidEndpoint | Verifies that an invalid path returns 404 |
| TestHealthEndpointInvalidMethod | Verifies that an unsupported method returns 405 |

Run the tests using:

```bash
go test -v ./...
```

## 5. Docker Implementation

Docker packages the application and its runtime environment into a portable image.

### Docker concepts

- **Image:** A packaged, read-only template used to create containers.
- **Container:** A running or stopped instance of a Docker image.
- **Virtual Machine:** A virtual computer that runs its own guest operating system. Containers generally share the host operating system kernel and are more lightweight.
- **Dockerfile:** A file containing instructions to build a Docker image.
- **Volume:** A mechanism for persisting and sharing data outside a container's writable layer.
- **Port mapping:** Connects a host machine port to a container port so the application can be accessed externally.
- Docker solves the problem of applications behaving differently across development, testing and production environments. It packages an application with its dependencies into a consistent, portable container environment, reducing configuration conflicts and the common "works on my machine" problem.

### Build the image

```bash
docker build -t docker-cicd-project .
```

### Run the container

```bash
docker run --name docker-cicd-app -p 8080:8080 -d docker-cicd-project
```

### Verify the running container

```bash
docker ps
```

Access the application at:

```text
http://localhost:8080/
```

## 6. CI/CD Concepts

- **Continuous Integration (CI):** Automatically integrates code changes and runs tests to detect issues early.
- **Continuous Delivery:** Keeps validated changes ready for release, typically with a manual production approval.
- **Continuous Deployment:** Automatically releases successful changes to production.
- **Pipeline:** An automated sequence of development and verification tasks.
- **Stage:** A logical phase in a pipeline.
- **Job:** A collection of steps executed as a unit.
- **Runner:** The machine or execution environment that runs pipeline jobs.

### Pipeline secrets

Secrets such as API keys, passwords and access tokens should be stored securely using GitHub Actions Secrets or an appropriate secret manager. They should never be hardcoded or committed to the repository.

This demonstration does not require any application secrets.

## 7. GitHub Actions Workflow

The project uses GitHub Actions to automate testing and Docker image creation.

The workflow is triggered on:

- Pushes to the `main` branch.
- Pull requests targeting the `main` branch.

### Pipeline jobs

**Job 1: Run Go Tests**

- Checks out the repository.
- Sets up the Go environment.
- Executes all automated tests.

**Job 2: Build Docker Image**

- Runs only after the test job succeeds.
- Checks out the repository.
- Builds the Docker image.

The `needs: test` dependency ensures that the Docker Build job is skipped if the test job fails.

The workflow builds the image on the GitHub Actions runner. It does not publish the image to Docker Hub.

## 8. Pipeline Failure and Recovery Demonstration

The pipeline was tested using three executions:

| Pipeline | Scenario | Test Job | Docker Build Job |
|---|---|---|---|
| Run 1 | Initial successful execution | Passed | Passed |
| Run 2 | Intentionally incorrect test expectation | Failed | Skipped |
| Run 3 | Test expectation corrected | Passed | Passed |

This demonstrates how automated testing prevents the Docker image build from proceeding when the tests fail.

## 9. How to Run the Project Locally

### Prerequisites

- Go installed
- Docker Desktop installed and running
- Git installed

### Clone the repository

```bash
git clone https://github.com/siyaa10/go-docker-cicd-demo.git
cd go-docker-cicd-demo
```

### Run tests

```bash
go test -v ./...
```

### Start the application

```bash
go run .
```

### Build and run with Docker

```bash
docker build -t docker-cicd-project .
docker run --name docker-cicd-app -p 8080:8080 -d docker-cicd-project
```

## 10. Project Structure

```text
go-docker-cicd-demo/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── Dockerfile
├── .gitignore
├── go.mod
├── index.html
├── main.go
├── main_test.go
└── README.md
```

## 11. Conclusion

This project demonstrates a complete basic development and CI/CD workflow using Go, Docker and GitHub Actions.

It covers API development, automated testing, containerization, pipeline execution, failure handling and recovery.

The pipeline ensures that Docker image creation takes place only after successful automated testing.