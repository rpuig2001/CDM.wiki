# vIFF API Documentation

Welcome to the **vIFF** API documentation!  
This page provides a comprehensive guide to available endpoints, parameters, and expected usage.  
Inspired by Swagger/OpenAPI formatting for clarity.

**Base URL:**  
`https://viff-system.network/`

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

### `POST /ifps/dpi`

Set CDM status in IFPS.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| callsign  | query  | string | No       | CSTVJ   |
| value     | query  | string | No       | TOT/1200/11   |
| x-api-key | header | string | No       | key     |

Possible values:
* TOBT: Set Off Block Time from a CDM System.
> Set only TOBT: `TOBT/1200` (Taxi time will be default 15 in that case, if not previously provided.)

> Set TOBT and EXOT: `TOBT/1100/11`.

> Remove TOBT: `TOBT/NULL`.

* TOT: Set Take Off Time from a CDM System.
> Set only TOT: `TOT/1200` (Taxi time will be default 15 in that case, if not previously provided.)

> Set TOT and EXOT: `TOT/1200/11`.

> Remove TOT: `TOT/NULL`.

* ATOT: Set Actual Take Off Time from a CDM System (Is not required, as system already sets AOBT automatically when flights are detected airborne).
> Set only ATOT: `ATOT/1200`.

* DLA: Sends a DLA message with a new Off Blocks Time (As a difference from TOBT and TOT DPIs, it does not trigger a direct ETFMS calculation for a possible CTOT).
> Send DLA: `DLA/1200`.

* SUSP: Triggers FLS-CDM Suspension.
> Set: `SUSP`.

* REA: Sets or removes flight as Ready for Improvement.
> Set: `REA/1`.

> Remove: `REA/0`

* SIR: Slot Improvement Request - Only for exceptional which require high priority.
> Set: `SIR/1`.

> Remove: `SIR/0`

* SWM: Slot Wanted Message - Fixes a CTOT for a flight (only when CTOT available).
> Set: `SWM/1`.

> Remove: `SWM/0`

* EXTEND: Extends CTOT 10 minutes (Only if CTOT available and FPL already activated - ATC_ACTIV). Only possible to trigger 1 extension.
> Set: `EXTEND/1`.


* REQTOBT: Sets or removes Requested TOBT (Sets TOBT and additionally connects to the CDM Plugin to update TOBT there).
> Set tobt 1533 from pilot: `REQTOBT/1533/PILOT.

> Set tobt 1533 from ATC: `REQTOBT/1533/ATC.

> Clear tobt and type: `REQTOBT/NULL/NULL.

* REQASRT: Sets or removes Requested ASRT (Sets ASRT and additionally connects to the CDM Plugin to update ASRT there).
> Set asrt 1533: `REQASRT/1533.

