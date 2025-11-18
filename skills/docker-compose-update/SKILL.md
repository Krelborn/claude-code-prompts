---
name: docker-compose-update
description: Update Docker Compose containers by stopping, pulling latest images, and restarting services. Use when the user requests to update, restart, or pull the latest version of their Docker containers, particularly when they mention specific compose file names like 'my-compose.yml'.
---

# Docker Compose Update

## Overview

This skill provides a standardized workflow for updating Docker Compose containers by stopping running containers, pulling the latest images, and restarting services with the updated images.

## Standard Update Workflow

When the user requests to update their Docker containers:

1. **Stop the containers** using `docker compose -f <compose-file> down`
2. **Pull latest images** using `docker compose -f <compose-file> pull`
3. **Start containers** using `docker compose -f <compose-file> up -d`

Execute these commands in sequence using bash_tool, checking for errors after each step.

## Usage Example

For a compose file named `my-compose.yml`:

```bash
docker compose -f my-compose.yml down
docker compose -f my-compose.yml pull
docker compose -f my-compose.yml up -d
```

## Error Handling

- If `down` fails, inform the user but proceed with `pull` (containers may not be running)
- If `pull` fails, report the error and do not proceed to `up`
- If `up` fails, provide the error details and suggest troubleshooting steps

## Output Format

After successful execution, confirm:
- Which containers were stopped
- Which images were pulled/updated
- Which containers are now running

Use `docker compose -f <compose-file> ps` to verify the final state if needed.
