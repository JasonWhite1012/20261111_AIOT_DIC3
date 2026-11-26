# Spec Delta

## Purpose

Turns a user's outdoor-activity question into an explicit, decision-ready context and asks for information that could materially change the answer instead of silently guessing.

## ADDED Requirements

### Requirement: Parse activity decision context
The system SHALL extract the requested location, activity time or time window, population, activity intensity, and expected duration from the user's message, retaining the original wording when a value cannot be normalized.

#### Scenario: Complete activity request
- **WHEN** a user asks whether a named population can run outdoors at a specified place and time, with an intensity and duration
- **THEN** the system SHALL provide each of the five values as structured context for data retrieval and advice

#### Scenario: Several activity hours
- **WHEN** a requested activity spans multiple hours
- **THEN** the system SHALL preserve the full start and end time and SHALL NOT reduce the request to a single-hour snapshot

### Requirement: Clarify decision-critical missing or ambiguous context
The system SHALL ask the user to clarify any missing or ambiguous location, time, population, intensity, or duration that could change the selected observations, forecast horizon, or applicable activity guidance before issuing a personalized recommendation.

#### Scenario: Population is unspecified
- **WHEN** a user asks whether an activity is suitable but does not identify the participant population
- **THEN** the system SHALL ask which population the advice should cover and SHALL NOT silently apply a sensitive-group or general-population rule

#### Scenario: Activity intensity or duration is unspecified
- **WHEN** the user's stated activity does not establish its intensity or expected duration and either value could change the applicable guidance
- **THEN** the system SHALL ask for the missing value before issuing a personalized recommendation

#### Scenario: Location cannot identify a relevant area
- **WHEN** the provided location is too broad or ambiguous to select relevant monitoring observations
- **THEN** the system SHALL ask for a more specific location before retrieving or presenting location-specific advice

#### Scenario: Time window is ambiguous
- **WHEN** the requested date or time window cannot be resolved to a local forecast period
- **THEN** the system SHALL ask the user to specify the intended local date and time window before making a forecast-based recommendation

### Requirement: Confirm normalized context
The system SHALL make consequential interpretations of relative dates, place names, population labels, or activity descriptions visible to the user when those interpretations affect the recommendation.

#### Scenario: Relative time is normalized
- **WHEN** the system resolves a phrase such as "tomorrow morning" to a local date and forecast window
- **THEN** the system SHALL show the resolved window in its response or clarification so the user can correct it