> Clear asrt`REQASRT/NULL.

* EXCLUDED: Set/Removes Flight as Excluded of ATFCM measures.
> Set: `EXCLUDED/1`.

> Remove: `EXCLUDED/0`

* AOBT: Sets/Clears AOBT in ATFCM system.
> Set: `AOBT/1642`.

> Clear: `AOBT/NULL`

---

### `POST /ifps/prediction`

Set CDM data for IFPS slot service.

| Parameter | In     | Type    | Required |
|-----------|--------|---------|----------|
|           | Body   | string  | Yes      | 

Body example:

```
[
    {
      "cid": 0,
      "callsign": "TGW939",
      "flight_plan": {
        "flight_rules": "I",
        "aircraft_short": "A320",
        "departure": "VHHH",
        "arrival": "WSSS",
        "cruise_tas": "468",
        "altitude": "34000",
        "deptime": "0745",
        "enroute_time": "0336",
        "route": "PECAN V12 EPDOS L642 EPKAL/K0867S1040 L642 EXOTO/K0865F350 L642 KARAN/K0857F360 L642 ESPOB/N0460F360 Q801 ESBUM/N0457F370 Q802 ELALO ELALO1A"
      }
    }
]
```

---

### `POST /ifps/setCdmData`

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

### `POST /etfms/addTrafficVolume`

Add or edit a Traffic Volume 
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BAPP |
| volumes   | query  | string | Yes      |LE-BL1,LE-BL2,LE-BL3|
| entries   | query  | string | Yes      | 35      |
| occupancy | query  | string | Yes      | 10      |
| status    | query  | string | Yes      | 1       |
| x-api-key | header | string | Yes      | key     |

---

### `POST /etfms/addTrafficVolumeRestriction`

Add or edit a Traffic Volume Restriction (timestamp must be the one kept to edit instead of create a new one)
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BAPP |
| start     | query  | string | Yes      | 1000    |
| end       | query  | string | Yes      | 1200    |
| value     | query  | string | Yes      | 30      |
| type      | query  | string | Yes      |ENR_OCCUPANCY| (ENR-OCCUPANCY or ENR-ENTRIES)
| reason    | query  | string | Yes      | STAFFING|
|deleteLater| query  | string | Yes      | false   |
| timestamp | query  | string | Yes      | 1653345 |
| x-api-key | header | string | Yes      | key     |

---

### `POST /etfms/removeTrafficVolume`

Removes a Traffic Volume 
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BAPP |
| x-api-key | header | string | Yes      | key     |

---

### `POST /etfms/removeTrafficVolumeRestriction`

Removes a Traffic Volume 
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BAPP |
| timestamp | query  | string | Yes      | 1653345 |
| x-api-key | header | string | Yes      | key     |

---

### `GET /etfms/scenarios`

Get ETFMS scenarios.  
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| active    | query  | string | Yes      | false  |

---

### `POST /etfms/addScenario`

Add or edit an Scenario 
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BCNEVENT |
| active    | query  | string | Yes      | true |
| useBookedPositions| query  | string | Yes      | true |
| positions | query  | string | Yes      | LEBL_APP,LEBL_F_APP |
| nopositions | query  | string | Yes      | LEBL_2_APP,LEBL_3_APP,LEBL_4_APP       |
| times | query  | string | Yes      | [[0,"1000","1200"],[0,"1500","1700"]]       |
| trafficVolumes | query  | string | Yes      | LE-TV1,LE-TV2       |
| x-api-key | header | string | Yes      | key     |

---

### `POST /etfms/removeScenario`

Remove an Scenario
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BCNEVENT |
| x-api-key | header | string | Yes      | key     |

---

### `POST /etfms/addScenarioTimes`

Add an Scenario time
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BCNEVENT |
| start | query  | string | Yes      | 1000 |
| end | query  | string | Yes      | 1200 |
| x-api-key | header | string | Yes      | key     |

---

### `POST /etfms/removeScenarioTimes`

Remove an Scenario period
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| id        | query  | string | Yes      | LE-BCNEVENT |
| start | query  | string | Yes      | 1000 |
| end | query  | string | Yes      | 1200 |
| x-api-key | header | string | Yes      | key     |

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

Get ETFMS airport counts.  
_No parameters._

---

### `GET /etfms/airportOccupancy`

Get ETFMS airport occupancy by airport.

| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| airport   | query  | string | No       | LEPA    |

---

### `GET /etfms/trafficVolumes`

Get all traffic volumes.  
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
| active    | query  | string | No       | true    | (By default is False. If true returns only active Traffic Volumes)

---

### `GET /etfms/restricted`

Get all ETFMS restricted airspaces.  
_No parameters._

---

### `GET /etfms/restrictions`

Get all ETFMS restrictions.  
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
|   type    | query  | string | No       |   ARR   |

---

### `GET /etfms/getCadAirports`

Get all Airports from the ETFMS system.  
_No parameters._

---

### `GET /etfms/getCadAirport`

Get an specific Airport from the ETFMS system.  
| Parameter | In     | Type   | Required | Example |
|-----------|--------|--------|----------|---------|
|   icao    | query  | string | No       |  LEBL   |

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

_Last updated: 2025-12-18_