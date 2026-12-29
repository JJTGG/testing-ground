# Testing Ground

**Reusable infrastructure for controlled, evidence-led technology experiments.**

Testing Ground brings external technologies into defined experiments, executes them under controlled conditions, and preserves the findings. The infrastructure is reusable; individual experiments remain isolated.

[Live project](https://testing-ground-gilt.vercel.app) · [Source](https://github.com/JJTGG/testing-ground)

![Testing Ground public interface](docs/portfolio/testing-ground-public-2026-12-29.jpg)

*Actual public deployment, captured 29 December 2026. The screenshot is not a mockup.*

## Current platform

- Public experiment dashboard, experiment listing and individual run records.
- Experiment registry, reusable runner boundary and result reader in `core/`.
- Inalpha experiment with pinned revisions, managed execution, recorded results and dedicated audit workflows.
- Python runtime space for experiments that require it.

```mermaid
flowchart LR
 A[External technology] --> B[Experiment definition]
 B --> C[Controlled execution]
 C --> D[Preserved result]
 D --> E[Public run record]
```

## Evidence and limitations

The live homepage displayed one active experiment and four recorded runs at review time. The latest [sealed holdout evaluation](https://github.com/JJTGG/testing-ground/actions/runs/36326447341) **failed** at real sealed holdout evaluation; the audit artifact upload succeeded, while result preservation was skipped. This is not a successful holdout validation or a profitability claim. See the [Inalpha evidence record](experiments/inalpha/README.md) for the narrower statistical correction finding and its limits.

## Run the web interface locally

Node.js and npm are required. The repository currently has no npm lockfile.

```sh
npm install
npm run dev
npm run build
```

The web build is separate from external experiment execution. Review the experiment-specific prerequisites and workflows before running an audit.

## Repository map

| Path | Role |
| --- | --- |
| `app/` | Dashboard, experiment listing, run detail |
| `core/` | Registry, runner and result reader |
| `experiments/` | Experiment definitions and evidence |
| `.github/workflows/` | Managed experiment audits |
| `python/` | Runtime space |

- [Architecture](docs/architecture.md)
- [Experiment boundaries](experiments/README.md)
- [Inalpha execution](experiments/inalpha/execution.md)

## Principles

Test real things under real conditions; isolate experiments; preserve results and failures; prefer evidence to assumptions; add infrastructure only when needed.

## License

[MIT](LICENSE).
