# Secure API Infrastructure

A security-focused FastAPI deployment project combining API-key authentication, request validation, rate limiting, Ubuntu server operations, and AWS networking documentation.

The project documents the API lifecycle from local development and automated testing to deployment behind Nginx, systemd service management, backup automation, and infrastructure troubleshooting.

## Problem Statement

Even a small API requires controls for authentication, input validation, abusive traffic, and operational recovery.

Without these controls, an API can be exposed to unauthorized requests, excessive traffic, invalid input, and deployment failures. Reliable operation also requires documented service management and backup procedures.

## Solution

This project implements a secured FastAPI application and documents its deployment on an Ubuntu virtual machine.

The API uses API-key authentication, Pydantic validation, request-size restrictions, rate limiting, trusted-host configuration, and security response headers.

Operational components include Nginx as a reverse proxy, systemd service management, automated deployment and backup scripts, and GitHub Actions testing.

A separate AWS networking lab documents VPC, subnet, route table, Internet Gateway, and security group configuration.

## Project Architecture

### Ubuntu API Deployment

```mermaid
flowchart LR
    Client[Client] -->|HTTP / HTTPS| Nginx[Nginx Reverse Proxy]
    Nginx -->|127.0.0.1:8000| API[FastAPI / Uvicorn]
    API --> Auth[API Key Authentication]
    Auth --> Validation[Pydantic Validation]
    Validation --> Limits[Rate Limiting]
    Limits --> Data[In-Memory Sample Items]
```

The FastAPI application runs as a systemd service behind Nginx. Uvicorn listens on the local loopback interface at `127.0.0.1:8000`.

The application uses in-memory sample data rather than a persistent database.

### AWS Networking Lab

The AWS directory documents a separate conceptual three-tier architecture:

- Public-facing load balancer tier.
- Private application tier.
- Private database tier.

These tiers describe a proposed production design. They have not been provisioned in AWS as part of this project.

## Screenshots

The following screenshots document the separate AWS networking lab.

| AWS VPC Configuration | AWS Subnet Configuration |
|---|---|
| ![AWS VPC configuration](aws/screenshots/vpc-configuration.png) | ![AWS subnet configuration](aws/screenshots/subnets-configuration.png) |

| Internet Gateway | Public Route Table |
|---|---|
| ![Internet Gateway](aws/screenshots/internet-gateway.png) | ![Public route table](aws/screenshots/public-route-table.png) |

| Private Route Table | Security Group Inbound Rules |
|---|---|
| ![Private route table](aws/screenshots/private-route-table.png) | ![Security group inbound rules](aws/screenshots/security-group-inbound-rules.png) |

| Security Group Outbound Rules | EC2 EBS Storage |
|---|---|
| ![Security group outbound rules](aws/screenshots/security-group-outbound-rules.png) | ![EC2 EBS storage](aws/screenshots/ec2-ebs-storage.png) |

| EC2 Instance Stopped | |
|---|---|
| ![EC2 instance stopped](aws/screenshots/ec2-instance-stopped.png) | |

## FastAPI Implementation

### API Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/` | Public | Health and welcome response |
| `GET` | `/items` | API key | Paginated sample items |
| `POST` | `/items` | API key | Validates and returns an item |

Protected endpoints require the `X-API-Key` request header.

Example:

```http
X-API-Key: YOUR_API_KEY
```

The application uses in-memory sample items. Data is not persisted across application restarts.

### Security Controls

| Control | Implementation |
|---|---|
| Authentication | API-key protection using `X-API-Key` |
| Request validation | Pydantic request and response models |
| Rate limiting | Five requests per minute per client IP on item routes |
| Request size | Maximum request body of 1 MiB |
| Host validation | Configurable trusted hosts |
| Error handling | Generic internal error responses |
| Logging | Application request logging |
| CORS | Configurable frontend origins |
| API documentation | OpenAPI and interactive documentation endpoints disabled |
| Security headers | Content type, framing, referrer policy, content security policy, and permissions policy |

**Rate-limiting scope:** The current limiter is process-local. A shared backend such as Redis is recommended when running multiple application workers or instances.

### CORS Configuration

The default development origins are:

```text
http://localhost:3000
http://127.0.0.1:3000
```

The `CORS_ALLOWED_ORIGINS` environment variable accepts a comma-separated list of exact frontend origins without trailing slashes.

