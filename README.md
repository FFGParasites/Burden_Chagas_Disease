# Burden_Chagas_Disease
National database analysis for burden of disease estimation from 2007 to 2021
# Chagas Disease Burden in Chile, 2007–2021

### Registry-informed estimation of premature mortality, disability, and disability-adjusted life years in a national notification cohort

**Research notebook:** `Chagas_Carga_V2_GBD.ipynb`\
**Analysis period:** January 1, 2007–December 31, 2021\
**Geographical setting:** Chile\
**Analytical environment:** Python 3 / Google Colab\
**Researcher:** Franco L. Fernández Guardiola

## Overview

This repository documents a Python-based analysis of the health burden associated with Chagas disease (*Trypanosoma cruzi* infection) among individuals notified through Chile's national disease surveillance system during 2007–2021. The notebook integrates longitudinal administrative health information to estimate:

- **Years of life lost (YLLs)** due to premature mortality;
- **Years lived with disability (YLDs)** associated with modelled chronic cardiac and digestive manifestations; and
- **Disability-adjusted life years (DALYs)**, calculated as YLLs + YLDs.

The analysis also examines the effects of clinical-model assumptions, uncertainty in heart-failure probability, alternative external clinical profiles, mortality-date definitions, age allocation, and comorbidity assumptions. Its outputs include manuscript-oriented summary tables, supplementary analyses, and publication figures.

**Scope:** Results refer to the **national cohort of notified individuals**, not to every person living with Chagas disease in Chile. Nationwide coverage of notification records does not make the cohort estimates equivalent to national population-level disease burden.

This README describes the **original notebook as supplied**. No cells, formulas, parameters, paths, outputs, or analysis decisions have been modified to produce this documentation.

## Study population and data sources

The notebook expects a linked, individual-level Excel dataset assembled from Chilean administrative health records, including:

- Mandatory disease notifications for confirmed Chagas disease cases;
- Hospital discharge records and ICD-10-coded clinical information; and
- Mortality records, including dates and recorded causes of death.

The primary dataset is loaded from the first worksheet of `df_all_merge_RUN.xlsx`. The notebook expects the original analytical cohort of **17,508 records** and checks that expected column names are present.

### Required input files

| File | Role | Required for |
|------------------------|------------------------|------------------------|
| `df_all_merge_RUN.xlsx` | Linked notification, hospital, and mortality dataset | Cohort construction and all downstream analyses |
| `tabla_vida_estandar_GBD.csv` | Reference remaining-life-expectancy values by completed age | YLL and DALY calculations |

The reference life-table CSV must include these columns:

| Column        | Meaning                                         |
|---------------|-------------------------------------------------|
| `edad`        | Age in completed years                          |
| `ex_estandar` | Reference remaining life expectancy at that age |

The notebook validates unique, non-missing age values and positive remaining-life-expectancy values. The life-table file must cover the ages observed among relevant deaths.

### Input fields explicitly checked by the notebook

The initial validation requires the following exact column names:

``` text
fecha_notificacion
edad
fecha_fallecimiento
FECHA_DEF_DF
FECHA_NAC_DF
DIAG1
```

Additional hospital diagnostic fields are detected dynamically from names matching `DIAG<number>_hosp<number>`, and later stages use hospitalisation-related information available in the linked dataset. The original source schema, including these auxiliary fields, is required to reproduce the full analysis.

### Data access

The individual-level source data are **not included** in this repository. They originate from linked administrative health records and are subject to the applicable data-access, confidentiality, and institutional authorisation requirements. The analysis cannot be reproduced end-to-end by external users without authorised access to the underlying data and the relevant life-table input.

## How to open and run the existing notebook

The file is a Google Colab notebook and uses Google Drive for input data. The original code mounts Drive and expects the two input files in its predefined project directory.

1.  Open `Chagas_Carga_V2_GBD.ipynb` in **Google Colab** with Python 3.
2.  Use an account authorised to access the original input dataset and life-table CSV.
3.  Mount Google Drive when requested by the notebook.
4.  Ensure both input files are available at the locations expected by the existing code.
5.  Execute the notebook **in cell order**, keeping its intermediate variables in the same runtime. Read the validation messages and assertions before proceeding.
6.  Review the exported spreadsheets and figures in the output locations described below.

**Important:** This is a **sequential research notebook**, not a standalone software package or command-line tool. Many later cells depend on variables created by earlier stages; running isolated cells in a fresh session can raise missing-variable errors. Its existing paths are specific to the author's Google Colab/Drive arrangement and are not automatically portable to another user's environment.

### Python packages

