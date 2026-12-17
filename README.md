# Hi, I'm Jawad Awan

**Software Engineer — Systems, Cloud & Reliability**  
Islamabad, Pakistan

I'm a software engineer with 2.9 years of experience. Currently at **Stash Technologies**, I own production infrastructure: failure domains, deployment automation, recovery, and observability—not just the application code that runs on top of it.

I've taken live stacks from a single VPS into independent failure domains: stateless applications on the host, MongoDB Atlas for data, and Cloudflare R2 for object storage. I work with least-privilege access, signed media URLs, documented cutovers, rollback plans, and recovery procedures.

After a provider ransomware event left three company servers unrecoverable, I rebuilt deployments on bare metal using GitHub Actions, parameterized Ansible playbooks, Dockerized environments, and Ubuntu hardening with UFW and fail2ban. Project redeployments now take approximately five to six minutes.

🌐 **[Portfolio](https://jawadawan.com/)** · **[Email](mailto:jawad.dev1@gmail.com)** · **[GitHub](https://github.com/jawad989)** · **[LinkedIn](https://www.linkedin.com/in/jawadawan077/)**

## What I Work On

- **Cloud & Migration** — Split single-VPS stacks into app, Atlas, and R2 failure domains.
- **CI/CD & Automation** — GitHub Actions, Ansible, and Docker for repeatable bare-metal deploys.
- **Observability** — Prometheus, Grafana, and centralized logging on production hosts.
- **Security & Hardening** — UFW, fail2ban, IP-restricted databases, tunnels, and signed URLs.
- **Backups & Recovery** — Off-stack dumps, runbooks, and tested redeployment procedures.

## Selected Work

### Deck — VPS Control Plane

A React and FastAPI control plane that runs Ansible entirely in Docker so the host only needs Docker Desktop. Operator workflows include Ubuntu hardening, staged deployments, multi-host backup pulls, smoke preflights, cancellation, local SSH keys, and locally bound UI access.

**Tech:** React · FastAPI · Ansible · Docker · Nginx · TLS

### Observability Stack — Metrics & Logs on VPS

A Docker Compose observability stack for production hosts. Prometheus scrapes node-exporter every 15 seconds with 15-day retention, Grafana is provisioned with Prometheus and Loki data sources, and node-exporter remains on the internal Docker network. Alloy tails Winston rotated logs and sends them to Loki for centralized logging.

**Tech:** Prometheus · Grafana · Loki · Alloy · node-exporter

### Failure-Domain Migration — Production Cut-over

Moved a live single-VPS stack into three failure domains: a stateless application, MongoDB Atlas, and Cloudflare R2. Added IP-restricted Atlas access, tunneled administration, short-lived signed media URLs, rclone bulk-then-delta migration, and a read-only old host for rollback.

**Tech:** MongoDB Atlas · Cloudflare R2 · rclone · Ansible · Docker

## Tools & Technologies

- **Infrastructure:** Docker, Ubuntu, Linux, Nginx, TLS, PM2
- **Automation:** Ansible, GitHub Actions
- **Observability:** Prometheus, Grafana, Loki, Alloy
- **Cloud:** Cloudflare R2/DNS, MongoDB Atlas
- **Security:** UFW, fail2ban, IP allowlists, tunnels, least-privilege credentials
- **Development:** TypeScript, Node.js

## My Principles

> “Software fundamentals matter more than ever.” — Matt Pocock

> “AI doesn't fix bad security. It amplifies it.” — Howard Holton

My home turf is making hosts disposable, deploys repeatable, and recovery practiced rather than improvised. I still ship Node.js and TypeScript when the product needs it.

## Get in Touch

- **Email:** [jawad.dev1@gmail.com](mailto:jawad.dev1@gmail.com)
- **Portfolio:** [jawadawan.com](https://jawadawan.com/)
- **GitHub:** [github.com/jawad989](https://github.com/jawad989)
- **LinkedIn:** [linkedin.com/in/jawadawan077](https://www.linkedin.com/in/jawadawan077/)

**Location:** Islamabad, Pakistan
