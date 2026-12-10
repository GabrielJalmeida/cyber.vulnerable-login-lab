<div align="center">

<img src="docs/assets/banner.jpg" alt="Cyber Lab — Vulnerable Login Lab: authentication under investigation" width="100%">

# Cyber Lab — Vulnerable Login Lab

**Educational laboratory for web authentication, evidence analysis, and defensive controls.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0.3%20%2F%203.1.3-222222?style=for-the-badge&logo=flask&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-8.3.3%20%2F%209.1.1-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-Lab-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![Status](https://img.shields.io/badge/status-educational%20lab-17663A?style=for-the-badge)

[Overview](#overview) · [Demonstration](#demonstration) · [Getting started](#getting-started) · [Versions](#the-two-versions) · [Evidence](#activities-and-evidence) · [Tests](#tests) · [Limitations](#security-and-limitations)

</div>

> [!CAUTION]
> **Educational and authorized use only.** The `vulnerable/` folder contains an intentionally vulnerable application and must not be exposed to the Internet. Run active tests only on your own machines or targets with explicit authorization. Use synthetic accounts and lists; never reuse personal, academic, or professional credentials.

> [!NOTE]
> Independent academic project by Gabriel Almeida, developed in the context of cybersecurity studies and a DIO activity. **It is not an official DIO system, has no integration with the platform, and does not represent endorsement or affiliation.**

## Table of contents

- [Overview](#overview)
- [Demonstration](#demonstration)
- [The two versions](#the-two-versions)
- [Technologies](#technologies)
- [Getting started](#getting-started)
- [Activities and evidence](#activities-and-evidence)
- [Architecture and environment](#architecture-and-environment)
- [Tests](#tests)
- [Project structure](#project-structure)
- [Security and limitations](#security-and-limitations)
- [Additional documentation](#additional-documentation)
- [Roadmap](#roadmap)
- [License and author](#license-and-author)

---

## Overview

The **Cyber Lab — Vulnerable Login Lab** brings together exercises to understand authentication responses, repeated login attempts, HTTP request analysis, and documentation of reproducible results. It also records connectivity and authentication exercises on FTP and SMB services in an authorized virtual environment.

The web scenario was adapted to an original Flask application because DVWA did not work in the environment used. Therefore, the web records in this project are from an **original Flask form**, not from a DVWA run.

The repository maintains two separate applications: a didactic vulnerable baseline and a `hardened` version with testable defensive controls. They have independent dependencies, configurations, and tests.

## Demonstration

The images below are historical captures of the exercises performed locally; they are not online demonstrations or captures of the new `hardened` interface.

<p align="center">
  <img src="images/web/01-tela-login.png" alt="Historical interface of the vulnerable Flask application used in the laboratory" width="32%">
  <img src="images/web/04-resultado-medusa.png" alt="Historical capture of the result of the controlled test with Medusa" width="32%">
  <img src="images/web/06-validacao-login-sucesso.png" alt="Historical validation of the demonstration login in the Flask application" width="32%">
</p>

**Evidence galleries:** [Web — Flask and Medusa](images/web/) · [FTP](images/ftp/) · [SMB](images/smb/) · [Development and baseline](images/desenvolvimento/)

## The two versions

| Version | Objective | Status and behavior |
|---|---|---|
| [`vulnerable/`](vulnerable/) | Baseline for authorized authentication exercises | Flask 3.0.3; does not limit attempts. Keeps the didactic markers `LOGIN_OK`/`LOGIN_FAILED` and uses HTTP `200` for both results. **It is not secure and must not be exposed to the Internet.** |
| [`hardened/`](hardened/) | Compare an implementation with defensive controls | Flask 3.1.3; Argon2id, CSRF, temporary session, defensive headers, input limits, and in-memory rate limiting. Neon tech/gamer interface with a padlock-shaped form. |

### Controls implemented in `hardened/`

- **Passwords:** Argon2id hash (`m=19456 KiB`, `t=2`, `p=1`) via `argon2-cffi`.
- **Repeated attempts:** up to five submissions per IP in a 60-second window; from the sixth attempt onward, the application returns `429` and blocks for 60 seconds.
- **Forms:** CSRF protection on login and logout.
- **Session:** signed cookie, `HttpOnly`, `SameSite=Lax`, and 15-minute expiration. `Secure` is disabled for the local HTTP laboratory.
- **Responses and browser:** controlled handling of invalid configuration, defensive headers, request/field size limits, and `Cache-Control: no-store`.
- **Configuration:** `setup_lab.py` generates the hash and a random session key, writing the local configuration to `.env`.

These controls reduce risks in the covered scenarios, but **do not make the application invulnerable or production-ready**. See [`hardened/README.md`](hardened/README.md) for policy, execution, and limitations.

## Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,flask,linux,git&perline=4" alt="Python, Flask, Linux, and Git">
</p>

| Technology/tool | Use |
|---|---|
| Python, Flask, Jinja2, HTML, and CSS | Web applications and laboratory interfaces |
| pytest | Automated tests separated by version |
| Flask-WTF | CSRF protection in the `hardened` version |
| argon2-cffi | Argon2id password hash in the `hardened` version |
| python-dotenv | Reading local configuration from `.env` in the `hardened` version |
| Kali Linux and Medusa | Controlled authentication exercises on your own/authorized targets |
| Nmap | Identification of ports and services in the isolated environment |
| enum4linux and smbclient | Querying and validation in the SMB scenario |
| Oracle VirtualBox | Virtual machines and isolated laboratory networks |
| Git and GitHub | Version control and documentation |

The Python dependencies are separate: `vulnerable/requirements.txt` serves the baseline; `hardened/requirements.txt` serves the implementation with defensive controls.

## Getting started

### Prerequisites

- Python 3.10 or higher (the version actually installed and the resolved dependencies may vary by environment).
- Windows, CMD/PowerShell, or a compatible terminal.
- To reproduce the network exercises: VirtualBox, Kali Linux, the necessary tools, and a properly configured Host-Only/Internal Network.
- Your own machines and explicit authorization for any active test.

> [!IMPORTANT]
> The IP addresses documented in the evidence are historical, not guaranteed current configurations. Before running network exercises, confirm the target identity, address, port, virtual adapters, and scope. Do not use a Bridged Adapter to deliberately expose vulnerable services.

### 1. Clone the repository

```bash
git clone https://github.com/GabrielJalmeida/cyber.vulnerable-login-lab.git
cd cyber.vulnerable-login-lab
```

### 2. Run the `hardened` version (recommended for the final demonstration)

On Windows, in CMD or PowerShell:

```bat
cd hardened
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe setup_lab.py
.venv\Scripts\python.exe -m pytest -q
.venv\Scripts\python.exe run.py
```

The `setup_lab.py` wizard will ask for a demonstration username and a laboratory-exclusive password, ask for confirmation, and generate an Argon2id hash and a random session key in `.env`. The plain-text password is not saved. The script does not overwrite an existing `.env`.

Open `http://127.0.0.1:5001`. The server binds only to `127.0.0.1`, with `debug=False`. Do not publish or expose this application to the Internet as if it were a production-ready authentication system.

**Protect the `hardened/.env` file: never version or share it.** The safe configuration template is [`hardened/.env.example`](hardened/.env.example); its placeholders are not usable credentials.

### 3. Run the `vulnerable` version (only for the isolated exercise)

From the repository root, create a separate environment and install only this version's dependencies:

```bat
py -m venv venv
venv\Scripts\python.exe -m pip install -r vulnerable\requirements.txt
venv\Scripts\python.exe -m pytest -q vulnerable\tests
venv\Scripts\python.exe vulnerable\app.py
```

By default, the application uses `127.0.0.1:5000`. Go to `http://127.0.0.1:5000`. The historical web scenario from Kali used a Host-Only network; if you reproduce that exercise, confirm the current private IP and see [`vulnerable/README.md`](vulnerable/README.md). Do not use `0.0.0.0` or a public interface.

The `vulnerable` version has no rate limiting and returns HTTP `200` for both success and failure, distinguishing the results by the response body. This is part of the didactic demonstration, not a recommendation for real applications.

## Activities and evidence

The exercises were recorded in the existing captures in the `images/` folders. The table summarizes the scope and does not claim that the network tests were repeated during the last documentation update.

| Scenario | Recorded activity | Evidence |
|---|---|---|
| Web — original Flask | DevTools inspection, `POST /login` request, controlled test with Medusa, and validation through the form. DVWA was not run in this environment. | [Web gallery](images/web/) |
| Activity 1 — FTP | Connectivity, identification of `21/tcp`, test with Medusa, and later authentication validation on the FTP service. | [FTP gallery](images/ftp/) |
| Activity 3 — SMB | Ports 139/445, enumeration with `enum4linux`, controlled test, and validation with `smbclient`. | [SMB gallery](images/smb/) |
| Hardened version | Local authentication with security controls, automated tests, and neon padlock interface. | [Code and tests](hardened/) |

The captures represent only the result visible at the moment they were produced. A successful FTP/SMB authentication demonstrates access to the service with the tested account; it does not prove, by itself, shell execution or administrative control of the operating system. The use of the `-U` and `-P` options does not prove password spraying without examining the actual order of the attempts.

For complementary procedures, see [`docs/guia-de-reproducao.md`](docs/guia-de-reproducao.md) and [`docs/diario-do-laboratorio.md`](docs/diario-do-laboratorio.md). Check the instructions and addresses before reproducing historical records.

## Architecture and environment

The web, FTP, and SMB scenarios were conducted on distinct virtual networks. Do not assume that the historical addresses are active simultaneously:

```mermaid
flowchart LR
    Kali[Kali Linux] -->|Local/Host-Only HTTP| Web[Flask: vulnerable or hardened]
    Web --> Auth[Authentication check]
    Auth --> Logs[Local events without submitted password]
    Kali -->|Authorized target only| FTP[Laboratory FTP service]
    Kali -->|Authorized target only| SMB[Laboratory SMB service]
```

The previously recorded addresses included `192.168.219.1`/`192.168.219.10` in the web scenario and `192.168.56.101`/`192.168.56.102` in the FTP/SMB scenarios. These values are historical references; validate IPs, services, and adapters in the current configuration before using any command. Identifying `vsftpd 2.3.4` from the banner alone does not prove that the binary contains the backdoor associated with CVE-2011-2523; see the [NVD reference](https://nvd.nist.gov/vuln/detail/CVE-2011-2523).

## Tests

Run the suites separately to avoid mixing the two applications' dependencies and objectives.

**Vulnerable baseline** — the existing suite covers page loading, valid/invalid credentials, invalid user, and missing fields:

```bat
venv\Scripts\python.exe -m pytest -q vulnerable\tests
```

**Hardened version** — inside `hardened/`, with its dependencies installed:

```bat
.venv\Scripts\python.exe -m pytest -q
```

**Latest local results reported during development (26/10/2026):** the `hardened` suite passed with `15 passed in 0.65s` on Windows using Python 3.14.6. The `vulnerable` baseline had a previously recorded run with five tests passing. These are local run records, not CI results or a guarantee for all systems.

The `hardened` suite includes scenarios for authentication, invalid configuration/hash, CSRF, session, rate limiting, recovery, and headers. The rate limit test uses a controlled clock so it does not depend on actually waiting 60 seconds.

## Project structure

```text
cyber.vulnerable-login-lab/
├── README.md
├── .gitignore
├── vulnerable/                       # Intentionally vulnerable Flask baseline
│   ├── README.md
│   ├── app.py
│   ├── requirements.txt
│   ├── templates/login.html
│   ├── static/style.css
│   └── tests/test_app.py
├── hardened/                         # Local application with defensive controls
│   ├── README.md
│   ├── .env.example                  # Placeholders only, no real secrets
│   ├── .gitignore
│   ├── requirements.txt
│   ├── run.py
│   ├── setup_lab.py
│   ├── benchmark_hash.py
│   ├── app/
│   │   ├── routes/auth.py
│   │   ├── security/passwords.py
│   │   ├── security/rate_limit.py
│   │   ├── static/css/
│   │   └── templates/
│   └── tests/
├── docs/
│   ├── assets/banner.jpg
│   ├── diario-do-laboratorio.md
│   ├── guia-de-reproducao.md
│   └── seguranca-e-limitacoes.md
├── images/
│   ├── desenvolvimento/
│   ├── web/
│   ├── ftp/
│   └── smb/
└── wordlists/                        # Short lists for didactic purposes
```

## Security and limitations

- `vulnerable/` is deliberately fragile and serves only as an isolated study target.
- `hardened/` is a didactic laboratory, not an audited, certified, or production-ready application.
- The rate limiter is in memory, is per IP, loses state on restart, and does not coordinate multiple processes/workers. Users behind the same IP share the limit; different origins do not share the counter.
- The session is signed in the Flask cookie, with no server-side session storage; a stolen cookie cannot be individually revoked before it expires. The short expiration reduces, but does not eliminate, this risk.
- The local server uses HTTP; the `Secure` cookie is disabled in this mode. Real HTTPS is required to enable it in a protected deployment.
- There is no MFA, account persistence, password recovery, centralized monitoring, or distributed abuse protection.
- Headers, CSRF, Argon2id hash, and tests are defense layers; their presence does not prove the absence of vulnerabilities.
- Never version `.env`, real credentials, cookies, tokens, raw logs, or temporary lists. Revoke/rotate any real exposed secret and assess the Git history.
- There is no authorization to test third-party services. Timeout, connection refused, or a version banner do not prove, on their own, blocking or a specific vulnerability.

Main references: [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) · [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) · [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final).

## Additional documentation

- [`vulnerable/README.md`](vulnerable/README.md) — execution and limitations of the vulnerable baseline.
- [`hardened/README.md`](hardened/README.md) — configuration, execution, rate limit, hashing, and limitations of the hardened version.
- [`docs/diario-do-laboratorio.md`](docs/diario-do-laboratorio.md) — history of the development and the web exercise.
- [`docs/guia-de-reproducao.md`](docs/guia-de-reproducao.md) — historical steps to reproduce the laboratory.
- [`docs/seguranca-e-limitacoes.md`](docs/seguranca-e-limitacoes.md) — documented risks, controls, and limits.

## Roadmap

- [x] Preserve the vulnerable baseline and its tests.
- [x] Document the adaptation of the web scenario to original Flask.
- [x] Record evidence of the web, FTP, and SMB exercises.
- [x] Implement the separate `hardened` version, with Argon2id, CSRF, session, headers, and rate limiting.
- [x] Create automated tests for the main implemented controls.
- [x] Update the `hardened` interface to the neon tech/gamer theme with a padlock.
- [ ] Gather a final vulnerable vs. hardened comparison with standardized retests and residual risk.
- [ ] Review and align all complementary guides with the final state of the code.
- [ ] Add CI and dependency/secret auditing when appropriate.

## License and author

This project is an independent academic activity. No `LICENSE` file was identified in the repository; until a license is added, do not assume that publication grants general authorization for reuse or redistribution.

**Gabriel Almeida** — [@GabrielJalmeida on GitHub](https://github.com/GabrielJalmeida)

Developed for educational purposes, with a focus on authorized scope, reproducible evidence, and an honest description of what was implemented and tested.
