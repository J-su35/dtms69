# Project State Summary — DTMS vs AMI

## 0. Document Metadata

| Field | Value |
| --- | --- |
| Project / repository | DTMS vs AMI / dtms69 |
| Generation date | 2026-12-16, Asia/Bangkok |
| Current branch | main — VERIFIED from .git/HEAD |
| Latest commit | f7117fa3680517430a07efde9db9093871a63adb; 2026-09-14 23:51:05 +07:00; feat(Agents): Integrate agents |
| Working tree before this document | Git index matches HEAD. Tracked file contents match index after CRLF normalization; 16 tracked text files differ only by CRLF. Native git status could not run, so Git's final platform-dependent status is unverified. Ignored data and reports are present. No existing PROJECT_STATE_VSCODE.md was found. |
| Available branches | main and agents/agents-window-usage-guide (db3bfdde53291c0811d6a95b1730c646f6be92e2); loose origin/main matches main. No fetch performed. |
| Inspection scope | All five Python scripts, app.py, six notebooks (292 cells including saved text outputs and output-type inventory), AGENT.md, dashboard README/dependencies, five task specifications, current and archived report text/CSV/HTML, all 17 Parquet footers, ignore rules, Git index/refs and accessible commit/tree objects. |
| Analysis limits | Static investigation only; no installation, model training, notebook execution, application launch, remote access or experiment rerun. Parquet inspection used footer schemas, row counts and pandas metadata, without loading measurement tables. Saved outputs are evidence of recorded results, not independently reproduced measurements. PNGs and embedded notebook figures were inventoried but not visually interpreted. |

Evidence labels apply throughout: **VERIFIED** = directly inspected content or recorded execution output; **DOCUMENTED** = specification/report assertion without independent validation; **INFERRED** = interpretation supported by evidence; **RECOMMENDED** = future work; **UNKNOWN** = insufficient evidence. VERIFIED existence of a result does not establish its scientific validity. Paths and symbols in section 16 identify evidence; notebook references use zero-based cell index and, where given, stored cell ID.

The shell process could not start (access denied), and direct Git subprocess execution was also denied. Read-only filesystem access through the available Node runtime supplied the inventory, Git loose-object/index inspection and Parquet metadata. Older packed commit history was not decoded; the first unavailable ancestor was 82ba6e274b7a12a484692e25b452b5ee92e63ffc. This limits historical completeness, not the inspection of current source. No secrets or raw customer measurement rows are reproduced here.

## 1. Executive Summary

**DOCUMENTED:** The project evaluates whether transformer-level DTMS measurements agree with the sum of customer AMI measurements under the same transformer, explains discrepancies and supports distribution-system engineering decisions [E1–E6].

**VERIFIED:** The repository contains monthly AMI preparation notebooks, a timestamp-preserving AMI merge, a conditional comparison/report runner, stored current and legacy results, four static figures per report directory, and a small Streamlit/Plotly dashboard [E7–E15]. It is an exploratory research prototype with useful artifacts, not an evidenced operational measurement-validation system.

The principal current result is a recorded S1 power MAE of **2.9336002788552014 kW**, RMSE **3.769061085233632 kW**, MAPE **111.23447779103893%**, and correlation **0.9219393702542504** over 8,832 intervals. These values are conditional on invented DTMS timing and a single inferred transformer assignment [E7, E10]. High correlation does not establish acceptable agreement.

**VERIFIED:** Source DTMS timestamps and identifiers are absent from its local Parquet schema; the runner manufactures a quarter-hour calendar. S2 does not add the entirely missing December meter profile, and all its aggregate metrics equal S1. Completeness is assigned 1.0 rather than measured. Energy metrics contain a very large November discrepancy. The dashboard is implemented but not execution-verified and omits most requested analytical pages [E7–E11].

**RECOMMENDED:** Restore source provenance and validate units/signs before further interpretation; repair and test scenario construction and coverage accounting; then regenerate a versioned research bundle. Credential remediation is also urgent [E16].

## 2. Project Goals and Research Scope

**DOCUMENTED objectives:** AGENT.md explicitly prioritizes measurement consistency, discrepancy quantification, possible engineering causes and insights, rather than merely joining datasets. Tasks 01–04 request validation, 5-minute to 15-minute alignment, power and energy comparison, abnormal-event analysis and engineering conclusions. Task 05 targets power-system engineers, smart-grid engineers, analysts, researchers and utility management [E1–E6].

Research questions explicitly requested in Task 04 include whether DTMS represents aggregated AMI, how accurate it is, when it can be trusted, which transformers require investigation, likely discrepancy causes, and readiness to replace or validate AMI aggregation [E5]. DTMS represents transformer-side monitoring; AMI represents customer-side import/export and load profiles. Potential applications are measurement cross-validation and investigation of communication gaps, mapping, clock, CT/PT and reverse-power issues. These applications are documented aims, not established diagnoses [E1, E4–E6].

**VERIFIED current scope:** One hard-coded inferred transformer, 20 AMI meter identities in October–November and 19 in December, October–December 2025 according to saved output; three scenario labels S1/S2/S3. Filename suffix 2026 is not the measurement year evidenced by outputs [E7, E9–E11].

**INFERRED research direction:** Determine whether missing customer coverage and accounting for export explain some residuals. This follows the net-power formula, missing-meter notebook output and S2 design, but no formal statistical hypothesis or preregistration was found [E3, E9]. No machine-learning contribution, forecasting objective or trained classifier is evidenced.

**DOCUMENTED boundaries/assumptions:** Compare common transformer/time intervals; average interval power and difference valid cumulative DTMS energy. Validate export sign; do not apply battery/loss adjustments without confirmed meter locations and definitions. Solar, battery, EV and technical-loss explanations remain possible causes, not confirmed facts [E1, E3, E4, E6].

**Success criteria:** Task 01 requires data-quality checks before analysis; Task 02 requires scenario-separated kW/kWh statistics, coverage and unmatched records; Task 05 specifies interactive and methodological reporting. No owner-approved quantitative operational acceptance tolerance, generalization sample size, uncertainty criterion or publication target was found. The quality score and severity bands are not substitutes for an engineering acceptance rule [E2, E3, E6, E7].

## 3. Timeline and Milestones

Dates below are commit dates in +07:00, not experiment execution dates. Commit trees were checked where stated; completion claims in messages were not accepted without artifacts [E17].

| Date / Period | Milestone | Description | Status | Evidence |
| --- | --- | --- | --- | --- |
| 2025-10 through 2025-12 | Measurement study period | Saved AMI/DTMS notebook outputs refer to this period; not a development milestone | VERIFIED recorded period; DTMS export alignment unverified | E9–E11 |
| 2026-06-24 | Initial accessible notebook/utilities phase | Tree includes notebook.ipynb and CSV/cloud utility scripts | VERIFIED tracked artifacts; runtime unknown | abe4a58a0d1677e5e852b960c95e75ceb9205894 |
| 2026-06-25 | Cleaning revision | Commit says complete cleaning data file; tree still contains early notebook/utilities | VERIFIED revision; full cleaning completion not established | fea240e0fc64fe4898abde375c0eb8b619071963 |
| 2026-07-14 | Monthly and DTMS investigation | Monthly notebooks, dtms_cleansing, later open_lp and notebook_dtms appear in inspected trees | VERIFIED artifacts; DTMS route incomplete | 8eb9158b44846e47ada44673b1c28aa3de07646e; aab750a1f303b21fd67aa8a163edd16059ee8f5b; db3bfdde53291c0811d6a95b1730c646f6be92e2 |
| 2026-07-26 | Repository organization and task brief | py/ and notebook/ layout; AGENT.md and tasks 01–04 | VERIFIED structure | 62304a3bd20f079783b2525b15d8af3e56da19e9; fd52796d42a086850677ecc0f97650c8c1152018 |
| By 2026-09-14 | Current comparison/dashboard integration | Latest tree includes runner, merge and December notebooks, app, README, Task 05 and archived reports | VERIFIED present by commit; exact run dates UNKNOWN | f7117fa3680517430a07efde9db9093871a63adb |
| Local artifacts, execution dates unknown | Current S1/S2/S3 bundle | Current reports contain scenario statistics and validation outputs; ignored files are not dated by commit history | VERIFIED artifacts, conditional findings | E10–E12 |
| 2026-12-16 | State investigation | Read-only analysis and this handover document | COMPLETED when file verification passes | This document |

