# QAMP 2026 Project Report

## Hardware-aware quantum error correction on IBM Nighthawk

**Purpose:** Explain the project, summarize the responsibilities and current evidence for Tracks A, B, and C, and give the Track C owner a practical workflow from first setup through final evaluation.

**Status basis:** This report reflects the proposal, repository contents, and Track B progress presentation available in this workspace. Research targets are goals, not guaranteed outcomes. “Implemented” below means present in the inspected repository; it does not mean a circuit has necessarily been run on a live IBM QPU.

## 1. Executive summary

This project studies how to improve repeated surface-code quantum memories on IBM’s Nighthawk square-grid hardware. The central research problem is that a larger quantum error-correcting code should suppress logical errors, but real devices have uneven qubits and couplers, leakage, readout-induced dephasing, crosstalk, and drift. Circuits, noise models, code layouts, and decoders therefore need to be designed and evaluated together, using the properties of the actual device rather than an idealized uniform chip.

The project is divided into three connected tracks:

| Track | Main responsibility | Main output |
|---|---|---|
| **A — Circuits and layouts** | Build surface-code memory circuits, place them on the 12 × 10 device grid, and package simulation or hardware experiments. | Stim circuits, Qiskit circuits, layout and run manifests, and a shared analysis interface. |
| **B — Noise and simulation** | Represent device errors and timing in a Nighthawk noise model; simulate and compare code, layout, and noise choices. | A calibrated or calibration-inspired noise model and reproducible simulation results. |
| **C — Decoders (your track)** | Infer likely faults from detection events, quantify logical performance, and test whether better noise information or decoding improves results. | A decoder plugged into the shared pipeline, fair decoder comparisons, LEP/ε/Λ results, and analysis for the report and showcase. |

The best starting point for Track C is **not** to rewrite everything. The shared Track A package already contains measurement-to-detector conversion, a PyMatching minimum-weight perfect matching (MWPM) baseline, logical-failure counting, and a logical-error-per-round fit. Your initial work is to verify that pipeline, agree on the noise-model and data interfaces with Tracks A and B, and then add decoder improvements and comparisons.

## 2. What problem is the project addressing?

### 2.1 Why quantum error correction is needed

Physical qubits are noisy: gates, measurement, and idling can all introduce errors. Quantum information cannot simply be copied and checked like classical bits, because directly measuring the encoded data would disturb the quantum state. A surface code instead spreads one logical qubit across many physical data qubits and repeatedly measures local parity checks using additional measure (ancilla) qubits. The data are not directly measured during syndrome extraction.

A change in a parity-check result is a **detection event**. The spatial and time pattern of these events provides clues about the underlying physical faults. A **decoder** uses those clues to estimate whether the encoded logical information flipped. If the code distance is `d`, an ideal distance-`d` surface code can correct up to `floor((d - 1) / 2)` errors. In this project, the key practical question is whether increasing distance continues to reduce logical error on a real, nonuniform device.

### 2.2 Why IBM Nighthawk?

The proposal describes Nighthawk r2 as a 120-qubit, 12 × 10 square grid with 218 tunable couplers. Its nearest-neighbor geometry is suited to surface-code checks, and its fast reset and high circuit throughput make repeated QEC experiments attractive. This project focuses on improving performance **within one chip**; larger-scale architectures and real-time decoding on an IBM cloud QPU are outside the stated scope.

The proposal identifies several gaps between idealized simulation and measured performance:

- Some qubits and couplers are substantially weaker than the chip median, and a larger patch has fewer placement choices that avoid them.
- Leakage can affect later rounds if it is not cleared.
- Long readout can expose data qubits to additional dephasing.
- Simultaneous operations can produce crosstalk, and device properties can drift.
- A decoder using incorrect or uniform error probabilities can make worse inferences than one using a better-matched model.

The presentation cites an approximately 0.86% per-round distance-5 error as the comparison point and sets a target of at most 0.25% per round at distance 5, with a distance-3-to-distance-5 suppression factor of at least 2 on average. These are ambitious research targets, not promised results.

### 2.3 Core measurements

For `N` shots, the **logical error probability** at round count `r` is:

`LEP(r) = decoded logical failures / N`

The project uses the repeated-memory fit:

`1 - 2 LEP(r) = A (1 - 2 ε)^r`

