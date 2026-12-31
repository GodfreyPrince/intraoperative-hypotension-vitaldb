# Can deep learning predict intraoperative hypotension better than a simple trend line? A locked evaluation across 1,009,264 decisions and a 600-surgery 100 Hz waveform + drug-infusion frontier in VitalDB

**Project 03 · VitalDB Intraoperative Hypotension Prediction**  
**Analysis lock:** PROTOCOL_REVIEW.md (locked 30 December 2026) · **Frontier extension:** exploratory 100 Hz waveform + drug-infusion cohort (31 December 2026) · **Seed:** 2026 · **Data:** VitalDB (Seoul National University Hospital)  
**Primary numeric cohort (3,683 processed / 3,468 eligible cases):** `results/eval/eval_results.json`, `results/cohort_flow.json`, `results/vitaldb_audit.json`  
**Exploratory 100 Hz frontier cohort (600 subject-locked surgeries; 575 with ≥1 eligible decision):** `results/waveform_frontier/waveform_eval.json`, `data/waveform_processed/wave_cohort_flow.json`  
**Figures:** `figures/fig1_model_ladder_ap_auroc.png`, `figures/fig2_clinical_alarm_burden.png`, `figures/fig3_subgroups_and_calibration.png`, `figures/fig4_waveform_frontier_and_drugs.png`  
**Interactive dashboard:** `figures/p3_hypotension_dashboard.html` · **Carousel:** `figures/carousel/slide_01.png`–`slide_06.png`

---

## Abstract

**Background.** Machine-learning models report good discrimination for intraoperative hypotension, but much of the apparent advantage can come from comparing against current blood pressure alone, from selecting unusually stable control windows, or from evaluating ranking metrics without counting the false alarms a clinician would actually see. We tested whether a deep-learning model predicts a new sustained hypotensive episode better than a simple current-MAP-plus-trend logistic regression using identical arterial pressure information, identical forward risk sets, and an explicit clinical alarm replay.

**Methods.** We analysed VitalDB, a single-centre retrospective anaesthesia database. From 6,388 surgical cases we retained 3,724 with invasive arterial MAP (`Solar8000/ART_MBP`), 3,683 adults with recorded surgical overlap (3,547 subjects), and 3,468 cases with at least one eligible decision after causal signal quality control. This yielded 1,009,264 eligible 30-second decisions over 8,410.5 monitored hours (705,940 train, 151,323 validation, 152,001 test) and 8,635 low-MAP episodes (7,249 incident). Each decision used only the trailing 5 minutes of valid arterial MAP; the label was a new sustained episode (≥30 valid 2-s ticks <65 mmHg) within 5, 10 or 15 minutes. Six models were locked: current MAP, trend logistic regression (current MAP + 3-min slope), rich logistic regression, LightGBM, a 1D residual convolutional network (1D ResNet), and a temporal transformer, each with MAP-only and augmented (MAP + HR + SpO₂ + pre-operative covariates) inputs. The primary confirmatory comparison was test average precision (AP) of 1D ResNet minus trend logistic regression at 5 minutes, with 2,000-replicate subject-cluster bootstrap 95% CIs. We additionally replayed alarms chronologically at validation-locked operating points, stratified by current MAP band, and evaluated calibration and a strict-lead target. In a separate exploratory frontier cohort of 600 subject-locked surgeries (420/90/90 train/validation/test) with 100 Hz `SNUADC/ART` waveform windows and all 21 `Orchestra/*_RATE` drug-infusion tracks, we evaluated six rows on protocol-identical labels and alarm replay: current MAP, trend logistic regression, numeric LightGBM, LightGBM on numeric + 100 Hz pulse-contour + drug-rate features, and end-to-end 100 Hz MultiScaleResNet and PatchTST models with drug fusion. This cohort yielded 200,560 eligible decisions (575 cases; 198,884 QC-valid windows; 596.7 million waveform samples, 410.8 million in training).

**Results.** The primary endpoint was met: at 5 minutes, 1D ResNet achieved AP 0.290 (95% CI 0.260–0.321) versus 0.233 (0.208–0.259) for trend logistic regression (ΔAP +0.0568, 95% CI +0.0376 to +0.0767) and 0.216 (0.192–0.241) for current MAP (ΔAP +0.0733, +0.0554 to +0.0946), against a no-skill prevalence of 3.98%. AUROC was 0.885 (0.873–0.897) versus 0.845 (0.829–0.861). The advantage persisted at 10 and 15 minutes (ResNet AP 0.322 and 0.353). Augmented inputs did not improve discrimination (5-min ResNet AP 0.274; LightGBM 0.269) and were slightly worse than MAP-only for most models. Calibration was strong for neural models (5-min ResNet Brier 0.0322, 10-bin ECE 0.0036 versus current MAP 0.0342 and 0.0122). In the 39,753 test decisions (26.2%) with current MAP 65–75 mmHg, all retained in both classes, ResNet AP was 0.332 versus 0.252 for current MAP. Clinically, however, the 5-min 80% and 85% actionable-sensitivity targets were not achievable on validation for any model (maximum validation sensitivity 75.2–76.7%). At the protocol fallback (~74% test sensitivity), false alarms ranged from 4.97 to 10.16 per hour: LightGBM (5.53) and rich logistic regression (4.97) beat current MAP (7.19), but 1D ResNet (10.16) and the transformer (9.13) did not. At ≤1 false alarm/hour, test sensitivity ranged only 38.7–49.0% (current MAP 40.9%, 1D ResNet 49.0%, LightGBM 48.6%), with median actionable warning 2.1–2.5 minutes. In the separate exploratory 100 Hz waveform frontier cohort, the pulse-contour + drug-rate LightGBM had the highest test AUROC at all horizons (0.872, 0.848 and 0.819 at 5, 10 and 15 minutes) and, at 5 minutes, an AP of 0.303 versus 0.213 for 100 Hz MultiScaleResNet (Δ +0.090, 95% CI +0.040 to +0.143) and 0.205 for 100 Hz PatchTST (Δ +0.098, +0.041 to +0.155), while numeric LightGBM was essentially tied (0.305). At the validation-locked 80% actionable-sensitivity target at 10 and 15 minutes, the pulse-contour + drug model reduced false alarms to 3.59 and 3.49 per hour from 5.10 and 4.84 per hour for current MAP (−29.7% and −28.0%) at achieved test sensitivity 85.5% and 81.3% (current MAP 84.1% and 80.8%), with median warning 5.4 and 7.1 minutes; at ≤1 false alarm/hour, sensitivity was 59.4% and 59.9% versus 51.2% and 51.1% for current MAP. At 5 minutes the 80% target was again infeasible and this model did not reduce false alarms (10.63 versus 10.28 per hour). Strict-lead discrimination was lower than cumulative-risk discrimination (5-min ResNet AUROC 0.780 versus 0.885) and declined with horizon.

**Conclusions.** Deep learning ranked future hypotensive episodes better than a simple trend line using identical arterial MAP, and the gain was not explained by excluding the 65–75 mmHg gray zone. But the ranking gain did not translate into a uniform reduction in alarm burden: at a clinically plausible ≤1 false alarm/hour, sensitivity improved by only about 8 percentage points over current MAP, and at matched ~74% sensitivity the best neural model produced more false alarms than current MAP. AP gains alone should not be presented as evidence of reduced alarm fatigue. In the separate exploratory 600-surgery 100 Hz waveform + drug-infusion frontier cohort, a pulse-contour + drug LightGBM was the best-ranking model and reduced false alarms by 28–30% versus current MAP at 10–15 minutes at matched or higher sensitivity, whereas end-to-end 100 Hz neural models did not match its AP; this supports rich waveform features and explicit operating-point selection but remains exploratory and requires external validation. External validation and prospective evaluation remain necessary. Primary numeric compute was approximately $1.05 on one NVIDIA L4 GPU; the frontier extension added one short GPU training/evaluation pass on the same L4.

**Keywords:** intraoperative hypotension; machine learning; deep learning; alarm fatigue; VitalDB; calibration; prediction; temporal validation.

---

## 1. Introduction

Intraoperative hypotension is common and associated with acute kidney injury, myocardial injury and other perioperative complications. Early prediction has therefore attracted substantial interest. The Hypotension Prediction Index (HPI) and related waveform models reported that a machine-learning model could predict hypotension several minutes before it occurred [1], and subsequent work explored deep-learning models using arterial pressure waveforms or numeric trends [2]. These results generated enthusiasm that a predictive monitor could give clinicians a useful early warning.

Two methodological issues make this literature harder to interpret than headline AUCs suggest. First, a model that uses current arterial pressure is already a strong predictor of a future low-pressure episode: patients whose current MAP is 68 mmHg are much closer to 65 mmHg than patients at 95 mmHg. If control or negative windows are restricted to unusually stable, high-pressure periods, current pressure alone can look nearly diagnostic, and the incremental value of a complex model shrinks or reverses [3]. Second, average precision, AUROC and average calibration across all decisions do not answer the question a clinician asks at the bedside: how many true episodes will be preceded by an actionable alarm, and how many false alarms will be emitted per monitored hour? A model can improve ranking while producing an unacceptable alarm load.

