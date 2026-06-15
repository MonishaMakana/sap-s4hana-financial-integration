# SAP S/4HANA to Financial Analytics Integration Framework

This repository contains a custom integration framework that simulates an end-to-end connection between an SAP S/4HANA ERP system and a financial analytics platform.

## Project Summary

- Implements a REST integration bridge with extraction, transformation, and submission logic
- Provides a local SAP simulator and financial analytics ingestion simulator
- Includes an OpenAPI-compatible API specification for the integration endpoints
- Uses TypeScript, Express, and modular service layers for protocol and transformation logic

## How to run

1. Open a terminal in `sap-s4hana-financial-integration`
2. Install dependencies:

```bash
npm install
```

3. Build the TypeScript application:

```bash
npm run build
```

4. Start the server:

```bash
npm start
```

## Available endpoints

- `GET /api/status` - health check
- `GET /api/spec` - API specification YAML
- `GET /api/sap/invoices` - sample SAP S/4HANA invoice data
- `GET /api/sap/customers` - sample SAP S/4HANA customer master data
- `POST /api/integration/run` - execute extraction, transformation, and analytics submission
- `POST /api/analytics/ingest` - analytics ingestion endpoint simulator

## Expected output

When the integration flow runs successfully, `POST /api/integration/run` returns a JSON summary with:

- number of SAP invoices extracted
- number of analytics records transformed
- analytics ingestion response
- protocol metadata and timestamps

Example output:

```json
{
  "status": "success",
  "message": "Integration completed successfully",
  "extractedRecords": 3,
  "transformedRecords": 3,
  "ingestion": {
    "received": 3,
    "accepted": 3,
    "protocol": "SAP-S4HANA-Integration-V1",
    "timestamp": "2026-06-15T12:00:00.000Z"
  }
}
```
