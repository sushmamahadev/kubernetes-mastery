# Kubernetes Mastery Development Workflow
## Application Flow
```text
React + Vite
|
| /api
v
FastAPI
|
| PostgreSQL connection
v
127.0.0.1:15432
|
| kubectl port-forward
v
PostgreSQL Service
|
v
PostgreSQL Pod