No experiment timestamps, run IDs or release/deployment milestones were found. Historic open_lp.ipynb and notebook.ipynb are tree entries, not inspected current notebooks; do not treat them as current entry points.

## 4. Repository Structure

**VERIFIED inventory** [E7–E17]:

~~~text
dtms69/
├── AGENT.md                         Research objective and workflow
├── README-dashboard.md              Minimal dashboard run instructions
├── requirements-dashboard.txt       Five unpinned dashboard dependencies
├── app.py                           Streamlit entry point
├── py/
│   ├── run_tasks.py                  Current local analysis/report entry point
│   ├── Clean_pattaya.py              Local CSV chunk filtering
│   ├── clean67.py                    Google Drive acquisition/filter utility
│   ├── sharepoint.py                 Cloud listing; download loop commented out
│   └── sorttt.py                     Local CSV ordering/grouping utility
├── notebook/
│   ├── notebook_oct.ipynb            Monthly AMI preparation and EDA
│   ├── notebook_nov.ipynb            Monthly AMI preparation and EDA
│   ├── notebook_dec.ipynb            AMI preparation with manual copied-week repair
│   ├── merge_LP.ipynb                Concatenate monthly AMI, retain time index, net kW
│   ├── dtms_cleansing.ipynb          Raw DTMS inspection; incorrect 384/day expectation
│   └── notebook_dtms.ipynb           DTMS reindexing followed by unrelated AMI cells
├── data/                            Local ignored Parquet inputs
│   ├── AMI/                         Monthly LP files and merge_LP_2026.parquet
│   │   └── obsolete/                Monthly exports without timestamp/index
│   └── dtms/dtms_cleaned.parquet    Numeric export without source time/identity
├── reports/                         Current ignored scenario artifacts
├── reports - v1/                    Archived report text/figures; local ignored tables
└── tasks/01_...05_...md              Intended requirements, broader than implementation
~~~

The notebooks prepare inputs; run_tasks.py reads the merged AMI and DTMS Parquets, writes reports, and app.py consumes only comparison_result.parquet. There is no package/service boundary, database, dashboard/ package, CI configuration or test directory in the inspected inventory. Acquisition scripts are separate manual utilities with external paths and authentication; they are not called by the runner [E7, E8, E16].

The obsolete directory is explicitly named obsolete and metadata confirms it lacks DATE_Time. Current code uses its parent monthly exports through the merge, not obsolete files. reports - v1 is an archive, not the app's input directory. Repeated engineering/final/presentation reports are generated from the same template in the current runner; they are not separate research studies [E7, E12–E14].

## 5. Technical Architecture and Technology Stack

**VERIFIED:** Python scripts and Python 3 Jupyter notebooks; pandas/NumPy tabular processing; PyArrow-backed Parquet exports; Matplotlib notebook plots; Streamlit with Plotly Express/Graph Objects for the local dashboard. Markdown/CSV reports and minimal HTML stubs provide reporting. Google Drive uses PyDrive2 and SharePoint uses the office365 package in standalone utilities [E7–E9, E15, E16].

The dependency file contains streamlit, pandas, numpy, plotly and pyarrow without versions. Matplotlib, a notebook runtime, PyDrive2 and Office365 libraries are imported elsewhere but absent from that file. SciPy, scikit-learn and statsmodels are preferred/optional in specifications; no implemented model/training pipeline uses them. Parquet writer metadata records Arrow 22.0.0 for most files and 24.0.0 for the source DTMS export, which does not establish an installed environment [E1, E6, E15, E18].

~~~mermaid
flowchart LR
  U[Manual local or cloud CSV utilities] --> N[AMI notebooks]
  N --> P[Local Parquet inputs]
  D[DTMS numeric Parquet] --> R[py/run_tasks.py]
  P --> R
  R --> O[Parquet plus CSV and Markdown reports]
  R --> H[Placeholder HTML]
  O --> A[app.py: Streamlit and Plotly]
  X[Raw timestamped DTMS recovery: required future work] -.-> D
~~~

**INFERRED:** This is a local batch analysis followed by in-memory interactive exploration. No GPU or accelerator requirement is evidenced; no hardware minimum, benchmark, deployment target, Python version pin, lockfile or container is provided. Source CSV filtering uses chunks of 200,000 rows, whereas the runner and dashboard load whole selected Parquets [E7, E8, E16]. No ML architecture or model artifact exists in the inspected inventory.

## 6. Dataset and Data Engineering

### 6.1 Local dataset catalog

All rows/bytes below are **VERIFIED metadata**, not full-table scans. Coverage and entities come from saved notebook/report output and are identified separately below [E9–E11, E18].

| Dataset | Rows | Bytes | Index | Role |
| --- | --- | --- | --- | --- |
| `data/AMI/LP_dec2026.parquet` | 56545 | 291155 | DATE_Time | Prepared AMI |
| `data/AMI/LP_nov2026.parquet` | 57600 | 238203 | DATE_Time | Prepared AMI |
| `data/AMI/LP_oct2026.parquet` | 59520 | 247018 | DATE_Time | Prepared AMI |
| `data/AMI/merge_LP_2026.parquet` | 173665 | 1142545 | DATE_Time | Prepared AMI |
| `data/AMI/obsolete/LP_dec2026.parquet` | 56545 | 237074 | none | Obsolete AMI, time lost |
| `data/AMI/obsolete/LP_nov2026.parquet` | 57600 | 192245 | none | Obsolete AMI, time lost |
| `data/AMI/obsolete/LP_oct2026.parquet` | 59520 | 202872 | none | Obsolete AMI, time lost |
| `data/dtms/dtms_cleaned.parquet` | 8832 | 487249 | none | DTMS numeric input |
| `reports/cleaned_ami.parquet` | 173665 | 1145233 | none | Current output |
| `reports/cleaned_dtms.parquet` | 8832 | 568357 | none | Current output |
| `reports/comparison_result.parquet` | 23520 | 1631842 | none | Current output |
| `reports/comparison_result_s1.parquet` | 8832 | 1101043 | none | Current output |
| `reports/comparison_result_s2.parquet` | 8832 | 1101043 | none | Current output |
| `reports/comparison_result_s3.parquet` | 5856 | 757474 | none | Current output |
| `reports - v1/cleaned_ami.parquet` | 173665 | 972210 | none | Legacy output |
| `reports - v1/cleaned_dtms.parquet` | 8832 | 568357 | none | Legacy output |
| `reports - v1/comparison_result.parquet` | 8832 | 761222 | none | Legacy output |

Current monthly AMI schemas contain nine data columns plus DATE_Time index: PEA_No (string), KWH, kW average, AA, AB, AC, kW exp average (float64), Finergy and Phase (object/string metadata). The merged file adds kW_net (float64). DATE_Time is datetime64[ns], with no timezone in pandas metadata [E18].

DTMS schema contains exactly 20 float64 columns: Ia, Ib, Ic; KWH_A, KWH_B, KWH_C, KWH_TOT; PF_TOT; P_A, P_B, P_C, P_TOT; Q_A, Q_B, Q_C, Q_TOT; S_A, S_B, S_C, S_TOT. There is no timestamp, stored index, transformer ID, voltage or frequency [E18].

**Units:** KWH is treated as interval kWh and kW average as KWH × 4 in AMI notebooks. Current comparisons interpret P_TOT as kW and KWH_TOT as cumulative kWh. Ia/Ib/Ic and AA/AB/AC are interpreted as phase current in amperes; Q and S naming suggests kvar and kVA, PF a dimensionless factor, but authoritative vendor unit/scaling documentation is UNKNOWN. Raw DTMS notebook columns include voltage, frequency, harmonics and temperature before dropping them; their units and physical validity are not independently verified [E1, E7, E9, E11].

### 6.2 Coverage and quality

**VERIFIED recorded outputs:** AMI monthly rows are 59,520 / 57,600 / 56,545; unique meter counts 20 / 20 / 19. Current validation gives AMI coverage 2025-10-01 00:00 through 2025-12-31 23:45, zero missing cells, one duplicate meter-time key, zero exact duplicate rows and 17,923 negative net-kW rows. DTMS validation gives 8,832 rows, zero missing cells and 66 negative P_TOT rows, but its date range is generated, not observed. Reported memory is 59.85 MB AMI and 2.0 MB DTMS after runner augmentation [E10, E11]. Negative net power is not automatically bad data when export is present.

