# How to Deploy Your Instance

This page is for the scientist who does not want to or is unable to share their data but wants to analyze the distribution of their data. We expect users to have installed the requirements before continuing with this page. Please refer to the [Requirements](https://github.com/SCAI-BIO/PDataViewer/wiki/Requirements) section of this wiki if you are unsure how to install them.

## Contents
- [Local deployment with Docker containers](#local-deployment-with-docker-containers)
  - [Downloading the Backend and Frontend Containers](#downloading-the-backend-and-frontend-containers)
  - [Running the Backend](#running-the-backend)
  - [Running the Frontend](#running-the-frontend)
- [Local deployment with command line interface](#local-deployment-with-command-line-interface)
  - [Clone the PDataViewer Repository](#clone-the-pdataviewer-repository)
  - [Setting Up the Backend](#setting-up-the-backend)
  - [Setting Up the Frontend](#setting-up-the-frontend)
- [Troubleshooting and Common Issues](#troubleshooting-and-common-issues)

---

## Local deployment with Docker containers

   PDataViewer uses separate Docker containers to run its Backend (API) and Frontend (user interface). These containers are pre-built and hosted on GitHub Container Registry. In this section, we will guide you through downloading and running them locally.

### Downloading the Backend and Frontend Containers

   - Download the Docker container containing the Backend of PDataViewer:

   ```sh
   docker pull ghcr.io/scai-bio/pdataviewer/backend:latest
   ```

   - Download the Docker container containing the Frontend of PDataViewer:

   ```sh
   docker pull ghcr.io/scai-bio/pdataviewer/frontend:latest
   ```

#### Running the Backend:

   - Run the backend container using the following command. Replace `<hashed_password>` with the Argon2 hashed version of your password. You can generate a hashed password using the [argon2](https://github.com/hynek/argon2-cffi) algorithm (for example, `argon2 -hash mypassword` in the terminal).
   
   ```sh
   docker run -p 4200:80 -e PDATAVIEWER_ADMIN_PASSWORD=<hashed_password> ghcr.io/pdataviewer/scai-bio/backend:latest
   ```

   - Setting up a username (Optional):
   
   By default, the username is "foo". You can specify a custom username with the following command, replacing `<username>` and `<hashed_password>` with your own values.

   ```sh
   docker run -p 4200:80 -e PDATAVIEWER_ADMIN_PASSWORD=<hashed_password> -e PDATAVIEWER_ADMIN_USERNAME=<username> ghcr.io/pdataviewer/scai-bio/backend:latest
   ```

   - Confirm the Backend is running:
   
   Open your preferred browser and navigate to [http://localhost:4200](http://localhost:4200). You should see the home page of PDataViewer API if the Backend is running successfully.

#### Running the Frontend:

   - Run the Frontend container using the following command:

   ```sh
   docker run -p 5000:80 ghcr.io/scai-bio/pdataviewer/frontend:latest
   ```

   - Confirm the Frontend is running:

   Open your browser and navigate to [http://localhost:5000](http://localhost:5000). You should see the user interface of PDataViewer.

## Local deployment with command line interface

In this section, we will guide you through deploying PDataViewer locally using the command line interface. We recommend using a virtual environment for local development to avoid dependency conflicts. This method uses Python for the Backend and Node.js for the Frontend.

### Clone PDataViewer repository:

First, clone the PDataViewer repository, which contains both the Backend and Frontend components:
   
   ```sh
   git clone https://github.com/SCAI-BIO/PDataViewer
   cd PDataViewer
   ```

### Setting Up the Backend

   - Create a virtual environment and activate it to isolate dependencies and prevent conflicts with global Python packages:

   ```sh
   cd backend
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   - Install the Backend Requirements:

   ```sh
   pip install -r requirements.txt
   ```

   - Change the API password: In the .env file located in the root folder, replace the default password "bar" with an Argon2 hashed password of your choice. You can hash your password using the argon2 tool (e.g., argon2 -hash mypassword).

   - Deploy the API locally:

   ```sh
   uvicorn api.routes:app --reload --port 4200
   ```

   - Confirm the Backend is running:

   Navigate to [http://localhost:4200](http://localhost:4200) in your browser to check if the Backend is up and running.

### Setting Up the Frontend

   - Navigate to the frontend folder

   ```sh
   cd ../frontend
   ```

   - Install the Frontend dependencies:

   ```sh
   npm install
   ```

   - Deploy the Frontend locally:

   ```sh
   ng serve
   ```

   - Confirm the Frontend is running:
   Navigate to [http://localhost:5000](http://localhost:5000) to check the Frontend.

## Troubleshooting and Common Issues:
   
   - Port conflicts:
   
   If you get an error about ports already being in use, make sure no other applications are running on ports 4200 or 5000. You can change the ports in the `docker run` or `uvicorn` commands by adjusting the `-p` flag (for Docker) or the `--port` argument (for uvicorn).

   - Missing dependencies:
  
   Ensure you have installed all the required dependencies, particularly for Python and Node.js. If you encounter errors during installation, check your Python and Node.js versions and consult the [Requirements](https://github.com/SCAI-BIO/PDataViewer/wiki/Requirements) page.

   - Docker not starting:
  
   Ensure Docker is installed and running properly. You can test Docker by running `docker --version` to verify your installation.