Here, `ε` is the fitted logical error per round and `A` absorbs preparation and final-readout boundary effects. Fit across several round counts, rather than estimating `ε` from just one circuit.

To compare code distances, the project uses the suppression factor:

`ln ε(d) = α + βd`, and `Λ = exp(-2β)`

For adjacent distances separated by two, this corresponds approximately to:

`Λ ≈ ε(d) / ε(d + 2)`

`Λ > 1` means the larger code has a lower error per round; `Λ ≥ 2` is the proposal’s target. Report the bases, placements, noise model, round range, decoder, and uncertainty alongside every metric. An average over placements is more informative than a result from only the best placement.

## 3. The four hardware-aware research levers

The proposal organizes the research around four ways to improve the memory experiment:

1. **Walking circuits and fast reset:** Alternate data and measure roles so every physical qubit is reset regularly. The intent is to prevent a leaked qubit from corrupting many later rounds. Test this only with a correct circuit/data contract and an agreed noise model.
2. **Defect-aware layouts:** Use per-qubit and per-coupler information to select or reshape placements that avoid the worst hardware elements. Compare the selected layout with the full placement distribution; do not report only the winner.
3. **Noise-tailored XZZX frames:** Change selected qubit bases when measured noise is biased, particularly when dephasing during readout dominates. Compare against the ordinary surface-code circuit under the same conditions.
4. **Learned noise models and better decoders:** Replace an inaccurate uniform assumption with better-calibrated error probabilities, then compare MWPM with stronger or data-informed approaches.

The proposal’s intended benchmark averages `Λ` across placements and both X and Z memories, with long-run behavior also investigated. The first implementation should vary one lever at a time; only combine levers after their individual effects and interactions are understood.

## 4. Track responsibilities, dependencies, and current progress

### Track A — Circuits and layouts

**Responsibility.** Define the experiment that the other tracks consume: a noiseless circuit, its placement on the device, the hardware-compatible circuit, and a manifest that records what was run.

**Evidence in the repository.** The Track A package builds rotated surface-code memories in Stim using CZ gates, converts them to Qiskit circuits, ranks placements, and provides packaging and results-loading helpers. Its README documents a stable interface: Track B supplies a function that adds noise, and Track C supplies a decoder accepting a detector error model (DEM) and detection events.

The current package includes:

- A distance-3 surface-code memory with 9 data qubits and 8 measure qubits (17 total).
- X and Z memory bases, multiple round counts, and standard-measurement or fused measure/reset variants.
- A d=3 package at `runs/phoenix_d3_tracked_free` with 16 circuit entries: two bases × four round counts × two readout variants. Its manifest records 20,000 shots per circuit and says `ready_to_run: true`.
- A baseline noise model and MWPM decoder so the analysis can run before Tracks B and C provide replacements.
- Tests covering circuit properties, conversion, package handling, and decoder integration.

**Important interpretation.** `ready_to_run: true` is a package setting, not proof of a completed hardware run. The inspected package contains circuits, Stim files, a manifest, and calibration data, but no results folder. The Track A README describes the current package as ready for the prescribed snapshot/check/pilot/full process.

**What Track A still coordinates with the other tracks.** Circuit changes such as walking memories must preserve the order and meaning of measurements, detectors, observables, and layout metadata or explicitly version the shared contract. Track A owns the circuit and hardware packaging; decoder and noise work should build on that contract rather than independently changing it.

### Track B — Noise and simulation

**Responsibility.** Supply realistic error probabilities and timing for the circuits, then use simulation to study how noise, layouts, and code variants affect performance.

**Evidence in the progress presentation.** The Track B deck reports that the team:

- Checked access to the named IBM backend and chose a synthetic-calibration fallback when direct access was unavailable.
- Collected published calibration information and per-qubit snapshots from FakeMiami and FakeBerlin.
- Checked a Qiskit/NighthawkR2 simulation toolchain.
- Built a Nighthawk-style device model using published medians and durations.
- Checked that a distance-3 round could be placed without SWAPs across the presentation’s enumerated placements, and compared scheduled circuit duration with values from the cited paper.

Those are toolchain and model-validation steps; they do **not** by themselves establish that the model reproduces hardware data. The deck lists adding noise to the shared Stim circuits, reproducing the distance-3 reference, adding per-element heterogeneity, and running code/layout/noise sweeps as next steps.