The missing December meter has zero of 2,976 expected slots; its October–November source has 5,856 records and 96 time-of-day slots. No customer identifier is needed to interpret this finding; the implementation selects it through TARGET_METER. The AMI notebook itself confirms the missing identity [E7:scenario_ami, E9:merge cells 13–15, E11]. Transformer count is one assigned by code, not an independently verified network topology.

Raw DTMS saved notebook output has 25,526 observations, 40 columns and dates ending at 2025-12-31 00:00. notebook_dtms records a full 26,496-slot five-minute grid and 970 missing timestamps; it reindexes onto that grid. Those raw CSVs are absent locally, and the inspected notebook does not explain creation of the 8,832-row timestamp-free quarter-hour input [E11].

### 6.3 Preparation, features and alignment

**VERIFIED implementation:** CSV utilities strip strings, deduplicate within chunks, filter a fixed 20-meter set and coerce/drop invalid dates. They do not deduplicate globally across files/chunks; converting values to strings before dropna can preserve string representations of missing data. Existing output files are deleted before acquisition/append [E16].

Monthly AMI notebooks compute import and export average power as quarter-hour energy × 4, drop voltage/self-read/reactive/export-energy columns, derive Finergy from a fixed seven-meter list, choose Phase as the first non-null current channel, then fill missing currents with zero. Phase inference is not independent wiring validation; Finergy's operational meaning is UNKNOWN. Sorting and datetime indexing precede Parquet export [E9:monthly cells 5–13, 52–59].

December manually drops one missing-energy row, copies 97 rows from a later 24-hour inclusive window and 24 rows from a later partial window backward seven days, concatenates and sorts. The inclusive 97-row boundary can duplicate a timestamp; causation of the recorded duplicate is INFERRED, not directly traced. These repairs are not given durable per-row imputation provenance in the merged input [E9:December cells 29–42].

merge_LP concatenates monthly exports, adds import minus export net power and writes index=True. run_tasks.load reconstructs DTMS timestamps from 2025-10-01 at 15-minute spacing and assigns both datasets the same transformer. No actual 5-to-15 resampling occurs in the runner. AMI is grouped by assigned transformer/time; import/export/net kW and KWH are summed, meters counted, then inner joined. DTMS interval energy is nonnegative first difference of KWH_TOT; negative differences are made missing [E7].

~~~mermaid
flowchart TD
  C[External monthly AMI CSVs: not supplied] --> M[Monthly notebooks: energy to power, features, manual repair]
  M --> LP[Timestamp-indexed monthly Parquets]
  LP --> MG[merge_LP: concatenate and net power]
  MG --> S[S1 observed-prepared data; S2 existing-row substitution; S3 Oct-Nov]
  D[DTMS numeric Parquet: no timestamp] --> T[Invented 15-minute calendar and transformer]
  S --> G[Sum AMI by transformer and time]
  G --> J[Inner join]
  T --> J
  J --> K[Power and energy errors, summary metrics, event rules]
  K --> R[Scenario artifacts and dashboard]
~~~

There is no training/validation/test split because no predictive model is implemented. October–November is the S2 profile source; December is the intended sensitivity target. Historical observations already include preparation/repair, so S1/S3 are observed-data scenario labels, not proof of untouched raw measurements. Leakage risk arises if copied future-week December observations are treated as independent observations or later used in a temporal holdout. S2 correctly selects only October–November for its profile but does not create missing December rows [E7, E9].

## 7. Research Methodology

**VERIFIED implemented methods:** descriptive statistics, missing-value counts, timestamp/meter counts, monthly meter coverage, per-meter/day counts, import-load profiles and saved plots in notebooks; deterministic transformer/time aggregation; scenario comparison; MAE, RMSE, signed bias, signed median error, 95th percentile absolute error, maximum/minimum signed errors, MAPE and pandas correlation for power and energy [E7, E9–E11].

The error convention is DTMS − AMI. For kW the reference is AMI net import minus export; for kWh it is summed AMI KWH, which is import interval energy as prepared. Thus the power/energy comparisons have different flow bases until vendor semantics are confirmed. MAPE uses absolute AMI reference > 0.1, separately in kW/kWh; excluded rows are counted. NaNs propagate through comparisons and pandas reductions may use differing valid sample counts, while matched_intervals remains the entire joined-row count [E7:metrics, compare].

S1 uses October–December prepared AMI; S2 intends a 96-slot median profile substitution; S3 restricts both series to October–November. There is no randomized experiment, confidence interval, significance test, cross-validation, forecasting, regression fit or trained anomaly model in current code. Current R², ratio, current aggregation, daily/monthly energy totals and unmatched-row exports requested in Task 02 are absent. Legacy artifacts contain ratio/current fields and R², but their results cannot be substituted into the current scenario analysis [E3, E7, E14, E18].

Current event detection selects percentage error >20%, groups successive flag runs and emits groups of at least four rows. It does not verify 15-minute temporal adjacency or separate transformers, and assigns every event the same cause, Medium confidence, High priority and recommendation. These are rule labels, not estimated causal probabilities. Four quarter-hours are described as 60 minutes even though first-to-last timestamps span 45 minutes; interval-start/end semantics must be defined. Exactly 20% is excluded by the event rule [E7:events].

**DOCUMENTED but not implemented in the current runner:** IQR/Z-score/rolling outliers, physical range checks, clock-shift testing, anomaly clustering, causal evidence triangulation, network loss quantification and broader anomaly categories [E2–E4]. Rationale for quarter-hour averaging and separating cumulative energy is explicitly given in AGENT.md/Task 02; no rationale for the numeric 0.1 floor or fixed quality score of 68 is supplied [E1, E3, E7].

Research validity depends first on real timing, mapping, energy counter semantics, import/export signs and repair provenance. One inferred transformer and three months cannot establish wider utility generalization. No calibration reference, independent ground truth, source lineage manifest or uncertainty budget is provided [E7, E11, E18].

## 8. Completed Work and Deliverables

Statuses: COMPLETED = implementation plus supporting completion evidence; IMPLEMENTED = code exists, successful validation unconfirmed; PARTIAL = incomplete; PLANNED = specified without implementation; UNKNOWN = insufficient evidence. COMPLETED below refers to a concrete artifact/work product, not operational acceptance.

| ID | Task / Deliverable | Description | Status | Evidence |
| --- | --- | --- | --- | --- |
| D01 | Acquisition utilities | Local CSV and Google Drive filtering; external sources unavailable | IMPLEMENTED | E16 |
| D02 | SharePoint acquisition | Auth/listing active; processing/download loop commented | PARTIAL | E16 |
| D03 | Monthly AMI extracts | Three existing timestamped exports and saved export outputs | COMPLETED | E9, E18 |
| D04 | Merged AMI/net kW | Existing 173,665-row indexed Parquet; saved merge/export output | COMPLETED | E9, E18 |
| D05 | DTMS source investigation | Saved raw schema/gap investigation; provenance-preserving export route absent | PARTIAL | E11 |
| D06 | Validation report artifacts | CSV/Markdown exist; validation lacks gate, coverage and physical checks | PARTIAL | E2, E7, E11 |
| D07 | Scenario comparison artifacts | Current combined and per-scenario Parquets, CSVs and Markdown exist | COMPLETED artifact generation; S2 methodology PARTIAL | E7, E10, E18 |
| D08 | Root-cause analysis | Event table and summary exist, generic single-category explanation | PARTIAL | E4, E7, E12 |
| D09 | Notebook EDA | Four notebooks contain saved figure output; counts/descriptions saved | COMPLETED recorded EDA | E9, E11 |
| D10 | Static figures | timeseries, scatter, error_distribution, error_heatmap exist in both bundles | UNKNOWN generation provenance/currentness | E13 |
| D11 | Report bundle | Engineering, management, executive and presentation Markdown files exist | COMPLETED files; full Task 04 coverage PARTIAL | E5, E7, E10–E14 |
| D12 | HTML dashboards | Current three HTML files contain only report pointers | PARTIAL | E7:write_reports, E13 |
| D13 | Interactive dashboard | Scenario/time/transformer filters, kW KPIs, two plots, data export | IMPLEMENTED; full specification PARTIAL | E6, E8 |
| D14 | ML model/training | No model code, checkpoints or evaluation split identified | UNKNOWN; not an evidenced project deliverable | E7–E9, inventory |
| D15 | Automated tests/reproducible environment | No tests/lockfile/runtime execution proof identified | UNKNOWN | E15, inventory |
| D16 | This handover | Repository state and evidence catalog | COMPLETED document | PROJECT_STATE_VSCODE.md |

