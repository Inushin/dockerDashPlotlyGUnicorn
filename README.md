# 🐳 Docker + Python 3.14 + Dash + Plotly + Gunicorn 🐳

![repo_logo](https://user-images.githubusercontent.com/57062736/191322069-a29952cf-e3ca-4acc-a78f-5ccbf0562111.png)

If you find this useful, remember about giving a start ⭐ to this repo or share it 🔁

## Description 📋

![docker_facebook_share](https://user-images.githubusercontent.com/57062736/139103227-36f3cb32-c3c1-4158-b99e-25a31e955f44.png)

The container is built from the repository's Dockerfile and serves the Dash app with Gunicorn. Direct dependencies and their pinned versions are listed in [app/requirements.txt](./app/requirements.txt).

## Installation ⌨

![Docker Installation Illustration](https://user-images.githubusercontent.com/57062736/139102730-d6f51d53-ffb3-44bb-be5e-2bdf48d91295.png)

0. You need **Docker** and **Docker Compose** where you are going to launch this so, if you do not have it... click [HERE](https://github.com/Inushin/dockerDashPlotlyGUnicorn#installing-docker-and-docker-compose-) or go to the end of this `.md` ^^

1. Clone this rep.

2. Build and start the container with `docker compose up --build -d`. Compose builds and tags it as `inushin/dash-plotly:latest`.

3. Check the container with `docker compose ps` and its output with `docker compose logs -f`. Stop it with `docker compose down`.

To publish the built image to Docker Hub, sign in with `docker login` and run `docker compose push`.

## Docker's useful commands 📑

![Docker Commands Illustration](https://user-images.githubusercontent.com/57062736/139102966-25f28be1-f768-49bd-a8a1-915a8465de9e.png)

- Run Docker Compose: `docker compose up -d` / `docker compose up`

- Check Docker Compose's volumens status: `docker compose ps -a` / `docker compose ps`

- Check Docker's images: `docker images -a`

- Remove Docker's images: `docker rmi -f imageID1 imageID2 ...` (-f = force)

- Enter to a Docker's volumen: `docker compose exec VolumenID sh` / `docker compose exec VolumenID bash`

- Copy a file to the docker we want to: `docker cp file docker_id:/dir`

- Remove all dangling (not tagged or associated with a container) containers, volumes, networks and images: `docker system prune`

- Remove all unused containers and images with at least one container associated to them: `docker system prune -a`

- Shows all unused local images: `docker images ls -f dangling=true`

- Shows all unused local volumes: `docker volume ls -f dangling=true`

- Remove all local volumes not used by at least one container: `docker volume prune`

## Installing Docker and Docker Compose 🛠

![Docker Composer](https://user-images.githubusercontent.com/57062736/141182130-b8ed2d7a-9a68-4387-b838-ba0d44bb4e0e.png)

**Adjust the installation to your OS. Here you have the one for Linux Mint (Ubuntu based)**

### Docker installation

1. Download and install Docker: `apt install docker`

2. Gives permisions so you can run it everywhere: `sudo usermod -aG docker $USER`

3. Starts Docker's service: `service docker start`

4. Starts Docker's service each time you run the SO: `sudo systemctl enable docker`

### Docker Compose V2 installation

Install Docker Engine and the Docker Compose plugin using the [official instructions](https://docs.docker.com/engine/install/), then verify Compose with `docker compose version`.

## ⭐ Feedback and bugs 🐞

If you find any bug or just want to give your feedback (remember the ⭐ ^^), **Feel free to do it**. I am, like you, constantly learning and things change so quickly that... no one knows ^^

## Version control 📝

- 1.0 - Repository created - 20/09/2022
- [v1.1 - Current](https://github.com/Inushin/dockerDashPlotlyGUnicorn/tree/v1.1) - Update README, create a separate branch for the Dockerfile's repo, and add custom image to the main branch - 18/11/2022
- 2.0 - Versions updated - 23/12/2026
