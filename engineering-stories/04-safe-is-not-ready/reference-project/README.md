# R4 Reference Project

The executable source for SAFE Is Not Ready is maintained in the shared [Spacecraft Recovery Evidence PoC](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc). This guide preserves the precise source and evidence identities without copying the implementation into a second repository.

## Reproduction

Use Linux or WSL with Python 3.12, Git, CMake, Ninja, a C compiler, curl, unzip and access to public GitHub and Python package sources. See the [pinned reader guide](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/b091f25a233ce2ecb750a8dd7b7f8820bf755e56/experiments/g1/reader/README.md) for all environment details.

```bash
git clone https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc.git
cd spacecraft-recovery-evidence-poc
git checkout --detach b091f25a233ce2ecb750a8dd7b7f8820bf755e56
./experiments/g1/run.sh
```

The underlying reader preparation and live experiment passed locally on December 3, 2026. Console replay and presentation tests passed separately; the full public CLI live path from a fresh checkout remains to be verified. No new run or acceptance is claimed here.

For exact replay of a complete retained work root, use `./experiments/g1/run.sh --replay /absolute/path/to/work-root`. The [public review evidence subset](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/evidence/g1-cplus-ad7a0ff089f4) is intended for inspection and cannot serve as an exact replay directory: original guard receipt bytes are not included. Verify its provided checksums without rewriting evidence.

- Source: [b091f25](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/b091f25a233ce2ecb750a8dd7b7f8820bf755e56)
- Original evidence: [8766d25](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/evidence/g1-cplus-ad7a0ff089f4)
- Joint review: [PR #6](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6)
- [Technical Deep Dive](../../../docs/engineering-stories/r4-safe-is-not-ready/technical-deep-dive.md)

The original A/B/C observations are retained offline; the new live C+ experiment creates a separate execution identity. No flight qualification, spacecraft-wide readiness or SAFE-exit authority is implied.
