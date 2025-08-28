# WE4US
Alumni-portal-cum-community-page for WE. Built around Lemmy, using React & Phoenix.

[Requirement doc in use](httpss://docs.google.com/document/d/1EOvy3KtNSXthx0VdpciAe1-puTyQEJVCzLI-dmggtAg/edit?tab=t.0#heading=h.8p2gij5mkuyk)

[Components design doc](httpss://docs.google.com/document/d/1EjnR7TSgLn45TygY310lEr0LRSvZNPNekAHC9m2lmn8/edit?tab=t.0#heading=h.7de2bm2l8amk)

## Development Setup

This project is fully containerized using Docker. The following instructions will guide you through setting up the development environment.

### Prerequisites
- Docker
- Docker Compose

### Running the application
1. Clone the repository.
2. Navigate to the root directory of the project.
3. Run the following command:
   ```sh
   docker-compose up --build
   ```
This command will build the images for the frontend and backend services and start all the services required for the application to run, including the Lemmy instance and the databases.

The application will be available at the following URLs:
- **Frontend (React)**: `http://localhost:5173`
- **Backend (Phoenix)**: `http://localhost:4000`
- **Lemmy UI**: `http://localhost:10633`

Changes to the frontend or backend code will be automatically detected and the services will be hot-reloaded.
