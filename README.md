# Task Manager API

A task-management web application and REST API built with Java 21, Spring Boot, Spring Data JPA, PostgreSQL, and an Nginx frontend, featuring an end-to-end DevOps pipeline with Jenkins, SonarQube, Docker Hub, AWS EC2, Ansible, and Kubernetes.

## Project Architecture

![Task Manager DevOps Architecture](docs/architecture.svg)

## Requirements

- Java 21+
- Docker Compose
- Maven 3.9+

## Run the application and database

Build the application image and start the API and PostgreSQL together:

```shell
docker compose up --build -d
```

Compose waits for PostgreSQL to be healthy before starting the API. The API listens on `http://localhost:8081` and the database on `localhost:5432`. The default database and credentials are `task_manager`, `task_manager`, and `task_manager`; override them with `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD` if needed.

The task manager interface runs in its own Nginx container at <http://localhost:3001>. It proxies API requests to the Java app container, which remains available at <http://localhost:8081>; Swagger API documentation is at <http://localhost:8081/swagger-ui/index.html>. You can create, edit, complete, search, filter, and delete tasks from the frontend.

## Portable Jenkins CI and GitHub webhooks

The repository includes Dockerfiles and Compose services for a Jenkins controller, its Docker socket proxy, and the ngrok tunnel. Jenkins and ngrok are opt-in profiles, so the regular app stack does not start them. Docker Desktop with Linux containers and internet access is required.

1. Copy `.env.example` to `.env` and add your ngrok authtoken from your ngrok account. Do not commit `.env` or share its contents.
2. Build the Jenkins agent image and start the application, PostgreSQL, SonarQube, Jenkins, and the Docker proxy:

   ```shell
   docker compose --profile agent-build build jenkins-agent-image
   docker compose --profile ci up --build -d
   ```

3. Open <http://localhost:8080>, complete Jenkins's first-run setup, and create an administrator account. The Jenkins image installs the GitHub, Docker, Pipeline, and SonarQube plugins when it is built.
4. In **Manage Jenkins → Clouds**, add a Docker cloud named `java-cloud`:
   - Docker Host URI: `tcp://docker-socket-proxy:2375`; test the connection before saving.
   - Add an enabled template with label and name `java-agent-template`, image `java-jenkins-agent:1.0`, and connect method **Attach Docker container**.
   - Set remote file system root to `/home/jenkins/agent` (created in the agent image), usage to only build matching labels, and container network to `task-manager_default`.
   - Keep the template capacity at `1`. The socket proxy is only on a private Compose network; do not publish port 2375.
5. Create a Pipeline job from this GitHub repository. Configure **Pipeline script from SCM** with the repository URL, branch specifier `*/main`, and script path `Jenkinsfile`. Enable **GitHub hook trigger for GITScm polling**. The Jenkinsfile also declares the GitHub push trigger. Add repository credentials in Jenkins if the GitHub repository is private.
6. Configure SonarQube at <http://localhost:9000>. On first sign-in, change the initial `admin` password. In Jenkins, add a SonarQube server named `TaskManagerSonarQube` with URL `http://sonarqube:9000` and select the `sonarqube-token` credential. Create a SonarQube token and store it in Jenkins as a Secret text credential with ID `sonarqube-token`; never put the token in this repository. In SonarQube, add a webhook to `http://jenkins:8080/sonarqube-webhook/`.
7. Start the tunnel after Jenkins and its job are configured:

   ```shell
   docker compose --profile ci --profile tunnel up -d
   docker compose logs -f ngrok
   ```

   Copy the HTTPS forwarding URL from the ngrok output. In the GitHub repository's **Settings → Webhooks**, add `<ngrok-https-url>/github-webhook/`, select `application/json`, and enable push events. A free ngrok URL can change after restarting ngrok, in which case update the GitHub webhook. A reserved ngrok domain avoids that URL change.

The Jenkins controller, agent image, and ngrok container can be recreated from these files. Jenkins configuration, job history, and credentials are stored in the `jenkins_home` volume on that laptop and are not part of the repository. Set up the Jenkins cloud, job, SonarQube token, and GitHub webhook once on each new laptop. The Docker socket gives Jenkins control of that laptop's Docker engine; use this setup only on a trusted device, and never expose the Docker proxy port publicly.

SonarQube data is stored in named Docker volumes and survives `docker compose down`; `docker compose down -v` removes those volumes.

## API documentation