The Hypotension Prediction Index literature has been criticised for selection bias and optimistic performance estimates [3]. More recently, Yang and colleagues evaluated selection bias and deep-learning-versus-MAP performance using VitalDB, a public high-fidelity surgical database [4,5], and showed that evaluation design materially changes apparent model performance [4; DOI 10.1016/j.bja.2025.03.024]. Our contribution is therefore not the first comparison of deep learning with MAP on VitalDB. It is a reproducible, locked comparison that (i) gives every model the same arterial MAP history, forward-looking risk set, natural prevalence and evaluation keys; (ii) explicitly compares a depth model against a simple current-value-plus-slope trend model and against a gradient-boosted tree model; (iii) retains all decisions with current MAP 65–75 mmHg rather than creating a clean high-MAP control group; (iv) evaluates within-horizon risk separately from a strict-lead target; and (v) reports the alarm burden a clinician would experience at validation-locked operating points.

We asked three primary questions. In adults undergoing surgery with invasive arterial monitoring, does a 1D residual CNN predict a new sustained hypotensive episode within 5 minutes better than a simple current-MAP-plus-trend logistic regression, using identical MAP information? Does the advantage persist across 10- and 15-minute horizons and in the 65–75 mmHg borderline band? And does the better ranking score reduce false alarms per monitored hour at clinically meaningful sensitivity? In a separate exploratory frontier analysis, we then asked whether a 100 Hz arterial waveform and intraoperative drug infusions improve ranking and alarm burden in a subject-locked 600-surgery cohort.

---

## 2. Methods

### 2.1 Data source and cohort flow

VitalDB is a de-identified, single-centre (Seoul National University Hospital) anaesthesia database of surgical cases with multi-parameter vital-sign waveforms and numerics [5]. We used the public metadata snapshots (`cases` and `trks`) and, for the primary locked analysis, downloaded only numeric tracks needed for the analysis. Snapshot SHA-256 values were recorded in the frozen metadata audit. No waveform morphology was used in the primary numeric cohort; the separate exploratory 100 Hz frontier cohort (Section 2.8) downloaded `SNUADC/ART` and 21 `Orchestra/*_RATE` tracks for its 600 selected surgeries only.

From **6,388** surgical cases in VitalDB:

1. **3,724 cases** (3,579 subjects) had `Solar8000/ART_MBP` invasive arterial mean pressure; 3,683 of these were adults (age ≥18 years) with positive recorded surgical overlap (**3,547 subjects**).
2. There were **0 download failures** for cases and tracks; **3,683** cases were processed.
3. After causal signal quality control and decision eligibility, **3,468 cases** had at least one eligible decision: 2,426 train, 521 validation and 521 test cases (pre-QC locked split: 2,482 subjects / 2,584 cases train; 532 / 548 validation; 533 / 551 test; zero subject or case overlap).
4. The final analysis contained **1,009,264 eligible decisions** over **8,410.5 monitored hours** (705,940 train / 5,882.8 h; 151,323 validation / 1,261.0 h; 152,001 test / 1,266.7 h) and **8,635 low-MAP episodes** (7,249 incident, 1,386 left-censored).

**Figure 1** and the interactive dashboard present the full flow. The test set is the only split used for the results reported below; the validation split was used for early stopping, probability recalibration and alarm threshold selection. Test performance was opened once after code and choices were frozen.

### 2.2 Causal signal processing and quality control

Numeric arterial pressure was processed causally at 2-second ticks on the surgical interval `[max(0, opstart), min(caseend, opend))`. For each track, duplicate timestamp/value rows were collapsed; conflicting values at one timestamp were treated as unknown. Each tick used the latest record at or before the tick with age <4 seconds; invalid latest records were not skipped to resurrect older values. No row-index joins, nearest-future assignment, centred filters or backward fill were used.

Arterial MAP was considered valid only when the simultaneous arterial triplet was finite and satisfied `0 ≤ DBP ≤ MAP ≤ SBP ≤ 300`, `20 ≤ MAP ≤ 200` and `SBP − DBP ≥ 5` mmHg. A rapid rise ≥50 mmHg from the preceding valid 2-s tick to MAP ≥150 mmHg flagged a possible flush and invalidated that tick and consecutive ticks ≥150 mmHg for at most 10 seconds. A frozen triplet was flagged from the 16th consecutive identical valid tick (30 s) through the last unchanged tick. HR outside 20–250 beats/min and SpO₂ outside 50–100% were treated as missing for that channel only. All rules were applied identically to features and outcome MAP.

Across all processed ticks, **94.6% of MAP ticks**, **98.45% of HR ticks** and **99.05% of SpO₂ ticks** were valid. Of 1,208,898 potential decision times, 151,357 were excluded because current MAP was <65 mmHg or invalid, and 48,277 because trailing validity was insufficient, leaving 1,009,264 eligible decisions. Brief low runs (<30 ticks) numbered 72,334 and were not counted as episodes.

### 2.3 Episodes, decisions and prediction labels

A **hypotensive episode** was a maximal run of at least 30 consecutive valid 2-second states with MAP <65 mmHg (≥60 seconds) entirely within surgery. Onset was the first low tick; exactly 65 mmHg ended the run, and missing data broke it without bridging. Runs starting at the beginning of the surgical interval or after a gap were left-censored (n=1,386) rather than treated as known new onsets.

A **decision** was evaluated every 30 seconds from `L + 300 s` to `R`. Only the 150 ticks in `(t − 300 s, t]` could be used. Eligibility required a valid current MAP ≥65 mmHg and at least 80% valid MAP ticks in each trailing 1-, 3- and 5-minute window. All other eligible decisions were retained, including recent recovery, earlier low episodes, cases with no events, and all 65–75 mmHg values in both classes. No stable-control sampling or class balancing was applied.

For horizon `H ∈ {300, 600, 900}` seconds, the **cumulative-risk label** was `Y_H(t) = 1` if a new onset satisfied `t < u ≤ t + H`, and 0 otherwise. A decision required complete valid observation through `t + H + 60 s`; otherwise that horizon was marked unknown rather than negative. For the **strict-lead target**, the score at horizon `H` was evaluated against the first onset in `[t + H, t + H + 60 s)` with complete observation through `t + H + 120 s`; earlier first onsets were competing outcomes coded 0 and counted separately. Cumulative risk is therefore not a fixed-lead prediction.

In the test set, complete-follow-up windows were 125,295 at 5 minutes (503 subjects, 517 cases; 4,986 events; prevalence 3.98%), 106,760 at 10 minutes (497 subjects, 511 cases; 7,564 events; 7.09%) and 90,735 at 15 minutes (490 subjects, 504 cases; 8,732 events; 9.62%). Strict-lead windows contained 873, 609 and 450 positive events at 5, 10 and 15 minutes respectively (prevalence 0.72%, 0.59% and 0.51%).

### 2.4 Model ladder

All models used the same `(subjectid, caseid, t, H)` evaluation keys, natural prevalence and unweighted binary log loss. Rows 1–3 were fitted separately per horizon; rows 4–5 shared an encoder with three sigmoid heads and averaged loss over observed labels only. Seed was 2026. Hyperparameters were locked before results.

| Row | Model | Inputs and specification |
|---|---|---|
| 0 | Current MAP | Raw ranking score `−MAP_t`; zero learned parameters. |
| 1 | Trend LR | Logistic regression on current MAP and ordinary least-squares MAP slope over the last 3 minutes (mmHg/min), L2 penalty C=1. |
| 2 | Rich LR | Logistic regression on current value plus trailing 1/3/5-minute summaries (mean, min, max, SD, slope, 10th/50th/90th percentiles, fraction missing), L2 C=1. |
| 3 | LightGBM | Same features as row 2; binary objective, 31 leaves, learning rate 0.05, minimum 100 rows per leaf, ≤500 trees, early stopping after 30 rounds without validation log-loss improvement. |
| 4 | 1D ResNet | Five-minute 2-s trajectory and mask; width-32 kernel-5 stem, three residual blocks of two same-padded kernel-5 convolutions (dilations 1/2/4), GroupNorm + ReLU; final and mean temporal representations concatenated with current MAP. |
| 5 | Temporal Transformer | Same trajectory as row 4; 150 projected tokens, sinusoidal positions, two pre-norm layers, width 32, four heads, feed-forward width 64, dropout 0.1; same readout. Attention never sees beyond `t`. |

**MAP-only** models used MAP alone. **Augmented** models added HR and SpO₂ trajectories/summaries plus age, sex, BMI, ASA class, emergency status, pre-operative hypertension and diabetes, with one-hot categorical fields and missing indicators. Continuous tabular features were median-imputed; neural channels were standardised using training valid ticks and masked entries were set to zero after scaling. Neural models used AdamW (learning rate 0.001, weight decay 0.01), batch size 512, up to 15 epochs and patience 3 on mean validation log loss, restoring the best checkpoint.

