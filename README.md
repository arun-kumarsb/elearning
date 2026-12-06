<div align="center">

# 🎓 XenLearn — Dynamic Resource Allocation for Scalable E-Learning

**Autonomous Hypervisor-Level CPU Hotplugging & Dynamic RAM Ballooning on XCP-ng / Xen**

[![Platform](https://img.shields.io/badge/Hypervisor-XCP--ng%20%2F%20Xen-0284c7?style=for-the-badge&logo=xen&logoColor=white)](#-system-architecture)
[![OS](https://img.shields.io/badge/Guest%20OS-Alpine%20Linux%203.24-0d597f?style=for-the-badge&logo=alpinelinux&logoColor=white)](#-infrastructure--vm-topology)
[![Backend](https://img.shields.io/badge/Backend-Flask%20REST%20API-111827?style=for-the-badge&logo=flask&logoColor=white)](#-rest-api-reference)
[![Frontend](https://img.shields.io/badge/Frontend-Streamlit%201s%20Live-ff4b4b?style=for-the-badge&logo=streamlit&logoColor=white)](#-live-proof-of-work--demo)
[![Database](https://img.shields.io/badge/Database-MariaDB%2011.8.9-003545?style=for-the-badge&logo=mariadb&logoColor=white)](#-database-schema--dual-engine-persistence)
[![Python](https://img.shields.io/badge/Python-3.14-3776ab?style=for-the-badge&logo=python&logoColor=white)](#-quick-start--deployment)
[![Tests](https://img.shields.io/badge/Tests-103%20Passing-16a34a?style=for-the-badge&logo=pytest&logoColor=white)](#-automated-test-suite)

[Architecture](#-system-architecture) •
[Elasticity Loop](#-closed-loop-elasticity-engine) •
[Live Proof of Work](#-live-proof-of-work--demo) •
[Directory Structure](#-project-directory-structure) •
[Quick Start](#-quick-start--deployment) •
[API Reference](#-rest-api-reference) •
[Project Report](docs/PROJECT_REPORT.md)

</div>

---

## 🌟 Overview

**XenLearn** eliminates the slow boot delays of horizontal cloud auto-scaling by performing **sub-second vertical elasticity directly inside running virtual machines** on **XCP-ng / Xen**. Built around a decoupled dual-VM e-learning architecture (**Application VM** + **Database VM**), the platform continuously monitors hypervisor CPU-time counters and guest OS metrics, evaluates asymmetric hysteresis policies, and executes verified **live vCPU hotplugging** and **dynamic memory ballooning** via **XenAPI (XAPI)**—all without dropping active student sessions.

### ✨ Core Capabilities
- **Decoupled Multi-VM E-Learning Platform:** Role-based portals for Administrators and Students (PBKDF2-SHA256 + signed HMAC session tokens), full student/course CRUD, and constraint-enforced enrollments.
- **Dual-Layer High-Fidelity Telemetry:** Combines hypervisor-level XenAPI metrics (`VCPUs_CPU_usage`, `VM_metrics`, VIF RX/TX) with in-guest OS instrumentation (`/proc/stat`, `/proc/meminfo`, `/sys/devices/system/cpu/online`, and MariaDB InnoDB Buffer Pool status).
- **Closed-Loop Allocation Engine:** Independent CPU & RAM scaling policies with consecutive breach filtering (3 up / 6 down), 60-second anti-thrashing cooldowns, host capacity validation, and **Autonomous (`AUTO`)** vs **Advisory (`MANUAL`)** execution modes.
- **Authenticated Student Load Simulator:** Multi-threaded load generator (`1` to `200` concurrent students across `@elearning.test`) with pre-flight auth verification, live RPS/QPS tracking, structured error breakdown, and >50% error circuit breaker.
- **Safety Interlocks & Controlled Maintenance:** Master Emergency Stop, MariaDB Buffer Pool Safety Envelope (prevents OOM ballooning), and non-destructive Controlled Baseline Maintenance when hot-unplug requires a cold reset.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    Users["👩‍🎓 Students & 🛡️ Administrators<br/>(Browser / Streamlit UI)"]

    subgraph XCP["⚙️ XCP-ng Bare-Metal Hypervisor (Management: XO Lite)"]
        XAPI["XenAPI (XAPI XML-RPC)<br/>Live Hotplug & Ballooning"]

        subgraph AppVM["🌐 Application VM: Alpine-Linux (Python 3.14)"]
            Nginx["Nginx Reverse Proxy :80"]
            UI["Streamlit Dashboard :8501<br/>(@st.fragment 1s Live Polling)"]
            API["Flask REST API :5000<br/>(Auth, CRUD, Load Sim, Xen Routes)"]
            Monitor["XenResourceMonitor & AllocationEngine<br/>(Telemetry + Hysteresis + Cooldown + Actuator)"]
        end

        subgraph DBVM["🗄️ Database VM: Alpine-DB (MariaDB 11.8.9)"]
            MariaDB[("MariaDB :3306<br/>elearning DB & Audit History")]
        end
    end

    Users -->|HTTP / WebSocket| Nginx
    Nginx --> UI
    UI -->|REST JSON| API
    API --> Monitor
    API -->|PyMySQL / Private Bridged Network| MariaDB
    Monitor <-->|XML-RPC| XAPI
    XAPI -.->|VM.set_VCPUs_number_live| AppVM
    XAPI -.->|VM.set_memory_dynamic_range| DBVM
```

### 🔌 Infrastructure & VM Topology

| Entity | Role | Ports | OS & Software Stack |
| :--- | :--- | :--- | :--- |
| **XCP-ng Host** | Bare-Metal Hypervisor | `80` / `443` | XCP-ng (Xen 4.17+), XO Lite, XAPI XML-RPC |
| **VM 1: `Alpine-DB`** | Database Tier | `3306` | Alpine Linux 3.24, MariaDB 11.8.9 LTS |
| **VM 2: `Alpine-Linux`** | Application Tier | `5000` (API), `8501` (UI), `80` (Nginx) | Alpine Linux 3.24, Python 3.14, Flask, Streamlit, Nginx |

*(All host IPs and VM names are configured dynamically via `.env`; see [`.env.example`](.env.example).)*

---

## 🔁 Closed-Loop Elasticity Engine

```mermaid
flowchart LR
    Load["🎓 Student Load<br/>(1–200 Workers)"] --> Poll["📡 Dual-Layer Poll<br/>(XenAPI + Guest /proc)"]
    Poll --> Breach{"⏱️ Threshold Breach?<br/>CPU > 80% (3x) | RAM > 85% (3x)<br/>CPU < 25% (6x) | RAM < 30% (6x)"}
    Breach -->|No| Hold["⏸️ HOLD<br/>Maintain Allocation"]
    Breach -->|Yes| Safety{"🛡️ Safety Checks<br/>Cooldown Clear + Host Capacity<br/>+ DB Buffer Envelope"}
    Safety -->|Blocked| Hold
    Safety -->|Approved| Mode{"⚙️ Controller Mode"}
    Mode -->|Advisory| Rec["💡 UI 1-Click Recommendation"]
    Mode -->|Autonomous| Actuate["⚡ XenAPI Actuation<br/>set_VCPUs_number_live /<br/>set_memory_dynamic_range"]
    Rec --> Actuate
    Actuate --> Verify["✅ Dual Readback Verification<br/>(VM_metrics + Guest sysfs)"]
    Verify --> Audit[("📜 Persist Audit Log &<br/>Engage 60s Cooldown")]
```

### 📏 Elasticity & Safety Policies

| Resource | Scale-Up Trigger | Scale-Down Trigger | Bounds (`Alpine-Linux` / `Alpine-DB`) | Cooldown & Guards |
| :--- | :--- | :--- | :--- | :--- |
| **vCPU** | `> 80%` for **3** samples (`+1 vCPU`) | `< 25%` for **6** samples (`-1 vCPU`) | `1` to `4` vCPUs (Baseline: `1`) | `60s` per-VM cooldown • Host CPU check • `MAINTENANCE_REQUIRED` if hot-unplug unsupported |
| **RAM** | `> 85%` for **3** samples (`+512 MB`) | `< 30%` for **6** samples (`-512 MB`) | `1024 MB` to `4096 MB` | `60s` per-VM cooldown • `256 MB` host free RAM headroom • Withholds scale-down if guest RAM is `N/A` • MariaDB `≤ 75%` buffer pool envelope |

---

## 🎬 Live Proof of Work & Demo

Full end-to-end recordings and 16 verified captures from a live XCP-ng deployment are archived under [`docs/`](docs/):

### 🎥 Recorded Video Walkthroughs
| Recording | Description | File |
| :--- | :--- | :--- |
| **Continuous Feature Walkthrough** | Uninterrupted end-to-end demo: Login, Admin CRUD, Xen Architecture, Preflight Auth, 25-Student Load Spike (`100%` CPU & Advisory `SCALE_UP`), and Student RBAC | [▶️ `docs/media/demo_walkthrough.mp4`](docs/media/demo_walkthrough.mp4) |
| **Full Verification Session** | Extended recording including live telemetry charts, allocation event history, and all 16 UI view captures | [▶️ `docs/media/full_verification_session.mp4`](docs/media/full_verification_session.mp4) |

### 📊 Verified Live Load Test Snapshot (25 Concurrent Students)
- **Authentication Preflight:** Passed (`Login HTTP 200`, Bearer token validated via `/api/auth/me` & `/api/courses`)
- **Traffic Metrics (`RUNNING`):** `25/25` Authenticated Active Workers • `0` Failed Logins • `34.0–40.5 req/s` • `64.5–84.0 QPS` MariaDB throughput • `100.0%` Success Rate (`0` errors)
- **`Alpine-Linux` Telemetry:** `99.2%–100.0%` CPU on `1 / 4 vCPUs` (`guest_proc_stat`) → Engine generated `SCALE_UP` (`1 → 2 vCPUs`) while keeping RAM decoupled (`HOLD` / independent reclaim)
- **`Alpine-DB` Telemetry:** `0.0%` nominal CPU across `4 vCPUs` (queries serviced in-memory from InnoDB Buffer Pool) • Guest RAM reported via `mariadb_buffer_pool_status`

<details>
<summary><strong>🖼️ Interactive Screenshot Gallery — Click to Expand All 16 Verified Captures</strong></summary>

#### 1. Authentication, Admin Portal & Infrastructure Views
| Login & Quick Credentials | Admin Dashboard (Live MariaDB KPIs) | Student Management (203 Accounts) | Course Management (CRUD) |
| :---: | :---: | :---: | :---: |
| ![Login Page](docs/screenshots/01_login_page.png) | ![Admin Dashboard](docs/screenshots/02_admin_dashboard.png) | ![Student Management](docs/screenshots/03_student_management.png) | ![Course Management](docs/screenshots/04_course_management.png) |

| Enrollment Overview | Administrator Hub (DB Health) | Xen Virtualization Architecture | Interlocks & Preflight Verification |
| :---: | :---: | :---: | :---: |
| ![Enrollment Overview](docs/screenshots/05_enrollment_overview.png) | ![Administrator Hub](docs/screenshots/06_administrator_hub_db_health.png) | ![Xen Architecture](docs/screenshots/07_xen_virtualization_architecture.png) | ![Orchestration Preflight](docs/screenshots/08_orchestration_interlocks_preflight.png) |

#### 2. Intelligent Resource Orchestration, Live Load & Student RBAC
| 25-Student Load Running | Live Traffic Telemetry (RPS / QPS) | Side-by-Side VM Monitors | Elasticity Matrix & Overrides |
| :---: | :---: | :---: | :---: |
| ![Simulator Running](docs/screenshots/09_orchestration_simulator_running.png) | ![Live Traffic Telemetry](docs/screenshots/10_live_student_traffic_telemetry.png) | ![Side-by-Side Monitors](docs/screenshots/11_side_by_side_vm_monitors.png) | ![Elasticity Matrix](docs/screenshots/12_elasticity_matrix_and_overrides.png) |

| Real-Time Charts & Audit History | Student Dashboard (RBAC) | Student Course Catalog | Student Enrolled Courses |
| :---: | :---: | :---: | :---: |
| ![Trend Charts](docs/screenshots/13_trend_charts_and_event_history.png) | ![Student Dashboard](docs/screenshots/14_student_dashboard.png) | ![Available Courses](docs/screenshots/15_student_available_courses.png) | ![Enrolled Courses](docs/screenshots/16_student_enrolled_courses.png) |

</details>

---

## 📁 Project Directory Structure

```text
XenLearn/
├── README.md                            # Interactive project overview & guide (you are here)
├── .env.example                         # Environment configuration template (XCP-ng, DB, thresholds)
├── .gitignore                           # Git ignore rules (.env, venv, __pycache__, db journals)
├── setup_alpine.sh                      # Alpine Linux 3.24 dependency installer
├── start_backend.sh                     # Flask REST API launcher (0.0.0.0:5000)
├── start_frontend.sh                    # Streamlit UI launcher (0.0.0.0:8501)
├── run_local.ps1 / run_local.bat        # Windows local development launchers (SQLite auto-fallback)
│
├── backend/                             # Flask Application Tier
│   ├── app.py                           # Flask app factory & Blueprint registration
│   ├── config.py                        # Dynamic environment & policy configuration
│   ├── database.py                      # Dual-engine PyMySQL + SQLite fallback + DB guest telemetry
│   ├── requirements.txt
│   ├── routes/                          # REST API Blueprints (auth, students, courses, enrollments, health, xen_routes)
│   └── services/                        # Business logic, workload_service, student_load_service, xen_service
│
├── frontend/                            # Streamlit Presentation Tier
│   ├── app.py                           # Entrypoint & unified session state routing
│   ├── api.py                           # HTTP REST client with Bearer token auth
│   ├── auth_utils.py                    # Role normalization & RBAC session guards
│   ├── assets/style.css                 # Academic UI theme
│   ├── components/                      # Reusable KPI cards & role-aware sidebar
│   └── pages/                           # dashboard, students, courses, enrollments, admin, xen_architecture, intelligent_orchestration
│
├── xen_monitor/                         # Hypervisor Monitoring & Dynamic Allocation Package
│   ├── xen_api_client.py                # XCP-ng XAPI XML-RPC client, live vCPU hotplug, RAM ballooning & readback
│   ├── resource_monitor.py              # Background daemon, closed-loop actuation & audit persistence
│   ├── allocation_engine.py             # Asymmetric hysteresis engine & per-resource cooldown manager
│   ├── vm_metrics.py                    # Hypervisor & guest telemetry normalizer
│   ├── network_monitor.py               # VIF RX/TX delta rate calculator
│   ├── monitor_config.py                # Policy parser
│   └── README.md                        # Deep-dive Xen monitoring & allocation specification
│
├── database/                            # Persistence Schemas & Migrations
│   ├── schema.sql                       # Canonical MariaDB schema
│   ├── migrations.sql                   # Idempotent non-destructive migration script
│   ├── apply_migrations.py              # Automated migration runner
│   └── elearning_local.db               # Local development SQLite store
│
├── nginx/
│   └── elearning.conf                   # Nginx reverse proxy configuration for Alpine Linux
│
├── tests/                               # Automated Verification Suites
│   ├── test_api.py                      # Phase 1 REST API tests
│   ├── test_xen_monitoring.py           # Phase 2 XenAPI monitoring tests
│   ├── test_dynamic_allocation.py       # Phase 3 allocation engine & hotplug tests
│   └── test_student_load_orchestration.py # Student load simulator & end-to-end orchestration tests
│
└── docs/                                # Documentation, Academic Report & Proof-of-Work Media
    ├── PROJECT_REPORT.md                # Complete VTU / NIE Minor Project (BIS586) Technical Report
    ├── screenshots/                     # 16 verified UI & telemetry PNG captures
    └── media/                           # MP4 walkthrough & verification recordings
```

---

## 🗄️ Database Schema & Dual-Engine Persistence

- **Production Engine:** MariaDB 11.8.9 running on isolated `Alpine-DB` (`3306`), accessed over the private bridged subnet.
- **Local Development / CI Engine:** Automatic zero-config SQLite fallback ([`backend/database.py`](backend/database.py)) registering `CONCAT`/`LPAD` compatibility functions when MariaDB is unreachable.

<details>
<summary><strong>📋 View Core Tables & Migration Details</strong></summary>

| Table | Purpose |
| :--- | :--- |
| `students` | Student profiles (`id`, `name`, `email`, `created_at`) |
| `courses` | Academic course catalog (`id`, `course_code`, `title`, `description`) |
| `users` | Auth accounts with PBKDF2-SHA256 hashes and normalized roles (`admin`, `student`) |
| `enrollments` | Student–course mapping with `UNIQUE(student_id, course_id)` duplicate guard |
| `vm_metrics_history` | Time-series hypervisor & guest telemetry snapshots |
| `allocation_decisions_history` | Decision matrix evaluations (`SCALE_UP`, `SCALE_DOWN`, `HOLD`, rationale, cooldown) |
| `resource_allocation_history` | Immutable audit trail of actuated CPU/RAM changes, Xen operations, and verification status |
| `workload_simulation_sessions` & `workload_simulation_test` | Isolated synthetic stress-test audit & transient DB load table |
| `student_load_test_sessions` | Authenticated multi-student load test metrics (`RPS`, `QPS`, latency, error counts) |

</details>

---

## 🚀 Quick Start & Deployment

### Option A: Local Development (Windows / macOS / Linux)
```powershell
# 1. Clone and configure
git clone https://github.com/arun-kumarsb/elearning.git
cd elearning
Copy-Item .env.example .env

# 2. Install dependencies & run (SQLite fallback activates automatically if MariaDB is offline)
pip install -r backend/requirements.txt -r frontend/requirements.txt
.\run_local.ps1
```
- **Frontend UI:** `http://localhost:8501`
- **Flask API:** `http://127.0.0.1:5000/api/health`

### Option B: Production XCP-ng / Alpine Linux Deployment
<details>
<summary><strong>🐧 Click for Alpine Linux VM Setup Commands</strong></summary>

1. Configure `.env` on **VM 2 (`Alpine-Linux`)** with your XCP-ng host credentials, `DB_HOST`, `APP_VM_IP`, and `DB_VM_IP`.
2. Run the automated Alpine setup and database migration:
   ```sh
   chmod +x setup_alpine.sh start_backend.sh start_frontend.sh
   ./setup_alpine.sh
   python3 database/apply_migrations.py
   ```
3. Launch the backend and frontend services:
   ```sh
   ./start_backend.sh    # Binds Flask REST API on 0.0.0.0:5000
   ./start_frontend.sh   # Binds Streamlit UI on 0.0.0.0:8501
   ```

</details>

### 🔑 Default Demo Credentials

| Role | Email | Password | Notes |
| :--- | :--- | :--- | :--- |
| 🛡️ **Administrator** | `admin@elearning.local` | `Admin@123` | Full orchestration, scaling overrides, student/course management |
| 🎓 **Student** | `student@example.com` | `Student@123` | Linked to `Student One` (ID `1`); role-scoped portal |
| 🧪 **Load Simulator Pool** | `sim_student_1..200@elearning.test` | `SimStudent@123` | Auto-seeded synthetic student accounts isolated from real users |

*(One-click demo sign-in buttons are also available directly on the login screen.)*

---

## 📡 REST API Reference

<details>
<summary><strong>🔌 Click to Expand All Core, Xen Telemetry, Allocation & Load Simulator Endpoints</strong></summary>

### Core E-Learning & Health
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Public | Database connectivity & schema check |
| `POST` | `/api/login` | Public | Authenticate user & return signed HMAC token |
| `GET` | `/api/auth/me` | Bearer | Current authenticated user profile |
| `GET` | `/api/dashboard` | Bearer | Live student, course & enrollment statistics |
| `GET/POST/DELETE` | `/api/students` | Admin | Manage student records |
| `GET/POST/PUT/DELETE` | `/api/courses` | Auth / Admin | Browse or manage courses |
| `GET/POST/DELETE` | `/api/enrollments` | Auth | Enroll or manage course enrollments |

### Xen Telemetry & Dynamic Resource Allocation
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/xen/status` | Auth | XCP-ng cluster metadata & thresholds |
| `GET` | `/api/xen/metrics` | Auth | Consolidated real-time Host, App VM & DB VM telemetry |
| `GET` | `/api/xen/metrics/history` | Auth | Time-series historical telemetry for trend charts |
| `GET` | `/api/xen/allocation/status` | Auth | Controller mode (`auto` / `manual`), cooldowns & interlocks |
| `POST` | `/api/xen/allocation/mode` | Admin | Switch between `auto` and `manual` modes |
| `GET` | `/api/xen/allocation/recommendations` | Auth | Live CPU & RAM scaling decision matrix |
| `POST` | `/api/xen/allocation/apply-recommendation` | Admin | 1-click execution of pending Advisory recommendation |
| `POST` | `/api/xen/allocation/cpu` | Admin | Manual live vCPU hotplug via XenAPI |
| `POST` | `/api/xen/allocation/ram` | Admin | Manual dynamic RAM ballooning via XenAPI |
| `POST` | `/api/xen/allocation/transition-baseline` | Admin | Safe transition to 1 vCPU / 1024 MB baseline |
| `POST` | `/api/xen/vm/configure-startup-vcpus` | Admin | Set startup vCPUs (returns `MAINTENANCE_REQUIRED` if running) |
| `POST` | `/api/xen/allocation/emergency-stop` | Admin | Master emergency stop / audit reset |

### Student Load Simulator
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/xen/student-load/preflight` | Admin | Validate synthetic auth, Bearer token & `/api/courses` |
| `POST` | `/api/xen/student-load/start` | Admin | Launch `1–200` concurrent student traffic workers |
| `POST` | `/api/xen/student-load/stop` | Admin | Gracefully stop active load test |
| `GET` | `/api/xen/student-load/status` | Auth | Live RPS, MariaDB QPS, latency & failure breakdown |
| `POST` | `/api/xen/student-load/emergency-stop` | Admin | Halt all load generators & scaling immediately |

</details>

---

## 🧪 Automated Test Suite

Run the complete test suite covering Phase 1 REST APIs, Phase 2 Xen monitoring, Phase 3 dynamic CPU/RAM allocation, and student-load orchestration:

```bash
python -m unittest discover tests
```

| Test Module | Coverage | Verified Result |
| :--- | :--- | :--- |
| [`tests/test_api.py`](tests/test_api.py) | Auth, Student/Course CRUD, Enrollments, Health | Passing |
| [`tests/test_xen_monitoring.py`](tests/test_xen_monitoring.py) | XAPI auth, VM discovery, metrics normalization | Passing |
| [`tests/test_dynamic_allocation.py`](tests/test_dynamic_allocation.py) | Hysteresis rules, cooldowns, live CPU/RAM actuation & readback | Passing |
| [`tests/test_student_load_orchestration.py`](tests/test_student_load_orchestration.py) | Student simulator, DB guest telemetry, startup vCPUs, advisory execution | Passing |

---

## 📄 Academic Project Documentation

- **Complete Minor Project Report (BIS586):** [`docs/PROJECT_REPORT.md`](docs/PROJECT_REPORT.md)
- **Xen Monitoring & Elasticity Deep-Dive:** [`xen_monitor/README.md`](xen_monitor/README.md)

### 👥 Project Team — NIE Mysuru (Dept. of ISE, 2026–27)
| Student Name | USN | Guide |
| :--- | :--- | :--- |
| **Ved Pranav Das** | `4NI24IS231` | **Dr. Girish**, Professor, Dept. of ISE |
| **Vishnu Kumar** | `4NI24IS233` | |
| **Mohit S** | `4NI24IS108` | |
| **Arun Kumar S B** | `4NI24IS023` | |