## 9. Experimental Results and Key Findings

### 9.1 Current comparison experiments

**VERIFIED recorded results; NOT rerun.** Source: reports/comparison_statistics.csv and comparison_statistics_by_scenario.csv [E10]. All use the same inferred DTMS calendar/mapping. No model hyperparameters or random seeds apply; processing is deterministic conditional on files/library behavior.

| Experiment | Objective / dataset | Configuration | Finding | Limitations / reproducibility |
| --- | --- | --- | --- | --- |
| S1 | Assess three-month agreement; merged AMI + DTMS export | October–December 2025, 8,832 joined intervals, maximum 20 active meters | Positive power bias; high correlation coexists with large MAPE | Positional DTMS time; December 19 meters; copied-week AMI repair; source inputs local/ignored |
| S2 | Sensitivity to missing December customer | Intended October–November 96-slot median profile; 8,832 intervals | All aggregate metrics equal S1 | VERIFIED code only replaces existing target rows; validation reports zero December target rows; no missing rows are constructed. This is ineffective sensitivity, not evidence of no customer effect |
| S3 | Assess October–November subset | 5,856 intervals, maximum 20 meters | Similar power MAE; energy aggregate dominated by abnormal November value | Removes December but does not cure timing/energy validity issues |

Exact aggregate CSV values are preserved below. Completeness columns are code-assigned **1.0**, despite names ending in pct; they are not verified percentages. Maximum error is signed maximum, p95 is absolute error, and median is signed error. Correlation is dimensionless; error metrics have kW or kWh units; MAPE is percent; excluded counts are rows [E7].

| scenario_id | matched_intervals | active_meters | ami_completeness_pct | dtms_completeness_pct | mae_kw | rmse_kw | bias_kw | median_error_kw | p95_abs_error_kw | max_error_kw | min_error_kw | mape_kw_pct | mape_excluded_kw | correlation_kw |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | 8832 | 20 | 1.0 | 1.0 | 2.9336002788552014 | 3.769061085233632 | 2.768811945818176 | 2.245333333333332 | 8.037266666666664 | 18.979999999999997 | -9.46 | 111.23447779103893 | 67 | 0.9219393702542504 |
| S2 | 8832 | 20 | 1.0 | 1.0 | 2.9336002788552014 | 3.769061085233632 | 2.768811945818176 | 2.245333333333332 | 8.037266666666664 | 18.979999999999997 | -9.46 | 111.23447779103893 | 67 | 0.9219393702542504 |
| S3 | 5856 | 20 | 1.0 | 1.0 | 2.9029316973126402 | 3.777413285751077 | 2.731664316275735 | 2.1793333333333327 | 8.439166666666667 | 16.028666666666666 | -9.46 | 112.90520871521778 | 41 | 0.9260914074517604 |

| scenario_id | matched_intervals | mae_kwh | rmse_kwh | bias_kwh | median_error_kwh | p95_abs_error_kwh | max_error_kwh | min_error_kwh | mape_kwh_pct | mape_excluded_kwh | correlation_kwh |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | 8832 | 24.538101711786585 | 2096.950508875514 | 24.18804954401387 | 0.29499999999999993 | 1.388 | 196899.39906722688 | -2.299 | 1404.27673548497 | 18 | -0.009911115236242794 |
| S2 | 8832 | 24.538101711786585 | 2096.950508875514 | 24.18804954401387 | 0.29499999999999993 | 1.388 | 196899.39906722688 | -2.299 | 1404.27673548497 | 18 | -0.009911115236242794 |
| S3 | 5856 | 36.660157741129666 | 2575.389880545029 | 36.380180320633535 | 0.29899999999999993 | 1.172 | 196899.39906722688 | -2.299 | 2104.6124528398113 | 18 | -0.012739730947481315 |

Monthly recorded values are preserved here for S1. S2 monthly rows are exactly equal to S1; S3 October/November rows are exactly equal to S1 for those months. Full remaining metric columns are in the referenced CSV and comparison report [E10].

| month | matched_intervals | active_meters | ami_completeness_pct | dtms_completeness_pct | mae_kw | rmse_kw | bias_kw | median_error_kw | p95_abs_error_kw | max_error_kw | min_error_kw | mape_kw_pct | mape_excluded_kw | correlation_kw |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025-10 | 2976.0 | 20.0 | 1.0 | 1.0 | 2.7981935876581456 | 3.6973297562450007 | 2.6425157930107517 | 2.137666666666666 | 8.277333333333333 | 15.607333333333333 | -6.4786666666666655 | 108.05391912988652 | 11.0 | 0.9301427233227666 |
| 2025-11 | 2880.0 | 20.0 | 1.0 | 1.0 | 3.0111610772889503 | 3.8584204535648925 | 2.8237844569828843 | 2.205666666666668 | 8.532733333333322 | 16.028666666666666 | -9.46 | 117.95225209083435 | 30.0 | 0.919614483540442 |
| 2025-12 | 2976.0 | 19.0 | 1.0 | 1.0 | 2.993948132858306 | 3.752571830758115 | 2.8419088942726556 | 2.439515202941595 | 7.570527939655835 | 18.979999999999997 | -4.58 | 107.94115564727615 | 26.0 | 0.9231172842461429 |

| month | matched_intervals | mae_kwh | rmse_kwh | bias_kwh | median_error_kwh | p95_abs_error_kwh | max_error_kwh | min_error_kwh | mape_kwh_pct | mape_excluded_kwh | correlation_kwh |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2025-10 | 2976.0 | 0.4696637427549791 | 0.5670140119567909 | 0.21529310924369716 | 0.2899421829005564 | 1.0525333333401239 | 1.8010000000000002 | -1.7656666666569651 | 17.715203546339072 | 0.0 | 0.9365110345590568 |
| 2025-11 | 2880.0 | 74.10945153075218 | 3673.685618079092 | 73.80297665241953 | 0.3066666666860691 | 1.2821999999970892 | 196899.39906722688 | -2.299 | 4276.182693010528 | 18.0 | -0.016158235394931046 |
| 2025-12 | 2976.0 | 0.6934387085394114 | 0.8623961820018997 | 0.2055461670047648 | 0.2837730691076322 | 1.6548999999999998 | 4.296666666656965 | -2.1550000000000002 | 30.450718320162007 | 0.0 | 0.8831566005044543 |

**Interpretation (INFERRED):** November energy results warrant counter continuity/reset/scaling and export checks: maximum signed energy error is 196899.39906722688 kWh and RMSE is 3673.685618079092 kWh. No inspected result establishes its physical cause. Positive jumps are not rejected by the runner, while negative differences are silently masked. Do not interpret these as validated technical losses [E7, E10].

### 9.2 Events and validation results

The current rule bundle records S1 = 255 events / 49,005 minutes; S2 = 255 / 49,005; S3 = 147 / 29,850. All are labelled Persistent measurement or aggregation bias, Medium confidence and High priority. Counts overlap across scenarios and must not be summed as unique real-world events. They do not confirm causes [E12].

Validation reports a maximum net-power formula residual of 0 kW at tolerance 1e-9, but load() first overwrites kW_net using that formula; validate() therefore checks its own generated column, not whether the stored input originally matched. The 68/100 score is literal report text, not a computed quality score. Notebook dtms_cleansing reports expected=35328, actual=25526, missing=9802 using an incorrect 384 samples/day; notebook_dtms instead records 26496 five-minute slots and 970 missing. Preserve these as conflicting diagnostics, not interchangeable missingness estimates [E7, E11].

### 9.3 Legacy comparison

reports - v1 contains a distinct conditional positional comparison with 8,814 metric intervals, although its result Parquet has 8,832 rows. Its metric inclusion logic is not available in the current runner; archived files describe reconstructed AMI timestamps and an excess December row. Its AMI metric field is ami_kw rather than the current ami_net_kw, with no separate import/export/net fields in that result schema. Exact flow basis and exclusion details require historical code recovery [E14, E18].

