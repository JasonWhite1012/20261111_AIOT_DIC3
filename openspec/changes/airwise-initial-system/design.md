# Design

## Context

See `proposal.md` for the motivation and capability scope. The repository currently contains AirWise proposal and project guidance documents but no tracked application source or existing capability specs. Accordingly, this design defines a new system flow rather than extending an observed runtime architecture.

The project materials identify MOENV AQI observations, CWA township forecasts, Taichung historical data, persistence/XGBoost/LSTM comparisons, Taiwan's official activity guidance, and 50 local evaluation scenarios. Exact current API contracts, credentials, freshness cutoffs, station-selection limits, and rule versions must be confirmed from official documentation during implementation.

## Goals / Non-Goals

**Goals:**

- Keep data quality, forecast uncertainty, rule selection, and source provenance explicit from ingestion through the final response.
- Make official rules—not free-form language-model reasoning—the authority for activity recommendations.
- Support measurable forecast and recommendation evaluation with reproducible data vintages and controlled comparisons.

**Non-Goals:**

- Deliver medical diagnosis, individual health-risk estimates, or a guarantee that an activity is safe.
- Replace official AQI monitoring or weather services, or introduce unvalidated consumer sensors.
- Claim model improvements or user-study outcomes before the specified evaluations are run.

## Decisions

### 1. Use a staged, evidence-carrying decision flow

The request flow is: parse and normalize the activity context; ask for decision-critical missing information; retrieve MOENV and CWA records; validate quality, time, and location coverage; forecast hourly AQI and intervals; select the official rule; validate the response references; render an evidence-backed response or a fixed fallback.

Each stage passes structured records that retain source, retrieval time, observation or valid time, station or forecast area, and quality state. The language model may interpret user wording and explain a completed decision, but it does not invent data, choose a health action independently, or bypass a failed validation. This is preferred to a single unconstrained generation step because each decision can be tested and traced.

### 2. Separate observed values, forecast values, and data-quality state

MOENV observations and CWA forecasts remain separate typed inputs; an observation is never relabeled as a forecast or vice versa. Source-specific freshness limits are checked against the source's update cadence, while forecast coverage is checked against its valid time. Freshness and spatial representativeness are independent checks.

An adapter normalizes each official response into a common internal record while preserving the original source identifiers and timestamps. API keys and other credentials are supplied through deployment configuration, not stored in source files or response content. If one source fails, its failure state is propagated independently so downstream behavior can make an explicit fallback decision.

### 3. Forecast per hour and horizon; calibrate intervals separately

The prediction interface returns an hourly AQI point forecast for horizons 1–24, plus interval bounds and a model/calibration version. Persistence, XGBoost, and LSTM are evaluated as documented baselines/candidates. Model selection and interval calibration use chronological training/validation data only; the final test period is not used to tune either.

Historical features must reflect information available at the forecast issue time. In particular, a backtest uses archived CWA forecast vintages when available, never future observed weather as a substitute. Interval calibration is tracked by horizon and evaluated with empirical coverage and width. If adequate calibration evidence is unavailable, the system marks the interval unavailable rather than showing a misleading range.

For activity decisions, each hour in the requested window is evaluated. For a sensitive participant, if an interval crosses AQI categories, the upper category is used for the rule lookup while the point estimate and interval remain visible. This makes the conservative decision explicit instead of hiding uncertainty in a single AQI number.

### 4. Make the official rule set versioned and deterministic

Represent each supported official activity instruction as a versioned rule with a stable rule ID, source citation, effective version/date, AQI category, population applicability, activity attributes where the source defines them, and the prescribed action. The rule lookup is deterministic. Do not extrapolate between populations, invent duration thresholds, or add advice that is absent from the source.

Before enabling a rule version, verify it against the current MOENV guidance and record the source and effective date. Historical evaluations crossing AQI or guidance revisions retain the applicable version or use a documented, validated harmonization.

### 5. Validate evidence before rendering; use a fixed fallback

Build the response from a decision result and its evidence references. A validator confirms that cited station records, forecast periods, rule IDs, source versions, and explanatory claims resolve to the underlying records used. Only validated content is eligible for generated explanation.

If validation fails, discard the generated recommendation and render a deterministic template from remaining validated facts. When no valid decision evidence remains, say that suitability cannot be determined. Do not fill missing values with generated citations or success-shaped defaults.

### 6. Keep the four evaluation configurations controlled

Use the same 50 versioned scenarios, scoring definitions, and citation-validation policy across four configurations: (1) pure LLM, (2) LLM plus real-time data, (3) LLM plus the same data and AQI predictions without the official rule engine, and (4) full AirWise with the rule engine. The third-versus-fourth comparison isolates the rule-engine contribution; all other controllable inputs and generation settings stay fixed. Report any unavoidable differences rather than attributing them to the rule engine.

For forecasting, split the Taichung 2023–2025 series chronologically and report metrics by horizon: MAE, RMSE, category accuracy, AQI > 100 recall, and interval coverage/width when intervals are available. Also report label or rule versions and exclusions.

## Risks / Trade-offs

- **[API contract or availability changes]** Official endpoint fields, quotas, or credentials may change → Isolate each source behind an adapter, validate schemas, and expose source-specific failures.
- **[Station is fresh but not representative]** A nearby monitor may not reflect a localized activity site → Keep spatial relevance separate from freshness, disclose station location, and avoid precise site-level claims when coverage is weak.
- **[Intervals are poorly calibrated at a horizon]** An overconfident interval can lead to an unsuitable rule lookup → Calibrate and report coverage by horizon; withhold unsupported intervals and recommendation claims.
- **[Guidance or AQI thresholds change]** A stale rule set can produce inconsistent advice or evaluation labels → Version rules and categories with effective dates and preserve the applied version in outputs and reports.
- **[Comparison confounds multiple changes]** Different data, prompts, or validators can obscure the effect of rules → Keep controlled inputs fixed and disclose deviations.
- **[LLM paraphrase changes rule meaning]** A fluent explanation may overstate an official instruction → Generate from validated structured decisions, check source-to-claim alignment, and use the fixed fallback on failure.

## Migration Plan

No existing application implementation or persisted user data was found in the repository, so no in-place data migration is assumed. Implement the capabilities as a new end-to-end vertical slice behind a disabled-by-default entry point. First validate official source access and the deterministic fallback; then add forecast/rule integration and evaluation. Enable for users only after data-quality, citation, and scenario acceptance checks pass. Roll back by disabling the entry point and retaining versioned evaluation artifacts; no user-facing behavior needs to be migrated back.

## Open Questions

- Which current MOENV and CWA API products, schemas, credentials, and historical forecast-vintage sources are available to the project?
- What source-specific freshness limits and station-relevance policy are supported by the official update cadence and available geography?
- Which official activity-guidance version and rule source will be approved as the initial rulebook?
- What nominal interval coverage target and calibration window can the available historical data support for each forecast horizon?
- Which Taichung stations and data-quality exclusions define the 2023–2025 backtest, and how will the 50 expected scenario outcomes be reviewed?