### 2.5 Performance metrics, calibration and subgroups

AP was non-interpolated average precision (AUPRC) with natural prevalence as the no-skill baseline. AUROC was computed from raw ranking scores. Probability metrics used a separate validation-fitted monotone logistic recalibration per model and horizon; calibration was summarised by Brier score and 10-bin expected calibration error (ECE; weighted absolute observed minus predicted risk across 10 fixed equal-width probability bins). Primary pooling weighted decisions equally; subject-weighted metrics were also computed and stored.

Pre-specified subgroups included current MAP 65–75 mmHg versus >75 mmHg, surgical department, age <65 versus ≥65 years, and sex. All 65–75 mmHg decisions were retained in both classes; no decisions below 65 mmHg were scored. Sparse strata are reported as support, not as independent claims.

### 2.6 Clinical alarm replay

Alarm replay ran chronologically within each case on every decision eligible from past data alone, including decisions later censored. An alarm was emitted when score ≥threshold and at least 5 minutes had elapsed since the last emitted alarm; repeat alerts were permitted if the score remained high. Cooldown reset only at case boundaries, and censored alarms still consumed cooldown.

For each horizon an episode had an **actionable opportunity** if at least one decision with complete `H` follow-up fell in `[u − H, u − 60 s]` and `u` was its first upcoming onset. Actionable sensitivity was credited episodes divided by episodes with opportunity. Overlapping positive windows were never counted as distinct detected episodes: the earliest actionable alarm was credited; later alarms for the same event were duplicates; alarms <60 seconds before an otherwise uncredited onset were late; alarms with no onset in `(t, t + H]` were false; alarms with incomplete follow-up or during cooldown were unassessable. False alarms per hour were false alarms divided by `30 × number of complete-H eligible decisions / 3600`, including cooldown time in exposure. Lead time was the median and IQR of `u − t` among credited episodes.

Thresholds were selected on validation only: all distinct raw-score values for current MAP and 1,001 empirical quantiles for other models. For validation targets of 80% and 85% actionable sensitivity, the threshold minimising false alarms/hour among those meeting the target was chosen; if the target was infeasible, the protocol fallback locked the model at its maximum validation sensitivity. The ≤1 false alarm/hour threshold was also locked on validation. Test thresholds were never retuned.

### 2.7 Uncertainty and compute

Uncertainty was estimated by bootstrapping test **subjects** with replacement 2,000 times (seed 2026), preserving all surgeries, times, alarms and multiplicities. Identical draws were applied to every model; pooled metrics, paired differences and alarm metrics were recomputed. Percentile 95% CIs are reported conditional on this training run, with models, recalibration and thresholds fixed. Only the 5-min 1D ResNet minus trend-logistic AP difference was confirmatory; other contrasts are exploratory.

The primary locked numeric study performed no waveform download, architecture sweep or test-driven reruns. Total compute for the primary study was approximately **$1.05 on one NVIDIA L4 GPU** (GPU instance for the neural fits; data preparation, classical models and evaluation ran on CPU). All code, weights, predictions, logs and manifests were copied to durable storage before teardown.

### 2.8 Exploratory 100 Hz waveform and drug-infusion frontier cohort

After the primary numeric analysis was locked, we added a separate exploratory frontier cohort to test whether 100 Hz arterial waveform morphology and intraoperative drug infusions change ranking or alarm burden. Selection was deterministic and subject-locked. From the numeric split-eligible pool (cases with both `Solar8000/ART_MBP` and `SNUADC/ART`), 420 train / 90 validation / 90 test surgeries (600 total; 413/88/89 subjects) were allocated across surgical departments in proportion to the eligible pool and ranked within stratum by any `Orchestra/*_RATE` coverage, number of rate tracks, and a SHA-256 hash of the case identifier; subject and case overlap across splits was zero. All 600 selected cases had at least one drug-rate track (propofol `Orchestra/PPF20_RATE` 489, remifentanil `Orchestra/RFTN20_RATE` 558, norepinephrine 50, phenylephrine 84; 580 had propofol or remifentanil). This is a drug-track-enriched subset and is distinct from the full 3,683-case processed numeric cohort.

Each frontier decision used a 30-second, 100 Hz `SNUADC/ART` window (3,000 samples) plus all 21 `Orchestra/*_RATE` infusion tracks. Waveform samples were standardised using training-only pixel mean 83.47 mmHg and SD 21.86 mmHg, clipped to ±8 SD and set to zero when causal waveform QC failed (missing, flatline, clipping, range or insufficient window). Of 200,560 eligible 30-s decisions in 575 cases with at least one decision (403/87/85 train/validation/test; 138,065/28,961/33,534 decisions), 198,884 (99.2%) passed waveform QC (596.7 million samples overall; 410.8 million in training). Labels, the 30-s decision grid, 5/10/15-min horizons, 300-s cooldown alarm replay, validation-locked thresholds, recalibration and 2,000-replicate subject-cluster bootstrap were identical to the primary protocol.

Six rows were evaluated: **A**, numeric current MAP; **B**, numeric MAP + 3-min OLS trend logistic regression; **C**, numeric-only LightGBM on 99 2-s MAP/HR/SpO₂ summaries plus static features; **D**, LightGBM on numeric features + 39 pulse-contour features derived from the 100 Hz waveform + 84 drug-rate features from the 21 tracks; **E**, end-to-end 100 Hz MultiScaleResNet with numeric MAP/drug fusion; and **F**, end-to-end 100 Hz PatchTST with numeric MAP/drug fusion. The frontier analysis is exploratory: test metrics were computed once after validation-locked model selection, all frontier contrasts are descriptive, and no frontier result changed the primary locked study.

---

## 3. Results

### 3.1 Cohort, signal validity and decision support

The locked flow from 6,388 VitalDB cases to the test set is shown in **Figure 1** and summarised in **Table 1**. After exclusions for absent invasive arterial MAP, paediatric age or absent surgical overlap, 3,683 adult cases were processed (3,547 subjects). After causal QC, 3,468 cases contributed at least one eligible decision and the total eligible decision count was 1,009,264 over 8,410.5 monitored hours. MAP was valid for 94.6% of ticks, HR for 98.45% and SpO₂ for 99.05%. The 1,208,898 potential decisions were reduced by 151,357 current-low/invalid exclusions and 48,277 trailing-validity exclusions; no decisions with current MAP <65 mmHg entered the label set.

**Table 1. Cohort flow from VitalDB cases to analysable decisions.**

| Stage | Cases | Subjects | Decisions | Monitored hours |
|---|---:|---:|---:|---:|
| All VitalDB surgical cases | 6,388 | 6,090 | — | — |
| Invasive arterial MAP (`Solar8000/ART_MBP`) | 3,724 | 3,579 | — | — |
| Adult (≥18 y) with recorded surgical overlap | 3,683 | 3,547 | — | — |
| Processed; 0 download failures | 3,683 | — | 1,208,898 potential | — |
| Eligible after causal QC | 3,468* | 3,547 | 1,009,264 | 8,410.5 |
| — Train | 2,426 | 2,482 | 705,940 | 5,882.8 |
| — Validation | 521 | 532 | 151,323 | 1,261.0 |
| — Test | 521 | 533 | 152,001 | 1,266.7 |

\*3,468 = 2,426 train + 521 validation + 521 test cases with at least one eligible decision. Pre-QC split counts were 2,482/2,584 (train), 532/548 (validation), 533/551 (test) subjects/cases, with zero subject or case overlap. Low-MAP episodes: 8,635 total (7,249 incident, 1,386 left-censored); brief low runs <30 ticks: 72,334.

### 3.2 Primary comparison and model ladder at 5 minutes

The primary confirmatory comparison was met. At the 5-minute horizon, **1D ResNet achieved AP 0.290 (95% CI 0.260–0.321) compared with 0.233 (0.208–0.259) for trend logistic regression**, a paired difference of **+0.0568 (95% CI +0.0376 to +0.0767)** (2,000 valid subject-cluster bootstrap replicates). Against current MAP alone, the difference was +0.0733 (+0.0554 to +0.0946); against LightGBM it was +0.0097 (+0.0010 to +0.0181). All models clearly exceeded the no-skill prevalence of 3.98% (Figure 1, Table 2).

**Table 2. Test performance at the 5-minute horizon (decision-weighted; 125,295 windows, 4,986 events, prevalence 3.98%).**