| period | intervals | mae_kw | rmse_kw | mape_pct | bias_kw | median_error_kw | p95_abs_error_kw | max_error_kw | min_error_kw | correlation | r2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Overall | 8814 | 2.1726748710493973 | 2.7665273691743155 | 23.27419875235386 | 0.7999272162465627 | 1.2023333333333337 | 5.507999999999999 | 18.991999999999997 | -12.126000000000001 | 0.9046592942712777 | 0.5415747271366635 |
| 2025-10 | 2976 | 1.7652595476167343 | 2.2134313878672724 | 17.012816980903533 | 0.8204593413978482 | 1.1176666666666675 | 4.180166666666668 | 9.895333333333333 | -12.126000000000001 | 0.9363924004243925 | 0.7372625132962228 |
| 2025-11 | 2862 | 2.023513430927792 | 2.5307818339647614 | 22.423650189086494 | 0.8048101378902098 | 1.2843333333333335 | 4.994133333333333 | 10.605333333333338 | -10.395333333333332 | 0.9095648298034259 | 0.5865027808293901 |
| 2025-12 | 2976 | 2.7235377891151353 | 3.4072053218912033 | 30.353547589688336 | 0.7746992168533019 | 1.2062789699570624 | 6.542577975729367 | 18.991999999999997 | -10.04 | 0.8803075744635038 | 0.21842190390637206 |

Legacy root-cause summary records 493 generic mismatch events. Legacy validation gives a fixed/documented 55/100 score, DTMS 8,832 rows and AMI 173,665 rows, and notes a 2,977-row December meter profile. Its statement that no negative kW values were found conflicts with its own DTMS negative_kw=66 row. The current bundle's different metrics are not demonstrated model improvement or deterioration: timing retention, flow basis, reference handling and interval selection differ [E14].

### 9.4 Other recorded research outputs

Monthly notebook EDA includes descriptive summaries and aggregate import-power plots, not predictive evaluation. October saved output shows 59,520 rows, 20 meters and no global quarter-hour timestamp gaps; November output and metadata show 57,600 rows; December prepared output and metadata show 56,545 rows. Merge notebook records zero missing cells in its nine pre-net data columns, then adds kW_net and records monthly counts 20/20/19 [E9]. Full describe tables remain in notebook saved outputs; they describe prepared customer data and are not reproduced as raw measurement records here. No trained model accuracy, forecasting error, publication result, independently validated root cause or calibrated technical-loss result was found.


## 10. Key Technical and Research Decisions

Confidence rates evidence for the decision, not the validity of its scientific conclusion. Alternatives are documented only where evidence exists; otherwise explicitly inferred.

| Decision | Rationale | Trade-offs | Evidence | Confidence |
| --- | --- | --- | --- | --- |
| Compare at 15-minute resolution | DOCUMENTED: harmonize 5-minute DTMS with AMI interval power; energy needs counter differences | Preserves comparable quantities, but requires aggregation and interval boundary rules; current runner bypasses source resampling | E1, E3, E7 | High for intended rule |
| Use merged timestamp-indexed AMI | DOCUMENTED: one retained-time input rather than separate monthly files | Better time provenance; monthly upstream repairs remain inherited; obsolete index-free exports are unsuitable | E2, E3, E9, E18 | High |
| Use import minus export net power | DOCUMENTED requirement and VERIFIED implementation; physical sign justification remains UNKNOWN | Represents reverse flow if source export is positive; current energy basis is still import-only | E3, E6, E7, E9 | High implementation, low physical validation |
| Reconstruct DTMS calendar and single transformer | VERIFIED explicit code comment: source provenance absent; inferred workaround enables conditional comparison | Allows exploration but cannot verify clock alignment, topology or operational agreement. Alternative: recover raw source (recommended in reports) | E7:load, E11 | High |
| S2 median profile from October–November | DOCUMENTED sensitivity design; median rationale beyond specification UNKNOWN | Limits December target contamination; ignores weekday/season effects; missing rows are not created | E3, E7:scenario_ami | High design, ineffective current execution |
| Inner join AMI and DTMS | DOCUMENTED Task 02 choice | Restricts comparison to matches; unmatched/coverage reporting required but absent | E3, E7:compare | High |
| Drop negative cumulative differences | VERIFIED code; INFERRED intent to reject invalid counter decreases | Removes resets/reverse changes without diagnosis; positive discontinuities remain | E7:compare | High code, inferred rationale |
| MAPE denominator floor 0.1 | VERIFIED implementation; INFERRED purpose: avoid near-zero division | Reduces unstable ratios but excludes low loads and uses same numeric floor for different units; no sensitivity justification | E7:metrics, E8 | High code |
| Rule-based persistent discrepancy | VERIFIED >20% and four-row rule; causal rationale UNKNOWN | Simple/inspectable; misses other anomaly types, assigns generic confidence and cause | E7:events, E4 | High |
| Streamlit/Plotly local UI | DOCUMENTED task technology; VERIFIED app imports/configuration | Simple local exploration; no evidenced deployment controls, full methodology or energy pages | E6, E8, E15 | High |
| Parquet with local artifacts | VERIFIED files and I/O; INFERRED benefit: typed compact data | Easy local research; .gitignore excludes required data and current outputs, so fresh clone is incomplete | E7, E15, E18 | High code, inferred rationale |

No architecture decision records, documented alternative-model comparison or optimization benchmark were found. These observations must not be presented as historical decisions with known owner rationale.

## 11. Current Implementation Status

**Operational evidence:** Local prepared AMI files, merged file, report datasets and saved results exist and metadata agrees with reported row counts. Saved notebook outputs demonstrate prior interactive work. No current executable was launched during this investigation; app usability, runtime dependency compatibility and exact report regeneration remain unverified [E9–E11, E18].

**Implemented but unverified:** run_tasks.py exports cleaned inputs, three scenario results, overall/monthly statistics, event tables and reports. app.py caches one result table, selects scenario/transformer/date, displays four kW KPIs, renders time-series/scatter plots and offers CSV download. It does not read the optional validation/anomaly/root-cause files, show kWh metrics, show imputation caveats/methodology, implement eight pages or the wider Task 05 filters [E6–E8]. Its required-file existence check is implemented; schema/type errors are not comprehensively handled.

**Incomplete/outdated:** notebook_dtms transitions at cell 26 into AMI-only columns that do not belong to the inspected raw DTMS schema, and ends exporting an October AMI-named file. A clean sequential run is therefore expected to fail on missing AA/AB/AC/PEA_No columns; this is static evidence, not an observed rerun. dtms_cleansing ends after inspection and uses the wrong daily expectation. Neither establishes the creation of dtms_cleaned.parquet [E11].

**Integration gaps:** validate() returns a report and summary but never blocks main() when source timing, duplicate keys or coverage fail. There is no configurable mapping, timestep contract, unmatched audit or lineage check. The current runner creates placeholder HTML, does not generate PNGs, and repeats report templates. PNG files therefore cannot be assumed to represent current S1/S2/S3 results [E7, E13].

**Environment/configuration:** runner resolves input/output paths relative to repository root; dashboard likewise resolves reports next to app.py. Notebooks and utilities mix E:, D:, C: and relative external paths. pandas groupby.apply(include_groups=False) requires a sufficiently recent pandas supporting that option; no version is pinned. A newer pandas can also change groupby behavior. The merge notebook's M frequency emits a recorded deprecation warning; a separate cell uses ME [E7, E9, E15, E16]. Installed dependencies are UNKNOWN, not confirmed missing.

**Working files:** Index versus HEAD has no staged differences; after CRLF normalization, tracked contents match index. Raw CRLF-only differences occur in five task documents and eleven archived Markdown/HTML files. Current reports/, all Parquets, *.csv, *.txt, __pycache__ and .agents are ignored by rules, except already tracked files remain tracked. requirements-dashboard.txt is present locally but absent from the inspected Git index, so a fresh clone cannot be assumed to contain it. Investigate.txt is also local/ignored. The summary is the only newly authorized output [E15, E17].

A continuing researcher needs local input access, vendor units/signs and authenticated transformer-meter mapping; timestamped raw DTMS; an isolated environment; and explicit preservation of existing reports before any rerun. The next implementation should address provenance and validity before expanding the UI [E2–E7].

