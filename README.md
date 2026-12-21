# Production Efficiency Management

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![Python](https://img.shields.io/badge/Python-096B66?style=flat-square) ![SQLite](https://img.shields.io/badge/SQLite-365B89?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/production-efficiency-management/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Industrial management platform for production efficiency, capacity, workforce allocation and operational decision support. The local simulation uses synthetic data.

## Worked example

Convert unit targets into workload before deciding whether to transfer staff. Match routing time units to available labor capacity.

| Scenario | How to read it |
| --- | --- |
| 120 parts at 6 labor minutes each | Theoretical workload is 720 minutes, or 12 labor hours. |
| Two people with 7 available hours each | Workload represents 85.7% of 14 available hours. Check equipment constraints separately. |

## How do I investigate a target at risk?

1. Select the plant, department, product and period. Compare actual output with the target and check the routing times used in the analysis.
2. Review capacity and staffing for the same period. If additional staff are needed, check offers or submit a transfer request.
3. Check acceptance and release in the transfer history before counting on extra staff. Compare operational and management views using matching filters.

## Workflow

```mermaid
flowchart TD
    A["Output"] --> C["Analysis"]
    B["Routings"] --> C
    D["Capacity"] --> C
    E["Target"] --> C
    F["Staffing"] --> C
```

**Explore the code** · [index.html](index.html)

## Features

- Management and operational views for targets, output, efficiency, capacity and staffing by plant, sector, product and period.
- Industrial master data, production and routing-time imports in UTF-8 CSV/XLSX.
- Workforce transfer requests, offers, acceptance/release and history with role restrictions.
- Excel/PDF reporting, local knowledge assistant and management, process engineering and plant/sector access profiles.

## Visual demonstration

![Production efficiency — local demonstration](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/eficiencia.jpg)

Reviewed local access interface; no operational records or credentials are displayed.

## Technology stack

HTML, CSS, modular JavaScript, Python 3.10+, HTTP server, SQLite, CSV/XLSX. Separate local simulation and shared persistence.

## Installation and usage

For local simulation, open `index.html` in Chrome or Edge. For the shared local Windows server, set `EFICIENCIA_GERENCIAL_SENHA` and `EFICIENCIA_PROCESSOS_SENHA` and run `INICIAR_EFICIENCIA.bat`, or:

```bash
python servidor.py --host 127.0.0.1 --port 8003
```

Default address: `http://127.0.0.1:8003`. The shared database is created at `dados/eficiencia.sqlite3`; simulation data are not copied. Optional local simulation protection uses `config.js` based on `config.example.js`.

## Data, security and limitations

The shared mode uses HttpOnly session cookies and server-side authorization; local simulation protection is not equivalent. The TEEP/HCM integration is mocked in this baseline. Daily production import can replace the synchronized dataset; consult the import documentation first. Keep operational data, configuration, backups and logs outside Git. Do not expose the development server without security review.

## Project documentation

[Project context](PROJECT_CONTEXT.md) · [Changelog](CHANGELOG.md) · [Import guide](docs/IMPORTACOES.md) · [Security](SECURITY.md)
