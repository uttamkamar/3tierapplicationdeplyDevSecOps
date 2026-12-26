# 3-Tier Application Deployment with DevSecOps

This repository provides infrastructure and Jenkins pipeline setup scripts for deploying a Python-based three-tier application with Docker Compose. It includes Jenkins installation, Docker configuration, SonarQube, Trivy, Docker Scout, Gitleaks secret scanning, and Jenkins pipeline definitions.

The Jenkins pipeline checks out the application from an external GitHub repository and deploys it using Docker Compose. The application repository must contain a `backend/` directory and a root `docker-compose.yml` file.

## Repository contents

| File | Purpose |
| --- | --- |
| `1st-Jenkins.sh` | Installs OpenJDK 17 and Jenkins on Ubuntu |
| `2nd-Docker.sh` | Installs Docker Engine and Docker Compose plugin |
| `3rd-Adduser+python.sh` | Adds the Jenkins user to the Docker group and verifies Docker access |
| `4th-Trivy.sh` | Installs Trivy for filesystem and container image scanning |
| `5th-DockerScout.sh` | Installs Docker Scout CLI and updates Docker socket permissions |
| `6th-RunSonarQube` | Starts a SonarQube LTS community container |
| `.pre-commit-config.yaml` | Configures the Gitleaks secret-scanning pre-commit hook |
| `7th-Pipeline-WithoutTrivy` | Jenkins pipeline with source analysis and deployment, without image scanning |
| `7th-pipeline-withTrivy` | Jenkins pipeline with filesystem and container image scanning |

## Example application stack

The provided pipelines are configured for an application consisting of:

- **Frontend or reverse-proxy tier:** Managed by the external application repository
- **Backend tier:** Python application built from `backend/Dockerfile`
- **Database tier:** MySQL service started by the root `docker-compose.yml`

The deployed backend is expected to be available on port `5000`. SonarQube is available on port `9000`.

## Prerequisites

Use an Ubuntu host with:

- A non-root user with `sudo` access
- Internet access for package repositories and container registries
- At least 4 GB of RAM (SonarQube and Docker should have sufficient memory)
- An open inbound port `8080` for Jenkins
- Open inbound port `9000` for SonarQube
- Open inbound port `5000` for the application
- A GitHub account for Jenkins source access, if private repositories are used
- A Docker Hub account and push permissions for the configured image

Open ports are best restricted to trusted networks or provided through a firewall or security group.

## Server setup

Run the setup scripts in order on the Ubuntu server that will host Jenkins and Docker.

```bash
chmod +x 1st-Jenkins.sh 2nd-Docker.sh 3rd-Adduser+python.sh 4th-Trivy.sh 5th-DockerScout.sh

sudo ./1st-Jenkins.sh
sudo ./2nd-Docker.sh
sudo ./3rd-Adduser+python.sh
sudo ./4th-Trivy.sh
sudo ./5th-DockerScout.sh
```

The Docker and Jenkins setup scripts assume Ubuntu and require `apt`, `curl`, `wget`, and `gpg`.

After installation, verify Jenkins and Docker:

```bash
sudo systemctl status jenkins
docker --version
docker compose version
trivy --version
sudo -u jenkins docker ps
```

Jenkins is initially available at:

```text
http://<server-ip>:8080
```

Retrieve the initial administrator password with:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Complete the Jenkins setup wizard and install the suggested plugins.

## SonarQube setup

Start SonarQube:

```bash
sudo ./6th-RunSonarQube
docker ps
```

Open `http://<server-ip>:9000`. The default credentials for a new SonarQube installation are `admin` / `admin`; change the password immediately after the first login.

Wait until SonarQube is healthy before running a pipeline.

## Jenkins configuration

Before creating the pipeline, configure the following Jenkins items.

### Required Jenkins plugins

Install from **Manage Jenkins > Plugins**:

- Docker Pipeline
- Pipeline
- Git
- SonarQube Scanner

Docker Pipeline may be unnecessary for these pipelines because Docker is used from the Jenkins agent. It is optional unless your implementation later uses Jenkins Docker DSL steps.

### SonarQube server

1. Open **Manage Jenkins > System**.
2. Add a SonarQube server named `sonar`.
3. Set the server URL to `http://localhost:9000`.
4. Add a SonarQube authentication token if the SonarQube server requires one.

Then open **Manage Jenkins > Tools** and add a SonarQube Scanner tool named `sonar-scanner`.

### Docker credentials

1. Open **Manage Jenkins > Credentials**.
2. Add the Docker Hub username and password or access token.
3. Use kind **Username with password**.
4. Store it with credential ID `docker`.

Use a Docker Hub access token instead of your account password where possible.

### Docker image

Both pipeline files currently use:

```text
vikas4cloud/devopsexamapp:latest
```

Replace `DOCKER_IMAGE` in the selected pipeline with an image in a registry you control, for example:

