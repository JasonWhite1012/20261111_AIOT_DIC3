# Spec Delta

## Purpose

Defines reproducible evidence for AirWise forecast quality, official-guidance adherence, citation reliability, and the contribution of the rule engine, without claiming outcomes before evaluation is run.

## ADDED Requirements

### Requirement: Evaluate AQI forecasts without future-data leakage
The evaluation SHALL test 1–24-hour AQI forecasts against a chronological 2023–2025 Taichung monitoring dataset and SHALL use only observations and weather forecasts available at each forecast issue time.

#### Scenario: Forecast backtest is run
- **WHEN** the forecast evaluation is executed on the specified historical period
- **THEN** it SHALL report results by forecast horizon for persistence, XGBoost, and LSTM using MAE, RMSE, AQI-category accuracy, and recall for observed AQI greater than 100

#### Scenario: Prediction interval is evaluated
- **WHEN** a model supplies prediction intervals for the backtest
- **THEN** the evaluation SHALL report interval coverage and interval width by horizon alongside point-forecast metrics

#### Scenario: Historical weather forecast vintages are unavailable
- **WHEN** a backtest cannot retrieve weather forecasts as they were available at the historical prediction issue time
- **THEN** the evaluation SHALL mark the affected results as limited or exclude them and SHALL NOT substitute weather observed after the issue time

#### Scenario: AQI rule version changes during the dataset
- **WHEN** category labels span a change in Taiwan AQI thresholds or rule versions
- **THEN** the evaluation SHALL record the version applied and SHALL report results by version or document a validated harmonization method

### Requirement: Evaluate a fixed set of 50 local scenarios
The system SHALL be evaluated on exactly 50 versioned Taiwan-local scenarios with expected outcomes and evidence references covering location, time, population, activity, AQI boundaries, data quality failures, and citation behavior.

#### Scenario: Scenario suite is executed
- **WHEN** the AirWise scenario evaluation is run
- **THEN** it SHALL execute all 50 versioned cases and report the case-set version, pass criteria, and results for each case

#### Scenario: Scenario tests a decision-critical omission
- **WHEN** a case omits context required to select the applicable station or official activity rule
- **THEN** the expected result SHALL require a clarification rather than an unsupported personalized recommendation

#### Scenario: Scenario tests invalid or missing evidence
- **WHEN** a case includes stale, missing, failed, or unverifiable data or citations
- **THEN** the expected result SHALL require the documented fallback and SHALL count invented or unsupported advice as a failure

### Requirement: Compare four controlled system configurations
The evaluation SHALL compare pure LLM, LLM with real-time data, LLM with the same data and AQI predictions but without the official rule engine, and the complete AirWise system with the rule engine.

#### Scenario: Four-system comparison is executed
- **WHEN** the 50-scenario comparison is run
- **THEN** it SHALL report all four configurations separately for official-guidance consistency, unsupported-claim or hallucination rate, and citation correctness

#### Scenario: Rule-engine contribution is assessed
- **WHEN** the no-rule and full-AirWise configurations are compared
- **THEN** they SHALL use the same scenarios, data, AQI predictions, and controlled generation settings so that the rule-engine difference can be interpreted

#### Scenario: Comparison conditions differ
- **WHEN** a model, prompt, source data, prediction, or validation setting differs beyond the intended configuration
- **THEN** the evaluation SHALL document the difference and SHALL NOT attribute the resulting comparison solely to the rule engine

### Requirement: Report measured findings without presuming success
Evaluation reports SHALL distinguish measured results from hypotheses and SHALL disclose dataset coverage, exclusions, configuration versions, and known limitations.

#### Scenario: Results are published
- **WHEN** forecast or system-comparison results are reported
- **THEN** the report SHALL include actual measured values and evaluation limitations and SHALL NOT state expected improvements as observed findings