The notebook imports or uses:

``` text
pandas
numpy
matplotlib
openpyxl       # Excel reading/writing through pandas
XlsxWriter     # explicitly installed within the notebook
python-dateutil
```

It also uses Python standard-library modules such as `pathlib`, `datetime`, `re`, `math`, and `hashlib`, together with `google.colab.drive` and `google.colab.files` when running in Colab.

The notebook itself installs `XlsxWriter` in a later cell using `%pip`. It does **not** provide a fully pinned environment or a lockfile; the library list above describes actual imports and required functionality rather than a tested version specification.

## Analytical workflow

The notebook is written in Spanish and contains five broad analytical stages, followed by numbered sub-stages for auditing, exporting, and plotting. The section and stage identifiers below refer to the existing code and are retained as originally organised.

### 1. Data import, variable checks, and date harmonisation

**Notebook sections:** *ETAPA 1–2* and associated audit cells.

- Imports the linked Excel dataset without overwriting the original source file.
- Verifies required columns and inspects available hospital diagnostic fields.
- Converts notification, birth, and death fields to date types.
- Computes completed age at death where dates permit.
- Distinguishes all-cause deaths from deaths identified through a recorded underlying ICD-10 **B57** cause.
- Audits discrepancies between mortality dates and dates relative to notification.
- Tests the age-calculation function using artificial examples.

The notebook distinguishes **death in a person with Chagas disease** from **death attributed to Chagas disease**. Hospital diagnoses are not used to automatically reassign the underlying cause of death in the primary analysis.

### 2. Premature mortality and YLL estimation

**Notebook sections:** *ETAPA 3*, mortality-audit stages **5.38**, **5.42**, and **5.43**.

YLLs are calculated for deaths identified through a B57-coded underlying cause and a recorded death date, using the reference remaining life expectancy at completed age at death:

``` text
YLL for a death = standard remaining life expectancy at age of death
Total YLL       = sum of YLL across included deaths
```

The principal cohort burden analysis counts B57-coded deaths occurring **on or after notification**. A separate expanded mortality tabulation includes linked B57-coded deaths predating notification. The notebook provides annual summaries, age-group summaries, and checks of mortality-date provenance.

The life table is loaded from the external CSV; it is **not derived from a fixed terminal age such as 86 years**. The notebook records a proposed GBD 2023 reference-life-table provenance and performs related checks. **Independent documentary confirmation of the exact normative life-table source, version, and transformation remains an identified audit item in the existing code.** The README does not independently certify that provenance.

### 3. Longitudinal follow-up and clinical person-time

**Notebook sections:** *ETAPA 5*, particularly stages **5.0–5.14**, **5.36**, and **5.48**.

Follow-up is constructed from the date of notification to death or the study endpoint, with calendar-year splitting and conversion to person-years using **365.2425 days per year**. Deaths predating notification contribute no post-notification follow-up time.

Recorded clinical evidence is identified from notification and hospital discharge information. The first documented evidence of cardiac and digestive Chagas disease is used to assign longitudinal time after its occurrence. Clinical states are treated as persistent once recorded.

Person-time is separated into four mutually exclusive categories:

1.  No recorded cardiac or digestive involvement;
2.  Cardiac involvement only;
3.  Digestive involvement only; and
4.  Both cardiac and digestive involvement.

Time in the final three categories can be aggregated to calculate person-years with any cardiac involvement, any digestive involvement, and their overlap. **No recorded organ involvement does not establish an asymptomatic or disease-free state.**

### 4. Registry-informed disability model (M1)

**Notebook sections:** stages **5.15–5.37**, **5.39–5.41**, and later clinical audits.

M1 estimates non-fatal health loss from the **observed organ-specific person-time**, externally informed probabilities of disabling complications, severity distributions, and disability weights (DWs).

#### Cardiac component

The principal cardiac formulation combines modelled heart failure and symptomatic atrial fibrillation (AF):

- Heart-failure probability conditional on the selected cardiac cohort: **97/343 (approximately 28.3%)**;
- AF probability: **0.121**;
- Assumed symptomatic fraction of AF: **0.40**;
- Symptomatic AF disability weight: **0.224**;
- Heart-failure severity-specific DWs: **0.049 (controlled), 0.041 (mild), 0.072 (moderate), and 0.179 (severe)**.

A referenced external severity distribution is used to calculate the mean cardiac disability intensity. The default model combines heart-failure and symptomatic-AF contributions multiplicatively, accounting for their joint disability rather than adding overlapping components without adjustment.

A simplified expression of the notebook's reference calculation is:

