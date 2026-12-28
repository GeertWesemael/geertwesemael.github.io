---
layout: post
title: "Running webMethods Integration Server with Trading Networks in Docker Containers"
date: 2026-12-11 10:00:00 +0100
categories: [webMethods, Containers & DevOps]
tags: [webMethods, docker, docker-compose, trading-networks, integration-server, postgresql, on-premise, b2b]
summary: "A blueprint for containerizing IBM webMethods Integration Server 12.1 and Trading Networks with PostgreSQL and MWS using Docker Compose, WPM package provisioning, and startup dependency gating."
---

Containerizing enterprise integration middleware like **IBM webMethods Integration Server (IS)** and **Trading Networks (TN)** can dramatically accelerate developer onboarding, test reproducibility, and CI/CD automation. To get everything running smoothly with Trading Networks there are some startup dependencies:

1. **PostgreSQL** must be initialized with the product database schema (`MWS`, `IS`, `Monitor`, `TN`).
2. **My webMethods Server (MWS)** must boot and become fully responsive before dependent services connect.
3. **Integration Server with Trading Networks** must mount database connection properties, load required JDBC drivers, install packages, and connect to MWS.

If you simply run `docker compose up` without deterministic gates, MWS and IS will crash or hang trying to connect to an uninitialized database or a non-ready MWS portal.

In this guide, we walk through a complete, reproducible **Docker Compose architecture for webMethods 12.1 & Trading Networks** that solves these dependencies with zero manual race conditions.

