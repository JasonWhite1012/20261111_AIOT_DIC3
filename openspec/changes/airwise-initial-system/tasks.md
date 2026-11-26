# Tasks

> Implementation status is based on the actual repository code and verification evidence. No AirWise application code is present yet, so all implementation tasks start unchecked and must remain unchecked until their code, tests, and stated verification exist.

## 1. Activity Context and Clarification

- [ ] 1.1 Implement structured extraction for location, local activity time window, population, intensity, and duration; verify each field with parser tests covering explicit, relative, and multi-hour requests.
- [ ] 1.2 Implement clarification for decision-critical missing or ambiguous fields and visible confirmation of consequential normalization; verify with tests proving no personalized advice is returned before required clarification.
- [ ] 1.3 Document supported input forms and local-time interpretation; verify examples match the parser and clarification tests.

## 2. Official Environmental Data and Quality

- [ ] 2.1 Confirm current MOENV AQI and CWA township forecast API contracts, access requirements, and permitted credential configuration from official documentation; record endpoints, required fields, and source versions in the integration documentation.
- [ ] 2.2 Implement MOENV and CWA adapters that preserve source identifiers, retrieval times, observation/valid times, and location metadata; verify response mapping with representative fixtures for both sources.
- [ ] 2.3 Implement required-field, timestamp, target-period, source-specific freshness, and station-relevance validation; verify stale, malformed, uncovered, and spatially weak records are explicitly marked in tests.
- [ ] 2.4 Implement explicit timeout, service-error, decode-error, valid-empty, partial-source, and cache handling; verify failures cannot be mistaken for successful current data.
- [ ] 2.5 Document configured freshness and station-selection policies with their official cadence/rationale; verify the policies are applied by the data-quality tests.

## 3. AQI Forecasting and Backtest

- [ ] 3.1 Prepare the Taichung 2023–2025 historical dataset with source timestamps, AQI/rule versions, quality exclusions, and chronological train/validation/test partitions; verify a data audit reports counts and rejects future information from model features.
- [ ] 3.2 Implement persistence, XGBoost, and LSTM forecasts for horizons 1–24 hours using only inputs available at issue time; verify horizon-boundary, chronological-split, and no-leakage tests.
- [ ] 3.3 Implement horizon-specific prediction intervals and record model/calibration versions; verify interval bounds and empirical coverage/width calculations on held-out data, and verify unavailable intervals are marked rather than fabricated.
- [ ] 3.4 Run and document the backtest with per-horizon MAE, RMSE, AQI-category accuracy, AQI > 100 recall, and interval coverage/width where available; verify the report identifies data versions, exclusions, and any missing historical CWA forecast vintages.

## 4. Official Rules, Traceability, and Safe Response

- [ ] 4.1 Verify the active Taiwan official AQI activity-guidance source and encode supported population/category/activity rules with stable IDs, source citations, and effective versions; verify each encoded rule against its cited official source.
- [ ] 4.2 Implement deterministic rule selection for the resolved population and activity context, including use of the upper category for sensitive participants when an interval crosses categories; verify boundary, population, and uncovered-rule cases with rule-engine tests.
- [ ] 4.3 Implement response evidence assembly for station, observation time, target time, forecast horizon/value/interval, rule ID, and source/model versions; verify response contract tests reject missing provenance.
- [ ] 4.4 Implement citation-to-source and claim validation before generated explanation is shown; verify missing, unresolved, mismatched, and unsupported citations trigger rejection in tests.
- [ ] 4.5 Implement deterministic evidence-backed fallback templates for partial and absent evidence; verify tests show only validated facts and never fabricate a station, timestamp, forecast, rule, or source.
- [ ] 4.6 Document rule versioning and fallback behavior; verify documented examples correspond to tested rule and failure outcomes.

## 5. Local Scenario Evaluation and System Comparison

- [ ] 5.1 Create exactly 50 versioned Taiwan-local scenarios with expected outcomes and evidence references covering intake, AQI boundaries, populations, activity attributes, data failures, and citation failures; verify the case set has 50 unique IDs and every expected outcome is reviewable against its source.
- [ ] 5.2 Implement the four evaluation configurations: pure LLM; LLM plus real-time data; LLM plus the same data and AQI forecasts without the official rule engine; and full AirWise; verify configuration tests confirm the intended components and keep citation validation policy fixed.
- [ ] 5.3 Implement scoring for official-guidance consistency, unsupported-claim/hallucination rate, and citation correctness; verify all 50 cases run and each of the four configurations produces separate, reproducible results.
- [ ] 5.4 Produce the comparison report with configuration versions, case-set version, scoring definitions, exclusions, and limitations; verify the report distinguishes measured outcomes from hypotheses and does not claim unmeasured improvement.

## 6. End-to-End Acceptance

- [ ] 6.1 Integrate intake, source retrieval, data-quality states, forecasts, rule selection, provenance validation, and fallback; verify end-to-end tests cover a valid recommendation, a clarification, stale/API-failure data, interval category crossing, and citation-validation failure.
- [ ] 6.2 Add operator/user documentation for source configuration, supported forecast horizons, known limitations, and evaluation commands; verify documented commands run and output the described reports.
