# Floodivo — proposed AWS architecture

Floodivo is designed on AWS so large geospatial datasets are processed quickly, risk rankings refresh as new data arrives, and agencies can share a single risk picture securely.

## Request flow

1. Forecasts + layers
2. Amazon S3
3. AWS Batch
4. SageMaker AI
5. AWS Lambda
6. DynamoDB
7. Officer approval
8. Bedrock brief

## Services

### Amazon SageMaker AI

**Role:** Train and host flood risk models

Trains geospatial risk models on past flood events, terrain and drainage data, evaluating each version against held-out events before it ranks live locations.

### AWS Batch

**Role:** Process terrain and rainfall grids

Runs geospatial jobs that derive flow paths from terrain and resample rainfall forecasts to each location as new forecasts arrive.

### Amazon S3

**Role:** Store geospatial layers

Holds terrain models, drainage maps, forecast grids and incident history, encrypted and versioned so every ranking can be reproduced.

### Amazon Location Service

**Role:** Maps and geofences

Provides base maps, geocoding for field reports and geofences for watched sites and depots.

### AWS Lambda

**Role:** Refresh rankings and alerts

Refreshes risk rankings on new forecasts and field reports and sends change alerts for watched areas.

### Amazon DynamoDB

**Role:** Keep rankings and field outcomes

Stores rankings, uncertainty, approved lists, field outcomes and audit events for the workspace and API.

### Amazon Bedrock

**Role:** Draft situation briefs

Drafts plain-language situation briefs from approved rankings and field reports for officers to edit before sharing.

## Principles

- **Uncertainty is a feature** — Every ranking shows how confident the model is.
- **Reproducible rankings** — Versioned inputs mean any past ranking can be explained.
- **Shared, secure picture** — Agencies share risk information with role-based access.

## Safeguards

- **Officials decide** — Floodivo supports preparedness. Warnings, evacuations and response decisions stay with authorised officials.
- **Uncertainty shown** — Every ranking carries an uncertainty range, wider where data is sparse.
- **Complements official warnings** — Floodivo does not replace NiMet, NIHSA or state emergency warnings.
- **Secure sharing** — Role-based access for agencies, encrypted data and full audit trails.

## MVP scope

We start with one flood-prone area. Floodivo combines forecasts, terrain, drainage and incident history, ranks inspection and preparedness priorities ahead of rain events, and your teams record what they find.

- Rainfall, terrain, drainage and history layers
- Local flood risk estimates with uncertainty
- Ranked drain inspection lists
- Field outcome capture
- Season review report