- Swagger UI: <http://localhost:8081/swagger-ui/index.html>
- OpenAPI JSON: <http://localhost:8081/v3/api-docs>

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/tasks` | Create a task |
| `GET` | `/api/tasks` | List all tasks |
| `GET` | `/api/tasks/{id}` | Get a task |
| `PUT` | `/api/tasks/{id}` | Replace a task |
| `DELETE` | `/api/tasks/{id}` | Delete a task |

Tasks have a required `title` and `status` (`TODO`, `IN_PROGRESS`, or `DONE`), and optional `description` and `dueDate` (`YYYY-MM-DD`).

Example request:

```json
{
  "title": "Read the module brief",
  "description": "Note the project requirements",
  "status": "TODO",
  "dueDate": "2026-11-01"
}
```

## Automated Cloud Deployment (Docker Hub, AWS EC2 & Ansible)

The main [Jenkinsfile](Jenkinsfile) runs a full CI/CD pipeline on every push to `main`:

1. **CI (`java-agent-template`):** Checks out the repository, runs Maven build and JUnit tests (`mvn -B clean verify`), runs SonarQube static analysis, and archives the `.jar` artifact.
2. **Release Tagging & Docker Hub Publish (`built-in`):** Tags both backend (`amirhamdani20/task-manager-app`) and frontend (`amirhamdani20/task-manager-frontend`) images with `<BUILD_NUMBER>-<git-short-sha>` and `latest`, then pushes them to Docker Hub using the Jenkins `dockerhub-creds` credential.
3. **Direct Deployment to AWS EC2 Control Node (`webserver2`):** Uses the Jenkins SSH Agent (`ec2-ssh-key`) to install Docker and Docker Compose v2 on `webserver2`, copy [docker-compose.prod.yml](docker-compose.prod.yml), pull the exact release tag, and start the full stack on port `5000` (with PostgreSQL kept strictly on the internal Docker network).
4. **Multi-Server Deployment via Ansible (`webserver3` & `webserver4`):** Installs `ansible-core` on `webserver2`, copies [ansible/inventory.ini](ansible/inventory.ini), [ansible/deploy.yml](ansible/deploy.yml), and [docker-compose.prod.yml](docker-compose.prod.yml), and runs `ansible-playbook` over private VPC IPs using SSH agent forwarding (`ssh -A`).

## Kubernetes Orchestration

Declarative manifests in [`kubernetes/`](kubernetes/) deploy the full Task Manager stack onto a 3-node `kind` Kubernetes cluster (1 control plane + 2 workers):

- [`kubernetes/postgres.yaml`](kubernetes/postgres.yaml) — PostgreSQL 16 Deployment with `pg_isready` readiness probe and internal `ClusterIP` Service (`postgres:5432`)
- [`kubernetes/backend.yaml`](kubernetes/backend.yaml) — Spring Boot API Deployment and internal `ClusterIP` Service (`app:8080`)
- [`kubernetes/deployment.yaml`](kubernetes/deployment.yaml) — Nginx frontend Deployment (horizontally scaled to 6 replicas across worker nodes)
- [`kubernetes/service.yaml`](kubernetes/service.yaml) — `NodePort` Service (`task-manager-service`) load-balancing HTTP traffic across all frontend Pods

Deploy and access locally via port-forwarding:

```shell
kubectl apply -f kubernetes/
kubectl get deployments,replicasets,pods,services
kubectl port-forward service/task-manager-service 8085:80
```

## Monitoring & Observability (Prometheus & Grafana)

The application exposes health and metrics endpoints via Spring Boot Actuator and Micrometer:

- **Health endpoint:** <http://localhost:8081/actuator/health>
- **Prometheus metrics:** <http://localhost:8081/actuator/prometheus>
- **Prometheus UI:** <http://localhost:9090>
- **Grafana Dashboard:** <http://localhost:3000> *(default login: `admin` / `admin`; override with `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD` in `.env`)*

Grafana automatically provisions the Prometheus datasource and loads the **Task Manager — Health & Metrics** dashboard (`monitoring/grafana/dashboards/task-manager-overview.json`) showing API UP/DOWN status, uptime, HTTP request rate, JVM heap/memory usage, CPU usage, and PostgreSQL HikariCP connections.

## Run tests

```shell
mvn test
```

Tests use an in-memory H2 database and do not require Docker or a running PostgreSQL server.

## Stop the application and database

```shell
docker compose down
```

Use `docker compose down -v` to also remove the persisted database volume.
