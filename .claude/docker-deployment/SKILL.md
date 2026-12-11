---
name: docker-deployment
description: >
  Containerize and deploy applications safely using Docker, Linux, Nginx, environment configuration, health checks, and repeatable release practices.
---

# Docker & Deployment

## Inspect before deployment
Identify runtime, build system, entry point, ports, environment variables, persistent data, health endpoints, dependencies, current hosting topology, and rollback method.

## Docker standards
- Use supported, minimal base images and pin versions appropriately.
- Use multi-stage builds when they reduce image size or remove build tools from runtime.
- Run as a non-root user where practical.
- Add only required files; use `.dockerignore`.
- Keep secrets out of Dockerfiles, image layers, build arguments, and committed environment files.
- Use explicit working directories, dependency installation, and startup commands.
- Prefer exec-form `CMD`/`ENTRYPOINT` for signal handling.
- Add health checks where suitable.
- Do not store durable application data only inside an ephemeral container filesystem.

## Runtime and networking
- Bind services to the intended interface and port.
- Configure reverse proxies such as Nginx with correct upstreams, headers, body limits, and timeouts.
- Configure TLS at the approved termination point and verify certificate renewal.
- Restrict exposed ports; do not expose databases or internal services publicly without an approved need.
- Configure CORS at the application/proxy boundary intentionally.

## Configuration and operations
- Separate development, staging, and production configuration.
- Use a secret manager or protected environment injection.
- Configure structured logs, rotation/collection, monitoring, health/readiness checks, and restart policy.
- Plan database migrations and static/media file handling.
- Use resource limits and graceful shutdown where supported.

## Release procedure
1. Build and scan the image.
2. Test the exact artifact in a staging-like environment.
3. Back up or verify recovery for stateful data.
4. Deploy with a documented migration and rollout order.
5. Verify health, logs, key user flows, and external integrations.
6. Monitor after release.
7. Roll back safely if acceptance checks fail.

## Safety
Never run destructive commands, overwrite production configuration, delete volumes, or restart critical services without explicit approval and a clear impact/rollback plan.

## Deliverables
Provide Dockerfile/compose or deployment changes, required environment variables (names only), ports, commands, health checks, verification steps, and rollback notes.
