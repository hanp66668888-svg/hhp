# Data Analyzer API Reference

## Overview

Perform statistical analysis on tabular data and generate reports. Trigger: analyze data, data report.

## Endpoint

- **Method**: POST
- **URL**: (placeholder — fill in actual endpoint)
- **Auth**: Bearer Token

## Request

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| input | string | Yes | Input content to process |

## Response

| Field | Type | Description |
|-------|------|-------------|
| status | string | "ok" or "error" |
| result | string | Processing result |
| error  | string | Error message (only when status is "error") |

## Example Request

```json
{
  "input": "sample input text"
}
```

## Example Response

```json
{
  "status": "ok",
  "result": "Processed: sample input text"
}
```
