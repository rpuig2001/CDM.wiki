# CDM PROD API Documentation

Welcome to the **CDM PROD** API documentation!  
This page provides a comprehensive guide to available endpoints, parameters, and expected usage.  
Inspired by Swagger/OpenAPI formatting for clarity.

**Base URL:**  
`https://cdm-server-production.up.railway.app`

---

## Table of Contents

- [Airport Endpoints](#airport-endpoints)
- [IFPS Endpoints](#ifps-endpoints)
- [ETFMS Endpoints](#etfms-endpoints)
- [Plane Endpoints](#plane-endpoints)

---

## Airport Endpoints

### `POST /airport/setMaster`

Set a master for a specific airport/position.

| Parameter | In     | Type   | Required | Example      | Description           |
|-----------|--------|--------|----------|--------------|-----------------------|
| airport   | query  | string | No       | LEBL         | ICAO airport code     |
| position  | query  | string | No       | LECB_RW_CTR  | Position identifier   |
| callsign  | header | string | No       | EXS22P       | User callsign         |

---

### `POST /airport/removeMaster`

Remove a master from a specific airport/position.

| Parameter | In     | Type   | Required | Example    | Description   |
|-----------|--------|--------|----------|------------|---------------|
| airport   | query  | string | No       | LEBL       | ICAO code     |
| position  | query  | string | No       | LEBL_TWR   | Position      |

---

### `POST /airport/removeAllMasterByPosition`

Remove all masters by position.

| Parameter | In     | Type   | Required | Example    | Description   |
|-----------|--------|--------|----------|------------|---------------|
| position  | query  | string | No       | LEBL_DEL   | Position      |

---

### `POST /airport/removeAllMasterByAirport`

Remove all masters by airport.

| Parameter | In     | Type   | Required | Example    | Description   |
|-----------|--------|--------|----------|------------|---------------|
| airport   | query  | string | No       | LEBL       | ICAO code     |

---

## IFPS Endpoints

### `POST /ifps/process`

Trigger IFPS process.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `POST /ifps/checkDisconnect`

Check IFPS disconnect.  
_No parameters._

---

### `POST /ifps/cdm`

Submit CDM data to IFPS.

| Parameter | In     | Type    | Required | Example   |
|-----------|--------|---------|----------|-----------|
| callsign  | query  | string  | No       | WAT4799   |
| taxi      | query  | integer | No       | 10        |
| tobt      | query  | integer | No       | 2036      |
| cdmSts    | query  | string  | No       |           |
| x-api-key | header | string  | No       | key       |

---

### `POST /ifps/setCdmStatus`

Set CDM status in IFPS.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| callsign  | query  | string | No       | CSTVJ   |
| cdmSts    | query  | string | No       | REA     |
| x-api-key | header | string | No       | key     |

REQTOBT, EXCLUDED and AOBT are set using this endpoint:
* REQTOBT/1533/PILOT - REQTOBT/NULL/NULL (to clear)
* EXCLUDED/1 - EXCLUDED/0
* AOBT/1642 - AOBT/NULL (to clear)
---

### `POST /slotService/ifps`

Set CDM data for IFPS slot service.

| Parameter | In     | Type    | Required | Example    |
|-----------|--------|---------|----------|------------|
| callsign  | query  | string  | No       | VLG2340    |
| tobt      | query  | integer | No       | 154500     |
| tsat      | query  | integer | No       | 154500     |
| ttot      | query  | integer | No       | 160000     |
| ctot      | query  | integer | No       | 1600       |
| reason    | query  | string  | No       | MAN CTOT   |
| x-api-key | header | string  | No       | key        |

---

### `GET /ifps/callsign`

Get IFPS info by callsign.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| callsign  | query  | string | No       | AUA8EG  |

---

### `GET /ifps/arrAirport`

Get IFPS info by arrival airport.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airport   | query  | string | No       | LEBL    |

---

### `GET /ifps/depAirport`

Get IFPS info by departure airport.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airport   | query  | string | No       | LEBL    |

---

### `GET /ifps/events`

Get IFPS events.  
_No parameters._

---

### `GET /ifps/status`

Get IFPS status by status.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| status    | query  | string | No       | EVENT   |

---

### `GET /ifps/allStatus`

Get all IFPS statuses.  
_No parameters._

---

## ETFMS Endpoints

### `POST /etfms/calculate`

Trigger ETFMS calculation.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `POST /etfms/pullAirspacesOccupancy`

Pull ETFMS airspace occupancy.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `POST /etfms/pullAirportsOccupancy`

Pull ETFMS airport occupancy.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `POST /etfms/addRestriction`

Add a restriction to ETFMS airspace.

| Parameter | In     | Type    | Required | Example |
|-----------|--------|---------|----------|---------|
| airspace  | query  | string  | No       | LPFR    |
| capacity  | query  | integer | No       | 1       |
| reason    | query  | string  | No       | TFC     |

---

### `POST /etfms/removeRestriction`

Remove a restriction from ETFMS airspace.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airspace  | query  | string | No       | LFBB    |

---

### `GET /etfms/airspaces`

Get ETFMS airspaces.  
_No parameters._

---

### `GET /etfms/airspaceOccupancy`

Get ETFMS airspace occupancy by airspace.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airspace  | query  | string | No       | LE-CCC  |

---

### `GET /etfms/airports`

Get ETFMS airports.  
_No parameters._

---

### `GET /etfms/airportOccupancy`

Get ETFMS airport occupancy by airport.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airport   | query  | string | No       | LEPA    |

---

### `GET /etfms/restricted`

Get all ETFMS restricted airspaces.  
_No parameters._

---

### `GET /etfms/restrictions`

Get all ETFMS restrictions.  
(optional)
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
|   type    | query  | string | No       |   ARR   |

---

## Plane Endpoints

### `GET /plane/cidCheck`

Check CID for a plane.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| callsign  | query  | string | No       | TRA55U  |
| x-api-key | header | string | No       | key     |

---

---

## Notes

- All endpoints use either `GET` or `POST` as specified.
- Some endpoints require the `x-api-key` header for authentication.
- All parameters are optional unless otherwise stated.
- All responses are currently unspecified in this documentation (consider providing response schemas/examples in future versions).

---

_Last updated: 2025-07-04_