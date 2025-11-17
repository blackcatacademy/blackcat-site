# BlackCat Site & Developer Portal – Roadmap

## Stage 1 – Content Scaffolding ✅
- `content/pages/` s markdown kopiemi (home, pricing, docs intro).
- CLI `bin/site preview <page>` pro rychlý náhled copy (pro AI/installer).

## Stage 2 – Next.js Implementation (planned)
- Next/Vite projekt s navázáním na `blackcat-content` + `blackcat-marketplace` feedy.

## Stage 3 – Developer Portal Integrace
- Login (auth), modul katalog, playground.

## Stage 4 – Cross-Ecosystem Automation
- Wire blackcat-site services into installer/orchestrator pipelines for push-button deployments.
- Expand contract tests covering dependencies listed in ECOSYSTEM.md.
- Publish metrics/controls so observability, security, and governance repos can reason about blackcat-site automatically.

## Stage 5 – Continuous AI Augmentation
- Ship AI-ready manifests/tutorials enabling GPT installers to compose blackcat-site stacks autonomously.
- Add self-healing + policy feedback loops leveraging blackcat-agent, blackcat-governance, and marketplace signals.
- Feed anonymized adoption data to blackcat-usage and reward contributors via blackcat-payout.

