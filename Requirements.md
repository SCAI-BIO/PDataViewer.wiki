# Requirements

PDataViewer consists of a **React and TypeScript frontend**, a **Python FastAPI backend**, and a **PostgreSQL database**. The requirements below are for developers running or deploying the project; visitors using the hosted web application do not need to install these tools.

## Local development prerequisites

| Component | Requirement | Notes |
| --- | --- | --- |
| [Git](https://git-scm.com/) | A recent version | Clone and contribute to the repository. |
| [Node.js](https://nodejs.org/) | **26 recommended**; supported by `package.json`: `^22.12.0 \|\| ^24.0.0 \|\| >=26.0.0` | Runs the Vite development server and frontend build. |
| [npm](https://docs.npmjs.com/) | Included with Node.js | Installs frontend dependencies using `npm ci`. |
| [Python](https://www.python.org/) | `>=3.14,<3.15` | Required to run the FastAPI backend locally. |
| [uv](https://docs.astral.sh/uv/) | A compatible current release | Manages Python dependencies from `backend/uv.lock`. |
| [PostgreSQL](https://www.postgresql.org/) | **18** | Required by the backend; can instead be run in Docker. |

A **Keycloak** instance is needed for functionality that uses authenticated API endpoints. Public functionality can be developed without setting up a dedicated Keycloak server, but protected operations require a working authentication configuration.

## Containerized development and deployment

Install [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/) to use the repository's container-based development environment. Docker is **optional** when running the frontend, backend, and database directly on your machine.

The repository's `docker-compose.yml` configures a Vite development frontend on port **5173**, the FastAPI backend on port **5000**, and PostgreSQL **18** on port **5432**. The separate production frontend image builds static assets using Vite and serves them with Nginx on container port **80**.

Kubernetes and Helm are only required when deploying to infrastructure that uses them; they are not needed for local development.

## Frontend dependencies

The frontend is built with **React 19**, **TypeScript 7**, and **Vite 8**, with React Router, TanStack Query and Table, Tailwind CSS, locally maintained Base UI components, Apache ECharts, and D3. Vitest and Oxlint provide testing and linting.

**Do not install React, TypeScript, Vite, or Angular CLI globally.** All JavaScript dependencies are declared in [`frontend/package.json`](https://github.com/SCAI-BIO/PDataViewer/blob/main/frontend/package.json) and installed locally:

```bash
cd frontend
npm ci
```

The backend's FastAPI and SQLAlchemy dependencies are managed through [`backend/pyproject.toml`](https://github.com/SCAI-BIO/PDataViewer/blob/main/backend/pyproject.toml) and `uv.lock`:

```bash
cd backend
uv sync --locked
```

## Environment configuration

For local frontend development, create `frontend/.env.local` with:

```dotenv
VITE_API_URL=/api
```

The Vite development proxy forwards `/api` requests to the locally running FastAPI backend on `http://localhost:5000` and strips the `/api` prefix. This proxy is **not** provided by the production Nginx container. For production, set `VITE_API_URL` to a browser-accessible API URL (or configure a reverse proxy for `/api`) **when building the frontend image**. Values prefixed `VITE_` are embedded into the client bundle and must not contain secrets.

The backend requires valid PostgreSQL connection settings (`POSTGRES_*`). Set `KEYCLOAK_*` settings when using protected endpoints and `ALLOWED_ORIGINS` to permit the appropriate browser origin—for example, `http://localhost:5173` in local development.

## Check your installation

```bash
node --version
npm --version
python --version
uv --version
```

If using Docker, also check:

```bash
docker --version
docker compose version
```

For installation, configuration, and launch instructions, see the [repository README](https://github.com/SCAI-BIO/PDataViewer#readme) and [frontend README](https://github.com/SCAI-BIO/PDataViewer/blob/main/frontend/README.md).