**What Track B provides to Track C.** A way to obtain a noisy version of a given noiseless circuit and its entry metadata, plus the resulting DEM or sufficient information to construct it. The model must preserve the circuit’s measurement, detector, and observable definitions. It should document whether probabilities come from a uniform median, a calibration snapshot, a synthetic backend, or fitted data.

**Placement-count caveat.** The Track B deck reports 96 distance-3 placements for its own enumeration. The current Track A README describes 192 candidate distance-3 placements and says 138 were usable for a particular calibration. These counts may use different symmetry, orientation, or hardware-validity conventions. The teams should define and compare the placement sets before combining their statistics.

### Track C — Decoders (your track)

**Responsibility.** Given a detector error model and a shot’s detection-event record, predict whether the encoded logical observable flipped. Then quantify the resulting logical performance and determine how decoder choice and noise-model quality change it.

**Current state.** `track_c_decoder/README.md` is empty in the inspected repository; there is not yet a standalone Track C implementation there. However, Track A already contains the baseline `mwpm` function, detection-event conversion, failure counting, and fitting/analysis functions. Track C should first validate and reuse this integration, then make its decoder replaceable through the documented interface.

**Inputs and outputs.** Track A documents the Track C function contract as:

```python
decoder(dem: stim.DetectorErrorModel, det: np.ndarray) -> np.ndarray
```

- `dem` describes the assumed error mechanisms and their effects on detectors/observables.
- `det` is a Boolean array with shape `(shots, detectors)`.
- The return value is a Boolean array with shape `(shots, observables)`. The current memory circuits have one logical observable.
- By default, the shared failure-counting path asks Stim to decompose the DEM into graphlike components. If a decoder consumes hyperedges directly, configure the DEM path accordingly and verify the behavior.

The decoder’s output is compared with the observable inferred from the original shot measurements. The observed logical flip is the reference label; the decoder prediction is not itself the ground truth.

### Dependency map

```text
Track A: noiseless Stim circuit + placement + manifest
                     │
                     ├── Track B: circuit + entry → noisy circuit / DEM
                     │
                     └── measurement bits → detection events + observed logical bit
                                                   │
Track C: DEM + detection events → predicted logical bit
                                                   │
                     LEP by round → ε fit → Λ across distances
```

The three tracks therefore share several invariants:

- The measurement-bit order must match the order expected by the Stim circuit.
- Noise insertion must not silently change measurements, resets, detectors, or observables.
- The DEM supplied to a decoder must describe the same circuit/noise assumptions used to produce or evaluate the shot data.
- For a fair decoder comparison, use the same circuits, data, shot set, placements, and observable convention.

## 5. Your Track C workflow: from setup to final results

### Stage 0 — Establish the environment and read the shared contract

1. Start from the repository’s documented Python environment and install the dependencies listed by Track A. Its README recommends Python 3.12.
2. Read the Track A README sections “Conventions,” “For Track C,” and “End to end and hardware runs.”
3. Confirm the current working branch and preserve unrelated repository changes. The QAMP project directory currently appears as a modified nested repository in the top-level Git status; coordinate before changing or committing that work.
4. Run the existing Track A test command before changing the pipeline:

   ```text
   python -m pytest track_a_circuits/tests -q -p no:cacheprovider
   ```

   This gives you a baseline for distinguishing new Track C failures from existing behavior.

### Stage 1 — Understand the data path and reproduce the baseline

Use the existing small distance-3 memory first. For a known noiseless circuit:

1. Generate or load measurement bits in Stim order.
2. Convert the measurements into detection events and observed logical flips.
3. Build the DEM from the corresponding noisy Stim circuit.
4. Decode the events with the existing PyMatching/MWPM baseline.
5. Compare predicted and observed logical flips shot by shot, then count failures.

The relevant existing helpers are `detection_events`, `mwpm`, `count_failures`, and `sample_bits` in `track_a_circuits/decoder_baseline.py`. The end-to-end entry point is `analyze` in `track_a_circuits/analysis.py`. Verify array shapes, Boolean types, observable ordering, and the detector-error-model decomposition setting before scaling up.

**First milestone:** successfully run the standard distance-3 simulation over several round counts and both memory bases, report LEP and fitted ε, and explain how the chosen noise assumptions affect the comparison with the distance-3 reference in the Track B deck.