| Model | MAP-only AP (95% CI) | MAP-only AUROC (95% CI) | Augmented AP (95% CI) | Augmented AUROC (95% CI) |
|---|---:|---:|---:|---:|
| Current MAP | 0.216 (0.192–0.241) | 0.844 (0.828–0.861) | 0.216 (0.192–0.241) | 0.844 (0.828–0.861) |
| Trend LR | 0.233 (0.208–0.259) | 0.845 (0.829–0.861) | 0.233 (0.208–0.259) | 0.845 (0.829–0.861) |
| Rich LR | 0.233 (0.209–0.260) | 0.870 (0.857–0.884) | 0.235 (0.209–0.265) | 0.870 (0.857–0.884) |
| LightGBM | 0.280 (0.252–0.311) | 0.882 (0.870–0.894) | 0.269 (0.238–0.305) | 0.881 (0.868–0.893) |
| 1D ResNet | 0.290 (0.260–0.321) | 0.885 (0.873–0.897) | 0.274 (0.243–0.308) | 0.882 (0.870–0.894) |
| Temporal Transformer | 0.273 (0.246–0.302) | 0.881 (0.869–0.893) | 0.276 (0.245–0.311) | 0.881 (0.869–0.893) |

AUROC showed the same ordering at the top but smaller spread: 1D ResNet 0.885, LightGBM 0.882, transformer 0.881, rich logistic 0.870, trend 0.845 and current MAP 0.844. Current MAP and trend logistic were essentially indistinguishable by AUROC (difference −0.0006, 95% CI −0.0013 to +0.00004), whereas trend logistic improved AP by +0.0165 over current MAP (current minus trend −0.0165, −0.0228 to −0.0114).

### 3.3 Horizon effects and augmented inputs

AP rose with horizon because prevalence rose (3.98%, 7.09%, 9.62% at 5, 10 and 15 minutes), so AP values are not comparable across horizons without their no-skill baselines. Discrimination fell with horizon: 1D ResNet AP was 0.322 (95% CI 0.285–0.360) at 10 minutes and 0.353 (0.309–0.397) at 15 minutes, with AUROC 0.839 and 0.812. The ResNet advantage over trend logistic persisted at 10 minutes (ΔAP +0.0572, +0.0395 to +0.0773) and 15 minutes (+0.0488, +0.0294 to +0.0692); both are exploratory (Table 3).

**Table 3. MAP-only discrimination across horizons (test set; decision-weighted).**

| Model | 5-min AP | 5-min AUROC | 10-min AP | 10-min AUROC | 15-min AP | 15-min AUROC |
|---|---:|---:|---:|---:|---:|---:|
| Current MAP | 0.216 | 0.844 | 0.258 | 0.791 | 0.297 | 0.766 |
| Trend LR | 0.233 | 0.845 | 0.265 | 0.790 | 0.304 | 0.765 |
| Rich LR | 0.233 | 0.870 | 0.268 | 0.819 | 0.306 | 0.792 |
| LightGBM | 0.280 | 0.882 | 0.308 | 0.834 | 0.345 | 0.807 |
| 1D ResNet | 0.290 | 0.885 | 0.322 | 0.839 | 0.353 | 0.812 |
| Temporal Transformer | 0.273 | 0.881 | 0.306 | 0.833 | 0.342 | 0.807 |

Adding HR, SpO₂ and pre-operative covariates did not improve discrimination. At 5 minutes, augmented 1D ResNet AP was 0.274 versus 0.290 MAP-only; augmented LightGBM was 0.269 versus 0.280; augmented rich logistic was 0.235 versus 0.233; only the transformer was marginally higher (0.276 versus 0.273) and its AUROC was unchanged (0.881). The pattern persisted at 10 minutes (ResNet 0.307 versus 0.322) and 15 minutes (0.346 versus 0.353). Thus, extra non-MAP inputs added complexity without a reliable gain in this cohort.

### 3.4 Calibration

Validation-fitted monotone logistic recalibration produced low calibration error, with neural models best calibrated. At 5 minutes, Brier score was 0.0322 for 1D ResNet, 0.0325 for LightGBM, 0.0326 for the transformer, 0.0338 for rich logistic, and 0.0342 for both current MAP and trend logistic. Ten-bin ECE was 0.0036 for 1D ResNet, 0.0033 for the transformer, 0.0041 for LightGBM, 0.0094 for rich logistic, 0.0122 for current MAP and 0.0128 for trend logistic. ECE increased with horizon but remained lowest for the neural models (15-min: ResNet 0.0095, transformer 0.0087, LightGBM 0.0102 versus current MAP 0.0232; Table 4). Full reliability-bin data are available in the verified JSON and dashboard.

### 3.5 The 65–75 mmHg gray zone

We retained all **39,753 of 152,001 test decisions (26.2%)** with current MAP 65–75 mmHg in both classes; no decisions below 65 mmHg were scored. At the 5-minute horizon, 33,099 decisions with complete follow-up lay in the 65–75 mmHg band (3,970 events; prevalence 12.0%) and 92,196 in the >75 mmHg band (1,016 events; 1.1%). Performance in the hard band was substantially higher than in the >75 mmHg band for every model, because events were much more frequent near the threshold: 1D ResNet AP 0.332 and AUROC 0.779 in the 65–75 band versus 0.082 and 0.809 in the >75 band (Table 5). The ranking of models was similar across bands: 1D ResNet had the highest AP in both bands (0.332 and 0.082), and current MAP was lowest (0.252 and 0.021). The subgroup analysis therefore supports the strong primary result without relying on a high-pressure control group; at the same time, the low absolute AP in the >75 mmHg band shows how rare new events are among patients currently well above threshold.

**Table 4. Calibration (Brier score and 10-bin ECE) and strict-lead AUROC across horizons, MAP-only.**

| Model | Brier 5m | ECE 5m | Brier 10m | ECE 10m | Brier 15m | ECE 15m | Strict AUROC 5m | Strict AUROC 10m | Strict AUROC 15m |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Current MAP | 0.0342 | 0.0122 | 0.0592 | 0.0209 | 0.0782 | 0.0232 | 0.738 | 0.666 | 0.645 |
| Trend LR | 0.0342 | 0.0128 | 0.0592 | 0.0195 | 0.0782 | 0.0225 | 0.737 | 0.670 | 0.654 |
| Rich LR | 0.0338 | 0.0094 | 0.0581 | 0.0133 | 0.0763 | 0.0171 | 0.766 | 0.693 | 0.686 |
| LightGBM | 0.0325 | 0.0041 | 0.0563 | 0.0078 | 0.0740 | 0.0102 | 0.778 | 0.704 | 0.692 |
| 1D ResNet | 0.0322 | 0.0036 | 0.0558 | 0.0072 | 0.0735 | 0.0095 | 0.780 | 0.701 | 0.698 |
| Temporal Transformer | 0.0326 | 0.0033 | 0.0564 | 0.0066 | 0.0741 | 0.0087 | 0.771 | 0.700 | 0.696 |

**Table 5. Performance in the hard 65–75 mmHg band versus >75 mmHg band at 5 minutes (MAP-only, decision-weighted).**

| Model | 65–75 AP | 65–75 AUROC | >75 AP | >75 AUROC |
|---|---:|---:|---:|---:|
| Current MAP | 0.252 | 0.720 | 0.021 | 0.661 |
| Trend LR | 0.272 | 0.724 | 0.022 | 0.661 |
| Rich LR | 0.270 | 0.757 | 0.063 | 0.762 |
| LightGBM | 0.319 | 0.773 | 0.083 | 0.803 |
| 1D ResNet | 0.332 | 0.779 | 0.082 | 0.809 |
| Temporal Transformer | 0.313 | 0.770 | 0.074 | 0.802 |

Support: 65–75 band n=33,099 decisions (3,970 events; 12.0% prevalence); >75 band n=92,196 (1,016 events; 1.1%); 39,753 total test decisions had current MAP 65–75 mmHg (26.2% of all 152,001 eligible test decisions).

### 3.6 Strict-lead versus cumulative-risk discrimination

Discrimination for the strict-lead target was markedly lower than for cumulative risk, as expected from the much narrower target and lower prevalence. At 5 minutes, 1D ResNet strict-lead AUROC was 0.780 (AP 0.0207; 873 positives; prevalence 0.72%) versus cumulative-risk AUROC 0.885 (AP 0.290). Strict-lead AUROC declined to 0.701 at 10 minutes and 0.698 at 15 minutes, while cumulative-risk AUROC was 0.839 and 0.812. Current MAP strict-lead AUROC was 0.738, 0.666 and 0.645 across the same horizons. The ResNet advantage over current MAP for the strict target was +0.043 AUROC at 5 minutes (0.780 versus 0.738) but only +0.035 at 10 minutes and +0.053 at 15 minutes; it did not preserve the size of the cumulative-risk separation. Cumulative-risk performance therefore should not be described as fixed-lead prediction accuracy.

### 3.7 Clinical alarm replay

At the 5-minute horizon, 1,046 incident test episodes were observed and **679 (64.9%)** had an actionable opportunity (a complete-follow-up decision in `[u − 300 s, u − 60 s]`). Recorded surgery exposure was 1,555.7 hours. The 10- and 15-minute horizons had 625 (59.8%) and 571 (54.6%) episodes with opportunity respectively.