``` text
r_cardiac = p_HF * DW_HF
          + p_AF_symptomatic * DW_AF
          - (p_HF * DW_HF * p_AF_symptomatic * DW_AF)

YLD_cardiac = cardiac person-years * r_cardiac
```

Here, `p_AF_symptomatic = 0.121 × 0.40`, and `DW_HF` is the severity-weighted heart-failure disability weight. The probability and severity assumptions are model inputs, **not direct individual-level measurements for every cohort member**.

#### Digestive component

Digestive disability is examined over **25 deterministic configurations**. Two parameters each take the values 0%, 25%, 50%, 75%, and 100%:

- Fraction of documented digestive person-time with a disabling manifestation; and
- Fraction of disabling digestive states assigned moderate severity.

The code uses disability-weight proxies of **0.011 (mild)** and **0.114 (moderate)**. Combined cardiac and digestive YLDs subtract the multiplicative overlap term for person-time with both recorded manifestations:

``` text
YLD_total = (PY_cardiac × r_cardiac)
          + (PY_digestive × r_digestive)
          - (PY_both × r_cardiac × r_digestive)
```

The four selected M1 reporting specifications are:

| Model | Description | Digestive assumptions |
|------------------------|------------------------|------------------------|
| `M1-C` | Cardiac reference | No digestive disability added |
| `M1-DL` | Mild digestive scenario | 100% disabling, 0% moderate |
| `M1-D50` | Intermediate digestive scenario | 50% disabling, 50% moderate among affected |
| `M1-DM` | Moderate digestive scenario | 100% disabling, 100% moderate |

These are modelled disability scenarios; the scenario values should not be interpreted as observed prevalences of digestive impairment.

### 5. External clinical-profile comparison (M2)

**Notebook sections:** the earlier model-comparison calculations and the **model nomenclature/catalogue cell** following stage 5.39 (labelled *NOMENCLATURA DE MODELOS*).

M2 provides an alternative comparison based on six externally derived clinical-profile estimates. In the current notebook, the **cumulative M2 YLD figures are entered as fixed numerical inputs** in the model catalogue, then compared with M1 outputs:

| Code | External profile | Cumulative YLDs recorded in notebook |
|----|----|---:|
| `M2-S1` | Population-based profile | 5,092.0 |
| `M2-S2` | Blood donor profile | 5,152.0 |
| `M2-S3` | Donor–endemic mixed profile (70%/30%) | 5,545.5 |
| `M2-S4` | Outpatient profile | 6,076.8 |
| `M2-S5` | Endemic-area population profile | 6,463.6 |
| `M2-S6` | Hospital-based profile | 8,274.5 |

The notebook documents the mixed-profile weighting and comparison, but **does not contain a complete, independently executable reconstruction of all six external clinical phenotype compositions from their original source data**. These fixed totals must not be mistaken for values calculated afresh from the linked cohort in this notebook. The M2 outputs are a **structural comparison of modelled YLDs**, not an independent estimate of population-wide Chagas disease burden in Chile.

### 6. Bayesian parameter uncertainty

**Notebook sections:** stages **5.26**, **5.31–5.33**, and related follow-up calculations.

The notebook propagates uncertainty in the heart-failure probability using a beta-binomial formulation:

- Jeffreys prior: `Beta(0.5, 0.5)`;
- Data: 97 cases in 343 individuals;
- Posterior: **`Beta(97.5, 246.5)`**;
- Monte Carlo draws: **20,000**;
- Random-number seed: **20261111**.

The code reports the 2.5th, median, and 97.5th percentiles of the resulting YLD distributions. When the YLL component is held fixed, the corresponding YLD draws are added to YLL to obtain **conditional 95% intervals for DALYs**.

These intervals reflect uncertainty in the modelled heart-failure probability; they are **not comprehensive GBD-style uncertainty intervals covering every data source, mortality attribution, disability weight, or structural assumption**.

### 7. Structural sensitivity analyses

**Notebook sections:** stages **5.27–5.35**, **5.44–5.46**, and the sensitivity figures.

The notebook examines:

- **Three heart-failure severity profiles**, including the reference severity distribution and alternative Chagas-related functional-class distributions;
- **Three AF symptom-duration fractions:** 0%, 50%, and 100%; and
- **25 digestive disability configurations**.

These combinations generate **225 clinical scenarios**. Each is additionally crossed with one of four hypothetical fractions of cardiac-equivalent disability assigned to person-time **without documented organ involvement**: **0%, 5%, 10%, and 20%**. The full design comprises **900 structural scenarios**.

