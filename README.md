# Download Enterprise React Free AI Web Templates

Free, production-shaped React templates for AI dashboards, ops consoles, and admin workspaces. **57** folders — **56** are self-contained Vite apps (install, run, restyle independently). `ai-security-operations-center` is still a README stub.

Maintained by [Poluru Labs](https://polurus.com). Source: [github.com/poluru-labs/enterprise-react-free-ai-web-templates](https://github.com/poluru-labs/enterprise-react-free-ai-web-templates).

## Showcase templates

| Template | Product | What it covers | Brand | Local demo |
| --- | --- | --- | --- | --- |
| [Agent monitoring](ai-agent-monitoring-dashboard/README.md) | AgentPulse | Fleet ops, incidents, traces, guardrails, and cost | `#003161` | [localhost:5173/agent-monitoring/overview](http://localhost:5173/agent-monitoring/overview) |
| [Computer vision](ai-computer-vision-dashboard/README.md) | Sightline | Cameras, models, detections, and quality | `#0F766E` | [localhost:5173/computer-vision/overview](http://localhost:5173/computer-vision/overview) |
| [Content moderation](ai-content-moderation-dashboard/README.md) | ReviewBay | Queue, policies, appeals, and automation | `#7C3AED` | [localhost:5173/content-moderation/overview](http://localhost:5173/content-moderation/overview) |
| [Data pipeline](ai-data-pipeline-dashboard/README.md) | Conduit | Ingestion, transformations, quality, and lineage | `#D45060` | [localhost:5192/data-pipeline/overview](http://localhost:5192/data-pipeline/overview) |
| [Marketing command](ai-marketing-command-center/README.md) | Marquee | Campaigns, audiences, content, and automation | `#3E0F8D` | [localhost:5193/marketing/overview](http://localhost:5193/marketing/overview) |
| [Document RAG](ai-document-rag-dashboard/README.md) | Contextly | Ingestion, retrieval, citations, and evals | `#0F766E` | [localhost:5173/document-rag/overview](http://localhost:5173/document-rag/overview) |
| [Governance](ai-governance-compliance-dashboard/README.md) | Charter | Inventories, risk, policies, and approvals | `#B0CDE6` | [localhost:5191/governance/overview](http://localhost:5191/governance/overview) |
| [LLM ops](ai-llm-ops-dashboard/README.md) | Poluru LLM Ops | Traces, playground, evals, and cost | `#4338CA` | [localhost:5185/llm-ops/overview](http://localhost:5185/llm-ops/overview) |
| [ML training](ai-ml-training-dashboard/README.md) | Kiln | Training runs, datasets, and GPU clusters | `#DE3E3E` | [localhost:5184/ml-training/overview](http://localhost:5184/ml-training/overview) |
| [Model evaluation](ai-model-evaluation-dashboard/README.md) | Prism | Eval suites, leaderboards, and human review | `#FF8383` | [localhost:5186](http://localhost:5186) |
| [Prompt management](ai-prompt-management-dashboard/README.md) | Prompt Bureau | Library, versions, evals, and releases | `#162E93` | [localhost:5187/prompt-management/overview](http://localhost:5187/prompt-management/overview) |
| [SaaS admin](ai-saas-admin-dashboard/README.md) | Nexus | Tenants, billing, flags, and audit | `#059669` | [localhost:5188/saas-admin/overview](http://localhost:5188/saas-admin/overview) |
| [Support helpdesk](ai-support-helpdesk-dashboard/README.md) | Relay | Inbox, SLA, macros, and copilot drafts | `#EA580C` | [localhost:5189](http://localhost:5189) |
| [Synthetic data studio](ai-synthetic-data-studio/README.md) | Poluru Synth Studio | Synthetic datasets, differential privacy, quality and TSTR evals | `#05339C` | [localhost:5194/synthetic-data/overview](http://localhost:5194/synthetic-data/overview) |
| [Enterprise dashboard](enterprise-dashboard/README.md) | Poluru DC | Facilities, power, capacity, and tickets | `#30AFFF` | [localhost:5173](http://localhost:5173) |

AgentPulse, Sightline, ReviewBay, Contextly, and Poluru DC use Vite’s default port **5173**. Start those one at a time, or pass `--port` when you run `npm run dev`. Marquee uses **5193**. Prism uses hash routes (`#/overview`).

## Desk demos (dedicated ports)

Light Bootstrap desk UIs (Roboto + Lato). Each folder sets `server.port` in `vite.config.js`.

| Folder | Product | Brand | Dev port |
| --- | --- | --- | ---: |
| [ai-accessibility-auditor](ai-accessibility-auditor/) | AuditDesk | `#C70039` | 5207 |
| [ai-algorithmic-fairness-auditor](ai-algorithmic-fairness-auditor/) | ParityDesk | `#04536C` | 5208 |
| [ai-assistive-learning-platform](ai-assistive-learning-platform/) | LearnDesk | `#F45905` | 5209 |
| [ai-citation-verification-console](ai-citation-verification-console/) | CiteDesk | `#185ADB` | 5210 |
| [ai-data-provenance-explorer](ai-data-provenance-explorer/) | ProvDesk | `#2391FF` | 5211 |
| [ai-dataset-quality-inspector](ai-dataset-quality-inspector/) | QualDesk | `#640D5F` | 5212 |
| [ai-disaster-resource-coordinator](ai-disaster-resource-coordinator/) | ReliefDesk | `#8C56D4` | 5213 |
| [ai-inference-benchmarking-lab](ai-inference-benchmarking-lab/) | BenchDesk | `#170C79` | 5214 |
| [ai-open-source-maintainer-workspace](ai-open-source-maintainer-workspace/) | MaintDesk | `#F5824A` | 5215 |
| [ai-privacy-preserving-analytics](ai-privacy-preserving-analytics/) | PrivDesk | `#fab95b` | 5216 |
| [ai-rag-retrieval-quality-analyzer](ai-rag-retrieval-quality-analyzer/) | RqDesk | `#6B3F69` | 5217 |
| [ai-research-reproducibility-workbench](ai-research-reproducibility-workbench/) | ReproDesk | `#4E1F6E` | 5218 |
| [ai-scientific-literature-mapper](ai-scientific-literature-mapper/) | LitDesk | `#118AB2` | 5219 |

## All template folders (57)

| Folder | Product / title | Dev port | Status |
| --- | --- | ---: | --- |
| `ai-accessibility-auditor` | AuditDesk | 5207 | App |
| `ai-agent-builder` | Agent Builder | 5173 | App |
| `ai-agent-builder-studio` | Agent Builder Studio | 5189 | App |
| `ai-agent-monitoring-dashboard` | AgentPulse | 5173 | App |
| `ai-algorithmic-fairness-auditor` | ParityDesk | 5208 | App |
| `ai-api-gateway-dashboard` | API Gateway (starter shell) | 5189 | App |
| `ai-assistive-learning-platform` | LearnDesk | 5209 | App |
| `ai-brand-identity-studio` | Brand Identity Studio | 5173 | App |
| `ai-chart-builder` | Chart Builder | 5173 | App |
| `ai-chat-workspace` | Chat Workspace | 5173 | App |
| `ai-citation-verification-console` | CiteDesk | 5210 | App |
| `ai-code-review-assistant` | Code Review Assistant | 5173 | App |
| `ai-computer-vision-dashboard` | Sightline | 5173 | App |
| `ai-content-moderation-dashboard` | ReviewBay | 5173 | App |
| `ai-data-pipeline-dashboard` | Conduit | 5192 | App |
| `ai-data-provenance-explorer` | ProvDesk | 5211 | App |
| `ai-dataset-quality-inspector` | QualDesk | 5212 | App |
| `ai-disaster-resource-coordinator` | ReliefDesk | 5213 | App |
| `ai-document-assistant` | DocDesk | 5173 | App |
| `ai-document-processing-dashboard` | Pagewise | 5194 | App |
| `ai-document-rag-dashboard` | Contextly | 5173 | App |
| `ai-edge-inference-dashboard` | CareLine | 5195 | App |
| `ai-energy-optimization-dashboard` | GridPulse | 5196 | App |
| `ai-experimentation-platform` | VariantLab | 5197 | App |
| `ai-financial-risk-dashboard` | RiskPulse | 5198 | App |
| `ai-forecasting-planning-dashboard` | PlanPulse | 5199 | App |
| `ai-governance-compliance-dashboard` | Charter | 5191 | App |
| `ai-healthcare-operations-dashboard` | ClinicPulse | 5200 | App |
| `ai-human-in-the-loop-workspace` | ReviewLoop | 5201 | App |
| `ai-inference-benchmarking-lab` | BenchDesk | 5214 | App |
| `ai-knowledge-base` | KbDesk | 5173 | App |
| `ai-knowledge-base-dashboard` | KnowPulse | 5202 | App |
| `ai-legal-contract-intelligence-dashboard` | ContractPulse | 5203 | App |
| `ai-llm-ops-dashboard` | Poluru LLM Ops | 5185 | App |
| `ai-marketing-command-center` | Marquee | 5193 | App |
| `ai-marketing-intelligence-dashboard` | MarkSight | 5189 | App |
| `ai-ml-training-dashboard` | Kiln | 5184 | App |
| `ai-model-evaluation-dashboard` | Prism | 5186 | App |
| `ai-open-source-maintainer-workspace` | MaintDesk | 5215 | App |
| `ai-personalization-dashboard` | PersonaDesk | 5200 | App |
| `ai-privacy-preserving-analytics` | PrivDesk | 5216 | App |
| `ai-prompt-management-dashboard` | Prompt Bureau | 5187 | App |
| `ai-rag-retrieval-quality-analyzer` | RqDesk | 5217 | App |
| `ai-recommendation-engine-dashboard` | Rankline | 5189 | App |
| `ai-research-reproducibility-workbench` | ReproDesk | 5218 | App |
| `ai-robotics-fleet-dashboard` | FleetPulse | 5204 | App |
| `ai-saas-admin-dashboard` | Nexus | 5188 | App |
| `ai-scientific-literature-mapper` | LitDesk | 5219 | App |
| `ai-search-analytics-dashboard` | Search Analytics (starter shell) | 5189 | App |
| `ai-security-operations-center` | Security Operations | — | README stub only |
| `ai-semantic-search` | SearchDesk | 5173 | App |
| `ai-supply-chain-control-tower` | ChainPulse | 5205 | App |
| `ai-support-helpdesk-dashboard` | Relay | 5189 | App |
| `ai-synthetic-data-studio` | Poluru Synth Studio | 5194 | App |
| `ai-translation-operations-dashboard` | LocalePulse | 5206 | App |
| `ai-voice-operations-dashboard` | Voice Operations | 5173 | App (minimal shell) |
| `enterprise-dashboard` | Poluru DC | 5173 | App |

Ports come from each template’s `vite.config.js` where set; otherwise Vite defaults to **5173**. `ai-document-processing-dashboard` and `ai-synthetic-data-studio` both use **5194** — run one at a time. Several apps also default to **5189**.

Browse source for any template:

`https://github.com/poluru-labs/enterprise-react-free-ai-web-templates/tree/main/<folder-name>`

## Getting started

Requires Node.js 20+ (Node 18 works on several of the older templates).

```bash
git clone https://github.com/poluru-labs/enterprise-react-free-ai-web-templates.git
cd enterprise-react-free-ai-web-templates/ai-agent-monitoring-dashboard
npm install
npm run dev
```

Replace the folder name with any template from the tables. Open that app’s local demo URL. Production build:

```bash
npm run build
```

Each template has its own `package.json`, so dependencies and scripts stay scoped to that app.

| Script | Description |
| --- | --- |
| `npm run dev` | Vite development server |
| `npm test` | Vitest unit tests (where the template includes them) |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build |

## Stack

Most templates share:

- React 18 + React Router 6 (Poluru DC uses React 19, Router 7, and TypeScript)
- Vite
- Bootstrap 5 + Bootstrap Icons (Poluru DC uses SCSS instead of Bootstrap; desk demos use Roboto + Lato)
- [`@poluru-labs/enterprise-design-system-react`](https://www.npmjs.com/package/@poluru-labs/enterprise-design-system-react)
- Vitest + Testing Library + jsdom

Copy and mock data live in each app’s `src/data/`. Layout and brand color live in `src` CSS/SCSS and the header/shell components.

Typical layout:

```text
src/
  App.jsx (or App.tsx)
  main.jsx
  components/layout/     header, sidebar, shell
  components/widgets/    page header, stat cards, tables
  components/charts/     SVG sparklines and charts
  data/                  JSON fixtures
  pages/ or views/
  test/setup.js
```

## License

MIT © 2026 [Subrahmanyam Poluru](https://polurus.com) / Poluru Labs