## 12. Unresolved Issues and Risks

Severity: Critical = immediate security or validity blocker; High = materially changes findings/reproduction; Medium = limits interpretation/maintenance; Low = presentation/secondary debt. Recommendations below are not claims of implemented fixes.

| ID | Issue / Risk | Category | Severity | Impact | Recommended Mitigation | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| R01 | Hard-coded account credentials in a tracked cloud utility, including commented credential material | Security | Critical | Potential unauthorized access if valid; exposure persists in history | Owner should revoke/rotate, assess access and remove from source/history under a separate approved remediation plan; use managed authentication. Values intentionally omitted | E16:sharepoint.py credential configuration |
| R02 | DTMS source time and transformer identity missing | Research validity/data provenance | Critical | Clock-aligned/topology-valid comparison cannot be established | Recover original timestamped source with timezone, ID and aggregation lineage | E7:load; E18 |
| R03 | S2 updates zero target December rows | Experiment correctness | High | Sensitivity comparison is ineffective despite reported labels | Define missing-row policy with owner; construct intended December grid if approved; assert imputed row count and changed totals | E7:scenario_ami; E11 |
| R04 | Completeness=1.0 and quality score=68 are literals | Data quality/reporting | High | Apparent complete coverage despite missing meter; unsupported score | Compute expected entity-time grid, unique coverage and evidence-based quality rubric; gate invalid runs | E7:validate, compare |
| R05 | Very large positive DTMS energy discontinuity; sign/scaling unresolved | Data quality/measurement | High | Dominates November/overall energy results | Inspect counter metadata, resets, offsets and source time before interval-energy acceptance | E7:compare; E10 |
| R06 | Net power versus import-only energy basis | Methodology | High | kW/kWh findings may answer different physical comparisons | Confirm energy counter direction and align import/export/net bases explicitly | E7:load, compare; E9 |
| R07 | Future-week December repair lacks durable provenance; inclusive endpoint | Leakage/data quality | High | Synthetic records may masquerade as observations; possible duplicate key | Tag repaired rows with source period/method; define half-open intervals and duplicate policy; retain raw/prepared separation | E9:December cells 29–42; E11 |
| R08 | Validation formula overwritten before checking; no fail gate | Validation | High | Circular formula check; bad inputs still generate authoritative-looking reports | Validate source columns before derivation; explicit pass/fail prerequisites | E7:load, validate, main |
| R09 | Required data, current outputs and dependency file ignored/untracked | Reproducibility | High | Fresh clone lacks necessary run assets | Publish access-controlled manifest/checksums and track safe environment specification; keep customer data private | E15, E17 |
| R10 | Raw-to-current DTMS export route not reproducible | Reproducibility | High | Unknown aggregation/imputation/scaling history | Recover generating code or rebuild small provenance-preserving transformation | E11, E18 |
| R11 | Inner join hides unmatched records; duplicate AMI key summed | Aggregation | High | Bias and missingness can be concealed/double-counted | Audit unique keys and unmatched timestamps before aggregation/join; document resolution | E3, E7, E11 |
| R12 | One inferred transformer / short study period / no uncertainty | Generalization | High | Utility-wide conclusions unsupported | Validate additional confirmed transformers/seasons; report uncertainty and engineering tolerances | E5, E7, E9 |
| R13 | Events use row runs, not validated clock adjacency | Anomaly detection | Medium | Gaps may appear continuous; durations and thresholds inconsistent | Group by transformer/scenario/time adjacency; define interval bounds and threshold inclusivity | E4, E7:events |
| R14 | Generic cause/confidence hard-coded | Causal validity | Medium | Hypotheses may be misread as verified diagnoses | Link each cause to independent field/network evidence; retain Unknown when absent | E7:events; E12 |
| R15 | Dashboard hides methodology/energy and imputation limitations | Communication | High | Users can mistake conditional KPIs for validated agreement | Add concise provenance/scenario warnings, correct completeness and separate energy metrics after validation | E6, E8 |
| R16 | Old/current reports and figures differ; no run manifest | Artifact integrity | Medium | Results from incompatible pipelines may be mixed | Version each bundle by inputs/code/environment/run ID; regenerate figures with statistics | E7, E10, E13, E14 |
| R17 | No test suite, pinned environment or CI found | Engineering | Medium | Silent regressions in scenarios/units/timestamps | Add focused invariant tests and documented supported environment | E15, inventory |
| R18 | Broken DTMS notebook and incorrect 384/day expectation | Technical debt | Medium | Failed reproduction and inflated missingness | Separate valid DTMS transformation from copied AMI cells; correct grid arithmetic | E11 |
| R19 | Cloud/local utilities overwrite outputs and only chunk-deduplicate | Data loss/acquisition | Medium | Partial downloads can replace useful output; cross-chunk duplicates survive | Stage output atomically, validate before replacement, deduplicate by global key | E16 |
| R20 | Phase/Finergy feature semantics unvalidated; zero-filled current | Feature validity | Medium | Missing current may be interpreted as physical zero; first non-null is not verified phase | Preserve missingness flags and confirm meter metadata | E9:monthly cells 8–10 |
| R21 | Full-file loading and raw table export in local dashboard | Performance/privacy | Medium | Memory grows with study size; downloadable data may reveal usage patterns | Restrict sharing, authorize datasets, use appropriate local access controls; optimize only after profiling | E8 |
| R22 | Fixed MAPE floor/severity rules differ at exact boundaries | Metrics | Medium | Threshold edge cases and near-zero loads change labels | Define unit-specific floors and boundaries; test 5/10/20% and low reference values | E6, E7 |

No secret was exercised, rotated or removed during this documentation-only task. No remote data service was accessed.

## 13. Prioritized Pending Tasks

P0 = critical blocker; P1 = high priority; P2 = medium; P3 = low. Prefix D means previously documented requirement; N means newly recommended from investigation. Acceptance criteria below are recommendations, not completed tests.

| ID | Task | Priority | Dependencies | Expected Outcome | Acceptance Criteria |
| --- | --- | --- | --- | --- | --- |
| N01 | Remediate hard-coded credentials | P0 | Owner/security authority | Safe utility authentication and incident assessment | Exposed credentials revoked/rotated as appropriate; safe code scan clean; history handling agreed |
| D01 | Recover timestamped DTMS and network mapping | P0 | Authorized raw-data/network export | Real measurement alignment | Source timestamps/timezone, measurement IDs, mapping validity dates, units and quarter-hour aggregation lineage available |
| N02 | Confirm energy semantics and investigate November jump | P1 | D01, vendor documentation | Defensible energy comparison | Counter direction/reset/scaling rules documented; anomalous jumps explained or flagged/excluded with audit counts |
| N03 | Resolve missing-December S2 behavior | P1 | Owner confirms intended substitution for an absent meter | Effective, labelled sensitivity dataset | Explicit expected December grid and nonzero labelled substitutions if imputation approved; all 96 source slots validated; S1 untouched |
| D02 | Implement complete input validation and gate | P1 | D01, N02 | Trustworthy coverage and validation | Unique keys, per-meter expected coverage, clock checks, physical ranges, unmatched counts and pass/fail recorded; no literal completeness |
| N04 | Preserve repair and source provenance | P1 | Authorized original AMI inputs | Observed versus repaired distinction | Copied-week rows identifiable with source dates; duplicate boundary resolved explicitly; immutable raw copy retained |
| N05 | Add focused invariant regression tests | P1 | Agreed semantics/policies | Prevent known failures | Tests cover absent target S2, duplicate keys, source net residual, missing timing, counter jumps/resets, gaps and threshold boundaries |
| N06 | Capture reproducible environment/data manifest | P1 | Dataset access policy | Another researcher can reproduce safely | Dependency specification available in clone; Python/library versions and input hashes recorded; access instructions omit secrets |
| D03 | Complete required kW/kWh comparison outputs | P2 | D01, N02, D02 | Complete research metrics | Separate valid counts, R²/ratio if appropriate, daily/monthly energy and coverage/unmatched exports; no scenario pooling |
| D04 | Expand anomaly evidence and scenario comparison | P2 | N03, D02 | Evidence-linked causes | Missingness/clock/spike/flat/negative categories supported; event adjacency correct; changed S1/S2 events reported |
| D05 | Finish key Task 05 dashboard requirements | P2 | Validated comparison bundle | Accurate interactive communication | Separate power/energy, methodology/caveats, quality/anomaly views; filters and downloads retain scenario/provenance |
| N07 | Regenerate and version complete report/figure bundle | P2 | D03, D04 | Internally consistent outputs | Every chart/report references one run/input/code manifest; archived bundle preserved; placeholder HTML distinguished |
| D06 | Verify solar/battery/meter-count questions | P2 | Confirmed device placement and data | Evidence-based explanatory tests | Source signs/meter locations confirmed; battery/loss adjustments applied only when supported; alternative explanations retained |
| N08 | Broaden field validation and uncertainty analysis | P2 | Valid initial case | Research generalization evidence | Additional mapped transformers/periods and tolerances agreed; uncertainty/sensitivity reported; no unsupported causal attribution |
| N09 | Consolidate duplicate documentation and portable paths | P3 | Stable workflow | Lower maintenance cost | One documented execution sequence; report variants have defined audiences; paths configurable only as needed |

