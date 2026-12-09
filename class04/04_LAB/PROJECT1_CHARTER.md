
# Project 1 — Well Performance and NPT Dashboard

**Charlotte Project | Week 12 | Project Kickoff Charter**

## 1. Project overview

The proposed project aims to develop a data-driven Well Performance and Non-Productive Time (NPT) Dashboard to support monitoring of oil production, operational interruptions and well performance.

The dashboard will help production engineers and operations managers examine production trends, identify operational deviations and investigate documented downtime.

## 2. Operational decision and target user

**Target users:**
- Production engineers.
- Field operations managers.
- Asset performance analysts.
- Operations monitoring teams.

**Decision to support:**

Provide reliable operational information to help identify production changes, monitor documented downtime and prioritize further investigation.

The dashboard will support investigation rather than independently diagnose equipment failures.

## 3. Three investigable questions

1. How do oil production rates and production trends vary across wells over time?

2. What proportion of recorded operating time is classified as productive operation versus documented downtime, and what are the recorded reasons for interruptions?

3. Which available operational variables are associated with changes in production performance, and how consistent are these relationships across wells?

## 4. Proposed data sources

**Primary source:**

Equinor Volve Open Data initiative.

Official access information:
https://www.equinor.com/energy/volve-data-sharing

**Standardized production-only dataset:**

https://zenodo.org/records/24270845

The exact dataset version, licence, download date and variable definitions will be documented after downloading and verifying the source.

The supplied Charlotte Class 4 CSV will be used only for educational analysis and methodology development.

## 5. Required variables and units

| Variable | Proposed unit | Purpose |
|---|---|---|
| Well identifier | ID | Identify individual wells |
| Date/time | Timestamp | Time-series analysis |
| Oil production | bpd | Production performance |
| Water production | bpd | Water cut calculation |
| Liquid production | bpd | Total liquid production |
| Operating status | Category | RUN/DOWN classification |
| Choke setting | % | Operational analysis, if available |
| Bottom-hole pressure | psi | Pressure analysis, if available |
| Temperature | °C | Operational monitoring, if available |
| Downtime duration | Hours | NPT measurement, if available |
| Failure category | Category | Downtime classification |

The production-only Volve release does not automatically provide all these variables. Choke settings, bottom-hole pressure, temperature, operating status and verified failure labels must not be assumed to exist.

## 6. Data quality and alignment checks

The project will include:

- Duplicate well-date key checks.
- Missing-value assessment.
- Date and timestamp validation.
- Measurement unit verification.
- Consistent well identifier validation.
- Sampling frequency assessment.
- Source and licence documentation.
- Validation of joins between production and operational datasets.

Records from different sources will only be joined after confirming compatible identifiers, timestamps and measurement units.

## 7. NPT taxonomy and ground truth

NPT will be measured only when reliable operational records provide the required downtime information.

Potential categories include:

- Equipment-related downtime.
- Planned maintenance.
- Operational delays.
- Unplanned shutdowns.
- Other documented interruptions.

A verified failure taxonomy and supporting operational records will be required before assigning failure causes.

A production gap alone will not be treated as proof of equipment failure.

## 8. Two candidate KPIs

**KPI 1: Average daily oil production**

Total recorded oil production rate across valid daily observations divided by the number of valid observations in the reporting period.

Unit: bpd.

**KPI 2: NPT percentage**

Total verified non-productive hours divided by total scheduled operating hours, multiplied by 100.

Unit: %.

The NPT KPI will only be calculated when verified downtime duration and scheduled operating hours are available.

## 9. Constraints and risks

- Limited availability of operational event records.
- Differences in sampling frequency between data sources.
- Missing measurements.
- Inconsistent variable names and measurement units.
- Licensing and data access restrictions.
- Risk of interpreting correlation as causation.
- Risk of treating production interruptions as confirmed failures.

The production-only Volve dataset may support production trend analysis but may be insufficient for verified NPT or failure analysis.

## 10. First milestone

**First GitHub issue:** Identify and validate the authentic Volve production dataset and document its schema, licence, variables and sampling frequency.

**Next milestone:** Develop a reproducible data-cleaning and production-trend analysis pipeline.

**Proposed tools:** Python, Pandas, NumPy, Matplotlib, SQL, GitHub and AWS S3.

## 11. Expected project outcome

A reproducible analytical workflow and dashboard prototype that communicates well performance, production trends and documented operational interruptions while clearly distinguishing observed evidence from unsupported conclusions.
