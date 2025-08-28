## About This Repository

This repository contains the source code for the WE4US application, an alumni portal built with Lemmy, React, and Phoenix.

The project is fully containerized using Docker and is intended to be run using the `docker-compose.yml` file in the root directory.

## Development Environment

To start the development environment, run the following command from the root of the repository:

```sh
docker-compose up --build
```

This will start all the necessary services:
- `frontend`: The React application, available at `http://localhost:5173`.
- `backend`: The Phoenix application, available at `http://localhost:4000`.
- `lemmy`: The Lemmy instance, available at `http://localhost:10633`.

## Making Changes

- **Frontend:** The frontend code is located in the `we4us` directory. Changes to the code will trigger a hot reload in the `frontend` service.
- **Backend:** The backend code is located in the `postgres-wrapper` directory. Changes to the code will trigger a hot reload in the `backend` service.

## Important Notes

- Do not attempt to run the frontend or backend services outside of the Docker environment, as they are configured to work within the Docker network.
- The `docker-compose.yml` file in the root directory is the single source of truth for the development environment. Do not create or use other `docker-compose.yml` files.
- The `lemmy_docker_server` directory contains configuration files for the Lemmy instance. Do not modify these files unless you know what you are doing.
