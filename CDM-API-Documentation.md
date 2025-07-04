# CDM PROD API Documentation

Welcome to the **CDM PROD** API documentation!  
This page provides a comprehensive guide to available endpoints, parameters, and expected usage.  
Inspired by Swagger/OpenAPI formatting for clarity.

**Base URL:**  
`https://cdm-server-production.up.railway.app`

---

## Table of Contents

- [Airport Endpoints](#airport-endpoints)
- [Slot Service Endpoints](#slot-service-endpoints)
- [ETFMS Endpoints](#etfms-endpoints)
- [Plane Endpoints](#plane-endpoints)

---

## Airport Endpoints

### `POST /airport/setMaster`

Set a master for a specific airport/position.

| Parameter | In     | Type   | Required | Example    | Description |
|-----------|--------|--------|----------|------------|-------------|
| airport   | query  | string | No       | LEBL       | ICAO airport code |
| position  | query  | string | No       | LECB_RW_CTR| Position identifier |
| callsign  | header | string | No       | EXS22P     | User callsign |

---

### `POST /airport/removeMaster`

Remove a master from a specific airport/position.

| Parameter | In     | Type   | Required | Example    |
|-----------|--------|--------|----------|------------|
| airport   | query  | string | No       | LEBL       |
| position  | query  | string | No       | LEBL_TWR   |

---

### `POST /airport/removeAllMasterByPosition`

Remove all masters by position.

| Parameter | In     | Type   | Required | Example    |
|-----------|--------|--------|----------|------------|
| position  | query  | string | No       | LEBL_DEL   |

---

### `POST /airport/removeAllMasterByAirport`

Remove all masters by airport.

| Parameter | In     | Type   | Required | Example    |
|-----------|--------|--------|----------|------------|
| airport   | query  | string | No       | LEBL       |

---

## Slot Service Endpoints

### `POST /slotService/process`

Trigger slot process.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `POST /slotService/calculate`

Calculate slot information.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `POST /slotService/checkDisconnect`

Check for slot service disconnect.  
_No parameters._

---

### `POST /slotService/cdm`

Submit CDM (Collaborative Decision Making) data.

| Parameter | In     | Type    | Required | Example   |
|-----------|--------|---------|----------|-----------|
| callsign  | query  | string  | No       | WAT4799   |
| taxi      | query  | integer | No       | 10        |
| tobt      | query  | integer | No       | 2036      |
| cdmSts    | query  | string  | No       |           |
| x-api-key | header | string  | No       | key       |

---

### `POST /slotService/setCdmData`

Set CDM data for a flight.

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

### `POST /slotService/setCdmStatus`

Set CDM status for a flight.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| callsign  | query  | string | No       | CSTVJ   |
| cdmSts    | query  | string | No       | PRIO    |
| x-api-key | header | string | No       | key     |

---

### `POST /slotService/addRestriction`

Add a restriction to an airspace.

| Parameter | In     | Type    | Required | Example |
|-----------|--------|---------|----------|---------|
| airspace  | query  | string  | No       | LPFR    |
| capacity  | query  | integer | No       | 1       |
| reason    | query  | string  | No       | TFC     |

---

### `POST /slotService/removeRestriction`

Remove a restriction from an airspace.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airspace  | query  | string | No       | LFBB    |

---

### `GET /slotService/airspaces`

Get all slot service airspaces.  
_No parameters._

---

### `GET /slotService/callsign`

Get slot information by callsign.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| callsign  | query  | string | No       | AUA8EG  |

---

### `GET /slotService/depAirport`

Get slot information by departure airport.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airport   | query  | string | No       | LEBL    |

---

### `GET /slotService/arrAirport`

Get slot information by arrival airport.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airport   | query  | string | No       | LEBL    |

---

### `GET /slotService/restricted`

Get all restricted airspaces.  
_No parameters._

---

### `GET /slotService/restrictions`

Get all restrictions.  
_No parameters._

---

### `GET /slotService/events`

Get all slot service events.  
_No parameters._

---

### `GET /slotService/status`

Get slot service status by status.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| status    | query  | string | No       | EVENT   |

---

### `GET /slotService/allStatus`

Get all slot service statuses.  
_No parameters._

---

## ETFMS Endpoints

### `POST /etfms/pullAirspacesOccupancy`

Pull ETFMS airspaces occupancy information.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `POST /etfms/pullAirportsOccupancy`

Pull ETFMS airports occupancy information.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| x-api-key | header | string | No       | key     |

---

### `GET /etfms/airspaces`

Get ETFMS airspaces.  
_No parameters._

---

### `GET /etfms/airspaceOccupancy`

Get occupancy for a specific airspace.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airspace  | query  | string | No       | LE-CCC  |

---

### `GET /etfms/airports`

Get ETFMS airports.  
_No parameters._

---

### `GET /etfms/airportOccupancy`

Get occupancy for a specific airport.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airport   | query  | string | No       | LEPA    |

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