Separate analyses assess dependence between heart failure and AF using **Fréchet overlap bounds**, independence assumptions, and multiplicative versus maximum-component disability aggregation. Further checks examine hospital I50/I48 codes, disability-weight assumptions, and mortality-date definitions.

**Interpretation:** Ranges across structural scenarios are deterministic sensitivity ranges, **not** posterior intervals or observed estimates of undetected Chagas-related morbidity.

### 8. Sex, age, and age-assignment sensitivity

**Notebook sections:** stages **5.48**, **5.48B**, and **5.49**, followed by age–sex plotting cells.

The final sections disaggregate cumulative and annual M1-C burden by sex and consecutive **five-year age groups (0–4 through 90–94, plus ≥95 years)**.

- **YLLs** are attributed to completed age at death.
- **YLDs** are allocated according to attained age during follow-up, with person-time split at age-group boundaries.
- **DALYs** are obtained as the sum of YLLs and modelled YLDs within the same sex–age category.

Where reliable dates of birth are unavailable, the code derives compatible birth dates from age at notification. A separate analysis compares alternative admissible age assignments and exports their influence on age-stratified YLDs. These are **absolute cohort burden estimates**, not age-standardised population rates.

## Outputs produced by the notebook

The notebook generates tables and figures in its existing Colab/Google Drive output locations. File creation depends on having executed the preceding analytical stages successfully.

### Main and supplementary Excel workbooks

The table-export stage writes two workbooks to **`/content/Chagas_Tables/`**:

| Workbook | Contents |
|------------------------------------|------------------------------------|
| `Chagas_Main_Tables.xlsx` | Principal M1 DALY scenarios, M2 YLD profiles, structural overview, annual M1-C estimates, annual scenarios, annual YLLs, and notification classification/person-time summaries |
| `Chagas_Supplementary_Tables.xlsx` | Annual person-time, 25 digestive configurations, 375 annual digestive estimates, parameter uncertainty, 225 and 900 structural scenarios, HF–AF analyses, mortality-date and disability-weight sensitivities, parameter documentation, and internal audit/control tables |

The main workbook contains these worksheet names:

``` text
01_M1_DALYs
02_M2_YLD
03_M1S_Overview
04_Annual_M1C
05_Annual_All_M1
06_YLL_Annual
07_PY_Notification
```

The supplementary workbook contains:

``` text
S01_PY_Annual
S02_YLD_25
S03_YLD_Annual_375
S04_YLD_UI95_25
S05_YLD_UI95_Annual
S06_Clinical_Scenarios
S07_M1S_900
S08_IC_FA_24
S09_Hospital_I50_I48
S10_Date_Sensitivity
S11_DW_Sensitivity
S12_DW_Parameters
S13_Audit_Checklist
S14_Numeric_Controls
```

The last two sheets are **internal audit and numerical-control outputs**; they should not automatically be treated as publishable scientific result tables.

### Age- and sex-specific Excel workbooks

Later cells also export:

- `Chagas_M1_Burden_by_Age_and_Sex.xlsx` — annual and cumulative age–sex YLL, YLD, and DALY summaries; sex totals; age totals; person-time and age-provenance audits.
- `Chagas_Age_Band_Sensitivity.xlsx` — age-allocation sensitivity ranges and supporting age-data audit information.

These are written to the notebook's existing `Paper_bd` project output directory in Google Drive.

### Figures

Figure-generation cells export **PNG, TIFF, PDF, and SVG** versions, generally accompanied by CSV data underlying each figure. The principal filenames and subjects are:

| Figure file stem | Content |
|------------------------------------|------------------------------------|
| `Figure_1_Annual_Burden_Final` | Annual YLL, M1-C YLD, and DALY series, with conditional uncertainty |
| `Figure_2_M1_Clinical_Scenarios` | Four main M1 DALY specifications |
| `Figure_3_Structural_YLD_M1_vs_M2` | YLD comparison across M1 and six external M2 profiles |
| `Figure_4_M1_Structural_Sensitivity` | Structural YLD ranges under hypothetical unrecorded morbidity fractions |
| `Figure_5_Person_Time_Organ_Involvement` | Annual person-time by recorded cardiac/digestive involvement |
| `Figure_6_Supplementary_IC_FA_Sensitivity` | HF–AF comorbidity and disability-combination sensitivity |
| `Figure_7_YLL_by_Age_at_Death` | YLL contribution by age at death |
| `Figure_8_YLL_by_Age_and_Sex` | Mirrored YLL distribution by age and sex |
| `Figure_9_YLD_by_Age_and_Sex` | Mirrored M1-C YLD distribution by attained age and sex |
| `Figure_10_DALYs_by_Age_and_Sex` | Mirrored age–sex DALYs, including mortality and disability components |

