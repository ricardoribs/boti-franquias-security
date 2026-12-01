# Boti Franquias Security

Privacy-conscious ELT demonstration for franchise sales analytics, orchestrated with Apache Airflow and deployed with Docker Compose.

## Executive Summary

This project demonstrates a small batch pipeline that generates synthetic franchise sales records, replaces customer email addresses with deterministic SHA-256 hashes, and loads the resulting records into PostgreSQL. Airflow manages the extraction and load tasks.

The repository is a learning and portfolio demonstration. It does not connect to Salesforce, advertising platforms, or any other external API, and it does not process real customer data.

## Architecture

```mermaid
flowchart LR
    A[ Synthetic sales source ] --> B[ Airflow extraction task ]
    B --> C[ Hash email with SHA-256 ]
    C --> D[ Remove original email field ]
    D --> E[ Write intermediate CSV ]
    E --> F[ Airflow load task ]
    F --> G[( PostgreSQL: vendas_raw )]
    H[ Airflow scheduler and webserver ] -. orchestrate .-> B
    H -. orchestrate .-> F
```

The Airflow metadata database and the `vendas_raw` table use the PostgreSQL service defined in `docker-compose.yaml`. The DAG writes an intermediate file to `/tmp/vendas_franquias_seguro.csv` in the Airflow task environment.

## Pipeline Behavior

The `boti_franquias_etl` DAG runs two tasks in sequence:

1. `extracao_segura_api` generates 50 synthetic sales records, computes `email_hash`, removes `email_cliente`, and writes the remaining fields to a CSV file.
2. `carga_banco_dados` reads that CSV and writes it to the PostgreSQL table `vendas_raw`.

Each run replaces the contents of `vendas_raw`. The DAG has no schedule and must be triggered manually. In the current Compose configuration, newly created DAGs are paused by default.

## Technology Stack

- Apache Airflow 2.9.1 for orchestration
- Python 3.12, pandas, and the Airflow PostgreSQL provider
- PostgreSQL 13 for Airflow metadata and pipeline output
- Docker and Docker Compose for the local environment
- Python `hashlib` with SHA-256 for the email pseudonymization demonstration

## Requirements

- Git
- Docker Engine with the Docker Compose plugin, or Docker Desktop with Compose enabled
- Available local ports `8080` and `5432`

## Run Locally

Clone the repository and start the services:

```bash
git clone https://github.com/ricardoribs/boti-franquias-security.git
cd boti-franquias-security
docker compose up --build -d
```

Open the Airflow web interface at [http://localhost:8080](http://localhost:8080) and sign in with the local demonstration account:

- Username: `airflow`
- Password: `airflow`

Before triggering the DAG, create the Airflow connection expected by the code:

1. In Airflow, open **Admin > Connections** and add a connection.
2. Set **Connection Id** to `airflow_db` and **Connection Type** to `Postgres`.
3. Set **Host** to `postgres`, **Database** to `airflow`, **Login** and **Password** to `airflow`, and **Port** to `5432`.
4. Save the connection.

The Compose file does not create this Airflow connection automatically. Then open the `boti_franquias_etl` DAG, unpause it, and select **Trigger DAG**. The tasks should complete in order, and the output table will be `vendas_raw` in the `airflow` database.

To stop the services while retaining the PostgreSQL volume:

```bash
docker compose down
```

To also remove the local PostgreSQL volume and its data:

```bash
docker compose down -v
```

## Repository Contents

| Path | Purpose |
| --- | --- |
| `dags/etl_franquias.py` | DAG definition, synthetic data generation, hashing, and PostgreSQL load |
| `docker-compose.yaml` | Local Airflow and PostgreSQL services |
| `Dockerfile` | Airflow image and Python dependencies |
| `airflow_graph.png.PNG` | Screenshot of the Airflow DAG graph |
| `resultado_final.png.PNG` | Screenshot of a sample database result |
| `logs/` | Airflow logs included with the repository |

## Demonstration Evidence

### Airflow DAG

![Airflow DAG graph](airflow_graph.png.PNG)

### Sample database result

![Sample database result](resultado_final.png.PNG)

## Security Scope and Limitations

This project illustrates where a data transformation can occur in a simple ELT workflow. It is not a production security or LGPD compliance implementation.

- The pipeline uses generated sample data; no external CRM or advertising API is integrated.
- SHA-256 hashing without a salt or secret key is deterministic and can be vulnerable to guessing attacks. The result is pseudonymized data, not guaranteed anonymous data, and hashing is not encryption.
- The original email field is removed before the CSV is written, but the value exists in process memory during generation and transformation.
- The intermediate CSV is written under `/tmp`; the code does not explicitly delete it after loading.
- The Compose configuration uses demonstration credentials and publishes PostgreSQL on port `5432`. Do not expose this setup to an untrusted network or use its default credentials for real data.
- The DAG replaces the `vendas_raw` table on each run, so previous output is not retained.

A production deployment would require an appropriate pseudonymization strategy, managed secrets, access controls, network restrictions, retention and cleanup policies, durable storage, monitoring, and separate databases or permissions for application data and Airflow metadata.