- If the variable is unset, localhost development origins are used.
- If explicitly empty, no cross-origin origins are allowed.
- Production deployments should specify only trusted frontend origins.

### HTTPS Configuration

`FORCE_HTTPS` defaults to `false`.

Enable it only after HTTPS termination and reverse-proxy handling have been configured correctly.

## Local Development

### Requirements

- Python 3.
- Git.
- Python 3.12 for the tested Ubuntu environment.

### Clone the Repository

```bash
git clone https://github.com/umararshad0/secure-api-infrastructure.git
cd secure-api-infrastructure
```

### Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements-dev.txt
```

### Configure Environment Variables

Create the environment file:

```bash
cp .env.example .env
```

Generate a strong API key:

```bash
python -c 'import secrets; print(secrets.token_urlsafe(48))'
```

Update `.env` with the generated secret and replace all example values.

Configure `ALLOWED_HOSTS` with the hostnames used to access the service.

Do not commit `.env` or API credentials to GitHub.

### Start the Development Server

```bash
uvicorn api.main:app --reload
```

The application runs locally using Uvicorn.

## Automated Testing

Run the test suite:

```bash
python -m pytest -v
```

The nine API tests cover:

- Public home route.
- API-key authentication.
- Protected endpoint access.
- Pagination.
- Request validation.
- Rate limiting.
- Item creation.

All nine tests passed in the latest recorded run.

### Dependency Security Audit

Install `pip-audit`:

```bash
python -m pip install pip-audit
```

Audit runtime dependencies:

```bash
pip-audit -r requirements.txt
```

This checks the declared dependencies against known vulnerability advisories.

## Continuous Integration

GitHub Actions automatically runs the API test suite.

**Workflow behavior:**

- Runs on pushes to `main`.
- Runs on pull requests targeting `main`.
- Uses Python 3.12.
- Executes `python -m pytest -q`.
- Uses a CI-only API key.
- Does not require AWS credentials.

This provides automated test validation before changes are merged.

## Ubuntu Deployment

The deployment scripts target an existing Ubuntu virtual machine.

The API runs as a systemd service behind Nginx.

### Setup Script

`deployment/setup-server.sh` installs prerequisite packages.

It does not independently configure the firewall, application secrets, Nginx, or systemd.

### Deployment Script

`deployment/deploy.sh` performs the following operations:

1. Pulls the latest changes from `main`.
2. Installs application requirements.
3. Runs the test suite.
4. Restarts the `secure-api` systemd service.
5. Checks the service state.

The script expects the repository, virtual environment, environment file, systemd unit, and Nginx configuration to have already been set up.

### Service Management

Check service status:

```bash
sudo systemctl status secure-api nginx --no-pager
```

Inspect application logs:

```bash
sudo journalctl -u secure-api -n 50 --no-pager
```

Validate Nginx configuration:

```bash
sudo nginx -t
```

### Backup Automation

`deployment/backup.sh` creates timestamped backup archives and verifies them.

The retention policy keeps the seven newest backups.

A daily backup is scheduled through cron and explicitly runs under Bash. Cron execution has been verified, and generated archives are restricted to owner access.

**Backup security:** Archives include project files, including `.env`. Treat them as sensitive credentials-bearing files. Restrict access, encrypt backups before transferring them to remote storage, and avoid committing archives to GitHub.

Refer to `deployment/README.md` for backup setup, deployment procedures, service management, rollback, and troubleshooting.

## AWS Networking Lab

The AWS networking documentation describes a separate environment in the Europe (Stockholm) region:

`eu-north-1`

### Network Configuration

| Component | Configuration |
|---|---|
| VPC CIDR | `10.0.0.0/16` |
| Public subnet | `10.0.1.0/24` |
| Private subnet | `10.0.2.0/24` |
| Availability Zone | Both subnets in the same AZ |
| Public route | Default route through an Internet Gateway |
| Private route | No NAT Gateway route |
| SSH | Restricted to the administrator's `/32` |
| HTTP / HTTPS | Allowed by the documented security group rules |
| Port 8000 | Not publicly exposed |

The AWS lab EC2 instance is currently stopped.

**Important distinction:** This AWS networking environment is separate from the Ubuntu VM hosting the FastAPI application. The AWS networking configuration is documented independently and is not the API's deployment environment.

Although port 443 is allowed by the AWS security group, TLS was not configured on the AWS lab instance.

### AWS Documentation

- `aws/networking-notes.md` — VPC and subnet configuration.
- `aws/security-groups.md` — Security group rules.
- `aws/architecture-diagram.md` — Conceptual three-tier architecture.

## Cloudflare Quick Tunnel Testing

A temporary Cloudflare Quick Tunnel was tested successfully for external connectivity checks.

The test and its limitations are documented in:

`cloudflare/quick-tunnel-testing.md`

The tunnel was used for temporary development testing. It does not configure a Cloudflare DNS zone or establish a permanent production deployment.

## Security Considerations

- API keys are required for protected item endpoints.
- Secrets belong in environment configuration, not source control.
- Request validation and body-size restrictions help control invalid input.
- Rate limiting reduces excessive requests but currently operates per application process.
- Trusted-host and CORS settings should be configured for the actual deployment environment.
- The Ubuntu lab uses a self-signed certificate for local-network HTTPS testing.
- A self-signed certificate is not equivalent to a publicly trusted production certificate.
- The `curl -k` option disables certificate verification and should be limited to controlled testing.
- Backup archives contain `.env` and require restricted access and encryption before remote storage.
- SSH hardening instructions are documented separately.

See `deployment/ssh-hardening.md` for Ubuntu SSH hardening procedures. Disable password authentication only after verifying a fresh key-based SSH session.

## Troubleshooting

### API Service

Check the systemd service:

```bash
sudo systemctl status secure-api --no-pager
```

Inspect recent logs:

```bash
sudo journalctl -u secure-api -n 50 --no-pager
```

### Nginx

Validate the configuration:

```bash
sudo nginx -t
```

Check Nginx status:

```bash
sudo systemctl status nginx --no-pager
```

### Deployment

If deployment fails, verify:

- The repository is available and on the expected branch.
- The virtual environment exists.
- Required dependencies are installed.
- The `.env` file contains valid configuration.
- The systemd service points to the correct application and virtual environment.
- Nginx forwards requests to the correct local Uvicorn address.
- The Ubuntu firewall permits the required traffic.

## Repository Structure

```text
secure-api-infrastructure/
├── .github/
│   └── workflows/
├── api/
│   └── FastAPI application
├── aws/
│   ├── screenshots/
│   ├── networking-notes.md
│   ├── security-groups.md
│   └── architecture-diagram.md
├── cloudflare/
│   └── quick-tunnel-testing.md
├── deployment/
│   ├── setup-server.sh
│   ├── deploy.sh
│   ├── backup.sh
│   ├── README.md
│   └── ssh-hardening.md
├── tests/
├── .env.example
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