```groovy
DOCKER_IMAGE = "dockerhub-username/devopsexamapp:latest"
```

## Create the Jenkins pipeline

1. In Jenkins, select **New Item**.
2. Enter a pipeline job name and choose **Pipeline**.
3. Select **This project is parameterized** only if you add pipeline parameters.
4. Choose **Pipeline script**.
5. Paste the contents of `7th-Pipeline-WithoutTrivy` or `7th-pipeline-withTrivy`.
6. Save and run **Build Now**.

Use `7th-pipeline-withTrivy` to scan both source files and the built image. Use `7th-Pipeline-WithoutTrivy` when image scanning is not required.

The pipelines currently checkout:

```text
https://github.com/Ayushmansen500/devops-exam-app.git
```

Update the URL and branch for the application repository you intend to deploy.

## Pipeline stages

| Stage | Description |
| --- | --- |
| Git Checkout | Checks out the application source |
| File System Scan | Runs Trivy against source files and configuration |
| SonarQube Analysis | Performs static analysis of Python source |
| Verify Docker Compose | Checks that Docker Compose is available |
| Build and Push Docker Image | Builds `backend/` and pushes the image |
| Trivy Image Scan | Scans the pushed image when using the Trivy pipeline |
| Deploy with Docker Compose | Stops old containers and starts the application |
| Verify Deployment | Displays containers and checks port `5000` |

## Trivy reports

Both pipeline variants archive a filesystem report. The Trivy-enabled variant also archives an image report.

Reports are available under:

```text
Jenkins Job > Build > Build Artifacts
```

Typical report names are:

- `trivy-fs-report.html`
- `trivy-image-report.html`

The current pipeline prints findings but does not fail based on vulnerability severity. Add `--exit-code 1` and a severity threshold if builds must be blocked by findings.

## Docker Scout setup

Docker Scout is installed by `5th-DockerScout.sh`. Authenticate it before using interactive or pipeline commands:

```bash
docker login
docker scout version
docker scout quickview <image-name>:<tag>
docker scout cves <image-name>:<tag>
```

Docker Scout is optional and is not invoked by either Jenkins pipeline as written.

## Secret scanning with Gitleaks

The repository includes a pre-commit configuration that runs Gitleaks v8.24.2 to detect credentials and other secrets before changes are committed.

Install the pre-commit framework and activate the hook:

```bash
sudo apt-get install -y python3-pip
python3 -m pip install --user pre-commit
pre-commit install
```

Run Gitleaks manually across the full repository:

```bash
pre-commit run gitleaks --all-files
```

To execute every configured pre-commit hook:

```bash
pre-commit run --all-files
```

If Gitleaks reports a secret, remove or rotate it immediately. Do not add the secret to `.gitignore` or commit a workaround that leaves the credential exposed in Git history.

## Verification

After a successful build:

```bash
docker compose ps
docker compose logs --tail=100
curl -I http://localhost:5000
```

Open:

- Application: `http://<server-ip>:5000`
- Jenkins: `http://<server-ip>:8080`
- SonarQube: `http://<server-ip>:9000`

## Security considerations

- Do not commit Docker Hub credentials or API tokens.
- Store registry credentials only in Jenkins Credentials.
- Avoid granting Jenkins unrestricted Docker socket access on shared hosts.
- Replace `chmod 777 /var/run/docker.sock` with a least-privilege Docker group and socket policy when possible.
- Change the SonarQube default administrator password.
- Run the Gitleaks pre-commit hook before every commit and add equivalent secret scanning to CI.
- Add dependency scanning to the pipeline.
- Pin application dependencies and container image versions where possible.
- Keep Trivy vulnerability databases and Jenkins plugins updated.
- Protect public ports with firewall rules, reverse proxies, HTTPS, and authentication.

The example scripts and pipeline use values intended for a training environment, including `prootpass`, `latest` tags, and permissive Docker socket settings. Review and replace these values before production use.

## Troubleshooting

### Jenkins cannot access Docker

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins docker ps
```

The Jenkins process may need a full restart after changing Docker group membership.

### Docker Compose service does not start

```bash
docker compose ps -a
docker compose logs --tail=100
docker compose config
```

### SonarQube is unavailable

```bash
docker ps
docker logs sonar
curl -I http://localhost:9000
```

SonarQube may require several minutes to initialize on its first startup.

### Jenkins cannot find the Sonar scanner

Verify that **Manage Jenkins > Tools** contains a tool named exactly `sonar-scanner` and that the job has not overridden or omitted `SCANNER_HOME`.

### Docker push fails

Confirm that Jenkins credential ID `docker` exists and that the `DOCKER_IMAGE` repository belongs to the authenticated Docker Hub account.

### Trivy command is missing

```bash
sudo ./4th-Trivy.sh
trivy --version
```