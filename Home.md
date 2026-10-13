# CHAIN55 — Project Wiki

**CHAIN55** is a web-based blockchain simulation and learning platform. It lets users configure agent-based blockchain networks, select consensus mechanisms, observe simulation activity, and inspect metrics such as block production, network propagation, forks, and agreement between nodes.

## Table of Contents

- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Installation and Setup](#installation-and-setup)
- [Simulation Guide](#simulation-guide)
- [API Reference](#api-reference)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Overview

### Key Features

- Configure blockchain simulations with different consensus mechanisms and network topologies.
- Model regular and Byzantine agents in a network.
- Track blocks, messages, forks, propagation delay, and canonical-chain agreement.
- Stream simulation updates to the frontend using WebSockets.
- Store simulation configurations and results in MongoDB.
- Process simulation work asynchronously through RabbitMQ.
- Explore the application's account, profile, team, and friend features.

### Repository Layout

```text
.
├── frontend/                 # React + Vite web application
├── Backend/Backend/           # Spring Boot backend
├── docker-compose.yml         # MongoDB and RabbitMQ services
├── .env.example               # Example configuration
└── README.md
```

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, JavaScript/JSX, React Router, Axios, STOMP.js, SockJS, Framer Motion, Three.js |
| Backend | Java 17, Spring Boot, Spring Web, Spring WebSocket, Spring Data MongoDB, Spring AMQP, Spring Security |
| Database | MongoDB |
| Messaging | RabbitMQ |
| Local infrastructure | Docker Compose |
| Build tools | npm, Maven |

## System Architecture

CHAIN55 uses a React frontend, a Spring Boot backend, MongoDB for persistence, RabbitMQ for asynchronous messaging, and WebSocket/STOMP for live updates.

```mermaid
flowchart TD
    U[User] --> FE[React + Vite frontend]
    FE -->|REST / HTTP| API[Spring Boot API]
    API --> DB[(MongoDB)]
    API -->|Publish simulation job| MQ[RabbitMQ]
    MQ --> WORKER[Simulation worker]
    WORKER -->|Progress and results| MQ
    MQ --> API
    API -->|WebSocket / STOMP| FE
```

### Frontend

The frontend is located in `frontend/`.

- `src/App.jsx` defines routes and the main application shell.
- `src/pages/` contains page-level UI, including login, landing, simulation, dashboard, and profile pages.
- `src/components/` contains reusable UI components.
- `src/services/api.js` contains API helpers for users, authentication, teams, and friends.
- `VITE_API_BASE_URL` configures the API base URL. It defaults to `http://localhost:8080/api`.

### Backend

The Spring Boot application is in `Backend/Backend/`.

| Package | Responsibility |
|---|---|
| `com.sim.controller` | REST controllers |
| `com.sim.engine` | Simulation state, tick execution, and engine |
| `com.sim.agent` | Blockchain agents, including Byzantine agents |
| `com.sim.consensus` | Consensus strategy implementations |
| `com.sim.blockchain` | Blocks, attestations, and blockchain state |
| `com.sim.network` | Network model and message handling |
| `com.sim.metrics` | Metrics snapshots and calculations |
| `com.sim.experiment` | Repeated experiment execution and aggregation |
| `com.sim.config` | Application configuration and data seeding |
| `com.sim.listener` | RabbitMQ listener components |

The Spring Boot configuration is in `Backend/Backend/src/main/resources/application.yaml`. The backend defaults to port `8080`.

### Persistence and Messaging

- **MongoDB** stores simulation configurations and results, along with other application data.
- **RabbitMQ** provides a message broker for asynchronous work.
- **WebSocket/STOMP** supports live simulation updates where configured.

### Simulation Lifecycle

1. A user configures a simulation in the frontend.
2. The frontend submits the configuration to the backend.
3. The backend validates and accepts the configuration.
4. Simulation work is run or queued for processing.
5. The engine initializes agents, network topology, blockchain state, and a consensus strategy.
6. Each tick delivers queued messages, lets agents process messages and execute consensus behavior, then recalculates metrics.
7. Progress and results can be persisted and made available to the frontend.

## Installation and Setup

### Prerequisites

Install Git, Java Development Kit (JDK) 17 or later, Node.js and npm, and Docker with Docker Compose.

Check your installations:

```bash
java -version
node --version
npm --version
docker --version
docker compose version
```

### 1. Get the Repository

```bash
git clone <repository-url>
cd CP1-2-main
```

Replace `<repository-url>` with your GitHub repository URL. If the repository is already on your machine, open a terminal at its root.

### 2. Start MongoDB and RabbitMQ

From the repository root:

```bash
docker compose up -d
docker compose ps
```

Default local service addresses:

| Service | Address |
|---|---|
| MongoDB | `localhost:27017` |
| RabbitMQ AMQP | `localhost:5672` |
| RabbitMQ Management UI | `http://localhost:15672` |

The local Compose configuration uses development credentials `guest` / `guest`. Do not use these defaults for a public or production deployment.

Stop the containers:

```bash
docker compose down
```

To remove the named MongoDB data volume too:

```bash
docker compose down -v
```

**Warning:** `docker compose down -v` deletes persisted local database data.

### 3. Configure the Backend

Defaults are defined in `Backend/Backend/src/main/resources/application.yaml`. Common environment variables include:

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8080` | HTTP server port |
| `MONGODB_URI` | `mongodb://localhost:27017/simulation_db` | MongoDB connection URI |
| `SPRING_DATA_MONGODB_URI` | Unset | Spring MongoDB URI override |
| `RABBITMQ_HOST` | `localhost` | RabbitMQ host |
| `RABBITMQ_PORT` | `5672` | RabbitMQ port |
| `RABBITMQ_USERNAME` | `guest` | RabbitMQ username |
| `RABBITMQ_PASSWORD` | `guest` | RabbitMQ password |
| `SESSION_COOKIE_SECURE` | `false` | Set to `true` when serving over HTTPS |
| `CORS_ALLOWED_ORIGINS` | Local frontend origins | Allowed frontend origins |

The repository includes `.env.example` as a reference. Environment variables must be made available to the backend process; an example file is not necessarily loaded automatically.

### 4. Run the Backend

From the repository root:

```bash
cd Backend/Backend
./mvnw spring-boot:run
```

On Windows:

```bat
mvnw.cmd spring-boot:run
```

The API should be available at `http://localhost:8080`, unless the port has been changed.

Build the backend:

```bash
./mvnw clean package
```

### 5. Run the Frontend

In a separate terminal, from the repository root:

```bash
cd frontend
npm install
```

Create `frontend/.env` with the local API URL:

```dotenv
VITE_API_BASE_URL=http://localhost:8080/api
```

Then start the frontend:

```bash
npm run dev
```

Vite prints the development URL, usually `http://localhost:5173`.

Available scripts:

```bash
npm run dev       # Start Vite development server
npm run build     # Build frontend assets
npm run preview   # Preview the production build
npm run lint      # Run Oxlint
```

### 6. Verify the Setup

- Confirm `docker compose ps` shows MongoDB and RabbitMQ running.
- Confirm the backend starts without database or broker errors.
- Open the frontend using the URL printed by Vite.
- If browser requests fail, verify `VITE_API_BASE_URL` and `CORS_ALLOWED_ORIGINS`.

Never put MongoDB credentials or backend secrets in frontend environment variables.

## Simulation Guide

CHAIN55 models blockchain participants as agents communicating over a network. Users can configure network and consensus settings, run simulations, and inspect metrics.

### Core Concepts

- **Agent / node:** A participant that receives blocks, processes messages, and executes a consensus strategy.
- **Block:** A record proposed by an agent and linked to a parent block.
- **Genesis block:** The initial block from which the simulated chain begins.
- **Consensus strategy:** Rules used by agents when deciding how to participate in block production or agreement.
- **Network topology:** The pattern of connections between agents.
- **Tick:** One discrete step of simulated time. During a tick, the network delivers messages, agents process messages and execute consensus behavior, and metrics are recalculated.
- **Byzantine agent:** An agent configured to represent faulty or adversarial behavior.

### Consensus Mechanisms

The backend factory recognizes these values (case-insensitive):

| Value | Mechanism |
|---|---|
| `PoW` | Proof of Work |
| `PoS` | Proof of Stake |
| `DPoS` | Delegated Proof of Stake |
| `PoA` | Proof of Authority |
| `PoL` | Proof of Location |

The implementations are in `Backend/Backend/src/main/java/com/sim/consensus/`. Inspect the code before assuming a strategy models every detail of a real-world protocol.

### Network Topologies

The project documentation and UI refer to topology options such as:

- Erdos-Renyi
- Small-World
- Scale-Free

Topology construction is implemented in the backend network model. Check the current UI and `NetworkModel` implementation for accepted values and parameters.

### Configuration Parameters

Depending on the current configuration model, settings may include node count, consensus type, network topology, block gossip latency, slot duration, random seed, and Byzantine-agent ratio. The backend validates configuration when creating a `SimulationEngine`; use the fields accepted by the current `SimulationConfig` model.

### Metrics

| Metric | Meaning |
|---|---|
| Block proposals | Total block proposals made by agents |
| Blocks produced | Blocks successfully produced by agents |
| Blocks accepted | Total non-genesis blocks in blockchain state |
| Blocks rejected | Rejected block count reported by agents |
| Active forks | Active forks tracked by blockchain state |
| Messages sent / delivered | Network message totals |
| Queued / dropped messages | Messages waiting for delivery or dropped by the network |
| Duplicate messages | Duplicate messages tracked by the network and agents |
| Average propagation delay | Average message delivery delay in ticks |
| Attestations produced / received | Attestation activity across agents |
| Canonical-head agreement | Share of agents reporting the most common canonical head |
| Converged | Whether all agents agree on the same canonical head |
| Convergence tick | First tick at which full agreement is recorded |
| Block production rate | Produced blocks divided by current tick, when nonzero |
| Message throughput | Delivered messages divided by current tick, when nonzero |
| Gini coefficient | Inequality in block production across agents |
| Canonical / stale / orphan blocks | Counts derived from agent knowledge of chain blocks |

Metric definitions depend on implementation and may change. Values accumulated across agents may count an item more than once, so consult the metric code before comparing results across experiments.

### Reproducibility

1. Keep node count, topology, latency, slot duration, and other settings constant when comparing mechanisms.
2. Change one factor at a time.
3. Record each configuration and random seed.
4. Run multiple seeds and compare aggregate results rather than relying on one run.
5. Document the CHAIN55 version or Git commit used.

## API Reference

Unless configured otherwise, the backend base URL is:

```text
http://localhost:8080
```

The frontend API base defaults to `http://localhost:8080/api`.

### Start a Simulation

`POST /api/simulations/start`

Submits a simulation configuration. A successful request returns `202 Accepted` with the accepted configuration. Invalid configuration can return `400 Bad Request`.

Example body (confirm field names against the current `SimulationConfig` model):

```json
{
  "nodeCount": 10,
  "consensusType": "PoW",
  "networkTopology": "Erdos-Renyi",
  "blockGossipLatency": 0.5,
  "slotDuration": 1.0
}
```

Example request:

```bash
curl -X POST http://localhost:8080/api/simulations/start \
  -H "Content-Type: application/json" \
  -d '{"nodeCount":10,"consensusType":"PoW","networkTopology":"Erdos-Renyi","blockGossipLatency":0.5,"slotDuration":1.0}'
```

### Get Simulation History

`GET /api/simulations/history`

Returns stored simulation configurations.

```bash
curl http://localhost:8080/api/simulations/history
```

### Get Simulation Results

`GET /api/simulations/{id}/result`

Returns stored result records for the specified configuration ID.

```bash
curl http://localhost:8080/api/simulations/REPLACE_WITH_ID/result
```

### Run a Repeated Experiment

`POST /api/simulations/experiment`

Runs repeated experiments for a supplied configuration and seed list, then returns aggregate results. The request contains a `configuration`; `seeds` is supplied through `ExperimentRequest`.

Example shape (confirm exact fields in `ExperimentRequest` before use):

```json
{
  "configuration": {
    "nodeCount": 10,
    "consensusType": "PoW",
    "networkTopology": "Erdos-Renyi",
    "blockGossipLatency": 0.5,
    "slotDuration": 1.0
  },
  "seeds": [1, 2, 3]
}
```

### WebSocket Updates

The project README documents these WebSocket/STOMP destinations:

- Endpoint: `/ws-simulation`
- Live updates: `/topic/simulation/{simulationId}`
- Result updates: `/topic/simulation/{simulationId}/result`

Replace `{simulationId}` with the relevant simulation ID. Confirm the active destinations in `WebSocketConfig`, publishing code, and frontend subscriptions before integrating another client.

### Other API Groups

The frontend API service also calls user, authentication, team, and friend endpoints. Their exact methods and authorization rules are defined in the backend controllers under `com.sim.controller`. Check those controllers for the current complete list.

### Error Handling

- `400 Bad Request`: validation failed or required configuration is missing.
- `500 Internal Server Error`: unexpected server-side error.
- Other status codes may be returned by Spring Security or other controllers.

This is a project-oriented reference, not a generated OpenAPI specification. Update it when controller mappings or request models change.

## Troubleshooting

### Frontend Cannot Reach the Backend

1. Confirm the backend is running on port `8080`.
2. Check `frontend/.env` and confirm `VITE_API_BASE_URL` points to the correct backend.
3. Restart Vite after changing environment variables.
4. Ensure the frontend origin is listed in `CORS_ALLOWED_ORIGINS`.
5. Check the browser developer console and Network tab.

### MongoDB Connection Errors

Check the containers:

```bash
docker compose ps
docker compose logs mongodb
```

Confirm the backend MongoDB URI is correct. The default local URI is:

```text
mongodb://localhost:27017/simulation_db
```

### RabbitMQ Connection Errors

Inspect the logs:

```bash
docker compose logs rabbitmq
```

Confirm the host, port, username, and password match the backend environment. Local Compose exposes AMQP on port `5672` and the management UI on port `15672`.

### Port Already in Use

Change the backend port using `PORT`, change the Vite port using Vite's options or configuration, or update Docker Compose port mappings and matching backend settings.

### Maven or Java Errors

Check Java:

```bash
java -version
```

The project targets Java 17. From `Backend/Backend`, run:

```bash
./mvnw clean package
```

On Windows, use `mvnw.cmd clean package`. Start with the first compilation or dependency-resolution error in the terminal output.

### Frontend Dependency or Lint Errors

From `frontend/`:

```bash
npm install
npm run lint
npm run build
```

Check Node/npm versions and the lockfile before deleting or regenerating dependency files.

### Live Updates Are Missing

- Verify the backend WebSocket endpoint and STOMP destinations match the frontend subscriptions.
- Check the browser console for connection errors.
- Confirm the simulation ID is correct.
- Inspect backend logs for publishing or listener errors.
- Verify the broker and backend are running.

### Reporting Bugs

Include steps to reproduce, expected behavior, actual behavior, relevant logs, browser/OS, Java and Node versions, and the Git commit. Remove passwords, session cookies, access tokens, and other secrets before sharing logs.

## Contributing

Thank you for helping improve CHAIN55.

### Development Workflow

1. Create an issue or discuss substantial changes with the maintainers.
2. Create a focused branch from the repository's working branch.
3. Make a small, reviewable change.
4. Run relevant checks.
5. Update documentation when behavior, configuration, API endpoints, or metrics change.
6. Open a pull request describing the motivation, implementation, test evidence, and known limitations.

Suggested branch names:

```text
feature/short-description
fix/short-description
docs/short-description
```

### Checks

Frontend:

```bash
cd frontend
npm run lint
npm run build
```

Backend:

```bash
cd Backend/Backend
./mvnw clean package
```

Run the application locally and test the affected workflow when practical.

### Simulation and Research Changes

For changes to consensus behavior, network propagation, agent behavior, or metrics:

- Explain the model assumptions.
- Keep metric definitions explicit.
- Add or update tests where feasible.
- Document changes that affect comparability with earlier experiments.
- Use controlled configurations and multiple random seeds when evaluating behavior.

### Security and Configuration

- Never commit `.env` files containing secrets, passwords, or private connection strings.
- Use `.env.example` for safe placeholders and defaults only.
- Do not use local RabbitMQ `guest` credentials in public or production deployments.
- Report security-sensitive issues privately to repository maintainers rather than publishing exploit details in a public issue.

### Pull Request Checklist

- [ ] The change has a clear purpose.
- [ ] Relevant lint/build/tests were run, or the reason they could not be run is stated.
- [ ] Documentation has been updated where needed.
- [ ] No credentials or personal data are included.
- [ ] Limitations and follow-up work are documented.
