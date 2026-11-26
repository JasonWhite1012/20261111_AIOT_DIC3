# Spec Delta

## Purpose

Combines short-horizon AQI forecasts, Taiwan's official population-specific activity guidance, and verifiable evidence into cautious recommendations for a specified outdoor activity.

## ADDED Requirements

### Requirement: Forecast AQI and prediction interval
The system SHALL provide an AQI point forecast and a prediction interval for each requested forecast hour from 1 through 24 hours, and SHALL identify the forecast horizon and interval method or calibration version.

#### Scenario: Forecast within supported horizon
- **WHEN** valid inputs and sufficient model evidence are available for a requested hour from 1 through 24
- **THEN** the system SHALL return that hour's AQI point forecast, interval bounds, and horizon

#### Scenario: Activity spans multiple forecast hours
- **WHEN** an activity overlaps more than one forecast hour
- **THEN** the system SHALL evaluate each covered hour and SHALL preserve the full range of forecast values and intervals in the decision context

#### Scenario: Requested time exceeds supported horizon
- **WHEN** a requested activity time is more than 24 hours ahead or cannot be mapped to a supported forecast hour
- **THEN** the system SHALL state that no supported AQI forecast is available for that time and SHALL NOT extrapolate a forecast

#### Scenario: Prediction interval is unavailable
- **WHEN** the point forecast can be produced but no valid interval can be estimated
- **THEN** the system SHALL mark interval information unavailable and SHALL NOT present an invented or uncalibrated interval as a prediction interval

### Requirement: Apply official Taiwan activity guidance
The system SHALL select an activity recommendation from a versioned rule set derived from Taiwan's official AQI activity guidance using the applicable AQI level, population, and activity attributes, without inventing guidance not present in the cited source.

#### Scenario: Applicable official rule exists
- **WHEN** a valid forecast decision level, population, and activity context match an active official rule
- **THEN** the system SHALL return the action specified by that rule and identify its rule ID and source

#### Scenario: Sensitive participant forecast interval crosses AQI categories
- **WHEN** the participant belongs to a sensitive group and the prediction interval spans more than one official AQI category
- **THEN** the system SHALL use the highest category reached by the interval for the rule lookup, retain the point forecast and both interval bounds, and disclose that the recommendation accounts for this uncertainty

#### Scenario: No official rule covers the context
- **WHEN** the validated rule set has no rule for the resolved population or activity context
- **THEN** the system SHALL state that no matching official rule was found and SHALL NOT substitute a generated health recommendation

### Requirement: Provide traceable evidence in activity advice
Every personalized activity recommendation SHALL include the selected monitoring station, the relevant observation time, the target activity time, the applied rule ID, and the official source reference; forecast-derived values SHALL also identify their forecast horizon and source.

#### Scenario: Recommendation has complete evidence
- **WHEN** the system issues a recommendation based on valid monitoring data, forecasts, and an official rule
- **THEN** the response SHALL include the station identity, observation time, target time, rule ID, and source references needed to trace those inputs

#### Scenario: Recommendation uses a forecast
- **WHEN** the advice depends on a predicted AQI
- **THEN** the response SHALL label the value as a forecast, show its target hour and interval, and identify the forecast data or model version

### Requirement: Validate references before presenting generated advice
The system SHALL validate that each cited rule and source exists, is attributable to the stated content, and matches the data and rule versions used for the recommendation before presenting generated explanatory text as evidence-backed advice.

#### Scenario: All references validate
- **WHEN** every generated citation resolves to the source or rule used and supports the associated claim
- **THEN** the system MAY present the generated explanation with the validated references

#### Scenario: Citation or rule validation fails
- **WHEN** a citation is missing, unresolvable, mismatched, or fails to support its claim
- **THEN** the system SHALL discard the unverified generated advice and SHALL use the evidence-backed fallback response

### Requirement: Use an evidence-backed fallback when advice cannot be verified
When required data or references are unavailable or invalid, the system SHALL use a deterministic response template that states the limitation and includes only validated facts; it SHALL not fabricate a station, timestamp, forecast, rule, or source.

#### Scenario: Evidence-backed fallback is possible
- **WHEN** generated advice fails validation but some source facts and official guidance remain validated
- **THEN** the system SHALL return the fallback template with those facts, their provenance, and a clear statement that a personalized recommendation could not be verified

#### Scenario: No valid decision evidence remains
- **WHEN** data and references are insufficient to support any activity decision
- **THEN** the system SHALL state that it cannot determine whether the activity is suitable and SHALL identify the unavailable evidence without issuing a directional health recommendation
