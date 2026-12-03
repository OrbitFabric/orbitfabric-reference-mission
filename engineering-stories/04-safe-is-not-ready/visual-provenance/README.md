# R4 visual provenance

The article uses six approved visual assets: an editorial cover and five figures. Numbering follows reading order.

| Asset | Source and method |
| --- | --- |
| `r4-cover.jpg` | Generated editorial illustration, resized to the R3 cover format (1200 x 630 JPEG); not a photograph of the demonstrator. |
| Figure 1 | Original ownership diagram derived from the architecture and native integration sources at the pinned PoC revision. |
| Figure 2 | AI-assisted editorial reconstruction of the original Studio capture below and declared G1 model information. It is not an unmodified Studio runtime capture; the graph retains all five nodes and four Core-owned relationships. |
| Figure 3 | Deterministic vector chart of the original A/B/C fixtures. Omitted C reports are not plotted as measurements. |
| Figure 4 | Deterministic vector timeline from the original C+ parsed capture and admitted observation views. |
| Figure 5 | Actual recorded CLI replay, arranged into two columns, with palette adapted and personal paths redacted. No simulator executed during this replay. |

Studio source baseline: `39033d071e770e7f3d77b6e08c812ef60c36c236`; Core 1.3.0, model `safe_thermal_evidence_demo` v0.1.0. The [original Context Map capture](figure-2-studio-original.webp) preserves the actual runtime UI. Figure 2's additional telemetry metadata comes from the same validated mission model and the [original telemetry Inspector capture](figure-2-telemetry-inspector-original.webp). The graph is a declaration view, not an observed FDIR transition.

CLI source: user-recorded December 3, 2026 replay of `g1-cplus-ad7a0ff089f4`, recorder exit 0. [Accessible transcript](figure-5-cli-replay.txt) preserves console text, with ANSI styling and recorder metadata removed, personal paths redacted and decorative rule lengths reduced. The Service 20 report is associated by parameter ID within the isolated single-request interval; it does not carry the full TC identity. The Service 1 acceptance and completion reports are correlated with that identity.

The experimental inputs are pinned in the [PoC source and evidence](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1). The original capture and assessments are not modified by the editorial process. `SHA256SUMS` records the bytes of the article images and the supporting visual records, not independent evidence authenticity.