### Stage 2 — Make the decoder replaceable without changing the circuit contract

Implement a decoder behind the shared function interface. Keep the existing MWPM implementation as the baseline and add your alternative as a separate implementation rather than replacing the reference behavior.

For every decoder, check:

- The input DEM is compatible with the algorithm (especially graphlike versus hyperedge errors).
- The input event array has the expected number of detectors and shots.
- The result has shape `(shots, observables)` and Boolean meaning.
- A noiseless or constructed known-fault test produces the expected event and logical prediction.
- Failures are reported explicitly; malformed input should not be converted into a plausible-looking successful result.

Keep the decoding implementation independent from experiment orchestration where practical. The shared `analyze` function already accepts a decoder parameter; use that seam rather than copying the analysis loop.

### Stage 3 — Validate Track A’s current distance-3 package end to end

Start with `runs/phoenix_d3_tracked_free`, whose manifest contains 16 circuit definitions for:

- X and Z memory,
- round counts 3, 5, 9, and 13,
- standard measurement and fused measure/reset.

Use simulated shots first. Track B’s noise function should generate the noisy Stim circuit and hence the DEM used by your decoder. The current Track A helpers can then calculate per-circuit logical failures and fit ε separately by readout variant and basis.

Before interpreting results, verify the manifest layout and measurement counts, record the exact noise source and random seeds, and ensure the data are genuinely from the intended circuit/noise pair. Do not describe a simulated run as hardware data.

### Stage 4 — Benchmark fairly and report uncertainty

For each round count and experiment condition, retain at least:

- number of shots and logical failures,
- raw/undecoded observable-flip rate,
- decoded LEP,
- detection-event rate,
- decoder and noise-model identifiers,
- distance, basis, placement, readout/reset variant, and random seed.

Fit ε across the same round counts for each comparison. The Track A analysis already provides `fit_epsilon` and `fit_with_interval`; the latter uses binomial resampling to produce an interval. Keep the uncertainty method and number of resamples visible in the report. Compare decoders using identical samples where possible so differences are not confused with Monte Carlo variation.

### Stage 5 — Measure distance suppression and placement sensitivity

After distance-3 is stable, coordinate with Track A and Track B to obtain distance-5 circuits and a clearly defined set of valid placements. Evaluate both X and Z memories. The proposal emphasizes the full placement distribution because a larger patch has less ability to avoid weak elements.

For each matched condition, fit ε at both distances and calculate `Λ ≈ ε(d=3) / ε(d=5)`. Report the average and spread across placements, not just the best case. If the placement sets differ by distance, state the aggregation rule and avoid implying that the comparison is paired when it is not. Include uncertainty on ε and Λ, preferably by resampling shots and placements consistently.

### Stage 6 — Test noise mismatch and data-informed decoding

The proposal identifies decoder mismatch as a major opportunity. Make the comparison controlled:

1. Generate test shots from a heterogeneous or otherwise more realistic “true” noise model.
2. Decode those same test shots with the baseline/uniform DEM.
3. Decode them with a better-calibrated or data-informed DEM.
4. Compare LEP, ε, and Λ on held-out test data.

Keep training/weight-estimation data separate from final evaluation data. Calibration-informed model parameters and empirically estimated parameters are not the same thing: document which one is used. If probabilities are fitted from data, describe the model assumptions and the training split; detection frequencies alone do not uniquely identify every physical error mechanism.

The result should quantify both the absolute logical error and the improvement (or lack of improvement) over the baseline. A decoder cannot recover information missing from the measurements, so a better decoder is not guaranteed to fix leakage, crosstalk, or an incomplete noise model.

### Stage 7 — Stretch goals: stronger decoders and additional noise regimes

Only after the baseline and data-informed comparison are validated, consider:

- **Relay-BP / belief-propagation-based decoding**, if the required implementation and model are available; or
- **A small neural decoder**, with a clear training set, held-out test set, reproducible seeds, and an honest account of hardware/runtime requirements.

Compare any stretch decoder to MWPM on exactly the same circuit and shot sets. Report accuracy and computational cost, including preprocessing and model-training cost where applicable. These are optional stretch goals, not prerequisites for a complete Track C contribution.

### Stage 8 — Ablations, long-run tests, and final hand-off

