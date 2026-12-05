# Employee Management App
[CI/CD](https://github.com/Jamesvean/employee-management-app/actions/workflows/deploy.yml/badge.svg)

A lightweight Flask application that serves sample employee records as JSON. The project demonstrates how to build a Docker image, verify it with an HTTP health check, publish it to Docker Hub, and deploy it through GitHub Actions.

## API endpoints

| Method | Endpoint | Response |
| --- | --- | --- |
| GET | `/` | HTML page confirming that the application is running |
| GET | `/employees` | Sample employee records with an `id`, `name`, and `role` |
| GET | `/health` | HTTP 200 with `{"status":"healthy"}` |

The employee records are defined in `app.py`. The API provides read-only access to the sample data.

## Run locally

Use Python 3.12 to match the Docker image. These commands use a Bash shell.

```bash
git clone https://github.com/Jamesvean/employee-management-app.git
cd employee-management-app

python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open [http://localhost:5000](http://localhost:5000) or run these commands in a second terminal:

```bash
curl --fail http://localhost:5000/health
curl --fail http://localhost:5000/employees
```

## Run with Docker

From the repository root, build and start the container:

```bash
docker build -t employee-management-app .
docker run --rm -p 127.0.0.1:5000:5000 employee-management-app
```

The same endpoints are available on `http://localhost:5000`. Stop any locally running copy of the app first so Docker can bind port `5000`.

## CI/CD pipeline

The [GitHub Actions workflow](.github/workflows/deploy.yml) runs on pushes to `main`.

1. A GitHub-hosted runner builds the Docker image and starts a test container.
2. The workflow calls `/health` and removes the test container.
3. After the health check passes, the workflow pushes the `latest` and commit SHA tags to Docker Hub under `jamesaws/employee-management-app`.
4. A self-hosted runner pulls `latest`, replaces the running container, and checks `/health` again.

The build job uses the GitHub Actions secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. The deployment runner needs Docker and `curl`, plus access to pull the image from Docker Hub.

## Repository files

| File | Purpose |
| --- | --- |
| [`app.py`](app.py) | Flask routes and sample employee records |
| [`requirements.txt`](requirements.txt) | Python dependency list |
| [`Dockerfile`](Dockerfile) | Container build and startup instructions |
| [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) | Build, health check, image publishing, and deployment |