D06 follows Investigate.txt (missing December meter, solar removal, battery effect, differing meter counts, apparent lead/polarity changes and requested meter-count selection), plus Tasks 03/05. Its mixed-year date ranges are unresolved notes, not verified event periods [E4, E6, E19].

## 14. Recommended Next Actions

**Immediate:** Preserve current artifacts; have the owner remediate credentials; recover the original DTMS timestamps and confirmed transformer-meter association. Obtain a vendor-backed data dictionary for import/export and cumulative counters. These remove the most consequential uncertainty [R01–R06].

**Short term:** Agree whether S2 must synthesize the entirely absent meter's December grid. Implement that policy with provenance, source-slot eligibility checks and focused tests. Measure expected versus observed coverage and duplicate keys before aggregation. Investigate the energy discontinuity using source timestamps/counter metadata. Preserve copied-week repair information rather than treating it as raw observation [R03–R11].

**Medium term:** Complete the most valuable missing metrics and dashboard views, then regenerate all reports and figures under one manifest. Use the existing batch script/application architecture; a new service, database or ML framework is not currently needed. Finish only the Task 05 features that improve engineering decisions [R15–R17].

**Research validation/publication:** Define operational tolerances and uncertainty, distinguish measured/prepared/imputed observations, evaluate additional mapped transformers/periods, compare loss/sign/clock hypotheses against independent evidence, and publish reproducible aggregate results with data-access limitations. Current statistics support exploratory description only [R02, R05–R08, R12, R14].

**Long term:** Consider battery/loss adjustments after topology and meter locations are established; optimize plotting/loading only after a measured bottleneck. Add predictive or learned anomaly models only if a concrete research question and independent evaluation design justify them [E4, E6].

## 15. Reproduction and Development Guide

These are source-supported instructions, **UNVERIFIED in this investigation**. Nothing below was installed or executed. Use a separate environment and preserve existing reports before running the writer; py/run_tasks.py overwrites files in reports/ [E7, E15].

1. Obtain the two actual runner inputs through authorized local access: data/dtms/dtms_cleaned.parquet and data/AMI/merge_LP_2026.parquet. Current files exist here but are ignored by Git. Prefer recovered source-provenance inputs for scientific validation; the current DTMS export permits only conditional reproduction.
2. Create/activate a Python environment as README-dashboard.md requests. No specific environment command or Python version is prescribed in the repository. Ensure the local requirements-dashboard.txt is available; it is not in the inspected index.
3. The README documents:

~~~bash
pip install -r requirements-dashboard.txt
~~~

This installs the listed dashboard/runner core libraries, not notebook/cloud requirements. Pin/record a compatible environment before research reproduction; compatibility is unverified. Notebooks additionally import Matplotlib and need a Jupyter kernel; cloud utilities import PyDrive2/office365. Do not run authentication or acquisition utilities without fixing credential handling and external paths.

4. To reproduce the current batch implementation from the root, the executable main guard supports this inferred invocation (not a documented README command):

~~~bash
python py/run_tasks.py
~~~

It calls load → validate → cleaned Parquet writes → compare(S1/S2/S3) → scenario Parquet writes → metrics → events → write_reports. Expected output includes cleaned_dtms.parquet, cleaned_ami.parquet, comparison_result.parquet, comparison_result_s1/s2/s3.parquet, two statistics CSVs, validation CSV/Markdown, anomaly/root-cause CSV/Markdown, report variants and three placeholder HTML files. PNGs are not produced. This reproduces the known limitations; a successful exit is not data-quality acceptance [E7].

5. For upstream AMI reproduction, obtain external filtered monthly CSVs, review their schema and paths, then inspect monthly notebooks in order before running them under separate authorization. Each writes a monthly LP Parquet. merge_LP reads the three monthly files from hard-coded C:/Code/dtms69 paths but writes to an external E: path; update/control paths in a future implementation task before expecting the runner input to change. Its stored index must be retained. Do not blindly rerun manual December row deletion/repair; it is data-dependent. notebook_dtms is not a valid end-to-end DTMS export procedure [E9, E11].

6. README-supported dashboard commands:

~~~bash
streamlit run app.py
# If the default port is occupied:
streamlit run app.py --server.port 8502
~~~

The documented default address is http://localhost:8501; Ctrl+C stops it. reports/comparison_result.parquet is required. It must contain scenario_id, transformer_id, timestamp, dtms_kw, ami_net_kw and error_severity for the visible controls/plots. The old reports - v1/comparison_result.parquet has incompatible column names and no scenario_id, so do not substitute it. Date filtering and CSV download are in app.py; only the first 10,000 filtered rows display in the table while export uses all filtered rows [E8, E15, E18].

There are **no evidenced model training/evaluation commands**. The batch script computes descriptive comparison metrics, not learned-model evaluation. No test command or CI gate is provided. Full scientific reproduction remains blocked by raw DTMS lineage, mapping, vendor semantics and local ignored data availability; exact current-output reproduction also depends on unspecified library versions.

## 16. Source References and Evidence

References below are repository-relative. Functions/cell IDs give stable navigation where line numbers may change. Only local inspected content is cited; cloud/raw external paths were observed in code but their targets were not inspected.