Earlier plotting cells also create preliminary age–sex figures; later cells generate revised layouts. The notebook retains those intermediate plotting stages rather than replacing the original history of its development.

## Internal numerical checks and reference results

The code uses `assert` statements, cross-stage comparisons, variable checks, and audit tables to verify internal consistency. With the input files used for the reported analysis, selected reference results appearing in the notebook include:

| Quantity                                  | Expected approximate result |
|-------------------------------------------|----------------------------:|
| Notified cohort                           |          17,508 individuals |
| Cumulative follow-up                      |      113,984.2 person-years |
| Linked B57-coded deaths                   |                         261 |
| B57-coded deaths on or after notification |                         235 |
| Primary post-notification YLL             |                    4,515.53 |
| M1-C cardiac YLD                          |                      931.14 |
| M1-C DALYs                                |                    5,446.67 |
| Digestive disability configurations       |                          25 |
| Core clinical structural scenarios        |                         225 |
| Full structural scenarios                 |                         900 |
| Bayesian Monte Carlo draws                |                      20,000 |

These are **reference checks from the existing analytical notebook**, not independently re-estimated values in this README. Reproduction requires the exact authorised input version and relevant external parameters.

## Interpretation and methodological boundaries

Readers should consider the following when using or citing the analysis:

1.  **Notification-cohort scope.** The analytical denominator comprises people notified with Chagas disease. It does not include all infected individuals living in Chile, including undiagnosed cases.
2.  **Recorded manifestations versus underlying disease.** Missing B57.2/B57.3 records mean that organ-specific involvement was not documented in the linked sources; they do not establish that the person had no clinical manifestations.
3.  **Model-based non-fatal burden.** The clinical probabilities, health-state severity assumptions, and DWs are externally informed parameters applied to observed person-time, not measured disability for every participant.
4.  **M1 and M2 are distinct model structures.** M1 uses recorded clinical evidence and derived person-time; M2 compares fixed external clinical-profile totals. They are not interchangeable estimates and are not pooled in the notebook's primary M1 DALY calculation.
5.  **Conditional parameter uncertainty.** Monte Carlo intervals propagate uncertainty in heart-failure probability. Structural sensitivity ranges and mortality-attribution considerations require separate interpretation.
6.  **Life-table and source provenance.** The code contains an explicit audit of the normative life table, ICD-10 cause-of-death field, and selected disability parameters. The existence of internal consistency checks does not substitute for documentary verification of these inputs.
7.  **Age allocation.** Approximate birth dates may be used for attained-age group assignment; the notebook assesses alternative allocations separately.
8.  **No universal external execution guarantee.** The notebook was developed for a specific Colab/Drive layout and restricted input schema. This repository documents the implementation rather than providing a public end-to-end replication dataset.

## Data confidentiality and responsible sharing

The Excel input contains linked health information and must **not** be made public without the necessary permissions and privacy review. Sharing a notebook path to Google Drive does **not** provide the public access to that Drive; however, filenames, directory names, execution outputs, saved tables, plots, and notebook metadata can still reveal information.

Before making the notebook public, examine its **saved outputs and embedded metadata**, in addition to the code, for patient-level or otherwise restricted material. The analysis in this README has **not** changed or removed anything from the uploaded notebook.

No personal-level data are distributed by this README. Requests for access to source administrative datasets should be addressed through the appropriate Chilean data custodians and institutional procedures.

## Research context and attribution

**Researcher:** Franco L. Fernández Guardiola\
**Associated research:** Burden of Chagas disease in Chile, 2007–2021, with an emphasis on premature mortality, chronic disability, and the sensitivity of burden estimates to alternative clinical assumptions.

The notebook was developed as part of an epidemiological burden-of-disease research programme involving linked national surveillance, hospital, and mortality records. The analytical code is an accompanying research product; this documentation is **not** a substitute for the study protocol, manuscript, clinical parameter bibliography, or data-access agreements.

### Citation

For scientific reuse, cite the corresponding manuscript once its final bibliographic details are available and identify the exact version of the notebook used. No DOI or software release identifier is assigned by this README.

### License

No software license is specified in the uploaded notebook. This README does not grant rights to redistribute the restricted source data or assign an open-source license to the code.

------------------------------------------------------------------------

*Documentation describes the original `Chagas_Carga_V2_GBD.ipynb` and its existing workflow. The notebook itself has not been edited, restructured, or executed as part of preparing this README.*