**The 80% and 85% sensitivity targets were not achievable on validation for any of the six models at 5 minutes** (maximum validation actionable sensitivity 75.2–76.7%). The protocol fallback therefore locked each model at its maximum validation sensitivity. Under that fallback, test actionable sensitivity was similar across models (73.5–74.8%) but false alarms per hour varied more than twofold: 4.97 (rich LR) and 5.53 (LightGBM) were lower than current MAP (7.19), whereas the transformer (9.13) and 1D ResNet (10.16) were worse (**Table 6A**, Figure 2). Test sensitivity was not higher for 1D ResNet (74.1%) than for trend LR (74.8%) at this fallback. At the validation-locked ≤1 false alarm/hour threshold, test sensitivity was 38.7–49.0%: current MAP 40.9%, trend LR 45.8%, rich LR 38.7%, LightGBM 48.6%, 1D ResNet 49.0% and transformer 46.8% (**Table 6B**). The 1D ResNet gain over current MAP was +8.1 percentage points, and LightGBM gained +7.7 points; false alarms per hour were 0.95–1.04 across all models. Median actionable warning time was 2.1–2.5 minutes, with IQR approximately 1.4–3.6 minutes. Actionable PPV at ≤1 false alarm/hour was 18.2–21.4%; duplicate alarms were zero for all models because the 5-minute cooldown prevented repeat alarms for the same episode at these thresholds. Unassessable alarms (362–395 per model at ≤1 FA/hr; 1,275–2,488 at the fallback) remained separate from false alarms and are included in the conservative burden calculation in the JSON.

**Table 6A. Alarm replay at 5 minutes, MAP-only, validation-locked 80% and 85% targets (both infeasible; identical fallback threshold = maximum validation sensitivity).**

| Model | Validation max sensitivity | Test sensitivity (95% CI) | False alarms/hr (95% CI) | Lead min median (IQR) | Credited / late / false / unassess. | PPV |
|---|---:|---:|---:|---:|---:|---:|
| Current MAP | 76.4% | 74.4% [71.1–77.6] | 7.19 [6.84–7.53] | 2.7 (1.7–4.0) | 505 / 141 / 7,507 / 1,692 | 6.2% |
| Trend LR | 76.5% | 74.8% [71.4–78.1] | 7.02 [6.67–7.36] | 2.8 (1.7–4.0) | 508 / 141 / 7,328 / 1,654 | 6.4% |
| Rich LR | 76.7% | 73.5% [70.1–76.8] | 4.97 [4.64–5.29] | 2.7 (1.8–3.9) | 499 / 146 / 5,193 / 1,275 | 8.5% |
| LightGBM | 75.6% | 74.4% [71.2–77.7] | 5.53 [5.23–5.82] | 2.8 (1.8–3.9) | 505 / 137 / 5,774 / 1,459 | 7.9% |
| 1D ResNet | 75.2% | 74.1% [71.2–77.1] | 10.16 [9.95–10.35] | 2.8 (1.8–3.9) | 503 / 139 / 10,606 / 2,488 | 4.5% |
| Temporal Transformer | 76.0% | 74.2% [71.1–77.5] | 9.13 [8.87–9.39] | 2.7 (1.7–3.9) | 504 / 142 / 9,532 / 2,261 | 5.0% |

**Table 6B. Alarm replay at 5 minutes, MAP-only, validation-locked ≤1 false alarm/hour.**

| Model | Validation sensitivity / FA per hr | Test sensitivity (95% CI) | False alarms/hr (95% CI) | Lead min median (IQR) | Credited / late / false / unassess. | PPV |
|---|---:|---:|---:|---:|---:|---:|
| Current MAP | 38.3% / 0.90 | 40.9% [36.9–45.0] | 0.95 [0.84–1.05] | 2.5 (1.5–3.6) | 278 / 227 / 988 / 362 | 18.6% |
| Trend LR | 40.9% / 0.99 | 45.8% [41.6–49.8] | 1.04 [0.92–1.15] | 2.5 (1.5–3.6) | 311 / 234 / 1,086 / 395 | 19.1% |
| Rich LR | 39.4% / 0.99 | 38.7% [34.9–42.9] | 0.96 [0.85–1.07] | 2.4 (1.4–3.7) | 263 / 176 / 1,006 / 386 | 18.2% |
| LightGBM | 44.9% / 1.00 | 48.6% [44.3–53.0] | 0.97 [0.86–1.07] | 2.2 (1.4–3.4) | 330 / 200 / 1,009 / 371 | 21.4% |
| 1D ResNet | 50.9% / 0.99 | 49.0% [45.0–53.4] | 0.99 [0.88–1.10] | 2.3 (1.4–3.4) | 333 / 205 / 1,031 / 384 | 21.2% |
| Temporal Transformer | 51.4% / 0.98 | 46.8% [42.5–51.5] | 0.96 [0.86–1.06] | 2.1 (1.4–3.3) | 318 / 189 / 1,001 / 368 | 21.1% |

At 10- and 15-minute horizons the 80% and 85% validation targets were feasible for all six models, but the locked operating points still did not favour deep learning uniformly. At 10 minutes, test sensitivity at the validation-locked 80% target was 84.5% for current MAP, 83.0% for trend LR, 78.7% for rich LR, 80.8% for LightGBM, 78.9% for 1D ResNet and 77.4% for the transformer (false alarms/hr 4.05, 3.87, 2.20, 2.09, 2.04 and 1.88 respectively). At 15 minutes, test sensitivity was 80.6%, 81.1%, 77.9%, 79.9%, 80.2% and 77.6% at 3.39, 3.50, 2.33, 2.31, 2.34 and 2.13 false alarms/hr. Thus, the ML advantage in ranking did not consistently convert into a sensitivity advantage at fixed false-alarm burden.

### 3.8 Exploratory 100 Hz waveform and drug-infusion frontier cohort

The exploratory frontier cohort selected **600 subject-locked surgeries** (420/90/90 train/validation/test; 413/88/89 subjects; 360 male/240 female; mean age 59.0 years, range 18–92; general surgery 383, thoracic 177, gynecology 30, urology 10). All 600 had at least one `Orchestra/*_RATE` drug track, including propofol in 489 and remifentanil in 558 (580 had propofol or remifentanil). This is a drug-track-enriched subset and is distinct from the 3,683-case processed numeric cohort. After applying the same eligibility and causal QC rules, **575 cases** (403/87/85) contributed **200,560 eligible 30-s decisions** (138,065/28,961/33,534) and **198,884 (99.2%)** 30-s 100 Hz waveform windows passed QC (596.7 million samples overall; 410.8 million in training). The test split comprised 85 cases contributing decisions (84 subjects with evaluable windows) and 33,534 decisions over 373.3 recorded surgery hours: 5-min 27,500 complete-follow-up windows with 1,610 events (prevalence 5.85%), 10-min 23,281 windows with 2,222 events (9.54%) and 15-min 19,589 windows with 2,441 events (12.46%). The 65–75 mmHg band was retained in both classes (11,201 of 33,534 test decisions, 33.4%). Because prevalence differs from the primary numeric cohort, AP values are not directly comparable across cohorts.

### 3.9 Ranking performance of the frontier rows

**Table 7. Test discrimination in the exploratory 100 Hz waveform frontier cohort (decision-weighted; Rows A–F).**

| Row | Model | 5-min AUROC | 5-min AP | 10-min AUROC | 10-min AP | 15-min AUROC | 15-min AP |
|---|---|---:|---:|---:|---:|---:|---:|
| A | Current MAP | 0.822 | 0.258 | 0.778 | 0.315 | 0.752 | 0.351 |
| B | Trend LR | 0.822 | 0.280 | 0.775 | 0.334 | 0.752 | 0.371 |
| C | Numeric LightGBM | 0.868 | 0.305 | 0.825 | 0.362 | 0.796 | 0.362 |
| D | **Pulse-contour + drugs LightGBM** | **0.872** | **0.303** | **0.848** | **0.363** | **0.819** | **0.375** |
| E | 100 Hz MultiScaleResNet + drugs | 0.847 | 0.213 | 0.809 | 0.266 | 0.785 | 0.297 |
| F | 100 Hz PatchTST + drugs | 0.840 | 0.205 | 0.801 | 0.255 | 0.776 | 0.283 |

Row D (LightGBM on numeric + 100 Hz pulse-contour + drug-rate features) had the **highest test AUROC at every horizon** (0.872, 0.848, 0.819), ahead of numeric LightGBM (0.868, 0.825, 0.796) and both end-to-end 100 Hz neural models (ResNet 0.847, 0.809, 0.785; PatchTST 0.840, 0.801, 0.776). On AP, Row D was essentially tied with numeric LightGBM at 5 minutes (0.303 versus 0.305) and higher at 10 and 15 minutes (0.363 versus 0.362; 0.375 versus 0.362). It beat both end-to-end waveform models at every horizon. At 5 minutes, AP was 0.303 for Row D versus 0.213 for 100 Hz ResNet (Δ +0.090, 95% CI +0.040 to +0.143) and 0.205 for 100 Hz PatchTST (Δ +0.098, 95% CI +0.041 to +0.155); at 10 minutes 0.363 versus 0.266 and 0.255, and at 15 minutes 0.375 versus 0.297 and 0.283. Against current MAP, Row D gained +0.046 AP and +0.050 AUROC at 5 minutes (0.303 versus 0.258; 0.872 versus 0.822) and +0.024 AP / +0.067 AUROC at 15 minutes.