| Ref | Source | Evidence anchor / use |
| --- | --- | --- |
| E1 | AGENT.md | Objective; Available Data; Required Analysis Workflow steps 1–9; preferred libraries and deliverables |
| E2 | tasks/01_data_validation.md | Input; timestamp/interval/outlier/completeness checks; Scenario-input validation; quality-score request |
| E3 | tasks/02_dtms_vs_ami.md | Required Analysis Scenarios; synchronization, net power, separate energy and power, unmatched-record requirements |
| E4 | tasks/03_root_cause_analysis.md | Trigger conditions; anomaly/engineering workflow; per-scenario investigation and confidence requirements |
| E5 | tasks/04_final_report.md | Engineering Assessment; Research Findings; Final Questions to Answer; scenario-separated summaries |
| E6 | tasks/05_dashboard_generation.md | Technology/execution; pages 1–8; AMI Net Power Convention; Community Battery Treatment; severity bands; validation requirements |
| E7 | py/run_tasks.py | Constants lines 9–10; load line 22; validate line 36; scenario_ami line 69; metrics line 84; compare line 92; events line 107; write_reports line 117; main line 134; main guard line 143 |
| E8 | app.py | Required-file check lines 8–12; cached load lines 13–16; scenario/transformer/date controls lines 17–24; KPI and plot/export code thereafter |
| E9 | notebook/notebook_oct.ipynb, notebook/notebook_nov.ipynb, notebook/notebook_dec.ipynb | Cell IDs b097a091/634b4bf6: energy to power; 8b7c1d92: Finergy; 98472902: Phase; 34e44fc0: current fill; a10c2d78/993eaf73: schema/descriptive outputs; 83574f58: export. December cells 33–42: manual repair; 99284ecd records 97-row copied window |
| E9a | notebook/merge_LP.ipynb | Cells 1–6 monthly reads/concat; cell 8 3e3e9fa9 info; cell 10 40c992d6 net kW; cell 13 91976eaf monthly counts/warning; cell 15 fc0858db missing meter; cell 17 ced076fc indexed export |
| E10 | reports/comparison_statistics.csv; reports/comparison_statistics_by_scenario.csv; reports/comparison_report.md | Exact current overall and monthly metric values, scenario labels and conditions |
| E11 | reports/validation_summary.csv; reports/validation_report.md; notebook/notebook_dtms.ipynb; notebook/dtms_cleansing.ipynb | Validation row/missing/negative counts. DTMS notebook cells 10–15 d2b98256/201d903b/d0e19850/d2ecb979: grid/missingness/reindex; cell 26 34e44fc0: invalid AMI transition. Cleansing cell 10 a5fb330a: 384/day diagnostic |
| E12 | reports/root_cause_summary.csv; reports/root_cause_report.md; reports/anomaly_timeline.csv | Generic hypothesis labels, scenario event counts/durations; timeline header/record inventory |
| E13 | reports/*.html; reports/*.png; reports - v1/*.png | Current HTML pointers; figure existence and sizes; visual content/currentness not validated |
| E14 | reports - v1/comparison_statistics.csv; comparison_report.md; validation_report.md; validation_summary.csv; root_cause_summary.csv; final_report.md and sibling summaries/HTML | Archived metrics, conditional provenance caveats, 493 event count, internal negative-value contradiction |
| E15 | README-dashboard.md; requirements-dashboard.txt; .gitignore | Run/stop/port instructions; five unpinned local dependencies; data/report/text ignore patterns |
| E16 | py/Clean_pattaya.py; py/clean67.py; py/sharepoint.py; py/sorttt.py | External local/cloud inputs, 200,000-row chunks, fixed meter filter, output deletion, chunk dedup, authentication. Credential configuration in sharepoint.py intentionally not quoted |
| E17 | .git/HEAD; .git/refs/heads/*; .git/refs/remotes/origin/*; .git/packed-refs; .git/index; accessible commit/tree objects | Main branch/hash, alternate branch, index and normalized working-content comparison, timeline. Loose refs override stale packed origin/main. No remote freshness claim |
| E18 | All local *.parquet footer schemas, row counts, pandas key/value metadata and writer strings | Dataset table in section 6; DATE_Time index preservation; missing DTMS time; result schemas; no full measurement-column scans |
| E19 | Investigate.txt | Informal Thai notes on missing meter, solar/battery, count mismatch, lead/polarity and selectable meter count; inconsistent date strings remain unresolved |

For references to the merged notebook elsewhere, E9 includes the monthly/merge workflow and E9a supplies the precise merged-cell anchors. Git commit identifiers are provided in section 3. Archived report paths in E14 are relative to reports - v1/.

## 17. Unknowns, Conflicts, and Verification Requirements

| Topic | Best current evidence | Remaining verification |
| --- | --- | --- |
| Filename year 2026 vs data year 2025 | Saved timestamps and current reports consistently use Oct–Dec 2025 | Confirm naming convention/source export year; never infer measurement year from suffix |
| DTMS 5-minute source vs 8,832-row export | Raw notebook grid is five-minute; stored input lacks time and is treated as quarter-hour | Recover generating transformation and original time mapping; row count alone does not establish cadence |
| Current vs legacy AMI time | Current footer retains DATE_Time; obsolete footer does not; legacy report says timing lost | Treat archive as an older input contract; do not propagate legacy AMI timing claim to current source |
| S2 narrative vs execution | Report says substitution; zero target rows and existing-row mask explain identical S1/S2 | Confirm whether absent meter should be synthesized or scenario explicitly rejected; no owner decision was found |
| Observed scenario wording | Monthly December preparation copies a future week's rows | Distinguish raw observed and repaired observations in every result |
| Energy error | Large November positive error is recorded | Counter unit, offset/reset/replacement and export semantics unknown; physical cause unconfirmed |
| Completeness and score | Literal 1.0, fixed 68 current and 55 archived | No scoring rubric/coverage denominator independently established |
| Negative values | Current net-export rows negative; legacy prose denies negatives but DTMS table records 66 | Distinguish reverse flow from faults; reconcile archived inconsistency |
| Severity bounds | Task 05 uses strict upper bounds and Critical >=20; pd.cut default is right-inclusive | At 5/10/20 code places values in lower band; events use >20. Define and test intended inclusivity |
| Dataset origin/authorization | Cloud/local utility paths and meter filter exist | Actual original export source, access permissions, calibration and network membership not verified |
| Solar/Finergy/battery | Export values and Finergy list exist; battery adjustment is conditional specification | No battery telemetry, confirmed solar metadata, losses or unmetered-load inventory found |
| Documentation/figure currency | Current runner writes repeated report bodies and HTML stubs; no PNG generator | Exact figure generation procedure/run/input basis unknown |
| Runtime | No experiments or application launched | Python/library versions, installed packages, application behavior and exact metric reproduction unverified |
| History | Ten loose commits and selected trees accessible; older packed ancestor not decoded | Full earliest history, exact experiment dates and remote freshness unknown |
| External work | No publication, model artifact, field log or calibrated reference found locally | Such evidence may exist outside repository; owner confirmation needed |

Questions for project owner: What is the authoritative transformer-meter mapping and its validity period? Can raw DTMS timestamps and cumulative-counter definitions be recovered? Does S2 require a synthetic missing-meter December grid? Which monthly rows are genuinely observed versus repaired? What operational tolerances and acceptable coverage define success? Are solar/battery devices inside or outside AMI aggregation boundaries? These are outstanding handover questions, not requests to stop this investigation.

No inaccessible raw file or remote service was treated as inspected. Local .agents and caches supplied no relevant research files in the inventory. No TODO/FIXME/NotImplemented/pass marker was found in the five Python scripts; substantive incomplete work is expressed through task specifications and the implementation gaps above, not marker comments.

## 18. AI Agent Handover Context

**Purpose:** Compare transformer DTMS against aggregated customer AMI power/energy, explain discrepancies and assess engineering usefulness. Current direction is deterministic measurement consistency and missing-meter sensitivity, not ML [E1–E7].

**State:** main at f7117fa3680517430a07efde9db9093871a63adb. No staged changes or substantive normalized tracked-content changes detected before this document; native Git status was unavailable. Local ignored inputs/current reports are essential. Do not overwrite them or existing user changes without preserving them. This task authorized documentation only.

**Inspect first:** AGENT.md, tasks/01_data_validation.md through 03_root_cause_analysis.md, py/run_tasks.py (especially load/validate/scenario_ami/compare), notebook/merge_LP.ipynb, December repair cells, current validation/statistics, then app.py/Task 05. Treat reports - v1 as a separate historical bundle.

**Architecture/data:** Small Python/pandas batch script produces Parquet/CSV/Markdown, Streamlit reads comparison_result.parquet. Inputs: indexed merged AMI 173,665 rows; numeric DTMS 8,832 rows without timestamp or ID. AMI recorded meters 20/20/19 across Oct/Nov/Dec 2025 despite 2026 filenames. Three scenario output files exist; combined output has 23,520 rows, not that many independent observed time intervals [E7–E11, E18].

**Results:** S1/S2 power MAE 2.9336002788552014 kW, RMSE 3.769061085233632 kW, MAPE 111.23447779103893%; S3 MAE 2.9029316973126402 kW. Recorded metrics are conditional, not validated field accuracy. November energy is abnormal. S2 equals S1 because it only edits existing target December rows and none exist [E7, E10, E11].

**Critical constraints:** Restore genuine DTMS time/mapping; verify energy unit/counter/sign; do not equate literal completeness=1.0 or fixed score=68 with validated quality. December AMI contains copied-week repairs. Current runner does not regenerate figures; HTML dashboards are placeholders. App implements only kW overview controls/plots. A tracked utility contains credentials; never echo/use them, and route remediation to owner [E7–E16].

**Recommended next task:** Obtain timestamped DTMS and authoritative topology/vendor semantics, then agree the missing-meter S2 policy and implement focused invariants for scenario construction/coverage/counter handling. If external evidence is unavailable, clearly constrain analysis to positional exploratory results rather than inventing provenance.

**Never assume:** 2026 filenames mean 2026 measurements; DTMS row count proves cadence; all meters belong to the assigned transformer; S1/S3 are untouched raw data; identical S1/S2 means the missing meter has no effect; high correlation proves agreement; negative net power is faulty; generic causes are diagnoses; battery/solar/loss metadata exists; saved notebooks run from a clean kernel; dependency installation or model training has been authorized. No source, data or configuration was changed by this investigation.
