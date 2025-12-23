# Django CI/CD Foundation

This project demonstrates the fundamentals of Continuous Integration using a Django application and GitHub Actions.

## Overview
The application exposes a health check endpoint used to validate application availability. A CI pipeline automatically runs Django tests on every push and pull request to ensure code reliability.

## CI Pipeline
- Triggered on push and pull requests
- Installs dependencies
- Executes Django test suite
- Fails fast if any test breaks

## Endpoint
GET /api/health/
Response:
{
  "status": "ok"
}

## Future Enhancements
- Code quality checks (flake8)
- Dockerized builds
- Continuous Deployment
- Kubernetes probes and monitoring
