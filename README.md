# Vulnhound

VulnHound is an Active Directory security analysis application for authorized penetration tests and internal security assessments. It imports SharpHound ZIP archives, evaluates the collected identity graph against a versioned rule pack, and presents prioritized findings and attack paths in a web interface.

## Features

- Import SharpHound ZIP archives directly.
- Identify weaknesses across permissions, credentials, delegation, Active Directory Certificate Services (AD CS), sessions, and attack paths.
- Track owned users and computers to support attack-path analysis.
- Review grouped findings with supporting evidence, relationship graphs, rationale, and remediation guidance.
- Browse users, computers, and groups, and export findings as JSON or CSV.
- Extend analysis through YAML rules containing Cypher queries.

## Distribution

The VulnHound 1.0 archive contains:

```text
VulnHound1.0_Source/       Application source, rules, tests, and setup instructions
VulnHound1.0_installer/    Linux launcher, SHA-256 checksum, and installer guide
```

## Install using the packaged launcher

The packaged launcher targets Linux x86_64, with Kali Linux as the primary supported distribution. Install Docker Engine, Docker Compose v2, Python 3.11 or newer, and Python venv/pip support first. Installation requires internet access to download dependencies and container images.

From the `VulnHound1.0_installer` directory:

```bash
sha256sum -c VulnHound.sha256
chmod +x VulnHound
sudo ./VulnHound --install
sudo /usr/local/bin/VulnHound --run
```

Open **http://127.0.0.1:8000**. Refer to the installer README for complete requirements and troubleshooting.

## Install from source

This option builds and runs the application from `VulnHound1.0_Source` using Docker Compose. The host Python environment is used for validation and development; the web application and databases run in containers.

Requirements: 64-bit Linux, Python 3.11 or newer, Docker Engine, Docker Compose v2, and internet access during setup. Allow at least 4 GB RAM and 10 GB free disk space; larger datasets may need more.

1. Install the system dependencies on Kali Linux and start Docker:

   ```bash
   sudo apt update
   sudo apt install -y docker.io docker-compose python3 python3-venv python3-pip ca-certificates
   sudo systemctl enable --now docker
   sudo docker version
   sudo docker compose version
   ```

   Both version checks must succeed. Docker Compose v2 must be available through `docker compose`; package names can vary by distribution.

2. Open the extracted source directory, replacing the example path with its actual location:

   ```bash
   cd /path/to/VulnHound1.0_Source
   ```

3. Create a Python virtual environment and install the validation dependencies:

   ```bash
   python3 -m venv .venv
   .venv/bin/python -m pip install --upgrade pip
   .venv/bin/python -m pip install -e '.[dev]'
   ```

4. Run the tests and validate the analysis rules. Both checks must pass before continuing:

   ```bash
   .venv/bin/pytest -q
   .venv/bin/validate-rules rules
   ```

5. Review the included `.env` file before the first startup:

   ```bash
   nano .env
   ```

   Set `POSTGRES_PASSWORD` and `NEO4J_PASSWORD` to strong, unique values before using real engagement data. Keep real credentials out of Git. Changing this file after database volumes have initialized does not automatically update the stored database passwords.

6. Build and start the application, then check service status:

   ```bash
   sudo docker compose up --build --force-recreate -d
   sudo docker compose ps
   ```

   Wait for the services to start and health checks to pass, then open **http://127.0.0.1:8000**. API documentation is available at **http://127.0.0.1:8000/api/docs**.

Run these management commands from the source directory:

```bash
# Follow application logs (Ctrl+C stops following)
sudo docker compose logs -f

# Stop while preserving stored data
sudo docker compose down

# Start again
sudo docker compose up -d

# Rebuild after source or rule changes
sudo docker compose up --build --force-recreate -d
```

Do not add `-v` to the stop command unless you intend to delete the Docker volumes. The installer and source deployments both use port 8000 by default; stop one before starting the other. They use separate deployment data and do not automatically migrate it.

See `VulnHound1.0_Source/manual_install.txt` for additional troubleshooting and update instructions.

## Usage

1. Collect SharpHound data from an authorized environment.
2. Enter an engagement name and upload the original ZIP archive.
3. Wait for the dataset status to become `ready`.
4. Mark any initially compromised users or computers as owned.
5. Select **Run full analysis**.
6. Review findings, evidence, attack paths, and remediation guidance.
7. Update owned principals as the assessment progresses and export results when needed.

## Technology

| Component | Technology |
| --- | --- |
| API and analysis | Python / FastAPI |
| Web interface and graphs | React / Cytoscape |
| Identity graph | Neo4j |
| Findings and workflow data | PostgreSQL |
| Analysis rules | YAML / Cypher |
| Deployment | Docker Compose |

## Operational notes

Use VulnHound only with explicit authorization. SharpHound archives and stored findings contain sensitive identity and infrastructure data.

The application has no authentication or TLS; keep it bound to localhost. One dataset can be actively analyzed at a time. Importing another archive supersedes the previous active graph while retaining stored finding evidence. Background analysis runs within the API process, and collector schema differences may require importer or rule updates.

## Acknowledgements

VulnHound builds on the graph-based identity analysis concepts and data formats established by [BloodHound](https://github.com/SpecterOps/BloodHound) and imports output from [SharpHound](https://github.com/SpecterOps/SharpHound). Credit goes to SpecterOps and the upstream project contributors.

VulnHound is an independent project and is not affiliated with or endorsed by SpecterOps. The SharpHound executable is not bundled.
