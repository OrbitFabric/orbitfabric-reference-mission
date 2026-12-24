# R4 Reference Project

The executable source for SAFE Is Not Ready is maintained in the shared [Spacecraft Recovery Evidence PoC](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc). This guide preserves the precise source and evidence identities without copying the implementation into a second repository.

## Reproduction

Use Linux or WSL with Python 3.12, Git, CMake, Ninja, a C compiler, curl, unzip and access to public GitHub and Python package sources. See the [pinned reader guide](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/reader/README.md) for all environment details.

```bash
git clone https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc.git
cd spacecraft-recovery-evidence-poc
git checkout --detach 358955540ccc86d1dee8d16fd62acba1a5a26dcf
./experiments/g1/run.sh
```

The 9 December 2026 run `g1-cplus-db3c1d041d16` passed locally through the full public CLI from a clean checkout of `c6d2522aa2719059832de76224caabb9a9fbfd47`, followed by read-only replay. OpenSVF v1.4.0 was used with the same OpenOBSW v0.20 Release binary, released adapter v0.1.2 and frozen policy. The consolidated commit above preserves the tested implementation and is reachable from PoC main through merged PR #6. Final maintainer source-level and editorial review approved publication on 24 December 2026; an independent execution of the complete C+ rerun is not claimed.

For exact replay of a complete retained work root, use `./experiments/g1/run.sh --replay /absolute/path/to/work-root`. The [public review evidence subset](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16) is intended for inspection and cannot serve as an exact replay directory: original guard receipt bytes are not included. Verify its provided checksums without rewriting evidence.

- Source: [3589555](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf)
- Current evidence: [3589555](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16)
- Original 3 December evidence: [8766d25](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/evidence/g1-cplus-ad7a0ff089f4)
- Joint review: [PR #6](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6)
- [Technical Deep Dive](../../../docs/engineering-stories/r4-safe-is-not-ready/technical-deep-dive.md)

The original A/B/C observations are retained offline; the new live C+ experiment creates a separate execution identity. No flight qualification, spacecraft-wide readiness or SAFE-exit authority is implied.
