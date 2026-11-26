# Spec Delta

## Purpose

Provides location- and time-relevant official air-quality observations and weather forecasts with explicit provenance and quality state, so downstream predictions and advice can distinguish valid evidence from missing, stale, or unavailable data.

## ADDED Requirements

### Requirement: Retrieve official environmental data
The system SHALL retrieve air-quality observations from the Taiwan Ministry of Environment (MOENV) and weather forecasts from the Central Weather Administration (CWA) for the resolved activity location and target period.

#### Scenario: Both official sources respond
- **WHEN** a complete activity context is available and both official services return data for the requested area and period
- **THEN** the system SHALL provide the retrieved AQI observations and matching weather forecasts, each with its source and valid or observation time

#### Scenario: Weather forecast does not cover target period
- **WHEN** the CWA response contains no forecast valid for part of the requested activity window
- **THEN** the system SHALL mark that portion as uncovered and SHALL NOT represent another period's forecast as valid for it

### Requirement: Validate environmental data completeness and validity
The system SHALL validate required fields, timestamps, location coverage, and source-specific freshness limits before marking an observation or forecast usable.

#### Scenario: Required observation field is missing
- **WHEN** an MOENV record lacks a required AQI value, station identity, or observation timestamp
- **THEN** the system SHALL mark that record unusable and expose the missing-field quality state to downstream decision logic

#### Scenario: Observation exceeds freshness limit
- **WHEN** an MOENV observation is older than the configured maximum age for that source
- **THEN** the system SHALL mark it stale, retain its original observation time, and SHALL NOT present it as current

#### Scenario: Forecast is expired or malformed
- **WHEN** a CWA forecast has an invalid timestamp, missing required forecast value, or does not cover the requested valid time
- **THEN** the system SHALL mark the affected forecast period unusable and SHALL NOT silently substitute a different valid period

### Requirement: Report spatial coverage and station relevance
The system SHALL preserve the identity and location of selected monitoring stations and SHALL disclose when available stations may not represent the requested activity location.

#### Scenario: Nearby station is available
- **WHEN** one or more valid MOENV stations cover the resolved location
- **THEN** the system SHALL make the selected station identity and its location available to the advice response

#### Scenario: Station coverage is spatially weak
- **WHEN** no station meets the configured spatial-relevance policy for the requested location
- **THEN** the system SHALL mark spatial representativeness as limited and SHALL NOT describe the selected observation as a precise measurement at the activity site

### Requirement: Handle official API failures explicitly
The system SHALL distinguish source unavailability from a valid empty result and SHALL expose source-specific failure state and retrieval time to downstream logic.

#### Scenario: Official API request fails
- **WHEN** an MOENV or CWA request times out, returns an error, or cannot be decoded
- **THEN** the system SHALL mark that source unavailable and SHALL NOT treat the failure as a normal empty response or valid data

#### Scenario: Only one source is unavailable
- **WHEN** one official source fails while the other returns usable data
- **THEN** the system SHALL retain the available source with its provenance and identify the unavailable source so downstream behavior can apply its documented fallback

#### Scenario: Cached data is the only available data
- **WHEN** a service failure leaves only cached records
- **THEN** the system SHALL retain each record's original timestamp and freshness state, and SHALL NOT imply that the cache is a new observation or forecast
