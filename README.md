# Task Manager API

A small task-management REST API built with Java 21, Spring Boot, Spring Data JPA, and PostgreSQL.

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

## Run tests locally

```shell
mvn test
```

Tests use an in-memory H2 database and do not require Docker or a running PostgreSQL server.