### 3.10 Alarm replay in the waveform frontier at 10 and 15 minutes

At 10 and 15 minutes the 80% actionable-sensitivity target was feasible on validation for all six frontier rows, so thresholds were locked on validation without fallback. At 10 minutes, Row D emitted **3.59 false alarms/hr** (95% CI 2.93–4.24) versus **5.10** (4.44–5.77) for current MAP (**−29.7%**) while achieving **85.5%** (81.6–89.5) actionable sensitivity versus 84.1% (79.5–88.3), with a median warning of 5.4 minutes (IQR 2.5–7.8). At 15 minutes, Row D emitted **3.49** (2.82–4.15) versus **4.84** (4.20–5.49) false alarms/hr (**−28.0%**), with sensitivity 81.3% (75.8–86.2) versus 80.8% (74.6–86.3) and a median warning of **7.0 minutes** (IQR 2.9–11.5; 7.05 minutes in the JSON) (**Table 8A**, Figure 4). End-to-end ResNet and PatchTST achieved lower test sensitivity at their locked thresholds (10 min: 79.2% and 75.8%; 15 min: 75.8% and 75.8%) at 3.69/3.20 and 3.82/3.48 false alarms/hr. Numeric LightGBM had fewer false alarms (3.13 and 2.89/hr) but lower sensitivity (80.7% and 76.4%). At the validation-locked ≤1 false alarm/hour threshold (**Table 8B**), Row D sensitivity was **59.4%** (49.0–68.5) at 10 minutes and **59.9%** (50.5–68.9) at 15 minutes, versus 51.2% (43.0–59.4) and 51.1% (42.3–59.5) for current MAP; test false alarms were 1.16 and 1.30/hr (current MAP 1.11 and 1.05/hr). At 5 minutes the 80% target was again unachievable on validation for all six rows; under the validation-maximum fallback Row D had 10.63 false alarms/hr at 77.0% test sensitivity versus 10.28/hr at 75.3% for current MAP (100 Hz ResNet 10.11/hr at 75.7%; PatchTST 8.75/hr at 72.8%). Thus, the frontier advantage appeared at horizons where the 80% sensitivity target was feasible, and not at 5 minutes where it was not.

**Table 8A. Waveform frontier alarm replay at the validation-locked 80% actionable-sensitivity target (10 and 15 minutes).**

| Row | Model | 10-min sensitivity (95% CI) | 10-min FA/hr (95% CI) | 10-min lead min (IQR) | 15-min sensitivity (95% CI) | 15-min FA/hr (95% CI) | 15-min lead min (IQR) |
|---|---|---:|---:|---:|---:|---:|---:|
| A | Current MAP | 84.1% [79.5–88.3] | 5.10 [4.44–5.77] | 5.1 (2.5–7.6) | 80.8% [74.6–86.3] | 4.84 [4.20–5.49] | 6.7 (2.8–11.0) |
| B | Trend LR | 81.2% [75.3–86.5] | 4.77 [4.13–5.45] | 5.3 (2.6–7.8) | 78.6% [71.3–84.9] | 4.21 [3.62–4.85] | 6.0 (2.7–11.1) |
| C | Numeric LightGBM | 80.7% [75.9–84.8] | 3.13 [2.60–3.68] | 5.1 (2.8–7.7) | 76.4% [68.4–83.5] | 2.89 [2.34–3.41] | 6.5 (2.8–11.0) |
| D | **Pulse-contour + drugs LightGBM** | **85.5% [81.6–89.5]** | **3.59 [2.93–4.24]** | **5.4 (2.5–7.8)** | **81.3% [75.8–86.2]** | **3.49 [2.82–4.15]** | **7.0 (2.9–11.5)** |
| E | 100 Hz MultiScaleResNet + drugs | 79.2% [73.4–84.8] | 3.69 [3.05–4.33] | 5.1 (2.8–7.5) | 75.8% [69.0–82.0] | 3.82 [3.19–4.48] | 6.6 (3.0–10.9) |
| F | 100 Hz PatchTST + drugs | 75.8% [70.8–81.1] | 3.20 [2.57–3.83] | 5.0 (2.6–7.4) | 75.8% [70.8–81.2] | 3.48 [2.79–4.15] | 6.0 (2.6–10.6) |

**Table 8B. Waveform frontier alarm replay at the validation-locked ≤1 false alarm/hour threshold.**

| Row | Model | 10-min sensitivity (95% CI) | 10-min FA/hr (95% CI) | 15-min sensitivity (95% CI) | 15-min FA/hr (95% CI) |
|---|---|---:|---:|---:|---:|
| A | Current MAP | 51.2% [43.0–59.4] | 1.11 [0.86–1.37] | 51.1% [42.3–59.5] | 1.05 [0.80–1.31] |
| B | Trend LR | 52.2% [44.4–59.5] | 1.15 [0.89–1.44] | 57.1% [47.5–65.9] | 1.30 [1.00–1.62] |
| C | Numeric LightGBM | 52.2% [42.1–62.4] | 0.95 [0.68–1.27] | 47.3% [35.5–59.0] | 1.02 [0.71–1.35] |
| D | **Pulse-contour + drugs LightGBM** | **59.4% [49.0–68.5]** | 1.16 [0.78–1.58] | **59.9% [50.5–68.9]** | 1.30 [0.88–1.77] |
| E | 100 Hz MultiScaleResNet + drugs | 38.6% [29.3–49.3] | 1.19 [0.84–1.56] | 44.0% [33.0–56.7] | 1.20 [0.80–1.62] |
| F | 100 Hz PatchTST + drugs | 37.7% [27.3–48.2] | 1.08 [0.66–1.52] | 40.1% [30.8–50.4] | 1.13 [0.70–1.60] |

---

## 4. Discussion

### 4.1 Principal findings

In 1,009,264 intraoperative decisions from 3,468 VitalDB surgical cases with invasive arterial monitoring, a 1D residual CNN improved prediction of a new sustained hypotensive episode within 5 minutes of a simple current-MAP-plus-slope logistic regression: ΔAP +0.0568 (95% CI +0.0376 to +0.0767), using identical arterial pressure information and identical forward risk sets. The improvement persisted at 10 and 15 minutes and was present in the clinically hard 65–75 mmHg band, which we retained in full rather than excluding as a gray zone. Neural models were also well calibrated (5-min ECE 0.0033–0.0036 for transformer and 1D ResNet). These results confirm that sequence architecture carries real information beyond a linear trend in arterial MAP.

The exploratory 100 Hz frontier cohort gave a second, more granular answer about signal and alarm burden. When 100 Hz arterial waveform morphology and all 21 drug-rate tracks were available in a separate 600-surgery subject-locked cohort, a feature-engineered LightGBM (Row D) achieved the best ranking (AUROC 0.872, 0.848 and 0.819 at 5, 10 and 15 minutes) and beat both end-to-end 100 Hz neural models by about 0.09 AP at 5 minutes, while essentially tying numeric LightGBM on AP. Unlike the primary numeric ladder, this advantage coincided with a clear alarm benefit at the horizons where the 80% target was feasible: at 10 and 15 minutes Row D reduced false alarms by 29.7% and 28.0% versus current MAP at slightly higher sensitivity, with median warnings of 5.4 and 7.0 minutes. This suggests that pulse-contour morphology plus drug context carries useful information and that alarm burden can improve when the operating point is matched to a feasible sensitivity target. It does not show that end-to-end deep learning on raw 100 Hz waveforms is superior; here it was not. Because the frontier cohort was smaller (85 test cases contributing decisions) and selected for drug-track coverage, these findings are exploratory.

The clinical alarm analysis tells a more cautious story. At 5 minutes, no model could reach an 80% or 85% actionable-sensitivity target on validation; at the protocol fallback (~74% test sensitivity) false alarms ranged from 5.0 to 10.2 per hour, and 1D ResNet had the highest false-alarm burden (10.16/hr) despite its best AP. At a validation-locked ≤1 false alarm/hour, deep models improved actionable sensitivity by about 8 percentage points over current MAP (49.0% versus 40.9%) but still missed about half of episodes with an opportunity and emitted roughly one false alarm per hour. The ranking gain is real; the claim that it "cuts alarm fatigue" is not supported uniformly.

### 4.2 Why AP gains did not translate into uniform alarm relief