## Validation and Project Status

The following results are documented for the project:

| Area | Status |
|---|---|
| FastAPI application | Running on Ubuntu VM |
| API-key authentication | Implemented |
| Request validation | Implemented |
| Rate limiting | Implemented |
| Request-size restriction | Implemented |
| Nginx reverse proxy | Configured |
| systemd service | Configured |
| HTTPS on Ubuntu lab | Self-signed certificate for local-network testing |
| API test suite | Nine tests passed in latest recorded run |
| GitHub Actions | Automated test workflow configured |
| Daily cron backup | Execution verified |
| Backup archive verification | Implemented |
| AWS networking documentation | Documented separately |
| AWS lab EC2 instance | Stopped |
| Cloudflare Quick Tunnel | Temporary connectivity test successful |
| AWS three-tier architecture | Conceptual design only |

## Potential Enhancements

- Add persistent storage using PostgreSQL.
- Introduce Redis-backed rate limiting for multi-worker deployments.
- Add structured logging and centralized log management.
- Configure trusted TLS certificates for public HTTPS.
- Add monitoring and alerting through Amazon CloudWatch.
- Provision the conceptual AWS three-tier architecture.
- Automate infrastructure provisioning with Terraform.
- Add encrypted off-site backup storage and restoration testing.
- Add deployment health checks and automated rollback.

## Author

**Umar Arshad**

GitHub: [umararshad0](https://github.com/umararshad0)

Repository: [secure-api-infrastructure](https://github.com/umararshad0/secure-api-infrastructure)
