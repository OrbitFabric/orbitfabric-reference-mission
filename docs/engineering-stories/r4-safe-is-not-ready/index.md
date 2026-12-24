---
title: SAFE Is Not Ready
description: A host software-in-the-loop experiment with OrbitFabric, OpenOBSW and OpenSVF, examining what incomplete telemetry can and cannot establish about spacecraft recovery.
story_social_title: SAFE Is Not Ready
story_social_description: A spacecraft recovery evidence experiment with OrbitFabric, OpenOBSW and OpenSVF. The same SAFE mode can support different conclusions.
story_social_image: engineering-stories/r4-safe-is-not-ready/images/r4-cover.jpg
---

# SAFE Is Not Ready

![A CubeSat above Earth, with a deliberately discontinuous observation motif. Editorial illustration for OrbitFabric Engineering Story R4.](images/r4-cover.jpg)

*An Evidence-Centred Approach to Spacecraft Recovery*

**Abstract.** A spacecraft can enter SAFE mode, clear the anomaly that caused the transition, and still lack sufficient observable evidence to support a recovery decision. This article examines that distinction through a documented host software-in-the-loop experiment combining three complementary engineering projects: OrbitFabric, OpenOBSW and OpenSVF. A thermal fault provides the controlled stimulus; native onboard software produces the response; a separate assessor evaluates admitted telemetry against a bounded, explicitly defined policy. Three initial cases distinguish supported clearance, supported violation and insufficient evidence. A separate continuous experiment demonstrates how an indeterminate assessment can lead to a read-only observation request and a later, separately admissible assessment within the same simulator process. The experiment isolates evidence availability from underlying behaviour, and makes semantic binding and observation coverage explicit parts of the decision process. Its contribution is a bounded demonstration of how a recovery assessment can remain traceable across mission semantics, native execution and subsequent observation, without transferring operational authority to any of those layers.

## 1. The problem with knowing that a spacecraft is SAFE

In three observation records, the onboard software reports the same operational mode: SAFE.

In the first, the thermal condition that triggered the transition has cleared, and the available housekeeping telemetry supports that conclusion. In the second, the temperature remains above the configured limit. In the third, the underlying behaviour is identical to the first, but part of the evidence needed to establish clearance is deliberately withheld from the observer.

The operational mode alone cannot distinguish these situations. Neither can the mere absence of a new alarm.

That is the starting point of this investigation. SAFE is a meaningful state of the onboard software, often entered to protect the spacecraft when nominal operation is no longer appropriate. It does not, by itself, describe the health of every subsystem, establish that a previous anomaly has been resolved, or tell an operator whether normal operations should resume.

Even when an anomaly has genuinely cleared, the information available to the decision-maker may be incomplete. An operational conclusion must account for both what the system is doing and what can be established from its observations.

Fault detection, isolation and recovery (FDIR), verification and mission operations have distinct responsibilities: protect the spacecraft, establish what was exercised and observed, and decide whether a subsequent action is justified. The difficult case may be a nominal value whose age is unknown, a history whose completeness is uncertain, or an event stream in which silence cannot be distinguished from an observation gap. A fault monitor can function correctly while the ground has an inadequate basis for interpreting its result.

This leads to a question that is more demanding than verifying a transition into SAFE:

**What evidence do we actually need before allowing spacecraft mission operations to resume?**

A complete answer depends on the spacecraft, its fault management design, mission rules and operational authority. We deliberately address a much smaller question: can a bounded thermal recovery condition be assessed consistently, without mistaking missing observations for healthy behaviour?

## 2. Three projects, complementary engineering responsibilities

