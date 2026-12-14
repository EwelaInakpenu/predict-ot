# PREDICT-OT

### Cyber-Resilience Intelligence for Operational Technology

[![Status](https://img.shields.io/badge/status-research%20prototype-blue)](#project-status) [![React](https://img.shields.io/badge/React-19-61DAFB)](#technology-stack) [![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6)](#technology-stack) [![Vite](https://img.shields.io/badge/Vite-6-646CFF)](#getting-started)

**Assess exposure. Forecast disruption. Optimize recovery readiness. Govern decisions. Rehearse and learn.**

PREDICT-OT is a browser-based research and decision-support framework for operational technology (OT) cyber-resilience across critical infrastructure sectors. It connects asset and service evidence, transparent risk scoring, scenario-based recovery forecasting, constrained resource allocation, human approval, simulated recovery exercises and evidence reporting in one integrated workspace.

The framework is intended to support researchers, infrastructure planners, cybersecurity specialists and recovery teams in exploring how preparedness decisions could reduce service disruption and strengthen continuity. Its emphasis is on the consequences of disruption for essential services, not merely the existence of a vulnerability.

> **Safety and scope:** PREDICT-OT is a research prototype, not a live OT security or control product. It does not connect to industrial equipment, scan networks, execute remediation, configure controllers or restore services. All seeded data are synthetic. Risk scores are prioritization indices, not calibrated attack probabilities. Forecasts are assumption-based estimates, not validated predictions of real incident outcomes.

![PREDICT-OT Command Center](docs/screenshots/03-command-center.png)

## Contents

- [Project status](#project-status)
- [Research motivation and objectives](#research-motivation-and-objectives)
- [Framework architecture](#framework-architecture)
- [Application modules](#application-modules)
- [Getting started](#getting-started)
- [User workflow](#user-workflow)
- [Guided simulation](#guided-simulation)
- [Mathematical methodology](#mathematical-methodology)
- [Data and evidence sources](#data-and-evidence-sources)
- [Data exchange and persistence](#data-exchange-and-persistence)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Testing and research validation](#testing-and-research-validation)
- [Security and limitations](#security-and-limitations)
- [Documentation](#documentation)
- [Development roadmap](#development-roadmap)
- [Collaboration and contributions](#collaboration-and-contributions)
- [Citation and licensing](#citation-and-licensing)

## Project status

The V2 React application implements an integrated, local research workflow. The standalone HTML file is an earlier demonstration build. Use the React application for the most complete experience.

| Capability | Current implementation |
|---|---|
| Asset and critical service registration | Implemented; manual input and asset CSV import |
| Exposure and risk prioritization | Implemented; configurable, versioned weighted index |
| Service dependency exploration | Implemented; asset-to-service relationships, not cascading simulation |
| Disruption forecasting | Implemented; deterministic scenario equations and assumption-based bands |
| Recovery resource optimization | Implemented; exact subset selection or greedy fallback |
| Human decision and audit | Implemented; local demonstration records |
| Recovery playbooks and exercise outcomes | Implemented; synthetic rehearsal workflow |
| Validation and reporting | Implemented; synthetic forecast-to-exercise error and exports |
| Guided simulation | Implemented in React source |
| Advisory Copilot | Implemented as offline, rule-based explanations |
| Public intelligence connectors | Registered source metadata only; not connected |
| External AI inference | Not implemented in current workflow; Groq is not called |
| Live monitoring, production authentication and OT deployment | Not implemented |

### Demonstration inventory

The default workspace contains **12 synthetic assets**, **6 critical services**, **6 sector categories**, **4 disruption scenarios**, **8 candidate preparation actions**, and **6 public evidence-source registrations**. The application provides **14 workspace modules** and a **12-step guided simulation**. The repository includes **12 unit test cases** across two test files. These counts describe the supplied source, not measured field performance.

## Research motivation and objectives

OT systems support electricity, drinking water, transportation, industrial production, emergency communications and healthcare continuity. Cyber-resilience planning therefore requires a connection between technical exposure, critical service dependencies, recovery objectives and the resources available to prepare for disruption.

PREDICT-OT explores a transparent method for linking these decision stages rather than treating vulnerability assessment, recovery planning and exercise evaluation as unrelated tasks.

| # | Document | File |
|---|----------|------|
| 0 | Complete pack (all documents in one PDF) | [`docs/pdf/00_PREDICT-OT_Complete_Documentation_Pack.pdf`](docs/pdf/00_PREDICT-OT_Complete_Documentation_Pack.pdf) |
| 1 | Core Framework Document: problem, architecture and methodology, implementation, use cases, inputs and outputs, limitations, impact | [`docs/pdf/01_PREDICT-OT_Core_Framework_Document.pdf`](docs/pdf/01_PREDICT-OT_Core_Framework_Document.pdf) |
| 2 | Technical & Process Flow Diagrams, each with a step-by-step reading guide | [`docs/pdf/02_PREDICT-OT_Technical_and_Process_Flow_Diagrams.pdf`](docs/pdf/02_PREDICT-OT_Technical_and_Process_Flow_Diagrams.pdf) |
| 3 | Methodology White Paper | [`docs/pdf/03_PREDICT-OT_Methodology_White_Paper.pdf`](docs/pdf/03_PREDICT-OT_Methodology_White_Paper.pdf) |
| 4 | README & User Guide (illustrated) | [`docs/pdf/04_PREDICT-OT_README_User_Guide.pdf`](docs/pdf/04_PREDICT-OT_README_User_Guide.pdf) |
| 5 | Screenshot Atlas | [`docs/pdf/05_PREDICT-OT_Screenshot_Atlas.pdf`](docs/pdf/05_PREDICT-OT_Screenshot_Atlas.pdf) |
| – | Raw screenshots (PNG) | [`docs/screenshots/`](docs/screenshots/) |

## What it does

| Framework phase | Station | Module(s) | Output |
|---|---|---|---|
| ASSESS / MODEL | 01 Assess | Asset & Service Registry, Data & Sources | Asset and service register with RTO/RPO |
| | 02 Model | Exposure & Risk Studio | Priority index 0–100 and tier (versioned model) |
| PREDICT | 03 Predict | Scenario Laboratory, Disruption Forecasting | Recovery hours, uncertainty band, impact, RTO verdict |
| PRIORITISE & OPTIMISE | 04 Fit | Recovery Optimization | Best portfolio of safe actions within budget and team-hours |
| DELIVER | 05 Approve | Governance & Audit | Human decision with a mandatory rationale |
| | 06 Rehearse | Recovery Playbooks, Exercise & Outcomes, Validation Laboratory, Reports | Exercise result, MAE/RMSE, report, exports |

The **Advisory Copilot** explains the stored results offline; it sends nothing to an external AI provider.

## Run simulation

Click **Run simulation** (top bar or Command Center) to watch one scenario travel the whole system live. It forecasts, optimises, submits for review, builds and works the playbook, rehearses, validates, reports and explains, opening each page as it goes. A console shows every station, live values and results, with pause, next-step, speed (0.5–4×) and stop controls.

- **Human gate:** by default the run stops at Governance & Audit and waits for *your* approve/reject decision, which is recorded under your name. If you turn the gate off, the simulation approves on its own and the audit trail records it as `Simulation · <name>`.
- **Safe to try:** the workspace is snapshotted first. At the end choose **Keep results**, **Discard & restore workspace** or **Run again**.

![Run simulation at the human gate](docs/screenshots/23-simulation-human-gate.png)

Code: `src/store/simulation.ts` (runner) and `src/components/Simulation.tsx` (setup dialog and console).

## Quick start

**No installation:** open `PREDICT-OT_V2_Interactive_Platform.html` in a modern browser.

**From source** (Node.js 20+):

```bash
npm install
npm run dev        # open the printed URL (usually http://localhost:5173)
npm test           # 12 unit tests (Vitest)
npm run build      # type-check, then build a static site in dist/
npm run preview    # serve the built site
```

Data is saved in **this browser's local storage** (`predict-ot.workspace.v1`, `predict-ot.session.v1`). Use **Backup** in the footer to export the workspace as JSON.

## The workflow in ten steps (demonstration data)

1. **Sign in** with your name, organisation and role (Research analyst, Sector planner, Recovery reviewer or Exercise lead).
2. **Command Center:** review the KPIs (12 assets, average priority 73/100, 9 high-priority assets).
3. **Exposure & Risk Studio:** keep the default weights (0.30 / 0.45 / 0.25) or save a new model version.
4. **Scenario Laboratory:** SC-100 “Substation communications interruption” is active.
5. **Disruption Forecasting:** *Run predictive scenario* gives **6.4 h** (band 5.2–7.6) against a **4 h** RTO, so a breach.
6. **Recovery Optimization:** budget **90** ($k) and **35** team-hours, then *Calculate optimal portfolio* picks AC-02, AC-04, AC-05 and AC-08 ($86k, 34 h, benefit 93). Then *Submit portfolio for human review*.
7. **Governance & Audit:** *Approve*, write a rationale, then *Record decision*.
8. **Recovery Playbooks:** *+ Create playbook from approval*, then tick all four tasks.
9. *Record synthetic exercise outcome* gives **5.8 h** against 4 h, still a breach.
10. **Validation Laboratory** shows MAE 0.60 h. **Reports & Evidence** lets you *Generate report*, then export the report, the audit CSV and a backup.

See the full [User Guide](docs/pdf/04_PREDICT-OT_README_User_Guide.pdf) for every module, field and message.

### Research objectives

1. Establish a structured representation of OT assets, critical services and recovery objectives.
2. Develop a reproducible exposure, criticality and restoration-difficulty prioritization index.
3. Estimate recovery duration and service impact under documented disruption assumptions.
4. Prioritize safe preparedness actions under financial and staffing constraints.
5. Preserve human oversight through explicit approval or rejection and documented rationale.
6. Record synthetic rehearsal outcomes and quantify differences from modeled recovery.
7. Support independent technical evaluation through versioned methods, reports and exportable evidence.

### Intended research contribution

The research contribution under investigation is the integration of risk-informed recovery forecasting, constrained preparedness optimization, governed decision workflows and outcome assessment. The mathematical components are deliberately interpretable. Their combination provides a foundation for repeatable experiments, sensitivity studies and controlled comparisons against conventional planning practices.

Novelty relative to existing literature, real-world recovery improvement, economic benefits and cross-sector generalizability remain subjects for independent research rather than established findings.

## Framework architecture

The documented framework follows four phases and six conceptual stations:

| Phase | Station | Output |
|---|---|---|
| ASSESS / MODEL | 01 Assess | Asset and service register, RTO and RPO |
| ASSESS / MODEL | 02 Model | Versioned priority index and risk tier |
| PREDICT | 03 Predict | Recovery estimate, assumption band, service impact and RTO verdict |
| PRIORITISE & OPTIMISE | 04 Fit | Feasible preparedness portfolio |
| DELIVER | 05 Approve | Human decision and rationale |
| DELIVER | 06 Rehearse | Playbook, synthetic outcome, error measures and evidence |

```mermaid
flowchart TD
    A[Manual input / Synthetic seed / Asset CSV] --> B[Asset and Service Registry]
    B --> C[Exposure and Risk Studio]
    B --> D[Dependency Explorer]
    C --> E[Scenario Laboratory]
    E --> F[Disruption Forecasting]
    F --> G[Recovery Optimization]
    G --> H{Human review}
    H -->|Reject| G
    H -->|Approve| I[Recovery Playbooks]
    I --> J[Synthetic Exercise and Outcomes]
    J --> K[Validation Laboratory]
    K --> L[Reports and Evidence]
    L -. research refinement .-> C
    F --> M[Offline Advisory Copilot]
    G --> M
    C --> N[Local Workspace and Audit Records]
    H --> N
    J --> N
    L --> N
```

The application is a client-side React single-page application using hash-based navigation. Domain functions compute results; Zustand stores manage workspace changes, session metadata, simulation state and audit records. The browser renders and persists the workspace. There is no application backend, external inference service or database server required.

## Application modules

| Module | Primary function |
|---|---|
| Command Center | Workspace KPIs, sector priorities and research workflow overview |
| Data & Sources | Registered evidence sources and connection status |
| Asset & Service Registry | Manage asset/service records and import or export asset data |
| Exposure & Risk Studio | Configure scoring weights, uncertainty and model versions |
| Dependency Explorer | Inspect relationships between essential services and registered assets |
| Disruption Forecasting | Compute recovery estimates, RTO gaps and modeled impact |
| Scenario Laboratory | Define and activate single-asset disruption scenarios |
| Recovery Optimization | Select candidate preparation actions within budget and staffing limits |
| Recovery Playbooks | Translate approved portfolios into simulated task checklists |
| Exercise & Outcomes | Record synthetic rehearsal results against recovery objectives |
| Validation Laboratory | Compare forecast and simulated outcomes with MAE and RMSE |
| Governance & Audit | Submit portfolios, record decisions and inspect audit history |
| Reports & Evidence | Generate research reports and export evidence records |
| Groq Advisory Copilot | Explain local workspace results through offline keyword-based logic; no Groq inference |

### Illustrative application views

| Risk assessment | Recovery optimization |
|---|---|
| ![Risk Studio](docs/screenshots/06-risk-studio.png) | ![Recovery Optimization](docs/screenshots/10-optimization.png) |
| **Disruption forecasting** | **Validation laboratory** |
| ![Forecast](docs/screenshots/09-forecast.png) | ![Validation](docs/screenshots/16-validation.png) |

## Getting started

### Prerequisites

- A modern browser supporting JavaScript, local storage and `structuredClone`.
- Node.js 22.12+ recommended for the supplied Vite/plugin dependency set; Node.js 20.19+ is an alternative.
- npm and the supplied `package-lock.json`.
- No API keys or external databases are required for the offline prototype.

### Option A: Standalone demonstration

Open `PREDICT-OT_V2_Interactive_Platform.html` directly in a modern browser. This older build does not contain the current guided simulation runner; use Option B for the latest repository features. Browser handling of local storage for local files can vary.

### Option B: Run from source

Download or clone this repository, then enter its root directory:

```bash
npm ci
npm run dev
```

Open `http://localhost:5179`. The supplied `vite.config.ts` fixes the development port at **5179** and enables strict port behavior. If that port is already occupied, stop the other process or deliberately select another port with `npm run dev -- --port 5180`.

### Build, preview and test

```bash
npm test          # Execute Vitest unit tests
npm run build     # TypeScript checking followed by Vite production build
npm run preview   # Preview the generated dist/ directory locally
```

A successful build produces static assets under `dist/`. Serve that directory using a static web host for a public demonstration. Configure the Vite base path if hosting under a repository subpath. The preview server is for local verification, not production hosting. Publishing a build does not make the local sign-in an authentication system.

## User workflow

1. Open the landing page and enter the workspace through the sign-in screen. Provide a demonstration name, organization and role.
2. Choose the seeded research workspace or begin with a blank workspace. A blank workspace retains the reference model, action catalog and source registrations.
3. Review sector and asset summaries in Command Center.
4. Register assets and services, or import a synthetic or appropriately de-identified asset CSV.
5. Inspect risk weights in Exposure & Risk Studio. Saving the model creates a new version.
6. Activate or create a scenario in Scenario Laboratory and run the forecast.
7. In Recovery Optimization, set the available budget (thousands of dollars) and team-hours, calculate the portfolio and submit it for review.
8. Approve or reject the portfolio in Governance & Audit, providing a rationale. A rejected portfolio should be reconsidered rather than executed.
9. Create a playbook from an approved portfolio, complete simulated tasks and record a synthetic exercise outcome.
10. Review error statistics, generate a research report and export the relevant records.

The supported demonstration role labels are Research analyst, Sector planner, Recovery reviewer and Exercise lead. These labels identify the local analyst session; they do not enforce enterprise permissions or separation of duties.

### Reproducible default scenario

The following expected values are derived from the bundled seed, existing README and unit test assertions. They are not newly executed test results or observations from a real substation.

| Input or output | Default demonstration |
|---|---|
| Scenario | SC-100: Substation communications interruption |
| Asset priority index | 84 / 100 |
| Scenario score | 82 / 100 |
| Modeled recovery duration | 6.4 hours |
| Assumption-based band | 5.2–7.6 hours |
| Service recovery-time objective (RTO) | 4 hours |
| Forecast RTO status | Breach |
| Portfolio budget and staff limit | $90,000 and 35 team-hours |
| Selected action IDs | AC-02, AC-04, AC-05, AC-08 |
| Selected cost and staff hours | $86,000 and 34 hours |
| Illustrative benefit index | 93 |
| Synthetic exercise recovery | 5.8 hours |
| Exercise RTO status | Still exceeds the 4-hour objective |
| Single-exercise MAE / RMSE | Approximately 0.60 hours each |

The modeled exercise is derived from the forecast and action count, so its difference from the forecast does not constitute independent validation of predictive accuracy.

## Guided simulation

The current React application includes a guided runner that uses the same workspace actions as the manual workflow. Select **Run simulation** in the top bar or Command Center. Configure the scenario and simulation options, then follow the console as it moves through the workspace.

The runner reads asset evidence, scores priority, activates the scenario, forecasts recovery, optimizes the portfolio, submits for review, records the decision, creates and completes a playbook, records the synthetic exercise, measures error, generates a report and explains results offline.

![Simulation at the human approval gate](docs/screenshots/23-simulation-human-gate.png)

- Playback supports pause, next-step, speed adjustment (0.5–4×) and stop.
- The human approval gate is enabled by default. Rejection stops the downstream workflow.
- If the human gate is disabled, automated simulation decisions are identified as simulation activity in the audit trail; they are not real-world authorization.
- The runner snapshots the workspace before starting. At completion, keep results, discard and restore the snapshot, or run again. Stopping a run does not automatically undo completed steps.

Implementation: `src/store/simulation.ts` and `src/components/Simulation.tsx`.

## Mathematical methodology

The equations below summarize the implemented deterministic domain functions. See `src/domain/risk.ts`, `forecast.ts`, `optimize.ts` and the methodology white paper for further detail.

### 1. Asset priority index

$$P=\operatorname{round}\left[100\left(w_E\frac{E}{5}+w_K\frac{K}{5}+w_D\frac{D}{5}\right)\right]$$

Here E is exposure, K is criticality and D is restoration difficulty (stored as `condition`). Each is rated on a 1–5 scale. The default weights are 0.30, 0.45 and 0.25, respectively; the weights are normalized to sum to one. The implementation clamps scores to 0–100 before rounding.

| Score | Tier |
|---|---|
| 80–100 | Critical |
| 65–79 | High |
| 45–64 | Elevated |
| 0–44 | Moderate |

This index ranks modeled preparedness priorities. It does not estimate the probability that an incident will occur.

### 2. Disruption scenario and recovery forecasting

For severity S, likelihood rating L, nominal disruption duration T (hours), readiness rating R and fractional uncertainty u:

$$S_c=\operatorname{round}(0.6P+0.4(100S/5))$$

$$B=\max(1,T(0.55+0.45D/3))$$

$$H=\max(1,B-R/10),\qquad [H_{low},H_{high}]=[H(1-u),H(1+u)]$$

The recovery time is compared with the linked service's RTO (not necessarily the asset's own RTO). A breach occurs when the unrounded H exceeds that RTO. Displayed hours and band limits are rounded to one decimal. The default uncertainty setting is 18%; it is an assumption rather than a statistically estimated confidence interval.

### 3. Modeled service impact

$$x=(E+L)/10,\qquad \sigma=S/5$$

$$I=\operatorname{round}\left(Q\min(1,1.5x\sigma)B\right)$$

Q is the service's demand parameter. The resulting impact is an illustrative demand-duration proxy, not a measured outage total or dollar loss. A separate scenario index is computed as round(100 × x × σ).

### 4. Recovery resource optimization

For each candidate action i, define selection variable z_i, illustrative benefit b_i, cost c_i and staff hours h_i. The solver seeks:

$$\max_{z}\sum_i b_i z_i$$

subject to

$$\sum_i c_i z_i\le C,\qquad \sum_i h_i z_i\le A,\qquad z_i\in\{0,1\}$$

C is the budget in thousands of dollars and A is the staffing-hour limit. Actions flagged unsafe are excluded. Up to 20 eligible actions, the solver enumerates subsets and selects the highest benefit, preferring the lower-cost portfolio for equal benefits. Above 20 eligible actions it uses a greedy benefit-per-cost heuristic; the fallback does not guarantee global optimality. Benefits are assumed additive and illustrative, not empirical treatment effects. The safety flag is demonstration metadata, not independent certification of an action.

### 5. Synthetic exercise and error measures

For n prepared actions and displayed forecast duration H:

$$H_{sim}=\max(0.5,\operatorname{round}_{1}(H(1-0.025n)))$$

Across m recorded exercises, the application computes:

$$MAE=\frac{1}{m}\sum_{j=1}^{m}|H_{sim,j}-H_j|$$

$$RMSE=\sqrt{\frac{1}{m}\sum_{j=1}^{m}(H_{sim,j}-H_j)^2}$$

No error statistic is returned when there are no exercises. Because the synthetic outcomes are mathematically dependent on the forecasts, these metrics only describe internal rehearsal differences. Real validation requires independent observed recovery times.

## Data and evidence sources

The following reference sources are registered in the seed. All are marked **Not connected**. The application does not retrieve, ingest or synchronize their data in this build.

| Source | Intended research relevance | Reference |
|---|---|---|
| CISA Known Exploited Vulnerabilities | Vulnerability prioritization context | [KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| NIST National Vulnerability Database | Vulnerability metadata | [NVD developer resources](https://nvd.nist.gov/developers/vulnerabilities) |
| MITRE ATT&CK for ICS | Industrial threat knowledge context | [ICS matrix](https://attack.mitre.org/matrices/ics/) |
| CISA ICS Advisories | Industrial cybersecurity advisories | [Advisories](https://www.cisa.gov/news-events/cybersecurity-advisories) |
| NOAA Weather | Environmental context | [Weather API documentation](https://www.weather.gov/documentation/services-web-api) |
| EIA Open Data | Energy-sector context | [EIA Open Data](https://www.eia.gov/opendata/) |

Source URLs are retained from the repository and have not been independently reverified. Public vulnerability records do not establish that a particular site is exposed or compromised. Seed CVE strings are illustrative identifiers and should not be interpreted as verified matches to the synthetic assets.

### Data model

| Entity | Principal fields |
|---|---|
| Asset | ID, name, sector, service, exposure, criticality, condition, site, RTO, RPO, optional CVE |
| Service | Name, sector, criticality, demand, RTO, linked assets |
| Scenario | Asset, severity, likelihood, duration, readiness, budget, owner, status |
| Risk model | Three weights, uncertainty percentage, version |
| Forecast | Scenario, model version, scores, duration, band, impact, RTO verdict |
| Portfolio | Selected action IDs, cost, hours, benefit, solver, status |
| Review / playbook | Decision, rationale, scenario, linked portfolio and simulated tasks |
| Exercise | Forecast duration, synthetic duration, RTO, outcome, mode |
| Evidence records | Reports, audit events, source metadata, local advisory exchanges |

RTO means recovery time objective; RPO means recovery point objective. RPO is recorded as asset metadata, not separately optimized by the current forecast model.

## Data exchange and persistence

### Asset CSV format

```csv
id,name,sector,service,criticality,exposure,condition,site,rto,rpo,cve
OT-701,Reservoir level RTU,Water & Wastewater,Drinking water supply,4,3,3,East Basin,4,1,
```

All columns except `cve` are required. Exposure, criticality and condition must be numeric values in the range 1–5; RTO and RPO must be finite nonnegative values for CSV import. The parser requires nonempty IDs, names and service names. Existing or repeated asset IDs are skipped on import. Invalid parsed rows reject the file before insertion. New service names are attached automatically with default demand of 100 and the asset's initial criticality and RTO; review these defaults before interpreting results.

### Browser storage and exports

| Item | Location or format |
|---|---|
| Workspace | `predict-ot.workspace.v1` in local storage |
| Session | `predict-ot.session.v1` in local storage |
| Asset template / registry export | CSV |
| Audit trail | CSV (`predict-ot-audit.csv`) |
| Workspace backup | JSON (`predict-ot-workspace-backup.json`) |
| Latest generated report | TXT (`PREDICT-OT-<report-id>.txt`) |

The application stores data in the current browser and origin. It does not offer multiuser synchronization. Clearing site data can remove the workspace; sign-out removes session metadata but does not erase the workspace. Export backups before resetting or switching workspace data. The store contains a restore function, but the current interface does not expose arbitrary JSON backup import. Simulation snapshot restoration is a separate feature.

No REST API or server endpoints are supplied. The integration surface consists of TypeScript domain functions and local Zustand store actions.

## Technology stack

| Component | Technology |
|---|---|
| UI | React 19.2, React DOM |
| Language | TypeScript 5.9 |
| Development and build | Vite 6.4, React Vite plugin |
| State management | Zustand 5 |
| Routing | Browser hash navigation |
| Storage | Browser local storage |
| Testing | Vitest 3.2 |
| Documentation | HTML, CSS, JavaScript diagrams, optional headless Chrome tooling |
| Advisory intelligence | Local deterministic keyword matching and response templates |

Versions are based on `package.json` dependency ranges. Use the lockfile for reproducible installations.

## Repository structure

```text
.
├── README.md
├── PREDICT-OT_V2_Interactive_Platform.html  # Earlier standalone demonstration
├── index.html                           # React application entry
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
├── src/
│   ├── App.tsx, main.tsx, nav.ts         # Application and navigation
│   ├── nav.test.ts                     # Navigation tests
│   ├── components/                    # Shell, UI, simulation and tour
│   ├── pages/                         # Public pages and 14 modules
│   ├── domain/                        # Models, optimization, data and tests
│   │   ├── risk.ts
│   │   ├── forecast.ts
│   │   ├── optimize.ts
│   │   ├── copilot.ts
│   │   ├── csv.ts, report.ts
│   │   ├── seed.ts, types.ts, workspace.ts
│   │   └── engines.test.ts
│   ├── store/                         # Workspace, session, simulation, UI
│   └── lib/                           # Formatting and file exchange
└── docs/
    ├── pdf/                           # Documentation pack
    ├── screenshots/                   # 25 application screenshots
    └── source/                        # HTML, diagrams, CSS and build script
```

## Testing and research validation

Run `npm test` to execute the existing unit test suite. The nine domain tests and three navigation tests cover weighted scoring, normalization, seeded forecasting, missing service handling, synthetic exercise errors, constrained portfolio selection, unsafe action exclusion, CSV/report behavior, offline explanations and route parsing.

The supplied tests are evidence of defined software expectations, not evidence that they passed in this documentation review. Neither the build nor test suite was executed for this README.

### Proposed independent evaluation protocol

| Research dimension | Suggested evaluation |
|---|---|
| Software correctness | Execute unit tests, browser integration tests and end-to-end workflow checks |
| Priority index validity | Compare scores with independent expert rankings; test sensitivity to weight choices |
| Forecast accuracy | Use authorized historical recovery observations, temporal holdout and MAE/RMSE comparisons against baselines |
| Uncertainty quality | Estimate empirical interval coverage and recalibrate assumptions |
| Optimization performance | Compare feasibility, objective values and runtime against exhaustive or mathematical-programming baselines |
| Human governance | Evaluate clarity of explanations, approval traceability and rejection handling |
| Practical relevance | Conduct structured tabletop studies with qualified OT professionals |
| Economic implications | Estimate avoided service disruptions and costs using independently supported observations and counterfactuals |

For reproducibility, preserve model versions, input records, scenario assumptions, solver settings, test outputs and de-identified exercise results. Separate synthetic examples from empirical validation datasets. Do not use the existing simulated exercises as independent ground truth.

## Security and limitations

PREDICT-OT is intended for research, education and controlled tabletop evaluation. It is not a substitute for authorized engineering judgment, incident response procedures, safety management or validated recovery plans.

- The application never operates industrial equipment. Human approval is a simulated planning decision, not an authorization to act on a live system.
- Sign-in collects local identity labels; it does not verify users or enforce role-based access. Audit records are editable through browser storage and capped at 200 events.
- Do not enter real critical-infrastructure configurations, credentials, sensitive site details or restricted incident data into a public demonstration.
- The models have uncalibrated weights and coefficients. Scenarios are single-asset; the dependency explorer does not model cascading failures.
- The action catalog uses illustrative benefits and a simplified deterministic exercise rule. It does not establish causal recovery improvement.
- The Advisory Copilot is offline and rule-based despite its Groq label. There is no trained ML model or external LLM inference in the present workflow.
- Registered public sources are not connected. There is no live threat monitoring, site vulnerability verification or external API data pipeline.
- Local storage is not an encrypted enterprise database, and the current prototype has no production multiuser isolation or tamper-evident audit infrastructure.
- The standalone HTML is older than the React build; arbitrary JSON backup restore is not exposed in the current UI.

The framework documentation discusses NIST CSF 2.0, NIST SP 800-82 and IEC 62443 as relevant context. This does not establish compliance, certification or formal conformance with any standard.

## Documentation

The repository includes a comprehensive documentation pack. All links below are relative to the repository root.

| Document | File |
|---|---|
| Complete documentation pack | [Combined PDF](docs/pdf/00_PREDICT-OT_Complete_Documentation_Pack.pdf) |
| Core framework document | [Framework PDF](docs/pdf/01_PREDICT-OT_Core_Framework_Document.pdf) |
| Technical and process flow diagrams | [Diagrams PDF](docs/pdf/02_PREDICT-OT_Technical_and_Process_Flow_Diagrams.pdf) |
| Methodology white paper | [Methodology PDF](docs/pdf/03_PREDICT-OT_Methodology_White_Paper.pdf) |
| Illustrated README and user guide | [User guide PDF](docs/pdf/04_PREDICT-OT_README_User_Guide.pdf) |
| Screenshot atlas | [Screenshots PDF](docs/pdf/05_PREDICT-OT_Screenshot_Atlas.pdf) |
| Raw application screenshots | [PNG directory](docs/screenshots/) |

### Rebuild documentation (optional)

The documentation generator uses headless Chrome and `playwright-core`. These tools are separate from the core application dependencies. Install Chrome or Chromium and provide its executable path if necessary. Install `pdfunite` if the combined PDF pack is required.

```bash
npm install -D playwright-core
node docs/source/build.mjs
```

The script accepts `CHROME_PATH` (default `/usr/bin/google-chrome`) and `PLAYWRIGHT_CORE` to select an existing Playwright Core installation. The optional package installation may change the dependency manifest and lockfile; review those changes before committing them.

## Development roadmap

The following milestones are proposed future work, not completed releases or committed delivery dates.

| Phase | Proposed work |
|---|---|
| 1. Reproducible demonstration | Run builds and tests; document input assumptions and resolve workflow issues |
| 2. Independent assessment | Obtain qualified OT, cybersecurity and operations-research reviews |
| 3. Evidence integration | Build and validate authorized public data connectors with provenance tracking |
| 4. Model validation | Calibrate recovery estimates against independent observations; study sensitivity and uncertainty |
| 5. Controlled institutional pilots | Conduct non-operational tabletop evaluations with documented consent and safety boundaries |
| 6. Deployment readiness | Evaluate secure authentication, authorization, storage, audit integrity and organizational governance before considering broader use |

## Collaboration and contributions

PREDICT-OT welcomes constructive technical feedback and research engagement from OT cybersecurity researchers, critical-infrastructure organizations, resilience planners, operations-research specialists, universities, sector associations and authorized exercise teams.

Potential collaboration areas include independent methodology reviews, reproducibility studies, model calibration, recovery planning evaluation, anonymized case studies and controlled pilot assessments. Institutional interest and adoption must be documented independently; publication of the repository does not establish deployment or endorsement.

To contribute, subject to the repository owner's permissions and licensing terms:

1. Review the methodology and limitations before proposing changes.
2. Open a GitHub issue describing the problem, relevant module and reproducible behavior using synthetic data.
3. For code changes, propose a focused branch or pull request with tests and documentation.
4. Keep confidential data, live asset details and credentials out of issues, commits and screenshots.
5. Send sensitive vulnerability reports privately to the repository maintainer rather than posting exploitable details publicly. A dedicated security contact has not yet been supplied.

For independent assessments, reviewers are encouraged to distinguish direct observations, methodological concerns, suggested improvements and any interest in further collaboration. Do not describe a trial or feedback submission as institutional adoption unless actual utilization is documented.

## Citation and licensing

Suggested citation template (replace placeholders before publication):

```bibtex
@software{predict_ot,
  author = {AUTHOR NAME},
  title = {{PREDICT-OT}: Cyber-Resilience Intelligence for Operational Technology},
  year = {2026},
  version = {V2 research prototype},
  url = {REPOSITORY URL},
  note = {Browser-based research prototype; synthetic demonstration data}
}
```

### License

No explicit LICENSE file was present in the supplied repository. No open-source license is asserted by this README. The copyright holder should select and publish appropriate licensing terms before inviting redistribution or reuse. Third-party dependencies remain subject to their respective licenses.

### Maintainer and contact

- **Research lead / maintainer:** [Add name and affiliation]
- **Official website:** [Add verified project URL]
- **Contact email:** [Add official project email]
- **Repository:** [Add public GitHub URL]

---

**PREDICT-OT | Research intelligence for safer, more resilient essential services.**

*Research demonstration only. All real-world OT interventions require independent validation, applicable safety procedures and authorization by qualified operators.*




# PREDICT-OT: Cyber-Resilience Intelligence for Operational Technology

PREDICT-OT is a browser-based research workspace that takes operational-technology (OT) resilience from **asset evidence** to a **recovery forecast**, then to an **optimised, human-approved recovery plan**, and finally to a **rehearsal whose error is measured**. Every step is recorded in an audit trail.

> **Safety:** PREDICT-OT never connects to industrial equipment. It cannot scan, configure, patch, isolate or restore anything. The demonstration data is synthetic, and scores are prioritisation indices, not probabilities.

![Command Center](docs/screenshots/03-command-center.png)

## Documentation pack

