# infra-beszel-stack

Self-hosted deployment stack for [Beszel](https://github.com/henrygd/beszel) and the Beszel Agent using Docker Compose.

## Prerequisites

- Docker Engine 20.10+ and Docker Compose v2
- A machine capable of running containers with access to the local Docker socket

## Quick Start

1. Copy the example environment file and adjust values as needed:
   ```pwsh
   Copy-Item .env.example .env
   ```
   - `LISTEN` controls the UNIX domain socket location shared between Beszel and the agent.
   - `HUB_URL` should match the URL where the Beszel UI is exposed.
   - `TOKEN` and `KEY` must match between the hub and agent for authentication.
2. Launch the stack:
   ```pwsh
   docker compose up -d
   ```
3. Navigate to `http://localhost:8090` (or your configured host/port) to access the Beszel dashboard.

## Data & Volumes

- `./beszel_data` stores Beszel hub data.
- `./beszel_agent_data` stores persistent state for the agent.
- `./beszel_socket` holds the shared UNIX socket directory.

Ensure these directories are backed up if you rely on historic metrics.

## Maintenance

- Pull updates and recreate containers:
  ```pwsh
  docker compose pull
  docker compose up -d
  ```
- View logs:
  ```pwsh
  docker compose logs -f
  ```
- Stop the stack:
  ```pwsh
  docker compose down
  ```

## Troubleshooting

- Keep the `beszel-agent` service on the host network so it can reach other monitored services.
- Confirm the Docker socket mount (`/var/run/docker.sock`) has the required permissions for the agent.
- If the agent fails to register, double-check that `TOKEN` and `KEY` values are identical in both services.