Three mechanisms explain the gap between ranking metrics and alarm performance. First, AP rewards separating the ordering of all decisions, including many low-risk decisions that will never trigger an alarm; alarm operating points depend on the extreme right tail near the chosen threshold. A model can improve overall ranking by correctly ordering low-probability decisions without improving the threshold region that determines alarms. Second, our primary endpoint evaluated cumulative risk over a 5-minute window; a decision at 2 seconds before an onset and one at 4 minutes 59 seconds before an onset both count as positives. The alarm replay only credits alarms at least 60 seconds before onset and within the actionable window; differences in the shape of predicted risk near onset are not captured by AP. Third, the no-skill baseline (prevalence 3.98%) is small, so AP differences look large in relative terms while absolute shifts at a 1-FA/hr threshold are modest.

The model ordering also reversed between the two clinical framings. At ~74% sensitivity, the two tree/linear models with lower AP (rich LR 0.233, LightGBM 0.280) produced fewer false alarms (4.97 and 5.53/hr) than the neural models with higher AP (ResNet 0.290, transformer 0.273; 10.16 and 9.13/hr). At ≤1 FA/hr, ResNet and LightGBM were similar (49.0% and 48.6%) and both improved over current MAP (40.9%). This should caution against selecting a model for deployment on AP alone; alarm burden at the locked operating point must be reported alongside discrimination. At 10 and 15 minutes, where the 80% target was feasible, current MAP and trend LR often achieved equal or higher test sensitivity than the neural models at the same locked thresholds. A potential explanation is that at longer horizons the neural risk score is less monotonic in current pressure, and the validation-locked threshold does not transfer perfectly to the test prevalence of events.

The frontier cohort partially qualifies this pattern and points to two levers that matter. First, richer input matters: adding 100 Hz pulse-contour features and drug-rate tracks improved ranking over the numeric ladder and over both end-to-end waveform models in this smaller cohort. Second, feasibility of the operating point matters: at 10 and 15 minutes, where the 80% validation target was achievable, Row D achieved slightly higher test sensitivity with 28–30% fewer false alarms than current MAP; at 5 minutes, where the target was again infeasible and the fallback threshold was used, Row D did not reduce false alarms (10.63 versus 10.28/hr). The contrasting 5-minute result is a direct reminder that the same model can look favourable or unfavourable depending on whether the clinical target the threshold was locked to is actually attainable.

### 4.3 Selection bias, gray-zone retention and comparison with prior work

Enevoldsen and Vistisen [3] showed that the apparent performance of the Hypotension Prediction Index can be overestimated when control windows are selected to be unusually stable and high-MAP, making current pressure nearly diagnostic by construction. Yang et al. [4] examined selection bias and deep-learning versus MAP performance on VitalDB specifically. Our design responds to both concerns: every eligible decision with MAP ≥65 mmHg is included, all 65–75 mmHg decisions are retained in positive and negative classes, and labels are forward-looking rather than event-centred. We do not claim to reproduce HPI [1] or prior waveform models [2]. The primary locked cohort used numeric arterial MAP only; the separate exploratory 100 Hz frontier cohort added raw `SNUADC/ART` waveform windows and all 21 drug-rate tracks in 600 drug-track-enriched surgeries, but it is an internal comparison of feature-engineered versus end-to-end architectures, not a reproduction or external validation of HPI.

Our results are consistent with the idea that deep learning adds modest but real ranking value beyond current MAP and a linear trend, while the largest share of discriminative information is already in the current pressure. The incremental AP of ResNet over current MAP at 5 minutes (+0.0733) is larger than over trend LR (+0.0568), showing that the simple slope adds some information but not all. The 65–75 mmHg subgroup is particularly informative: AP was 0.332 for ResNet versus 0.252 for current MAP, and AUROC 0.779 versus 0.720, in 33,099 scored decisions with 12.0% prevalence. Retaining these decisions matters: excluding them would make the problem easier and inflate apparent discrimination, as well as misrepresenting the clinical ambiguity at the threshold. At the same time, event rates are much lower above 75 mmHg (1.1% prevalence), and even the best model's AP there was 0.082; a clinician should not expect strong prediction for patients currently well above threshold.

### 4.4 Calibration, strict lead and what the score means

Neural models were well calibrated after validation-fitted monotone logistic recalibration (5-min ECE 0.0033–0.0036). Good calibration supports the use of predicted probabilities for risk communication, but calibration is conditional on the training distribution and recalibration mapping; it does not establish transportability. The strict-lead analysis shows that cumulative-risk discrimination is not fixed-lead prediction accuracy: ResNet AUROC fell from 0.885 for "any onset within 5 minutes" to 0.780 for "first onset 5–6 minutes from now", and strict-lead AUROC was 0.698 at 15 minutes. Papers that report cumulative-window AUC should not describe it as predicting an event at a precise future time. The strict-lead target is a different, harder question and should be reported when the claim is about lead time.

### 4.5 Augmented inputs and model complexity

Adding HR, SpO₂ and pre-operative covariates did not improve discrimination and slightly worsened AP for most models. Possible reasons include the dominance of MAP dynamics for this outcome, the low incremental signal in the added channels after MAP is known, and the larger input space increasing overfitting without architecture or hyperparameter tuning (which was deliberately not performed under the locked budget). The result does not prove that HR/SpO₂ are useless in other cohorts or with waveform-derived features; it does show that, in this locked evaluation, more inputs were not a free gain. The similar performance of LightGBM and 1D ResNet at 5 minutes (0.280 vs 0.290 AP; Δ +0.0097, CI +0.0010 to +0.0181) also warns that a deep architecture's advantage over a well-specified gradient-boosted model is small.

The exploratory 100 Hz frontier makes the complexity point more concrete, in the opposite direction: with raw waveform data available, a well-specified gradient-boosted model on 39 pulse-contour features plus 84 drug-rate features outperformed both end-to-end 100 Hz neural models on AP (by about 0.09 at 5 minutes) and led AUROC at every horizon. Thus, added waveform capacity did not automatically help; feature engineering and drug context did. This should be interpreted cautiously: the frontier used 85 test cases contributing decisions, the neural waveform rows were trained for only 4–5 epochs before early stopping, and the cohort was selected to have drug-rate tracks. Larger models, longer training or different waveform encoders could narrow or reverse this comparison. The result is hypothesis-generating, not a claim that end-to-end waveform learning is inferior in general.

### 4.6 Clinical and research implications

The findings support three practical points. First, evaluations of hypotension prediction should include current MAP and a simple trend model as baselines using the same information; comparison with a zero-detail baseline or a selected control group is not sufficient. Second, alarm performance should be reported at validation-locked operating points with achieved sensitivity, false alarms per hour, warning-time distribution and alarm composition; AP and AUROC alone are not clinical endpoints. Third, the difficult 65–75 mmHg band should be retained and reported explicitly, because excluding it is a form of selection bias and hides the decision problem at the threshold. When 100 Hz waveform and drug-infusion data are available, feature-engineered pulse-contour models should be benchmarked against end-to-end architectures, and operating points should be checked for feasibility before deployment. For future work, prospective external validation in a different centre and monitoring configuration is needed, together with an explicit analysis of how rescue interventions change the observed label and how clinicians respond to alarms. The current results do not demonstrate clinical benefit.

---

## 5. Limitations

This study has several important limitations.

1. **Retrospective, single-centre cohort.** VitalDB comes from Seoul National University Hospital. Case mix, surgical practice, monitoring equipment and rescue thresholds may differ elsewhere; there is no external or prospective validation and no evidence of clinical benefit.
2. **Invasive arterial monitoring only.** Both cohorts required invasive arterial monitoring (`Solar8000/ART_MBP` in the primary numeric cohort; `Solar8000/ART_MBP` plus `SNUADC/ART` in the frontier cohort); results do not apply to cuff-only or non-invasive monitoring. The primary locked cohort used numeric MAP only; the exploratory frontier cohort did include 100 Hz arterial waveform morphology, but only for 600 drug-track-enriched surgeries and without external validation.
3. **Rescue interventions confound the observed outcome.** Observed hypotension occurred under recorded care. Treatments can prevent or truncate a hypotensive episode, so some "false" alarms may represent prevented events, and some apparent misses may reflect interventions before the recorded threshold. This makes the alarm burden and false-alarm rate conservative in one direction and optimistic in another; we cannot estimate treatment effects from these data.
4. **Incomplete follow-up and opportunity fraction.** Only 679 of 1,046 incident test episodes (64.9%) had an actionable opportunity at 5 minutes because of censoring and the requirement for complete follow-up. Sensitivity over all incident episodes is lower than actionable sensitivity; both are retained in the JSON. The complete-follow-up requirement may select for uninterrupted monitoring.
5. **Calibration is conditional.** CIs and calibration are conditional on this training run (seed 2026, fixed recalibration, fixed thresholds); they do not include training-set variability or architecture uncertainty. No architecture sweep or test-driven retuning was allowed.
6. **Model scope.** Primary neural networks were trained for at most 15 epochs with limited compute (~$1.05 on one L4), and the locked primary design deliberately avoided waveform features, hyperparameter searches and additional sensor modalities. The exploratory frontier added 100 Hz waveform rows on the same L4, but those neural models stopped after 4–5 epochs; larger models, longer training or different architectures could change the end-to-end comparison. The "augmented" result should not be generalised to all uses of HR/SpO₂.
7. **Threshold transfer.** Alarm thresholds were locked on validation; test prevalence and case mix can differ. Even small shifts in score distribution can change false alarms per hour, as seen between horizons. We did not retune on test.
8. **Multiple exploratory comparisons.** Only the 5-min 1D ResNet minus trend AP contrast in the primary numeric cohort was confirmatory; other horizon, model and subgroup contrasts, and all 100 Hz frontier contrasts, are descriptive/exploratory and should not be treated as confirmatory.
9. **Label definition.** Hypotension was defined as MAP <65 mmHg for ≥60 seconds (30 valid 2-s ticks) with a 60-second confirmation buffer; other thresholds or duration definitions would change prevalence and performance.
10. **No clinical utility study.** We did not test whether alarms change clinician behaviour or patient outcomes, nor did we model alert fatigue over repeated shifts.
11. **Exploratory waveform frontier is smaller and selected for drug coverage.** The 100 Hz frontier used 600 subject-locked surgeries (575 contributing decisions; test 85 cases, 84 subjects with evaluable windows) selected to have both `SNUADC/ART` and at least one `Orchestra/*_RATE` track (580 had propofol or remifentanil). It is not representative of all 3,683 processed numeric-cohort cases, test CIs are wide, prevalence differs from the primary cohort (5.85%/9.54%/12.46% versus 3.98%/7.09%/9.62%), and AP values should not be compared directly across cohorts. The frontier extension was added after the primary analysis lock and is reported separately; it did not alter the primary cohort, models, thresholds or conclusions.

