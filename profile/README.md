<p align="center">
  <img src="https://raw.githubusercontent.com/Jev-Engineering/.github/main/profile/assets/banner.jpg" alt="Dark banner in violet and cyan: one glowing node fans out into five parallel lanes, each ending in a different geometric shape, with the middle lane illuminated as the chosen answer" width="100%">
</p>

<h1 align="center">Jev-Engineering</h1>

<p align="center"><b>Open research and tooling around JEV: structured decisions instead of free text.</b></p>

JEV is a model that answers small structured questions (for example, which of five known actions fits a situation) instead of generating free text.

## What we do

We build open tooling around that idea: finding where a decision point in a codebase might benefit, compiling typed decision questions, and researching parallel typed decisions and calibration.

## Repositories

| Repository | Summary | License |
| --- | --- | --- |
| [`jev-integration-evaluator`](https://github.com/Jev-Engineering/jev-integration-evaluator) | Scan a codebase for decision points where JEV might help, offline and read-only, and test them with evidence | MIT |
| [`TypeWright`](https://github.com/Jev-Engineering/TypeWright) | Declare a decision, compile typed Jev questions, measure them, and ship a JSON program | MIT |
| [`layev`](https://github.com/Jev-Engineering/layev) | Open research implementation of parallel typed decisions and calibration inspired by Kev and Laya | Apache-2.0 |
| [`jraphyte`](https://github.com/Jev-Engineering/jraphyte) | TRACE-GC evidence-bound graph synthesis, GraphRAG, and first-page research validation | MIT |
| [`cookbook`](https://github.com/Jev-Engineering/cookbook) | Sixty notebook recipes for typed decisions with Jev: Choice, Noul and Score patterns from a first classification to closed-loop control | MIT |
| [`TypeCheck`](https://github.com/Jev-Engineering/TypeCheck) | Opt-in text and image moderation for Discord, powered by Jev, with reusable moderation packs. Formerly Jev Image Guard | MIT |
| [`jev-learning-lab`](https://github.com/Jev-Engineering/jev-learning-lab) | Self-contained Jupyter course on building auditable agents with JEV; 42 lessons and offline fixtures | MIT |
| [`paper-package`](https://github.com/Jev-Engineering/paper-package) | Jev research manuscript, evidence, and reproducible paper package | AGPL-3.0 |
| [`jev-sentinel`](https://github.com/Jev-Engineering/jev-sentinel) | Multi-harness installer and security evaluator that keeps agent authorization with the host; reference implementation | MIT |

## Limits

- `layev` is a research candidate, not a validated Jev replacement. Its CPU fixture tests pass; native Qwen/CUDA checks and Jev-relative quality are still open.
- `jraphyte` is a reference implementation with explicit deployment gates, not a qualified production service. Its demo uses fabricated observations and no provider.
- `jev-integration-evaluator` is read-only and offline by default.
- `TypeWright` is alpha: its no-key demo and core tests pass, but no live provider study has been completed and no measured accuracy gain is claimed.
- Live provider results are not claimed here; each README states what was and was not exercised.

<p align="center">
<a href="https://github.com/Jev-Engineering/.github/blob/main/CONTRIBUTING.md">Contributing</a> · <a href="https://github.com/Jev-Engineering/.github/blob/main/SUPPORT.md">Support</a> · <a href="https://github.com/Jev-Engineering/.github/blob/main/SECURITY.md">Security</a> · Steward: CompleteTech LLC
</p>
