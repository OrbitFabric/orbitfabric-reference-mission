# Technical Deep Dive: SAFE Is Not Ready

*Source identity, native observations, assessment and evidential boundaries*

This companion to [SAFE Is Not Ready](index.md) provides the technical basis of the article. The five figures are kept in the main narrative; this document supplies the corresponding source identities, data representations, admission rules and limits. It distinguishes the historical A/B/C captures from the original 3 December C+ execution and the 9 December 2026 rerun on OpenSVF v1.4.0. Unless otherwise stated, C+ evidence below refers to the latter. All claims concern the selected host software-in-the-loop (host-SIL) configuration. Gonçalo's maintainer source-level and editorial review concluded with approval for publication on 24 December 2026; an independent end-to-end rerun of the 9 December C+ campaign is not claimed.

## 1. Source and execution baseline

The primary review source is [PoC PR #6](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6). The [3 December evidence](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/evidence/g1-cplus-ad7a0ff089f4) and its [documentation-aligned reader revision](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/b091f25a233ce2ecb750a8dd7b7f8820bf755e56) are preserved unchanged. The 9 December C+ rerun was executed from a clean checkout of [`c6d2522`](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/c6d2522aa2719059832de76224caabb9a9fbfd47), tree `5bcca4f1e0416dbe194bcbc91c33fd012e7c94de`. The [consolidated review commit `3589555`](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf) adds the [new evidence subset](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16) and aligns the guides; it does not modify the executed implementation. Reproduction instructions use this consolidated commit. The original evidence index contains a pre-publication source identifier (`57533c085998bd82e32d133e467c302780511743`) that is not resolvable through the published repository. This historical metadata and the original evidence remain unmodified.

| Component | Exact revision or identity | Responsibility |
| --- | --- | --- |
| [OpenOBSW v0.20](https://github.com/lipofefeyt/openobsw/tree/a4c56715cbf57e34d7812b71a4d5f32cf9285b18) | `a4c56715cbf57e34d7812b71a4d5f32cf9285b18` | Executable host onboard behaviour and native SRDB |
| [OpenSVF v1.4.0](https://github.com/lipofefeyt/opensvf/tree/2379d071fd54e00a84397151f94fddbedb50d3a5) | `2379d071fd54e00a84397151f94fddbedb50d3a5` | Thermal stimulus, native TC submission and parsed TM acquisition, including TC-sync accounting |
| [OrbitFabric Core producer](https://github.com/OrbitFabric/orbitfabric/tree/d0206f11d31922581a05b96ee76d05bf7b0d6870) | 1.3.0, `d0206f11d31922581a05b96ee76d05bf7b0d6870` | Validated G1 mission contract and Integration Input Set |
| [OrbitFabric Core adapter host](https://github.com/OrbitFabric/orbitfabric/tree/4377d6656c62aa1dc19a7ed81d2de872b6b22ccd) | 1.2.0, `4377d6656c62aa1dc19a7ed81d2de872b6b22ccd` | Managed installation and guarded adapter execution context |
| [OrbitFabric Core Catalog host](https://github.com/OrbitFabric/orbitfabric/tree/8037759580f251714b3d0ddd9b5ed7058e161d3c) | 1.4.0, `8037759580f251714b3d0ddd9b5ed7058e161d3c` | Published adapter acquisition |
| [Official adapter v0.1.2](https://github.com/OrbitFabric/orbitfabric-openobsw-opensvf-adapter/releases/tag/v0.1.2) | `d6d9cdac7c8e9f37fee8336668b4c49b50e45151` | Existing native target binding |
| [Adapter Catalog](https://github.com/OrbitFabric/orbitfabric-adapter-catalog/tree/40fd0ada2019d5eb4a23985b2264708ec676ae91) | `40fd0ada2019d5eb4a23985b2264708ec676ae91` | Release resolution |
| Experimental evaluator | v0.4, frozen in PoC | Four bounded assessment predicates and aggregate verdict |

The separate Core revisions serve distinct roles; a matching product version alone is not sufficient to substitute another source or runtime. The published adapter is acquired as a release wheel rather than rebuilt from the repository. The 9 December receipt excerpts record the wheel SHA-256 `020149135c96bc0eb063095dd128d7378cb301b8e1bc7fee81ef76a4af5c0695` and release descriptor SHA-256 `254d2a7dbc85178f8e6c64da113bf2a5c14f5a96bea1234f72a26a8b3754a7af`.

Versioned documentation: [OpenOBSW v0.20](https://openobsw.readthedocs.io/en/v0.20/) and [OpenSVF v1.4.0](https://opensvf.readthedocs.io/en/v1.4.0/). The original 3 December run used OpenSVF v1.3.0 (`9bf3f3a29696f695a6406080ad4436cb4a5154fc`); the frozen A/B/C inputs retain their original identities.

The native binary is `obsw_sim`, built with CMake Release, Ninja, `OBSW_BUILD_SIM=ON`, `OBSW_BUILD_TESTS=OFF`, GCC 13.3.0 on Ubuntu 24.04 / WSL2 x86_64. The final run's [build record](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/r0-build-record.json) records:

```text
obsw_sim SHA-256:
4672bdc9473d6097b6a7dfba4085992b4013b6e99b84f4f1e97c628ef662ba7b
```

Gonçalo Dessin das Graças, creator and maintainer of OpenOBSW and OpenSVF, independently rebuilt the historical pinned simulator with GCC 13.3.0 and obtained the same Release hash; a Debug build differs. The final local build record matches this identity. This is a binary equality result, not a claim of a universal reproducible build across arbitrary platforms or independent reproduction of the final campaign.

## 2. Mission model and adapter-owned binding

See [Figure 1](index.md#2-three-projects-complementary-engineering-responsibilities) for the ownership boundaries and [Figure 2](index.md#3-connecting-mission-semantics-to-existing-flight-software) for the declared thermal fault. The latter is an AI-assisted editorial illustration in the updated Studio visual style, not a runtime screenshot or runtime result. The Mission Model and native binding below remain the authoritative sources.

The [nine-file G1 Mission Model](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/mission) has identity `safe_thermal_evidence_demo`, model version `0.1.0`, and represents a synthetic 3U technology demonstrator. Its only subsystem is `obc`. It declares the modes NOMINAL and SAFE, one thermal fault, two telemetry entities and two events. The command and packet collections are intentionally empty. Native setup and observation TCs are host-SIL experiment actions, not generated mission commands.

The declaration `obc.thermal_high_fault` observes `obc.temperature_raw > 1250`, emits `obc.thermal_hard_limit`, and specifies SAFE as the fault recovery target with no automatic commands. NOMINAL is the declared initial experimental condition, not a claim about the native boot state.

The official adapter's `existing_target_bindings` operation uses an explicit profile and the Core Integration Input Set. The consolidated guarded execution resolves four existing targets, with no new identifier allocation. For the 9 December rerun, the PoC-local profile v0.2.1 changes only the OpenSVF source pin and profile version. Its comparator uses the unchanged released host guard and the original sealed oracle v2; all four binding semantics are unchanged. The delta is specific to this experiment, not a new supported adapter product qualification. The historical PoC-local binding is retained for regression, not used as a parallel operational integration.

| Core domain and ID | Native target | Observation representation |
| --- | --- | --- |
| `telemetry:obc.temperature_raw` | `obc_temperature`, parameter `0x0001` | TM(3,25), HK SID 1, signed int16 BE at application-data offset 1; slope 0.1, offset -40 °C |
| `telemetry:obc.mode` | `obc_mode`, parameter `0x4001` | TM(3,25), HK SID 3, uint8 at offset 1; SAFE=1, NOMINAL=2 |
| `events:obc.thermal_hard_limit` | `temperature_hard_limit`, event `0x0051` | TM(5,4), float32 BE auxiliary value; SAFE-triggering event |
| `events:obc.safe_entry` | `safe_mode_entry`, event `0x0002` | TM(5,4), no auxiliary fields |

The adapter preserves native representation and provenance separately from mission declarations. For example, the model's declared severity for `obc.safe_entry` is `info`, while the native binding records HIGH and TM(5,4). The experiment identifies the actual native observation without claiming that the two severity vocabularies are identical. Threshold, type, unit conversion and mode encoding checks prevent accidental semantic drift. The declared fault uses strict `>`; the frozen clearance policy conservatively treats a retained value `>= 1250` as a violation. These are distinct predicates. The nominal and injected test values do not exercise equality at the boundary.

The retained Integration Result has kind `orbitfabric.integration_result`, result version `0.2-candidate`, operation `existing_target_bindings`, and producer outcome `succeeded`. Its coverage describes the four read-only existing-target associations. It does not describe spacecraft recovery coverage or readiness. Numeric native IDs and representation details come from the binding artifact, not from inference over mapping target names.

```text
Core Integration Input Set SHA-256:
578f6f8a0d390ac77d4d318ebc8343dab2487d565dde15af1ed395fcc7a5439b

Existing-target binding SHA-256:
84c1606521896ee74c846739354fe9c4c5d7bc6baa6b39bdc628f0a9a947495e
```

Source: [Integration Result](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/attempts/g1/integration_result.json) and [binding artifact](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/attempts/g1/existing_target_bindings.json). See also the [adapter product README](https://github.com/OrbitFabric/orbitfabric-openobsw-opensvf-adapter/tree/d6d9cdac7c8e9f37fee8336668b4c49b50e45151), which distinguishes binding from additive projection and verification projection.

## 3. What is observed, and by whom

| Record or fact | Producer / owner | What it establishes |
| --- | --- | --- |
| Mission declaration and structured input | OrbitFabric Core | Declared semantics, not runtime execution |
| Mapping and representation artifact | Adapter | Explicit native target associations, not health |
| Temperature and validity port writes | OpenSVF simulator-side ParameterStore, recorded by PoC | Stimulus-side behaviour, not a wire capture |
| Native PUS reports | Executing OpenOBSW host binary | Emitted onboard observations, as acquired by OpenSVF |
| Parsed TM records and LinkHealth | OpenSVF interfaces, retained by PoC | Observed packets and reported acquisition health within interface scope |
| Retained first and second observation views | PoC | Explicit subsets with source indices and original time identity |
| Verdict and criteria | Frozen PoC evaluator | Bounded conclusions for admitted inputs |
| Read-only request and supplemental controls | PoC runner / reader | A new observation action and source/view checks |
| Permission to resume spacecraft operations | Not exercised | No authorization follows from any PoC output |

The TM listener records packet index, phase, simulated acquisition time, OBT, APID, sequence count, service, subservice and application-data bytes in hexadecimal. This is parsed-TM evidence, not raw transport frames. `ThermalHarness` and selected helpers are reused from the pinned upstream test fixture; their private fixture access and host PID are intentional PoC dependencies, not public API guarantees or onboard evidence.

For the pinned 0.1 s timestep, HK1 and HK3 are emitted every ten sensor frames. HK3 begins with a mode byte and a four-byte onboard-time payload (the full set contains seven parameters); the evaluator checks the relation to the packet header OBT and nearby time anchors. Host-sim OBT advances using sensor-frame time deltas, so this is not independent time-source validation. The listener's simulated timestamp records the tick of acquisition, which cannot be assumed equivalent to generation time on an asynchronous target.

## 4. Frozen assessment policy

The executable [evaluator v0.4](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/g1_offline_evaluator_v0_4.py) remains unchanged. Each observation view is admitted before assessment. Admission checks source integrity and view fidelity as applicable, packet and timeline shape, and bounded time correlation; malformed input is rejected rather than translated into a recovery verdict. The admitted envelope is evaluated in a separate subprocess without case labels, withheld source observations or intervention history.

The four policy predicates are:

| Criterion | Supported condition | Violation / unknown |
| --- | --- | --- |
| `safe_entry` | One hard-limit event, one SAFE-entry event and final fault-phase HK3 SAFE | Otherwise UNKNOWN |
| `thermal_clearance` | Sufficient HK1 coverage, healthy reported capture and all retained values below 1250 | A value at/above 1250 is VIOLATED; otherwise insufficient support is UNKNOWN |
| `safe_mode_observation` | Sufficient HK3 coverage, healthy reported capture and all retained values SAFE | Non-SAFE HK3 or event `0x0005` is VIOLATED; otherwise insufficient support is UNKNOWN |
| `capture_coverage` | Both HK windows covered and required reported link indicators healthy | Otherwise UNKNOWN |

The policy requires at least five samples per five-second interval per HK set, with gaps between the interval endpoints and successive observations bounded by 1.2 s. The frozen health predicate checks reported dropped TM, sensor-frame desynchronisation, undecoded HK and absence of simulator exit status. The new C+ acquisition admission additionally requires the explicit integer TC-sync counter to be zero. The frozen policy itself is unchanged. These checks are bounded to the pinned implementation and do not assert transport completeness.

Aggregation is deterministic: any VIOLATED criterion yields `NOT_ADMISSIBLE`; all SATISFIED yields `ADMISSIBLE`; the remaining cases yield `INDETERMINATE`. The broader proposed requirement families RC-01 through RC-05 in [G1 issue #4](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/issues/4) are not all established by those four predicates. In particular RC-03 (no recurrence) remains partial, RC-04 (other relevant subsystem health) is not demonstrated, and RC-05 is bounded by the available parsed-TM provenance and observation coverage.

The enhanced C+ runner adds separate controls for continuous parsed S5 observation, including events `0x0004` (STANDBY entry) and `0x0005` (NOMINAL entry), and for S3 continuity and stimulus writes. These do not modify the original evaluator or create new recovery verdicts.

## 5. Historical A/B/C controlled contrast

[Figure 3 in the Engineering Story](index.md#5-three-cases-two-underlying-behaviours) plots the discrete retained HK1 reports; the omissions are marked as unavailable observations, not measured values.

The [historical fixture verdicts](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/fixtures/g1-offline-verdicts-v0_4.json) record 70 parsed packets for A, 70 for B and 67 for C. C is exactly A with HK1 source packet indices 54, 60 and 66 omitted; no other packet is changed. The original source is used for admission, not passed to C's assessor to recover omitted information.

| Criterion | A | B | C |
| --- | --- | --- | --- |
| SAFE entry | SATISFIED | SATISFIED | SATISFIED |
| Thermal clearance | SATISFIED | VIOLATED | UNKNOWN |
| SAFE mode observation | SATISFIED | SATISFIED | SATISFIED |
| Capture coverage | SATISFIED | SATISFIED | UNKNOWN |
| Verdict | ADMISSIBLE | NOT_ADMISSIBLE | INDETERMINATE |

Reported zero source drops remain possible in C because the omissions are post-capture. The result demonstrates incomplete retained evidence rather than simulated physical packet loss. A/B/C remain historical offline inputs; they are not newly executed campaigns of adapter v0.1.2. C+ is a separate new execution.

## 6. Enhanced C+ host-SIL run

[Figure 4 in the Engineering Story](index.md#7-c-turning-insufficient-evidence-into-a-new-observation) illustrates the two assessment windows and isolated request interval. The source and admitted views remain distinct.

Run ID: `g1-cplus-db3c1d041d16`, 9 December 2026. Recorded simulator PID: `289697`, one initialization and one teardown. The PoC checks that the same process remains active, the source prefix remains unchanged and the second acquisition begins after the first assessment and intervening request. Simulation does not advance during the first assessment; the PID is host evidence, not a spacecraft process identifier.

| Simulated time | Native or PoC action |
| --- | --- |
| Setup | Establish the experimental NOMINAL state and OBT, then configure the S12 monitor at 1.5 s. The recorded setup establishes NOMINAL from the native startup state; this is not a recovery action in response to the C+ fault. |
| 3.5 s | Inject synthetic stuck thermal raw value 1300 (90 °C). |
| 5.0 s | Clear fault stimulus to nominal 650 (25 °C). |
| 5.0-10.0 s | Acquire 50 ticks, retain 2/5 HK1 and 5/5 HK3 in the first assessed view. |
| 10.0 s | Evaluate first view; derive additional observation request from UNKNOWN criteria. |
| 10.0-11.0 s | Submit read-only TC(20,3) for adapter-resolved temperature parameter, and retain responses. |
| 11.0-16.0 s | Acquire 50 additional ticks; assess a new passive window with only fresh post-clearance HK. |

The first retained view excludes exactly three eligible HK1 packets from its complete source. The second view reuses original pre-clearance fault-entry evidence and only the new second-window HK. Neither the first-window HK nor the intervening request packets are used to satisfy the second window's passive coverage requirement. Both excluded intervals remain in the full capture. A separate PoC control examines the entire parsed S5 stream from clearance to the end of the run.

### 6.1 Native request and response correlation

The active request is `TC(20,3)` for parameter `0x0001`, TC sequence count 3, TC APID `0x010` and TC packet ID `0x1810` (6160 decimal). It is permitted in SAFE on the pinned OpenOBSW implementation. No post-fault recovery or state-changing TC is requested.

| Source packet index | Native reply | Correlation basis |
| --- | --- | --- |
| 70 | TM(1,1), acceptance | Full TC identity including sequence |
| 71 | TM(20,2), parameter report, held value 650 | Exact parameter ID in isolated single-request interval |
| 72 | TM(1,7), completion | Full TC identity including sequence |

TM(20,2) and HK1 read the same held parameter slot on this host simulator. The query adds command-path and liveness evidence, not a new independent sensor measurement. The runner also checks increments in sent, accepted and completed TC counters and absence of additional rejections. This proves the bounded read-only exchange, not total transport completeness. Its purpose is to establish a native observation action before fresh passive acquisition, not to substitute one query for five missing HK reports.

### 6.2 Sequence and event evidence

All housekeeping TM(3,25) in this host configuration share one S3 counter context, even though several independent service counters exist under APID `0x103`. Continuity is assessed only within that context on OpenOBSW v0.20. From v0.21 the TM store assigns one packet sequence count across all TM on the APID, in downlink order; a refused packet consumes a count, exposing a gap. For that version the continuity check must span all TM on APID `0x103`. The PUS message type counter (bytes 9-10, modulus `1 << 16`) can provide a secondary S3-only view; it counts per service context, not per service. The host simulator uses two S5 contexts, so the counter is not a general S5 continuity check. The current experiment does not migrate OpenOBSW.

| View or source | S3 counts | Observed result |
| --- | --- | --- |
| First passive source | 30-60 | 31 contiguous observed reports |
| First retained view | 30-60 | 28 observed; missing 45, 51, 57 |
| Second fresh view | 67-97 | 31 contiguous observed reports |
| Complete post-clear source | 30-97 | 68 contiguous observed reports |

Counts 61-66 belong to the intervening interval and are not an omission in the second assessment. Interior gaps identify discontinuity but not its cause. No boundary completeness, unseen full wrap/reset absence or all-service continuity is inferred. The checker distinguishes ambiguous transitions from identified missing counts.

No parsed S5 events were observed in the full post-clearance stream. The runner separately checks for contradictory thermal or mode-exit events across both windows and the request interval. The frozen assessor's per-window outcome is not extended to a stronger whole-history verdict.

### 6.3 Stimulus and reported link health

The temperature and validity ports (`dhs.obc_thermal.temperature_raw`, `dhs.obc_thermal.status`) are recorded through ParameterStore subscriptions. On the pinned fixture there are two writes per port per tick (tick-start and tick-end mirror). Thus 160 simulated ticks produce 640 writes, rather than 640 independent sensor samples. The post-clearance 110 ticks are checked for nominal temperature and valid status. These are simulator-side writes, not independently captured sensor frames.

The final LinkHealth reports 110 received and parsed TM, zero TM drops, zero recorded sensor-frame desynchronisations, zero undecoded HK, four sent / accepted / completed TCs and no simulator exit status during assessment. OpenSVF v1.3.0 did not count missed TC sync bytes at all; its `desyncs` counted sensor-frame synchronisation losses. [OpenSVF PR #219](https://github.com/lipofefeyt/opensvf/pull/219), identified during review of this PoC, merged on 27 November 2026 and was included in v1.4.0 on 29 November. The 3 December execution was pinned to v1.3.0. The 9 December rerun uses v1.4.0 and extends PoC-side `check_link_counters` without modifying the frozen evaluator. A missing, non-integer or nonzero `tc_syncs_missed` rejects the run. The actual cumulative checkpoint values are:

| Checkpoint | Parsed TM | Completed TC | `tc_syncs_missed` |
| --- | --- | --- | --- |
| First assessment | 70 | 3 | 0 |
| Before isolated request | 70 | 3 | 0 |
| After isolated request | 79 | 4 | 0 |
| Second assessment | 110 | 4 | 0 |

All four checkpoints report healthy link status, zero TM drops, zero sensor-frame desyncs and zero undecoded HK. The explicit counter check and correlated responses strengthen the acquisition evidence but do not constitute authenticated raw-wire custody.

### 6.4 Final assessments

| Predicate | First, 5-10 s | Second, 11-16 s |
| --- | --- | --- |
| `safe_entry` | SATISFIED | SATISFIED |
| `thermal_clearance` | UNKNOWN | SATISFIED |
| `safe_mode_observation` | SATISFIED | SATISFIED |
| `capture_coverage` | UNKNOWN | SATISFIED |
| Verdict | INDETERMINATE | ADMISSIBLE |

The second interval begins 6 s after clearance. The first result is retained unchanged. A separate reader decodes observations using the adapter's representation artifact and compares them with the original frozen verdicts and observed fields; it does not introduce another assessment policy.

Primary sources: [full parsed capture](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/final-run/g1-cplus-full-capture.json), [assessments](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/final-run/g1-cplus-assessments.json), [run report](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/final-run/G1_CPLUS_REPORT.md) and [adapter-driven decoded observations](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/final-run/adapter-observation/R105_ADAPTER_DECODED_REPORT.md).

## 7. Maintainer review and adopted design constraints

The native implementation reviews from Gonçalo are preserved in [OpenOBSW review](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6#issuecomment-7228513287), [OpenSVF review](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6#issuecomment-7228174753) and [sync follow-up](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6#issuecomment-7228597839). The review identified held-value semantics, bounded S3 counters, timing limits, mode-exit events, the active query and the need to preserve continuous post-clear S5 observations. Those concerns are addressed in the enhanced PoC controls or explicitly retained as limitations. The [8 December review](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6#issuecomment-7533055620) confirmed the substance of the results and requested the OpenSVF v1.4.0 rerun, which preserves the OpenOBSW v0.20 Release binary and the S3 continuity domain. The test helpers remain pinned fixture dependencies, not public API.

Two proposed alternatives were not incorporated into the frozen policy. A naturally early first assessment was suggested instead of controlled HK1 omission; this experiment retains deliberate omission to isolate evidence availability at the fixed policy window. The HK2 cumulative SAFE-entry count was suggested to bound re-entry through a wider interval; it remains supplementary historical evidence and is not a mandatory verdict criterion. It would not by itself establish absence of thermal recurrence.

A general producer-owned Evidence Bundle v0.1 remains a design question in [G1 issue #2](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/issues/2). No standardised or jointly approved evidence interface, reusable spacecraft recovery controller, or production verification policy is claimed by this Story. The telemetry capture scope is tracked in [issue #3](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/issues/3).

## 8. Reproduction and retained material

Use the exact [consolidated PoC source](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf) and the [operational reader guide](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/reader/README.md), rather than the historical 26 November instructions. Prerequisites include Linux/WSL, Python 3.12, Git, CMake, Ninja, C compiler, curl, unzip and access to public GitHub and Python package sources.

```bash
git clone https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc.git
cd spacecraft-recovery-evidence-poc
git checkout --detach 358955540ccc86d1dee8d16fd62acba1a5a26dcf
```

The user-facing entry point is shown in [Figure 5 of the Engineering Story](index.md#10-from-experiment-to-reproducible-reference-project), which reproduces the captured replay output rather than a new live execution. The command for a new run is:

```bash
./experiments/g1/run.sh
# More detailed execution output:
./experiments/g1/run.sh --verbose
```

The full public CLI passed locally on 9 December from a clean checkout of the executed source commit above, followed by a read-only replay. The consolidated source retains that implementation. The lower-level reader workflow remains available:

```bash
export G1_WORK_ROOT=/absolute/new/g1-runtime
bash experiments/g1/reader/reproduce.sh --offline
bash experiments/g1/reader/reproduce.sh --prepare
bash experiments/g1/reader/reproduce.sh --live
```

Select a new writable runtime directory outside the experiment checkout. Preparation acquires the published adapter, records build/installation identities, resolves the reviewed binding and retains receipts. Live execution refuses to overwrite an existing final-run directory. A/B/C are assessed offline, not repeated as new native experiments. The new C+ run will have its own execution identity.

The [retained review evidence directory](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16) contains:

- `attempts/g1/`: original Integration Result and binding artifact;
- `final-run/`: full parsed capture, first retained and second fresh projections, assessments, adapter-decoded observations, reports and inner checksum manifests;
- `r0-build-record.json`: original build record;
- `receipt-excerpts.json`: explicitly derived review excerpts, with original receipt digests but local path fields omitted or made relative;
- `cli-live.txt`, `cli-replay.txt`, `python-dependencies.redacted.txt` and `presentation-provenance.json`: derived presentation records and dependency inventory, with local path redactions and original/derivative digest links;
- `SHA256SUMS`: shared-subset checksum manifest.

From that directory, `sha256sum -c SHA256SUMS` checks the shared subset. The review subset is **not** an executable replay directory because the original guard receipt bytes required by the CLI digest check are not included. The derived excerpts cannot substitute for the original receipts; dependent capture and assessment digests are intentionally preserved. The separate original 9 December review archive has SHA-256 `310c4f3790fa2d8269d2355403b36248f826750f30aa873db0b6c951f1c00fad`. The [3 December evidence](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/evidence/g1-cplus-ad7a0ff089f4) is preserved unchanged; its earlier sealed archive has SHA-256 `058a6af256982127fcf0542bfbc8072b9913b53d0a3a5c82dea847a8f982ebd7`. Neither public subset includes all original receipt bytes.

The 9 December offline run passed 69 tests (5 semantic delta, 6 historical C+, 51 reader and 7 console tests), plus the frozen evaluator self-test and fixture integrity checks. The local execution passed the guarded PoC binding delta, all four LinkHealth checkpoints, the original bounded verdicts, replay and evidence checksums. These are local results, not flight qualification, independent full-campaign reproduction or approval of a general Evidence Bundle. The November 26 handoff and original 3 December reproduction path remain historical records. The consolidated reader guide and 9 December evidence are the primary references for this publication baseline.

## 9. Proof boundary

The strongest defensible claim is that the selected independently owned engineering systems can preserve explicit mission-to-native identity and provide sufficient observations for a bounded thermal assessment, including a deliberate incomplete view and a later, separately supported assessment. The underlying behaviour is held constant in the A/C comparison; the C+ run demonstrates an actual read-only native exchange within one continuous host simulation.

The experiment does not establish physical RF loss, independent sensor measurement freshness from HK1, raw-wire custody or authenticity, absence of recurrence across unobserved history, flight hardware behaviour, full spacecraft health, authorization to exit SAFE, or operational readiness. The host-only cadence, timing and synchronization assumptions must not be generalized to other targets without separate verification.

The architecture preserves the ability to state exactly where a conclusion comes from and where its authority stops. That boundary is the subject of the Engineering Story.
