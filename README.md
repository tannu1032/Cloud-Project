# CloudWise — Service-Model & Cost Advisor

**Problem Statement 2** | Cloud Computing CIA Assessment Hackathon (Units 1, 2 & 3)

CloudWise helps teams choose the right cloud **service model** (`IaaS`, `PaaS`, or `SaaS`) and **deployment model** (`Public`, `Private`, `Hybrid`, or `Community`), compare monthly costs using the fictional **ABES Cloud** rate card (with a roll-number personal variant multiplier), and simulate **24-hour auto-scaling** to compare fixed peak provisioning against elastic scaling.

## Key Features

- **Model Advisor (`POST /api/recommend`)**: Scores `IaaS`, `PaaS`, and `SaaS`, recommends a deployment model, and maps the workload to all five NIST cloud characteristics.
- **ABES Cloud Cost Compare (`POST /api/cost-compare` & `GET /api/rate-card`)**: Itemized monthly cost breakdown in INR including compute, RAM, storage, bandwidth, managed DB/LB add-ons, and ops labor hours. Supports the student's **personal variant** using the last two digits of their roll number (`0.90x` to `1.15x`).
- **24-Hour Auto-Scaling Simulator (`POST /api/simulate-scaling`)**: Simulates hourly traffic (`00:00`–`23:00`) for 4 workload profiles (`exam-spike`, `daytime`, `steady`, `batch`), visualizes active instances and RPS on an SVG chart, and calculates cost savings vs. fixed peak provisioning and SLA breaches.
- **Preset Campus Scenarios (`GET /api/scenarios`)**: One-click loading for *ABES Exam Result Portal*, *Tech Club Event Website*, *Hospital EHR*, and *Campus Placement Analytics API*.
- **Health Endpoint (`GET /health`)**: Returns JSON service status, version, uptime, and timestamp.
- **Evaluator Login (`POST /api/auth/login`)** & **Printable Export Report** (`window.print()`).

## Architecture Diagram

```mermaid
flowchart LR
  U["User / Evaluator Browser"] --> FE["Frontend UI (HTML/CSS/JS + SVG Charts)"]
  FE -->|"REST JSON"| API["Node.js HTTP Server (server.js)"]
  API --> HEALTH["GET /health"]
  API --> ADV["Advisor Engine (/api/recommend)"]
  API --> COST["ABES Cloud Rate Card (/api/cost-compare)"]
  API --> SCALE["24h Auto-Scaling Engine (/api/simulate-scaling)"]
  API --> AUTH["Demo Auth (/api/auth/login)"]
```

## Cloud Services Used (Zero-Cost Policy)

| Layer | Service | Plan |
|---|---|---|
| Source Code & CI | GitHub | Free |
| Backend + Static Hosting | Render (`render.yaml`) or Vercel (`vercel.json`) | Free (no card required) |
| Runtime | Node.js (>= 18, zero external npm dependencies) | Free / Open Source |

## Test Login for Evaluators

- **Email:** `evaluator@abes.ac.in`
- **Password:** `CloudWise@2026`

## Run Locally

```bash
node server.js
```

Open `http://localhost:3000` in your browser. Health check is at `http://localhost:3000/health`.

## Free Deployment

- **Render**: Push this folder to a public GitHub repo, create a new **Web Service** on Render (Free tier), and Render will auto-detect `render.yaml` (`node server.js`, health check `/health`).
- **Vercel**: Import the GitHub repo in Vercel (Free tier); `vercel.json` routes all requests to `server.js`.

## Submission Checklist

- [ ] Roll number, name, and section
- [ ] Problem chosen: **Problem 2 — CloudWise**
- [ ] Deployed frontend URL & `/health` URL
- [ ] Public GitHub repository URL
- [ ] 2–3 minute demo video link
- [ ] Architecture diagram (included above)
- [ ] Test login provided (`evaluator@abes.ac.in` / `CloudWise@2026`)
- [ ] Declaration of AI tools used: *[Fill in before submitting]*
- [ ] Declaration that the work is my own: *[Fill in before submitting]*