Evaluate one project lever at a time before combined experiments: decoder/noise-model choice, layout, XZZX versus standard frame, and walking/reset strategy when supported by Track A. For long memories, inspect how LEP changes with round count and whether performance drifts or remains stable. The proposal mentions 150+ and 500+ round investigations; treat those as goals contingent on circuit support and available simulation/hardware resources.

Deliver:

- a documented decoder module that satisfies the Track A interface;
- focused tests for input/output shape, known faults, and expected baseline integration;
- reproducible notebooks or scripts with environment, model, seed, and manifest information;
- benchmark tables and plots for LEP versus rounds, fitted ε with uncertainty, Λ across placements, and decoder/runtime comparisons;
- a Track C contribution to the technical report and QAMP showcase, including limitations and negative results.

## 6. Proposed project schedule and collaboration

The proposal gives a 12-week plan with three checkpoints. The exact dates are to follow the official QAMP 2026 calendar.

| Period | Project checkpoint | Track C focus |
|---|---|---|
| Weeks 1–2 | Onboarding and QEC basics | Understand Stim, detector events, and PyMatching; validate the existing distance-3 baseline and data contract. |
| Weeks 3–5 | Model the device; Checkpoint 1 | Reproduce the distance-3 analysis using the shared noise model; document decoder and model assumptions. |
| Weeks 6–8 | Test the proposed levers; Checkpoint 2 | Compare baseline and improved decoder/model; begin distance/layout/basis studies where upstream circuits are ready. |
| Weeks 9–11 | Benchmark and write-up | Run fair placement and distance comparisons, uncertainty analysis, and any mentor-approved hardware pilot. |
| Week 12 | Showcase; Checkpoint 3 | Finalize plots, technical report contribution, reproducible code, and presentation. |

The proposal expects weekly 30-minute calls, asynchronous chat, and GitHub code review. Agree early with Track A on circuit/measurement changes and with Track B on DEM provenance, model versions, and detector decomposition. Any IBM QPU run requires explicit mentor approval and an agreed QPU-time budget. Simulation is the default; never put personal API keys or account credentials in source files or reports.

## 7. Immediate Track C starting checklist

1. Confirm with the team which Python environment and repository root are authoritative.
2. Run the Track A tests and save the baseline result.
3. Trace one distance-3 circuit through bits → detection events → DEM → MWPM predictions → logical failures.
4. Write down and validate the decoder signature and array shapes.
5. Use the existing `analyze(..., decoder=...)` hook to compare a custom decoder against MWPM; do not fork the analysis pipeline.
6. Ask Track B for the current noise-model function, its calibration source, and whether it preserves detector/observable structure.
7. Agree on the placement enumeration with Track A and Track B before reporting a placement average.
8. Produce the first milestone table: round count, shots, raw LEP, decoded LEP, fitted ε and interval, basis, readout, noise model, and decoder.
9. Only then scale to distance 5, all placements, data-informed noise weights, or a stretch decoder.

## 8. Source notes and caveats

This report synthesizes:

- [Project proposal presentation](QAMP2026_QEC_IBM_Quantum_Hardware.pptx)
- [Surface-code background note](project%20understanding.docx)
- [Track A implementation and interface guide](QAMP_hardware_aware_qec/track_a_circuits/README.md)
- [Track A circuit implementation](QAMP_hardware_aware_qec/track_a_circuits/surface_code.py)
- [Track A baseline decoder](QAMP_hardware_aware_qec/track_a_circuits/decoder_baseline.py)
- [Track A analysis pipeline](QAMP_hardware_aware_qec/track_a_circuits/analysis.py)
- [Current distance-3 experiment manifest](QAMP_hardware_aware_qec/runs/phoenix_d3_tracked_free/manifest.json)
- [Track B progress presentation](QAMP_hardware_aware_qec/track_b_noise/track_b_progress_presentation.pdf)

The root file named `project_desc.docx` is not a valid Word document in the inspected workspace; it contains plain-text/Python-output content. The Track B summary above was cross-checked against the actual progress PDF and repository. The Track B and Track C README files are empty, so their progress and planned work are distinguished using the presentation and Track A’s documented integration contract.

Hardware specifications, published comparison numbers, and targets above are reported as stated in the supplied project materials; this report does not independently validate those external claims. Progress can change, so update the implementation-status statements when the team adds code or produces hardware results.
