# DevSpace Python Quickstart

## Overview
Simple Python HTTP server deployed to local Kubernetes cluster using DevSpace. Demonstrates hot-reload development workflow with Python in Kubernetes.

## What's Inside
- Basic Python HTTP server serving static files
- DevSpace configuration for local development
- Hot-reload on file changes
- Port forwarding to localhost:8080

## Prerequisites
- Docker
- kubectl
- DevSpace CLI
- KIND cluster running (`cvl-local`)

## Quick Start

### Using the helper script (Recommended)
```bash
./start.sh
```

### Manual setup
```bash
# Set kubeconfig to use kind cluster
export KUBECONFIG=~/.kube/config-kind-local

# Start development
devspace dev
```

## Access
- Application: http://localhost:8080
- Serves `index.html` and other static files

## Development Workflow
1. Run `./start.sh` to start dev mode
2. Edit `main.py` or `index.html`
3. Changes sync automatically and container restarts
4. Refresh browser to see changes

## Notes
- Uses separate kubeconfig (`~/.kube/config-kind-local`) to avoid conflicts with cloud clusters
- DevSpace uses `ghcr.io/loft-sh/devspace-containers/python:3-alpine` as dev image for fast iteration
- If devspace caches wrong context, run: `rm -rf .devspace/`