> 📦 **GitHub Repository:** The complete, ready-to-run orchestration and Dockerfile templates for this guide are available on GitHub at [**GeertWesemael/webmethods_TN_IS_containerized**](https://github.com/GeertWesemael/webmethods_TN_IS_containerized).

## Prerequisites & Requirements

Before building the container stack, ensure you have the following:

1. **Linux Build Machine (x86_64 / amd64)**:
   In this guide the official IBM Linux Installer for 64-bit environment is used (`IBM_webM_Install_Linux_x64.bin`) Only the Linux installer is able to build a base container image for Trading Networks. After building the base image, the Linux 64-bit machine is not required anymore. If working on macOS or Windows, use a Linux VM (or WSL2) to execute the installer binary. Download the Linux installer with your IBM_ID from [FixCentral](https://www.ibm.com/support/fixcentral/swg/doIdentifyFixes?query.parent=WebMethods&query.product=ibm~Other%20software~IBM%20webMethods%20Integration%20Server&query.release=12.1&query.platform=Linux%2064-bit,x86_64).

2. **Container Engine & Tooling**:
   While testing I was using Docker version 29.6.2-rd and Docker Compose version v5.3.1.

3. **Supported Relational Database (SQL)**:
   Data is saved in a relational database instance. This guide uses a containerized **PostgreSQL 18** instance, but you can also connect to an external PostgreSQL, Oracle Database, or Microsoft SQL Server.

4. **IBM Entitlement Key & Credentials**:
   An active IBM Container Library Entitlement Key from [myibm.ibm.com](https://myibm.ibm.com/products-services/containerlibrary). This key is used to download the container images during the creation of the base containers.

5. **webMethods Package Manager (WPM) Registry Credentials**:
   Access to [packages.webmethods.io](https://packages.webmethods.io) (or your private WPM registry) to pull packages like `WmJDBCAdapter` and `WmFlatFile`. Press the profile button on the top-right and navigate to the settings menu to view your access tokens.


6. **Required Packages & Drivers**:
   Standard PostgreSQL JDBC Driver (`.jar`) or corresponding database drivers for your target DB.

7. **Database Component Configurator (`dbConfigurator.sh`)**:
   Access to the webMethods Database Component Configurator (typically located in the `<WM_HOME>/common/db/bin` folder in a standard webMethods 12.1 installation with db-scripts) to execute `./init-db.sh` and create the required component database schemas.


## 1. Architectural Overview & Dependency Chain

The architecture consists of three core services communicating across the Docker Compose network:

```mermaid
flowchart TB
    subgraph AppTier ["Application & Portal Services"]
        WMTN["<b>wmtn:5555</b><br/>Integration Server + Trading Networks"]
        MWS["<b>mws:8585</b><br/>My webMethods Server (Portal)"]
    end

    subgraph DataTier ["Database Tier"]
        PG["<b>postgres:5432</b><br/>PostgreSQL 18 Database"]
    end

    WMTN <-->|TN Server Registration| MWS
    WMTN -->|JDBC Connection Pool| PG
    MWS -->|JDBC Connection Pool| PG

    classDef service fill:#161b22,stroke:#0f62fe,stroke-width:2px,color:#f0f6fc;
    classDef database fill:#1f242c,stroke:#00d2d3,stroke-width:2px,color:#79c0ff;

    class WMTN,MWS service;
    class PG database;
```

* **`wmtn:5555`**: webMethods Integration Server 12.1 runtime hosting Trading Networks, packages (`WmJDBCAdapter`, `WmFlatFile`), and JDBC drivers.
* **`mws:8585`**: My webMethods Server portal for partner profiles, document tracking, user permissions, and TN administration.
* **`postgres:5432`**: Relational database storing product schemas (`TNS`, `MWS`, `ISI`, and `Monitor`).

### Startup Sequence & Dependency Gates

To ensure zero-downtime boots and predictable startup, our Docker Compose setup handles both **first-time initialization** and **subsequent restarts** with deterministic gating:

```mermaid
flowchart LR
    A["<b>postgres</b><br/><small>(DB container)</small>"] --> B{"<b>db-ready</b><br/><small>Schema check</small>"}

    B -- "Uninitialized<br/>(First Run)" --> C["<b>./init-db.sh</b><br/><small>(DBC schema init)</small>"]
    C --> B

    B -- "Schema exists<br/>(Subsequent Runs)" --> D["<b>mws</b><br/><small>(Portal container)</small>"]
    D --> E["<b>mws-ready</b><br/><small>(HTTP gate)</small>"]
    E --> F["<b>wmtn</b><br/><small>(IS + TN container)</small>"]

    classDef service fill:#161b22,stroke:#0f62fe,stroke-width:2px,color:#f0f6fc;
    classDef gate fill:#1f242c,stroke:#00d2d3,stroke-width:2px,color:#79c0ff;
    classDef decision fill:#1f242c,stroke:#d29922,stroke-width:2px,color:#f0f6fc;
    classDef init fill:#161b22,stroke:#a371f7,stroke-width:2px,color:#f0f6fc;

    class A,D,F service;
    class E gate;
    class B decision;
    class C init;
```

### Execution Paths Explained:

* **Path A — Initial Setup (Empty Volume)**: When starting for the first time, `postgres` boots with an empty `db-data` volume. The `db-ready` gate polls PostgreSQL, detects missing tables, and logs `Database not initialised yet - run ./init-db.sh`. Running `./init-db.sh` triggers the webMethods Database Component Configurator scripts. Once all required database components are detected, `db-ready` exits successfully and unblocks downstream services.
* **Path B — Subsequent Runs (Persistent Volume)**: On subsequent `docker compose up` runs, the persistent volume already holds the complete schema. The `db-ready` gate verifies the tables immediately on its first check, skips `./init-db.sh` completely, and releases `mws` without any manual intervention.
* **`mws-ready` HTTP Gate**: Both execution paths funnel into `mws-ready`, which polls `http://mws:8585/` until My webMethods Server returns HTTP `200` or `302`.
* **`wmtn` Container**: Once MWS is confirmed ready, Integration Server with Trading Networks starts up and mounts its configuration properties.


## 2. Building Base Container Images

Before building custom layers, you create base images using the official **IBM webMethods Installer** (`IBM_webM_Install_Linux_x64.bin`). The 64-bit Linux installer supports the creation of containers.

### Step 2.1: Obtaining Your IBM Entitlement Key
1. Sign in to [myibm.ibm.com/products-services/containerlibrary](https://myibm.ibm.com/products-services/containerlibrary).
2. Copy your **Entitlement Key** (a token starting with `eyJ...`).
3. Export your credentials in your build terminal without writing them to your shell history:

```bash
export IBM_USERNAME="<your-ibmid>@ibm.com"
read -r -s -p "IBM entitlement key: " IBM_ENTITLEMENT_KEY && export IBM_ENTITLEMENT_KEY
```

### Step 2.2: Building the Base Trading Networks Image
Run the installer in headless container creation mode:

```bash
./IBM_webM_Install_Linux_x64.bin create container-image \
  --name wmtn:12.1 \
  --release 12.1 \
  --admin-password="<your-admin-password>" \
  --username "$IBM_USERNAME" \
  --password "$IBM_ENTITLEMENT_KEY" \
  --products TNServer,MSC,WSIddj,PIEWpm \
  --accept-license
```

* `TNServer`: Trading Networks Server engine.
* `MSC`: Microservices Runtime / Integration Server core.
* `WSIddj`: Database components and connectivity drivers.
* `PIEWpm`: webMethods Package Manager (WPM).

### Step 2.3: Building the My webMethods Server Base Image

```bash
IBM_HOME=/opt/webmethods ./IBM_webM_Install_Linux_x64.bin create container-image \
  --name mws:12.1 \
  --release 12.1 \
  --admin-password="<your-admin-password>" \
  --username "$IBM_USERNAME" \
  --password "$IBM_ENTITLEMENT_KEY" \
  --products MwsProgramFiles,TNPortal,MWScdc,TPSddj \
  --accept-license
```


## 3. Customizing the TN Image with WPM & JDBC

With your custom base image (`wmtn:12.1`) created in [Step 2.2](#step-22-building-the-base-trading-networks-image), we build a tailored application image using a custom `Dockerfile`.

This stage installs standard packages (`WmJDBCAdapter`, `WmFlatFile`), places the PostgreSQL JDBC driver, and deploys your custom IS packages using WPM (webMethods Package Manager).

> Make sure to substitute `wmtn:12.1` and everything related to GitHub. Change the first one to the `BASE_IMAGE` created in [Section 2.2](#step-22-building-the-base-trading-networks-image). If you have any packages ready to deploy on the Integration Server, change the `GIT_USER`, `GIT_PASSWORD`, `GIT_REPO_BASE` and `GITHUB_PACKAGE` to point towards a git repo containing IS packages. If not you can remove everything related to git.

```dockerfile
# docker/tn/Dockerfile
# Replace with your custom base image tag
ARG BASE_IMAGE=wmtn:12.1
FROM ${BASE_IMAGE}

ARG WPM_CRED
ARG GIT_USER
ARG GIT_PASSWORD
# Replace with your custom GitHub repo containing IS packages
ARG GIT_REPO_BASE=https://github.com/YourOrg

ENV JRE_HOME=/opt/webmethods/jvm/jvm

# 1. Install licensed & supported IBM packages via WPM Registry
RUN /bin/sh /opt/webmethods/wpm/bin/wpm.sh install \
    -ws https://packages.webmethods.io \
    -wr licensed \
    -d /opt/webmethods/IntegrationServer \
    -j ${WPM_CRED} \
    WmJDBCAdapter:v10.3.10.25

RUN /bin/sh /opt/webmethods/wpm/bin/wpm.sh install \
    -ws https://packages.webmethods.io \
    -wr supported \
    -d /opt/webmethods/IntegrationServer \
    -j ${WPM_CRED} \
    WmFlatFile:latest

# 2. Add PostgreSQL JDBC Driver to Integration Server classpaths
ADD --chown=1724:1724 https://jdbc.postgresql.org/download/postgresql-42.7.8.jar \
    /opt/webmethods/IntegrationServer/packages/WmJDBCAdapter/code/jars/
ADD --chown=1724:1724 https://jdbc.postgresql.org/download/postgresql-42.7.8.jar \
    /opt/webmethods/IntegrationServer/lib/jars/custom/

# 3. Install internal Git-managed packages
RUN /bin/sh /opt/webmethods/wpm/bin/wpm.sh install -u ${GIT_USER} -p ${GIT_PASSWORD} -r ${GIT_REPO_BASE} -d /opt/webmethods/IntegrationServer GITHUB_PACKAGE
```

<div class="callout callout-tip">
  <div class="callout-title">💡 Automated Package Deployment</div>
  In the code above the custom made packages are pulled in via GitHub. This way it is easy to automate the process of deploying new IS Packages. Add all the packages from GitHub as shown above and build the image again to pull the latest changes into the image.
</div>

## 4. Provisioning the PostgreSQL Database

Before MWS or Trading Networks can start, the database must contain the required webMethods 12.1 tables. We use the host `dbConfigurator.sh` utility to execute schema creation against the Postgres container. This sh-file can be found within the `<WM_HOME>/common/db/bin` folder in a standard webMethods 12.1 installation with Database Scripts selected during the installation.

Here is the initialization script (`init-db.sh`):

```bash
#!/bin/sh
set -eu

cd "$(dirname "$0")"
[ -f .env ] && . ./.env
DB_PORT="${DB_PORT:-5432}"
URL="jdbc:wm:postgresql://localhost:${DB_PORT};databaseName=postgres"

DBC_BIN="${DBC_BIN:-/opt/WebMethods/v12db/common/db/bin}"
DBC_JAVA_HOME="${DBC_JAVA_HOME:-/opt/WebMethods/v12db/jvm/jvm}"

export JAVA_HOME="$DBC_JAVA_HOME"

# Wait for Postgres container port to be ready
until docker compose exec -T postgres pg_isready -U postgres >/dev/null 2>&1; do
  echo "Waiting for postgres..."; sleep 3
done

# Ensure database is clean
TABLES=$(docker compose exec -T postgres psql -U postgres -tA -c "select count(*) from pg_tables where schemaname='public'")
if [ "$TABLES" != "0" ]; then
  echo "public schema already has $TABLES tables. Reset first with: docker compose down -v"
  exit 1
fi

# Run dbConfigurator for all required products
for PRODUCT in MWS IS Monitor TN; do
  echo "=== Running dbConfigurator for: $PRODUCT ==="
  "$DBC_BIN/dbConfigurator.sh" -a create -pr "$PRODUCT," -d pgsql -l "$URL" -u postgres -p "${DB_PASSWORD:-dbpassword}"
done

# Verify installed component versions
docker compose exec -T postgres psql -U postgres -c "select component_cd, component_level from installed_component order by 1"
```

In this script, there are four products being configured: `MWS`, `IS`, `Monitor`, and `TN`


## 5. Server Configuration as Code (`tnserver.properties`)

In modern containerized deployments, configuring JDBC connection pools, functional database aliases, and adapter connections manually via the Integration Server web UI is inefficient and error-prone. webMethods Integration Server / Microservices Runtime provides **Configuration Variables (Configuration as Code)** to automate this on boot.

By setting the environment variable:

```yaml
SAG_IS_CONFIG_PROPERTIES: /opt/webmethods/config/application.properties
```

and mounting your local properties file to that destination, Integration Server automatically applies all database pools and connection settings during early bootstrap.

Here is the core configuration snippet (see the complete [`compose/config/tnserver.properties`](https://github.com/GeertWesemael/webmethods_TN_IS_containerized/blob/main/compose/config/tnserver.properties) on GitHub):

```properties
# 1. PostgreSQL Core JDBC Pool
jdbc.WebMethodsDatabase.dbURL=jdbc:wm:postgresql://postgres:5432;DatabaseName=postgres
jdbc.WebMethodsDatabase.userid=postgres
jdbc.WebMethodsDatabase.password=your_secure_db_password
jdbc.WebMethodsDatabase.driverAlias=DataDirect Connect JDBC PostgreSQL Driver
...

# 2. Functional Pool Aliases (Points TN and IS Core to PostgreSQL)
jdbcfunc.TN.connPoolAlias=WebMethodsDatabase
jdbcfunc.CentralUsers.connPoolAlias=WebMethodsDatabase
jdbcfunc.ISInternal.connPoolAlias=WebMethodsDatabase
...

# 3. JDBC Adapter Connections (WmJDBCAdapter)
artConnection.DB_Connection.db_connection.jdbc.tndb.connectionEnabled=true
artConnection.DB_Connection.db_connection.jdbc.tndb.connectionSettings.datasourceClass=org.postgresql.ds.PGSimpleDataSource
artConnection.DB_Connection.db_connection.jdbc.tndb.connectionSettings.serverName=postgres
artConnection.DB_Connection.db_connection.jdbc.tndb.connectionSettings.portNumber=5432
artConnection.DB_Connection.db_connection.jdbc.tndb.connectionSettings.databaseName=postgres
...
```

<div class="callout callout-warning">
  <div class="callout-title">⚠️ Secure Password Handling & Secret Vaults</div>
  Never commit plaintext or static encrypted passwords to source control. In production and secure container environments, webMethods Integration Server and Microservices Runtime support external <strong>Secret Vaults</strong> (such as HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, or Kubernetes Secrets).<br><br>
  Instead of hardcoding values, you can reference secrets dynamically in your properties file using the syntax:<br>
  <code>jdbc.WebMethodsDatabase.password=${secret:myVault:postgres_password}</code><br>
  Alternatively, you can inject passwords at runtime through environment variables using the <code>SAG_IS_CONFIG_VARIABLES</code> container hook.
</div>

### Key Volume Mounts Explained:

* **`./config/tnserver.properties:/opt/webmethods/config/application.properties:ro`**:
  Mounts your host configuration file into the container as read-only (`:ro`). Integration Server reads this file upon startup and configures all JDBC connection pools and functional aliases before Trading Networks packages initialize.
* **`../../:/opt/git`**:
  Mounts your local workspace root directly into `/opt/git` inside the container. This enables **live local package development** and synchronization without needing to rebuild or restart the container for every code change.


## 6. The Complete `docker-compose.yml`

This unified `docker-compose.yml` file ties together the entire multi-tier architecture—PostgreSQL, My webMethods Server (MWS), and Integration Server with Trading Networks. To prevent race conditions, it implements lightweight gating sidecars: 

* `db-ready` polls PostgreSQL until the required component schemas are verified.
* `mws-ready` probes the MWS portal until it responds over HTTP before allowing Trading Networks to start.

The file also configures dedicated persistent volumes for database and runtime states, and mounts our configuration properties file and Git packages for live local development.

> Replace the `wm-tn:12.1-custom` image tag with the image you built in [Section 3](#3-customizing-the-tn-image-with-wpm--jdbc).

```yaml
name: wmtn-compose

services:
  postgres:
    image: postgres:18
    ports:
      - "${DB_PORT:-5432}:5432"
    environment:
      POSTGRES_PASSWORD: "${DB_PASSWORD:-dbpassword}"
    volumes:
      - db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Gate 1: Blocks MWS and TN until init-db.sh has installed all 3 required components
  db-ready:
    image: postgres:18
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      PGHOST: postgres
      PGUSER: postgres
      PGPASSWORD: "${DB_PASSWORD:-dbpassword}"
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        until [ "$$(psql -tA -c "select count(*) from installed_component where (component_cd='TNS' and component_level like 'v12%') or component_cd in ('MWS','ISI')" 2>/dev/null)" = "3" ]; do
          echo "Database not initialised yet - run ./init-db.sh"
          sleep 10
        done
        echo "Database schema verified."

  mws:
    image: mws:12.1
    platform: linux/amd64
    ports:
      - "127.0.0.1:${MWS_PORT:-8585}:8585"
    environment:
      NODE_NAME: mws
      DB_TYPE: postgresql
      DB_URL: "jdbc:wm:postgresql://postgres:5432;DatabaseName=postgres"
      DB_USERNAME: postgres
      DB_PASSWORD: "${DB_PASSWORD:-dbpassword}"
    volumes:
      - mws-data:/opt/webmethods/MWS/volumes/data
      - mws-logs:/opt/webmethods/MWS/volumes/logs
      - mws-configs:/opt/webmethods/MWS/volumes/configs
      - mws-apps:/opt/webmethods/MWS/volumes/apps
    healthcheck:
      disable: true # Built-in check expects java on PATH
    depends_on:
      db-ready:
        condition: service_completed_successfully
    stop_grace_period: 90s

  # Gate 2: Blocks TN until MWS portal is responding with HTTP 200 or 302
  mws-ready:
    image: curlimages/curl:latest
    depends_on:
      - mws
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        until curl -s -o /dev/null -w "%{http_code}" http://mws:8585/ | grep -qE "^(200|302)"; do
          echo "MWS initializing..."
          sleep 10
        done
        echo "MWS is up and ready."

  wmtn:
    build:
      context: ../docker/tn #location of Dockerfile (Section 3)
      args:
        GIT_USER: "${GIT_USER:-}"
        GIT_PASSWORD: "${GIT_PASSWORD:-}"
        WPM_CRED: "${WPM_CRED:-}"
    image: wm-tn:12.1-custom
    platform: linux/amd64
    ports:
      - "127.0.0.1:${TN_PORT:-5555}:5555"
    environment:
      SAG_IS_CONFIG_PROPERTIES: /opt/webmethods/config/application.properties
    volumes:
      - ./config/tnserver.properties:/opt/webmethods/config/application.properties:ro
      - ../../:/opt/git
    depends_on:
      mws-ready:
        condition: service_completed_successfully
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:5555/health/liveness"]
      interval: 30s
      timeout: 5s
      retries: 5
      start_period: 180s
    stop_grace_period: 90s

volumes:
  db-data:
  mws-data:
  mws-logs:
  mws-configs:
  mws-apps:
```


## 7. Step-by-Step Running Guide

### Step 1: Navigate to the Compose Directory & Start PostgreSQL
```bash
cd compose
docker compose up -d postgres
docker compose ps
```
Wait until PostgreSQL status reports `(healthy)`.

### Step 2: Initialize Database Schemas (First-Time Only)
```bash
./init-db.sh
```
This executes `dbConfigurator.sh` for `MWS`, `IS`, `Monitor`, and `TN`.

> **Note on Subsequent Restarts:** This step is only required once. On all future runs, Docker Compose will detect the existing database volume and start MWS and Trading Networks automatically without re-running `./init-db.sh`.

### Step 3: Build & Launch Entire Stack
```bash
docker compose build wmtn
docker compose up -d
```

### Step 4: Follow the Startup Gating in Real Time
```bash
docker compose logs -f mws-ready
```
Output:
```
MWS initializing...
MWS initializing...
MWS is up and ready.
```
Once `mws-ready` exits successfully, Docker Compose immediately starts `wmtn`.


## 8. First-Time Configuration in My webMethods Server

1. Open `http://localhost:8585/` in your browser and log in as `Sysadmin` with your configured administrator credentials.
2. Navigate to **Applications > Administration > User Management** and create an administrator with:
   * **TN Administrators**
   * **My webMethods Administrators**
   * **My webMethods Users**
3. Log in as your newly created user, navigate to **Applications > Administration > My webMethods > System Settings > TN Servers**.
4. Change the TN Server URL from `localhost:5555` to `wmtn:5555`
   *(Because both containers run within the internal Docker Compose bridge network, `wmtn:5555` resolves directly).*

Trading Networks is now accessible at `http://localhost:5555/` and integrated with MWS!


## 9. Common Pitfalls & Operational Troubleshooting

<div class="callout callout-warning">
  <div class="callout-title">⚠️ MWS Volume Marker Invalidation</div>
  If you ever run <code>docker compose down -v</code> to clear Postgres data, you <strong>must also clear the MWS volumes</strong>. If Postgres is reset while MWS volume data remains, MWS will fail to start with:<code>Unable to use volume data. Volume marker is invalid.</code><br>
  Always reset database and MWS volumes together when starting from scratch.
</div>

### 1. Product PIEWpm isn't available
During the creation of the base container the error `APP_ERROR> Installer: ... products are available in --products parameter but don’t exist: PIEWpm` pops up.
* **Root Cause**: Certain installer distributions or release channels do not bundle `PIEWpm` under the base installer product codes.
* **Resolution**:
  1. Remove `PIEWpm` from the installer `--products` parameter in [Step 2.2](#step-22-building-the-base-trading-networks-image):
     ```bash
     ./IBM_webM_Install_Linux_x64.bin create container-image \
       --name wmtn:12.1 \
       --release 12.1 \
       --admin-password="<your-admin-password>" \
       --username "$IBM_USERNAME" \
       --password "$IBM_ENTITLEMENT_KEY" \
       --products TNServer,MSC,WSIddj \
       --accept-license
     ```
  2. Manually copy your local WPM folder into `/opt/webmethods/wpm` as `root` inside `docker/tn/Dockerfile` before running WPM commands:
     ```dockerfile
     USER root
     COPY wpm /opt/webmethods/wpm
     RUN chmod -R a+rX /opt/webmethods/wpm
     USER 1724
     ```

---

### 2. Unprovisioned database
The docker compose command prints `Database not initialised yet`.
* **Root Cause**: Database schema has not been provisioned yet.
* **Resolution**: Keep Docker Compose running and execute `./init-db.sh` in a separate terminal window.

---

### 3. Residual tables within PostgreSQL
The initialization script returns `public schema already has N tables`
* **Root Cause**: Residual tables exist in PostgreSQL from a previous or partial run.
* **Resolution**: Clear the database volume and restart:
  ```bash
  docker compose down -v
  docker compose up -d postgres
  ./init-db.sh
  ```

---

### 4. Outdated version error in Trading Networks UI
The Trading Networks module complains about `expected version:v12.0 got:v11.1.fix1`.
* **Root Cause**: Database tables were provisioned using an older Database Component Configurator version.
* **Resolution**: Reset the database volume (`docker compose down -v`) and verify that `DBC_BIN` in `./init-db.sh` points to a valid webMethods 12.1 `dbConfigurator.sh` script.

---

### 5. End of file error in Trading Networks UI
`Premature end of file` in Trading Networks Components.
* **Root Cause**: Cached JDBC connection pool initialization issue during the initial bootstrap.
* **Resolution**: Log into Integration Server Admin (`http://localhost:5555`), navigate to **Settings > JDBC Pools**, and restart the **`CentralUsers`** pool alias.


## Summary

By combining Docker Compose dependency gates (`db-ready` and `mws-ready`) with automated package installation via WPM, you achieve a completely reproducible local environment for **IBM webMethods Integration Server and Trading Networks 12.1**.

Developers can spin up or tear down complex multi-tier integration environments in minutes with zero manual intervention.