The investigation grew out of a collaboration with Gonçalo Dessin das Graças ([GitHub: lipofefeyt](https://github.com/lipofefeyt)), creator and maintainer of [OpenOBSW](https://github.com/lipofefeyt/openobsw) and [OpenSVF](https://github.com/lipofefeyt/opensvf), and earlier work connecting those projects to [OrbitFabric](https://github.com/OrbitFabric/orbitfabric), the project I develop and maintain.

Gonçalo had encountered checks that passed even though OpenSVF was unable to read the flight software's telemetry. A test result could appear conclusive while the observation needed to justify it was unavailable. That experience gave our investigation a concrete starting point.

**OrbitFabric** is an open-source, model-first Mission Data Fabric for small spacecraft. Its Core validates a multi-file YAML Mission Data Contract covering commands, telemetry, modes, faults, events and other mission domains. It exposes structured integration inputs, generates contract and documentation artifacts, and supports deterministic host-side scenario evidence. Its purpose is to preserve mission meaning across evolving flight, ground and verification systems, not to replace their implementations. Here Core establishes the mission-level identities and declared semantics.

**OpenOBSW** is an open-source, flight-oriented onboard software stack written in portable C11 without dynamic allocation. It implements CCSDS Space Packets, PUS-C services, operational mode management, FDIR and attitude control. Its targets include a Linux host simulator and embedded implementations such as STM32H7 and MSP430. Its requirements and source-level verification are inspectable. Here the actual `obsw_sim` executable performs monitoring, event generation and SAFE entry. OpenOBSW is flight-oriented, not flight-proven.

**OpenSVF** is an open-source, Python-based spacecraft Software Validation Facility, with the entire repository licensed under Apache-2.0 from [v1.4.0](https://github.com/lipofefeyt/opensvf/releases/tag/v1.4.0). It combines equipment models, fault injection and PUS telecommand/telemetry infrastructure with a broader architecture supporting six-degree-of-freedom dynamics, FMI co-simulation and requirements-traceable validation campaigns. Its host pipe mode runs compiled onboard software as a subprocess receiving simulated sensor inputs and returning native responses. Here we use its thermal model and parsed-TM acquisition, not the complete dynamics, emulation or ground-station stack.

The [OrbitFabric OpenOBSW/OpenSVF adapter](https://github.com/OrbitFabric/orbitfabric-openobsw-opensvf-adapter) connects the mission contract to native interfaces. Its supported operations include additive contract projection, verification projection and read-only bindings to existing native definitions. Only the latter is used here. A PoC-specific runner orchestrates the experiment, while a separate assessor evaluates admitted observations under a frozen policy. Neither is an upstream recovery capability.

The separation is deliberate: the authority that defines a parameter does not thereby own its implementation, the observations produced by it or the conclusion drawn from them. Figure 1 distinguishes the semantic binding path from native execution and the subsequent admission of evidence.

![Mission semantics and native bindings, native host-SIL execution, retained observations, evidence admission and a separate frozen thermal evaluator.](images/figure-1-ownership-boundaries.svg)

*Figure 1. Separation of semantic, native execution, acquisition and assessment responsibilities in the host-SIL experiment. The adapter resolves existing native definitions; the PoC-local evaluator assesses only admitted observations, the window and reported link health against the bounded thermal policy.*

Open development mattered in practice. Early source inspection identified the lack of a suitable simulator-driven thermal input that could clear while SAFE. Upstream changes supplied that input, the associated OpenSVF model and the required event and time information. The [historical source reconciliation](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/b091f25a233ce2ecb750a8dd7b7f8820bf755e56/docs/gates/g0-source-baseline-20261120.md) records those changes and their target-specific limits.

## 3. Connecting mission semantics to existing flight software

Many integrations begin by generating interfaces for a new target. This investigation takes a different route: the target already has its own telemetry dictionary, parameter identifiers, event definitions and monitoring behaviour.

The synthetic three-unit CubeSat demonstrator Mission Model contains one onboard computer (OBC) subsystem, two telemetry entities, two events, one thermal fault and two operational modes. The declared fault condition observes `obc.temperature_raw`, emits `obc.thermal_hard_limit` and targets SAFE. The model declares a transition from NOMINAL to SAFE, but no automatic return to NOMINAL. This deliberately minimal model is specific to the collaborative experiment, rather than a slice of the canonical Reference Mission.

Figure 2 makes the declared fault condition and its relationships visible. OrbitFabric Studio provides a useful way to inspect this semantic context; the representation brings the relevant fault and telemetry declarations together. The graph describes the model, not an observed state transition. The term recovery target here means entry into the protective mode SAFE, not clearance or permission to resume operations.

![Editorial illustration in the updated OrbitFabric Studio style: context map of the thermal fault, its four declared relationships, threshold, target mode and monitored telemetry contract.](images/figure-2-declared-thermal-semantics.png)

*Figure 2. Declared thermal fault semantics of the validated G1 Mission Model. AI-assisted editorial illustration in the updated OrbitFabric Studio visual style, showing the five entities and four declared relationships. It is not a runtime screenshot, execution trace or proof of recovery.*

The temperature is represented in raw counts with a declared critical limit of 1250. In the native representation, the conversion is:

```text
Temperature [°C] = raw / 10 - 40
```

Thus 650 corresponds to 25 °C, 1250 to 85 °C and 1300 to 90 °C. These are synthetic experimental values, not flight limits for an actual spacecraft.

The integration must preserve the identity and interpretation of those values, not merely match names that happen to look similar. The released adapter, version 0.1.2, provides an `existing_target_bindings` operation for exactly this kind of association. It consumes validated Core inputs and an explicit binding profile, resolves existing native definitions and emits a machine-readable Integration Result and binding artifact. It does not allocate new native identifiers or rewrite the onboard software dictionary.

For this experiment, the following associations were resolved:

| Mission-level entity | Existing native definition | Native ID |
| --- | --- | --- |
| `obc.temperature_raw` | `obc_temperature` | `0x0001` |
| `obc.mode` | `obc_mode` | `0x4001` |
| `obc.thermal_hard_limit` | `temperature_hard_limit` | `0x0051` |
| `obc.safe_entry` | `safe_mode_entry` | `0x0002` |

The binding also describes representation details: housekeeping set membership, offsets, signedness, byte order, conversion and mode enumeration. The native Spacecraft Resource Database (SRDB) defines these resources and supplies generated C definitions and XTCE ground-system artifacts. Resolving a mission identifier to the right native parameter is necessary but insufficient: a signed 16-bit field interpreted with a different scale or threshold can lead to a technically well-formed but semantically wrong assessment.

This is not a hypothetical integration concern. The earlier G1 correlation experiment included a negative control in which the declared threshold was changed from 1250 to 1200 raw. The modified mission model was structurally valid, but the correlation check rejected its association with the frozen experiment. A valid model and an individually valid observation record do not automatically constitute a valid pair.

Even with the correct association, the meaning of fault detection and the meaning of clearance are deliberately distinct. The mission declares a fault above 1250 raw; the experimental clearance policy requires all admitted thermal observations to be strictly below 1250. A reading exactly at the boundary is not accepted as cleared. That policy choice does not modify the native fault trigger, and the actual A/B/C and C+ values do not exercise equality at the boundary.

The resulting binding is an explicit, inspectable artifact rather than an implicit assumption shared by several tools. The PoC uses it to configure the relevant monitoring inputs and interpret the telemetry. A separate consumer verifies that adapter-bound observations agree with the frozen assessment results. This exercises semantic continuity against an existing runtime, rather than implementing that runtime again.

## 4. Designing an experiment around evidence, not just behaviour

The selected fault is intentionally simple: a synthetic thermal input starts nominal, rises above a hard limit and, in the recovered case, returns to nominal. A single fault mechanism isolates the observation problem.

OpenSVF applies the stimulus through its thermal equipment model. OpenOBSW consumes the valid thermal input, evaluates a native PUS Service 12 monitoring definition, emits the configured Service 5 hard-limit event and enters SAFE through its native mode-management path. The observation infrastructure retains the resulting PUS telemetry; it does not manufacture the expected event or state transition.

Two periodic housekeeping sets provide the primary observations. HK1 contains the OBC temperature parameter; HK3 contains the observed operational mode and onboard time information. Event reports corroborate the thermal hard-limit occurrence and entry into SAFE.

A first design requirement is that the assessor must be able to express uncertainty. A binary healthy/unhealthy answer would collapse two importantly different situations: evidence of a violated condition and a lack of evidence about that condition.

The experiment therefore uses three bounded outcomes:

| Outcome | Meaning within this experiment |
| --- | --- |
| `ADMISSIBLE` | All required predicates of the selected thermal observation policy are supported. |
| `NOT_ADMISSIBLE` | The admitted evidence supports at least one violation. |
| `INDETERMINATE` | No violation is supported, but one or more required predicates remain unknown. |

The policy contains four predicates. At the pinned 0.1 s simulator step, HK1 and HK3 are emitted every ten sensor frames. Each set requires at least five observations over five seconds, with a maximum gap of 1.2 s including the window boundaries. A count alone could allow samples to cluster in an otherwise unobserved interval.

| Criterion | What the assessment needs to establish |
| --- | --- |
| SAFE entry | The relevant hard-limit and SAFE-entry events, corroborated by the observed fault-phase mode |
| Thermal clearance | Sufficient admitted HK1 coverage and values strictly below the declared experimental limit |
| SAFE observation | Sufficient HK3 coverage reporting SAFE, without the specified contradictory observations |
| Capture coverage | Required sample coverage and healthy reported acquisition indicators |

A supported violation takes precedence over an unknown criterion; all required criteria must be supported for an admissible result. The duration, cadence and gap bound are experiment-specific policy choices, not general spacecraft recovery requirements. Nor do these four predicates constitute the full proposed recovery criteria.

Malformed or inadmissible inputs are rejected before this assessment. They are not another spacecraft recovery outcome.

The assessor runs in a separate subprocess with admitted observations, the window and reported link health, not the case label, intervention history or withheld source observations. The full capture can validate projection fidelity at admission but cannot inform the verdict. This is independence of the decision input, not independent certification or authenticated third-party custody.

## 5. Three cases, two underlying behaviours

The first experimental contrast consists of A, B and C.

**Case A** contains the native observations of a cleared fault. Five retained HK1 reports carry the nominal value of 650 raw counts, and five HK3 observations report SAFE. The frozen policy returns `ADMISSIBLE`.

**Case B** contains sufficient observations, but the thermal condition has not cleared. Five HK1 reports carry 1300 raw counts, above the configured limit. HK3 still reports SAFE. The result is `NOT_ADMISSIBLE`.

**Case C** is the critical control. It is not a third native simulator execution. It is a derived observation record created from the original A capture by deliberately removing three HK1 packets. The unmodified original remains available for checking the fidelity of that derivation, but the assessor cannot use the omitted observations to decide C.

| Case | Retained HK1 values (raw) | HK3 SAFE | Assessment |
| --- | --- | --- | --- |
| A | 650 × 5 | 5/5 | `ADMISSIBLE` |
| B | 1300 × 5 | 5/5 | `NOT_ADMISSIBLE` |
| C | 650 × 2 | 5/5 | `INDETERMINATE` |

A and C describe the same underlying execution. Their assessments differ because the information admitted to the decision differs. Figure 3 shows the actual retained temperature samples and the corresponding SAFE observations on a common scale. The absent slots are deliberately excluded reports, not interpolated temperatures.

![Three aligned sample plots show five nominal reports in A, five above-limit reports in B and two retained nominal reports in C. All retain five SAFE-mode observations.](images/figure-3-abc-evidence.svg)

*Figure 3. A and C share the same underlying execution. Three HK1 reports are deliberately excluded from C's assessment view, not lost during transmission. B retains observations of a persistent thermal violation. All three views report SAFE through HK3. Verdicts apply only to the bounded thermal policy.*

This is the most revealing part of the initial experiment. An assessor that returned `ADMISSIBLE` for C would be attributing knowledge to the observer that the observation record does not support. Under this policy, an assessor that returned `NOT_ADMISSIBLE` solely because information was missing would be claiming a demonstrated violation that it had not observed. In an operational setting, an indeterminate assessment may still justify withholding permission to resume.

The distinction has operational consequences: a supported violation calls for investigation of the condition, while an unknown may call for additional observations or repair of the acquisition path. Both can prevent resumption, but for different reasons.

A synthetic negative control in the offline evaluator retains a value of 1300 raw in an incomplete temperature history. The result remains `NOT_ADMISSIBLE`. This asymmetry matters: clearance requires sufficient positive evidence; incomplete coverage cannot erase an admitted contradiction.

The controlled omission is not a simulation of RF propagation, a physical link fault or packet loss inside OpenSVF. It is a reproducible way to isolate the effect of incomplete retained evidence while holding the underlying behaviour constant.

## 6. What the telemetry can actually establish

The initial results were useful, but they also exposed a deeper question: what does it mean to observe a healthy temperature?

During his [technical review of the pinned OpenOBSW sources](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6#issuecomment-7228513287), Gonçalo pointed out that HK1 reports the value held by the onboard parameter table. The host simulator updates that parameter when valid thermal input is supplied. If valid input ceased, a previously stored nominal value could continue to appear in periodic housekeeping reports.

Five HK1 reports at 25 °C are therefore five observations of an onboard parameter, not necessarily five independent sensor measurements.

The consolidated experiment records simulator-side temperature and validity writes separately from the native telemetry. This provides a way to inspect whether the stimulus continued throughout the observation interval, without pretending that the simulator's internal writes constitute independently captured sensor-wire data.

A second improvement came from the packet sequence counters. In this pinned host implementation, the TM(3,25) housekeeping reports share one Service 3 (S3) sequence context. Other services use separate counters despite sharing the same application process identifier (APID). Treating APID alone as the continuity domain would therefore manufacture gaps that do not exist. Removing the three HK1 packets from the retained first window exposes interior gaps at sequence counts 45, 51 and 57. The intact source does not contain those gaps. From OpenOBSW v0.21, the TM store assigns packet sequence counts across the APID in downlink order. A newer implementation therefore requires an all-TM continuity check on APID `0x103`; the 16-bit PUS message type counter provides a secondary, per-service-context view. This experiment retains v0.20.

A sequence discontinuity is evidence of an incomplete observed sequence within that context; it does not, on its own, identify the reason for the discontinuity. Nor does an internally contiguous span prove that every packet outside its observed boundaries was retained.

The review also clarified the relationship between simulation time and onboard time (OBT). Their agreement in this host implementation is a consistency check, not independent clock verification: onboard time advances from the simulation's sensor-frame time deltas, and the listener records the tick in which the telemetry was acquired. On an asynchronous embedded target, generation and acquisition can occur in different scheduling intervals.

There is a similar issue with negative event evidence. A temperature limit event is emitted when a monitored condition enters an out-of-limit state, not as a continuous assertion of health. The S12 monitor runs on every simulator tick (10 Hz here), while HK1 is emitted at 1 Hz. A crossing detected between two housekeeping reports can therefore raise an event even when the reports alone would not reveal it. Inferring non-recurrence from the absence of a new event requires a defensible observation interval, knowledge of the producer's monitoring semantics and confidence that the relevant stream was actually acquired. A zero drop counter describes what its implementation counts; it cannot establish that every observation required by a different downstream consumer survived retention.

The meaning of the reported value, its temporal semantics and the completeness of its retained history are separate engineering obligations. Source-level review made them explicit without changing the original question.

## 7. C+: turning insufficient evidence into a new observation

An indeterminate result need not be the end of an investigation. It can identify what must be observed next.

Case C+ explores this possibility in a new, continuous host-SIL execution. The simulator is initialized once, the experiment establishes its NOMINAL starting condition, configures monitoring, injects a thermal fault at 3.5 simulated seconds and clears it at 5.0 seconds.

In the first passive observation interval, from 5 to 10 seconds, the experiment records the complete parsed telemetry source but admits a view with only two of the five available HK1 observations. HK3 retains all five SAFE observations. The assessor returns `INDETERMINATE` because temperature clearance and required observation coverage are not established by that view.

Gonçalo proposed a useful refinement: the observer should not merely wait for more telemetry, but exercise a native read-only observation capability available in SAFE. The experiment now produces a structured request referencing the mission-level temperature entity, the unknown coverage conditions and the first assessment's digest. The runner maps that deficit to a predefined action, not an automatically planned spacecraft command: a PUS Service 20, subservice 3 parameter query.

Between 10 and 11 simulated seconds, OpenSVF sends `TC(20,3)` for the adapter-resolved parameter `0x0001`. The retained response includes:

- `TM(1,1)`: telecommand acceptance;
- `TM(20,2)`: parameter report;
- `TM(1,7)`: telecommand completion.

The Service 1 reports are correlated with the telecommand identity. The Service 20 report is associated with the requested parameter in the isolated single-request interval. It returns 650 raw counts from the same onboard parameter slot that HK1 reports.

This establishes something quite specific: the onboard software accepted and completed the read-only request, and the expected parameter was reported in that exchange. It adds command-path and liveness evidence, not a second view of temperature. It does not establish that the returned value is a new independent measurement, and it does not resolve the missing first-window observations.

The query does not enable housekeeping or cause thermal clearance. It establishes a correlated native exchange in response to the evidence deficit. The periodic reports would continue without it, and the single response cannot substitute for the new passive observation interval.

The simulator is not restarted. The first assessment completes without advancing simulated time, and the same process proceeds through the request interval into a new passive observation interval from 11 to 16 seconds. This time five newly emitted HK1 reports and five HK3 SAFE observations are retained. The observed S3 span is contiguous. A second assessment returns `ADMISSIBLE` for that later thermal window.

| Simulated interval | Observation | Outcome |
| --- | --- | --- |
| 5-10 s | Retained HK1 2/5; HK3 SAFE 5/5; three interior S3 gaps in the retained view | `INDETERMINATE` |
| 10-11 s | One read-only parameter request; correlated acceptance, report and completion | Additional native evidence |
| 11-16 s | HK1 5/5 at 650 raw; HK3 SAFE 5/5; contiguous observed S3 span | `ADMISSIBLE` |

Figure 4 shows the full source HK1 reports separately from those admitted to each assessment. The one-second request interval remains in the source timeline and outside both passive assessment windows.

![One continuous simulated timeline with an incomplete first window, a read-only query interval and a complete later window, with separate assessment verdicts.](images/figure-4-cplus-timeline.svg)

*Figure 4. C+ preserves a single simulator lifecycle across two separately assessed passive windows and an isolated read-only parameter query. The original incomplete assessment remains indeterminate. The later admissible result applies only to the new observation window. The parameter query reports the same held onboard value as HK1, not an independent sensor measurement. The timeline is unchanged in the 9 December rerun.*

The 9 December run recorded 110 parsed telemetry packets, zero reported telemetry drops and four accepted and completed telecommands including setup. All four recorded LinkHealth checkpoints reported zero missed TC synchronisation bytes. The simulator-side record contains 160 ticks and 640 temperature and validity port writes, with 110 ticks after fault clearance. Those writes include the tick-end mirrors of the two ports; they are not 640 independent sensor readings. A separate control checks the complete parsed post-clearance event stream, including the request interval; no parsed S5 events were observed there.

The central result is not a transition from an unsafe spacecraft to a safe one. The simulated thermal fault had already cleared before the first assessment. Nor is it an automatic transition back to NOMINAL. No recovery command was issued in response to either assessment.

What changed was the basis for a conclusion about a bounded interval. The first assessment remains `INDETERMINATE`. The second is `ADMISSIBLE` only within its own window, starting six seconds after fault clearance. Later observations do not make earlier unavailable evidence reappear.

## 8. From a verdict to an actionable evidence requirement

In C+, the meaning of an evidence deficit survives the transition from assessment to native action. The request names `obc.temperature_raw` and its observation requirement. The adapter resolves `obc_temperature`, parameter `0x0001`, with the native HK representation. OpenSVF carries the query to OpenOBSW and retains its response. The same policy subsequently assesses a new window.

OrbitFabric makes this cross-system semantic contract inspectable without centralising execution. OpenOBSW and OpenSVF retain their native responsibilities; the experiment-specific policy remains outside all three projects.

There are three consequences for spacecraft verification and operational architecture.

**A verification result and a recovery assessment are different engineering artifacts.** A procedure can establish execution of a commanded sequence; an assessment needs evidence of the condition justifying a subsequent action. Likewise, a successful Integration Result establishes the binding operation, not spacecraft health. Native execution can behave as intended while an incomplete evidence view remains indeterminate.

**Evidence requirements should be explicit, not implicit in a test procedure.** A nominal-value requirement does not specify the observations needed to support it. Identity, representation, time domain, interval, coverage and treatment of missing data belong to the assessment contract. Acquisition need not implement recovery policy, but assessment must understand the acquisition semantics. Our controls illustrate this interface without defining a general evidence standard.

**A conclusion has a temporal scope.** C+ produces a new conclusion for a different interval, not an updated answer to the original five-second question. The first assessment and its reason for requesting further evidence remain identifiable. Retaining only the latest verdict would discard information that could matter to a subsequent decision.

Consider a future rule requiring thermal stability, no intervening recurrence and corroborated power subsystem health. A new thermal window might satisfy the first requirement while leaving the others unknown. Explicit criterion states would allow further observations to target the unresolved requirement. This is an architectural implication, not functionality implemented here.

The useful pattern is thus not an automatic recovery loop. It is an evidence-directed assessment loop in which the authority to observe, the authority to interpret and the authority to act are distinct. The PoC exercises one deliberately narrow instance of it, with a pre-defined read-only action and a frozen assessment policy.

## 9. Findings and limitations

The experiment supports three conclusions within its selected scope. First, the same observed operational mode can coexist with different thermal assessment outcomes. Second, incomplete retained evidence can make an otherwise supported conclusion indeterminate, even when the underlying execution is unchanged. Third, the missing knowledge can motivate a specific read-only request and a new observation interval without rewriting the previous assessment.

A/B/C isolate evidence availability under a fixed policy, not statistical fault-detection performance. C+ establishes a native re-observation path in one host-SIL execution, not a general strategy for choosing observations under limited contact time.

Several limits are equally important.

The experiment exercises host software-in-the-loop, not a flight-qualified system. Its cadence and synchronisation assumptions are specific to the pinned implementations. During review of this PoC, Gonçalo identified that OpenSVF v1.3.0 counted missing sensor-frame sync bytes but did not count missed TC sync bytes at all. His [upstream fix](https://github.com/lipofefeyt/opensvf/pull/219) merged on 27 November 2026 and was released in v1.4.0 on 29 November, before the original 3 December C+ execution. In response to his [further review](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6#issuecomment-7533055620), we repeated C+ on 9 December using v1.4.0 and the identical OpenOBSW v0.20 Release binary. The new acquisition admission requires an explicit zero `tc_syncs_missed` counter at both assessments and before and after the isolated TC. All four checkpoints pass; the thermal verdicts and native observations are unchanged. This improvement to producer-reported link health does not establish raw-wire completeness.

The evidence comprises parsed telemetry, simulator-side writes and retained artifacts with unsigned checksums. It is not independently authenticated raw-wire evidence. The absence of observed contradictory events is not an unlimited proof that no recurrence occurred. Other spacecraft subsystems are outside the assessment. The cumulative SAFE-entry count proposed during review is not a mandatory verdict criterion; it could provide complementary evidence about re-entry in a wider interval but would not itself establish absence of thermal recurrence.

A real mission must also account for evidence age, contact opportunities and system evolution before commanding. A supported historical assessment is not automatically sufficient for a later action. Interval and provenance should therefore accompany the verdict, not disappear into a readiness flag.

Most importantly, `ADMISSIBLE` does not mean READY. It means that the specified five-second thermal observation policy has been satisfied for the admitted evidence. A real decision to resume operations would need mission-specific health and operational constraints, an agreed recovery policy, appropriate confidence in the evidence and the authority to act on it. None is supplied by this PoC as a complete spacecraft-wide decision.

The distinction is not a weakness to hide. It is the reason the experiment is useful.

## 10. From experiment to reproducible Reference Project

The implementation is available in the open [Spacecraft Recovery Evidence PoC](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc), with the consolidated G1 implementation merged through [PR #6](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6). The [Technical Deep Dive](technical-deep-dive.md) documents exact source revisions, observation rules, data lineage, build identity and evidence files.

The original A/B/C captures can be assessed offline. The C+ experiment can be executed in a new host-SIL workspace using the pinned upstream implementations and the published adapter acquired through the [OrbitFabric Adapter Catalog](https://github.com/OrbitFabric/orbitfabric-adapter-catalog). The [current Reference Project guide](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/README.md) provides the prerequisites and exact reproduction paths. After checking out the documented revision, the public-facing command is:

```bash
./experiments/g1/run.sh
```

The console prepares the isolated environment, acquires the released adapter, resolves the native binding, runs the experiment and presents the resulting bounded assessments. It also provides a replay mode for a complete retained work root. The CLI exposes the relevant engineering information rather than reducing the result to a green or red test indicator: the native resource identities, the anomaly, the coverage deficit, the read-only request and the fresh observation window. Detailed execution logs and retained evidence remain available for deeper inspection.

Figure 5 shows a successful replay of the actual retained local execution. It does not show a new simulator run. The [recorded console transcript](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/blob/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16/cli-replay.txt) is also available in the PoC repository. The review subset published in the PoC contains original observations and derived receipt excerpts for inspection, not the complete original receipts required for exact replay.

![Recorded CLI output showing the pinned environment, fault, first indeterminate assessment, parameter query, later admissible assessment and explicit limitations.](images/figure-5-cli-replay.png)

*Figure 5. Recorded output of the Reference Project CLI replay for run `g1-cplus-db3c1d041d16`. Retained evidence is inspected without executing the simulator. The original console output is arranged in two columns; personal workspace paths are redacted. Both assessments retain their individual thermal scope.*

The original [3 December C+ run](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/8766d25f6453a420bc059b32620cd927a949059b/experiments/g1/evidence/g1-cplus-ad7a0ff089f4) used OpenSVF v1.3.0. The [9 December rerun](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1/evidence/g1-cplus-db3c1d041d16) retains OpenOBSW v0.20, Core 1.3.0 for the mission input contract, the released adapter v0.1.2 and the frozen thermal policy. It uses OpenSVF v1.4.0 and a PoC-specific admission extension for the new native source pin and TC-sync counter. Gonçalo independently reproduced the pinned Release simulator binary identity during his review; the rerun matches that hash. The full public CLI passed end to end from a clean checkout, followed by read-only replay. Gonçalo completed his source-level and editorial review and confirmed the article was ready to publish on 24 December 2026. This is not a claim that the full new C+ campaign was rerun independently. The reproduction procedure and evidence limitations are detailed in the [Technical Deep Dive](technical-deep-dive.md).

The collaboration also leaves useful questions for future work: how a versioned evidence interface could describe missing or uncertain observations, how evidence requirements should evolve across subsystem boundaries, and how an operations tool might expose the precise reason why a decision remains unsupported. Those are opportunities for separate engineering work, not capabilities claimed by this experiment.

## 11. Conclusion

Spacecraft fault management tells us how a system responds when something goes wrong. Recovery assessment asks whether the available information supports what should happen next. These are related problems, but they are not the same problem.

A system can report SAFE correctly while the available evidence is insufficient to justify even a bounded recovery conclusion. The appropriate response to such uncertainty is not to weaken the policy until the answer becomes positive. It is to preserve the unknown, identify the missing information and, where possible, acquire new evidence under an explicitly defined scope.

This small experiment shows how that reasoning can be made concrete through open engineering systems: explicit mission semantics in OrbitFabric, native onboard behaviour in OpenOBSW, controlled stimulus and telemetry acquisition in OpenSVF, and an independent experimental assessment at the decision boundary.

There is no claim here that a spacecraft has been made ready to resume its mission. There is something more specific: a traceable demonstration of the conditions under which one limited conclusion is supported, contradicted or still unknown.

A recovery decision must be accountable not only for the answer it gives, but also for the evidence that makes that answer defensible.

**SAFE is a state. Readiness requires evidence.**

---

### Acknowledgements and project resources

This investigation builds on the development of OpenOBSW and OpenSVF by their creator and maintainer, Gonçalo Dessin das Graças, and his source-level technical review of the experimental design, native telemetry, timing and evidence boundaries. His review informed the active re-observation request, the separation of stimulus from held onboard values, sequence continuity checks, the treatment of later observation windows and the explicit accounting of missed TC sync bytes, which he implemented upstream in OpenSVF. OrbitFabric and Gonçalo's projects retain their own ownership and maintenance responsibilities.

- [OrbitFabric Core](https://github.com/OrbitFabric/orbitfabric)
- [OrbitFabric OpenOBSW/OpenSVF adapter](https://github.com/OrbitFabric/orbitfabric-openobsw-opensvf-adapter)
- [OrbitFabric Adapter Catalog](https://github.com/OrbitFabric/orbitfabric-adapter-catalog)
- [OpenOBSW](https://github.com/lipofefeyt/openobsw) · [OpenSVF](https://github.com/lipofefeyt/opensvf)
- Versioned documentation: [OpenOBSW v0.20](https://openobsw.readthedocs.io/en/v0.20/) · [OpenSVF v1.4.0](https://opensvf.readthedocs.io/en/v1.4.0/)
- [Experimental review and technical discussion](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/pull/6)
- [Technical Deep Dive](technical-deep-dive.md)