---

## 6. Conclusion

Using identical invasive arterial MAP information, forward risk sets and an explicit alarm replay across 1,009,264 decisions, a 1D residual CNN predicted a new sustained intraoperative hypotensive episode better than a simple current-MAP-plus-trend logistic regression (5-min ΔAP +0.0568, 95% CI +0.0376 to +0.0767). The advantage persisted across 10- and 15-minute horizons and in the hard 65–75 mmHg band, and neural models were well calibrated. However, the ranking gain did not uniformly reduce alarm burden: at 5 minutes the 80% and 85% sensitivity targets were unachievable on validation, and at ≤1 false alarm/hour test sensitivity was only 38.7–49.0%. Reporting AP gains as a clinical win would overstate the evidence. In a separate exploratory 600-surgery 100 Hz waveform + drug-infusion frontier cohort, a pulse-contour + drug LightGBM had the best test AUROC at every horizon (0.872/0.848/0.819) and, at 10 and 15 minutes where the 80% target was feasible, reduced false alarms by 29.7% and 28.0% versus current MAP at slightly higher sensitivity with median warnings of 5.4 and 7.0 minutes; end-to-end 100 Hz neural models did not match its AP. That frontier result supports rich waveform features and explicit operating-point selection, but it is exploratory and does not overturn the primary caution that AP gains alone do not establish reduced alarm fatigue. Future work should retain the gray zone, report alarm burden alongside discrimination, test waveform and drug-augmented models externally, and validate prospectively.

---

## References

1. Hatib F, Jian Z, Buddi S, Lee C, Settels J, Sibert K, Rinehart J, Cannesson M. Machine-learning algorithm to predict hypotension based on high-fidelity arterial pressure waveform analysis. *Anesthesiology*. 2018:663–674. doi:10.1097/ALN.0000000000002300
2. Lee S, Lee HC, Chu YS, Song SW, Ahn GJ, Lee H, Yang S, Koh SB. Deep learning models for the prediction of intraoperative hypotension. *British Journal of Anaesthesia*. 2021:808–817. doi:10.1016/j.bja.2020.12.035
3. Enevoldsen J, Vistisen ST. Performance of the Hypotension Prediction Index may be overestimated due to selection bias. *Anesthesiology*. 2022:283–289. doi:10.1097/ALN.0000000000004320
4. Yang HL, Celi LA, Lee H, Park SA, Lee S, Jung CW, Lee HC. The effect of selection bias on the performance of a deep learning-based intraoperative hypotension prediction model using real-world samples from a publicly available database. *British Journal of Anaesthesia*. 2025:571–581. doi:10.1016/j.bja.2025.03.024
5. Lee HC, Park Y, Yoon SB, Yang SM, Park D, Jung CW. VitalDB, a high-fidelity multi-parameter vital signs database in surgical patients. *Scientific Data*. 2022:279. doi:10.1038/s41597-022-01411-5

---

## Figure legends

**Figure 1. Model ladder across horizons.** Test-set average precision (Panel A) and AUROC (Panel B) for six models across 5-, 10- and 15-minute horizons, for MAP-only and augmented inputs. Points are estimates; error bars are 95% subject-cluster bootstrap CIs (2,000 replicates, seed 2026). Dashed black bars mark no-skill AP (test prevalence: 3.98%, 7.09%, 9.62%). The confirmatory 5-min contrast is 1D ResNet − Trend LR ΔAP = +0.0568 (95% CI +0.0376 to +0.0767). `figures/fig1_model_ladder_ap_auroc.png`

**Figure 2. Clinical alarm burden at 5 minutes.** Panel A: actionable episode sensitivity versus false alarms per hour at validation-locked 80% target, 85% target and ≤1 false alarm/hour for all six MAP-only models. Both 80% and 85% targets were unachievable on validation (maximum validation sensitivity 75.2–76.7%) and share the fallback threshold at maximum validation sensitivity. Panel B: median and IQR actionable warning time (minutes) and alarm composition at ≤1 false alarm/hour. `figures/fig2_clinical_alarm_burden.png`

**Figure 3. Subgroups, calibration and strict-lead discrimination.** Panel A: average precision and AUROC in the hard 65–75 mmHg band versus >75 mmHg band at 5 minutes; all 39,753 test decisions with MAP 65–75 mmHg were retained and none below 65 mmHg were scored. Panel B: Brier score and 10-bin ECE across horizons; strict-lead AUROC versus cumulative-risk AUROC. `figures/fig3_subgroups_and_calibration.png`

**Figure 4. Exploratory 100 Hz waveform + drug-infusion frontier (Rows A–F).** Separate subject-locked cohort of 600 surgeries (420/90/90; 575 cases and 200,560 decisions contributing; 198,884 QC-valid 30-s 100 Hz `SNUADC/ART` windows; 21 `Orchestra/*_RATE` tracks). Panel A: test AUROC and average precision at 5, 10 and 15 minutes for Row A (Current MAP), Row B (Trend LR), Row C (Numeric LightGBM), Row D (Pulse-Contour + Drugs LightGBM), Row E (100 Hz MultiScaleResNet + drugs) and Row F (100 Hz PatchTST + drugs), with 95% subject-cluster bootstrap CIs; Row D has the highest AUROC at every horizon and is +0.090 AP above 100 Hz ResNet and +0.098 above 100 Hz PatchTST at 5 minutes. Panel B: at the validation-locked 80% actionable-sensitivity threshold, false alarms per hour at 10 and 15 minutes (B1) and the sensitivity–false-alarm operating points (B2) show Row D at 3.59 and 3.49 false alarms/hr versus 5.10 and 4.84 for Current MAP (−29.7% and −28.0%), with 85.5% and 81.3% sensitivity and 5.4 and 7.0 min median warning. `figures/fig4_waveform_frontier_and_drugs.png`

---

## Data and code availability

- Verified numeric result files: `results/eval/eval_results.json`, `results/cohort_flow.json`, `results/vitaldb_audit.json`.
- Verified waveform frontier result files: `results/waveform_frontier/waveform_eval.json`, `data/waveform_processed/wave_cohort_flow.json`.
- Analysis protocol and locked definitions: `PROTOCOL_REVIEW.md`; frontier selection and feature schema: `src/train_waveform_frontier.py`, `src/waveform_models.py`, `src/evaluate_waveform_frontier.py`.
- Figure and carousel generators: `figures/generate_figures.py`, `figures/generate_waveform_figure.py`, `figures/generate_carousel.py`, `figures/generate_dashboard.py`.
- Interactive dashboard: `figures/p3_hypotension_dashboard.html` (standalone, zero CDN, light/dark compatible, variant/horizon/metric toggles, bootstrap CIs, alarm-burden tables, and a separately labelled 100 Hz waveform & drug-infusion frontier section).
- Dataset: VitalDB, publicly available at https://vitaldb.net [5]. No individual-level data are redistributed here.

**Compute statement.** Total compute for neural training and evaluation was approximately $1.05 on one NVIDIA L4 GPU; classical models, preprocessing and evaluation ran on CPU. GPU outputs (weights, predictions, manifests, logs) were copied to durable storage before teardown.

**Reporting note.** Every numeric result in this manuscript and in the figures/dashboard is read from the verified JSON files (`eval_results.json`, `cohort_flow.json`, `vitaldb_audit.json`, `waveform_eval.json`, `wave_cohort_flow.json`) rather than transcribed from logs. Percentages are rounded for readability; exact values and CIs are in the JSON and dashboard.
