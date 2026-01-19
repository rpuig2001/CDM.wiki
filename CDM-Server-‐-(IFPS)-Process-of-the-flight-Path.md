# Creation of the flight Path

## Fetch plane data
We get an aircraft from VATSIM datafeed:

```
      "flight_plan": {
        "flight_rules": "I",
        "aircraft": "A320/M-SDE2E3FGIJ1LORWXYZ/HB1",
        "aircraft_faa": "A320/L",
        "aircraft_short": "A320",
        "departure": "EDDF",
        "arrival": "LPMA",
        "alternate": "GCLP",
        "cruise_tas": "445",
        "altitude": "35000",
        "deptime": "0955",
        "enroute_time": "0342",
        "fuel_time": "0521",
        "remarks": "PBN/A1B1C1D1O1S2 NAV/RNP2 SUR/A2 DOF/241115 REG/DAIUT EET/EDUU0015 EBUR0017 LFFF0022 LECM0135 LPPC0204 CODE/3C66B4 OPR/OCN PER/C RVR/075 RMK/TCAS /V/",
        "route": "ULKIG3L/18 ULKIG Y180 DIK UN857 GIMER UT300 BSN/N0448F370 UT300 PON UN872 ERIGA UN741 AZFIC DCT LOTEE/N0449F390 DCT AGADO DCT ASMAR DCT VERAM DCT TELMU DCT PECKY DCT LIDRO",
        "revision_id": 5,
        "assigned_transponder": "2007"
      }
```
## First checks
First checks to proceed with the calculation:
1. FPL is IFR? - Expected **YES**.
2. FPL departs or arrives from specied zone `['BI','EB','ED','EE','EF','EG','EI','EH','EK','EL','EN','EP','ES','ET','EV','EY','GC','LE','LF','LG','LC','LH','LI','LJ','LK','LM','LO','LP','LS','LZ','LD','LT','DA','DC','GM',]` - Expected **YES**.

## Process the flight-path
ITEM15 is processed
`EDDF ULKIG Y180 DIK UN857 GIMER UT300 BSN/N0448F370 UT300 PON UN872 ERIGA UN741 AZFIC DCT LOTEE/N0449F390 DCT AGADO DCT ASMAR DCT VERAM DCT TELMU DCT PECKY DCT LIDRO LPMA`

0. We calculate based on the time EOBT + Taxi time or if existing TOBT, TOBT + Taxi time (Taxi time is 15 if not sent by the CDM - During later calculations it will be updated).
1. Fetch the route based on waypoints and airways. Keeping speed and level changes.
2. Create a point every minute. Starting at the constant Speed and level (`cruise_tas`, `altitude`). In case of a level/speed change the speed/level is changed accordinlgy to continue the creation of the following points.
4. Use 20% speed reduction from the depAirport until the first waypoint (direct path) adding extra miles based on the configured [sidStarDistances.txt](https://github.com/rpuig2001/Capacity-Availability-Document-CDM/blob/main/sidStarDistances.txt), then 20% speed reduction from last waypoint until the airport (direct path) adding extra miles based on the configured [sidStarDistances.txt](https://github.com/rpuig2001/Capacity-Availability-Document-CDM/blob/main/sidStarDistances.txt)
5. With this information, we then get all the airspaces data (https://raw.githubusercontent.com/rpuig2001/Capacity-Availability-Document-CDM/main/airspaces.geojson) and we can see at which point we enter and exit each airspace.
6. As the values are with the given TAS, we will use the difference between provided `enroute_time` and the `calulated_enroute_time` and we will trigger again the re-calculation using GS instead of TAS.

With all the above we can calculate a path

```
{
        "airspaces": [
            {
                "airspace": "LECB-CCU1",
                "capacity": [
                    [
                        "LE-CCC",
                        14
                    ],
                    [
                        "LE-RE",
                        999
                    ],
                    [
                        "LE-RN",
                        999
                    ]
                ],
                "entryTime": "1515",
                "exitTime": "1519",
                "reason": ""
            },
            {
                "airspace": "LECB-VNI1",
                "capacity": [
                    [
                        "LE-VNI",
                        14
                    ],
                    [
                        "LE-RE",
                        999
                    ],
                    [
                        "LE-RN",
                        999
                    ]
                ],
                "entryTime": "1519",
                "exitTime": "1523",
                "reason": ""
            },
            {
                "airspace": "UIR_RAW",
                "capacity": [
                    [
                        "LF-RAW",
                        22
                    ]
                ],
                "entryTime": "1523",
                "exitTime": "1539",
                "reason": ""
            },
            {
                "airspace": "UIR_RAE",
                "capacity": [
                    [
                        "LF-RAE",
                        20
                    ]
                ],
                "entryTime": "1539",
                "exitTime": "1553",
                "reason": ""
            },
            {
                "airspace": "LSAG",
                "capacity": [
                    [
                        "LS-AG",
                        20
                    ]
                ],
                "entryTime": "1553",
                "exitTime": "1612",
                "reason": ""
            },
            {
                "airspace": "LSAZ",
                "capacity": [
                    [
                        "LS-AZ",
                        20
                    ]
                ],
                "entryTime": "1612",
                "exitTime": "1628",
                "reason": ""
            },
            {
                "airspace": "EDUU-TGO",
                "capacity": [
                    [
                        "ED-TGO",
                        14
                    ]
                ],
                "entryTime": "1625",
                "exitTime": "1638",
                "reason": ""
            },
            {
                "airspace": "EDUU-WUR",
                "capacity": [
                    [
                        "ED-WUR",
                        12
                    ]
                ],
                "entryTime": "1638",
                "exitTime": "1647",
                "reason": ""
            },
            {
                "airspace": "EDUU-FUL",
                "capacity": [
                    [
                        "ED-FUL",
                        12
                    ]
                ],
                "entryTime": "1647",
                "exitTime": "1654",
                "reason": ""
            },
            {
                "airspace": "EDUU-SAL",
                "capacity": [
                    [
                        "ED-SAL",
                        15
                    ]
                ],
                "entryTime": "1654",
                "exitTime": "1700",
                "reason": ""
            },
            {
                "airspace": "EDMM-HOF",
                "capacity": [
                    [
                        "ED-HOF",
                        10
                    ]
                ],
                "entryTime": "1700",
                "exitTime": "1705",
                "reason": ""
            }
        ]
    }
```

## Process the ETA
In case the path could not be correctly calculated for any internal issue, then the ETA will be calculated based on the departure time and we increase the flight time to get the ETA. Otherwise, if path can be generated correctly, then the calculated ETA is used.

## Re-process
In case, the pilot updates the flightplan with **new route**, **new depAirport** or **new arrAirport**, the processing will be re-calculated.

## ECFMP Event flights:
If an event with a VATCAN code is created in ECFMP, it will be checked which flights are applicable in the provided list (for the VATCAN code).
Event flights:
- Can NOT be affected by "Ground Stop" regulation.
- Are subject to other restrictions (due to ETFMS or ECFMP calculations).
- Have "priority" over non-event traffic when it comes to calculations (EVENT priority - Check ETFMS wiki for more info).


## ECFMP restrictions
The IFPS processes "Gound Stop" and "Mandatory Routes".
* Ground Stop:
If the departure airport of the flight is affected by a Ground Stop measure, the flight will automatically be suspended "FLS".
isInvalid flag will be set to true.

* Mandatory Routes:
If a Mandatory route ECFMP restriction applies to the flight. The flight must have a compilant route. If it does not, the flight will automatically be suspended "FLS".
isInvalid flag will be set to true.

## When?
Automatic complete processings run every 2 minutes.

## Flight Plan Disconnection
A Flight Plan will be removed from the system after 10 min of disconnection.
In case the Flight Plan is filed again after a removal. Flight will be considered as AIRB (Connected as Airborne).

## cdmSts Values
* REA: Ready for improvement. With this Status, an Allocated CTOT can never be worst.
* FLS-***: Flight is suspended, all possible codes in "ATFCM Status" section.
* COMPLY: Flight was detected airborne between CTOT +/- 15 minutes. In case of non-CTOT, then TOBT/EOBT + EXOT is used as a TOT.
* AIRB: Flight was processed when was already airborne (Meaning that the pilot connected when airborne).

(Check /ifps/setCdmSts for more information about input values by API endpoint)

## ATFCM Status
* FLS-NRA: Flight Suspended due to Not Reported As Airborne.
* FLS-CDM: Flight Suspended Triggered by CDM.
* FLS-MR: Glight Suspended due to Mandatory Route.
* FLS-GS: Flight Suspended due to Ground Stop.
* DES: Flight is De-Suspended
* SAM: Slot (CTOT) Allocated - Slot Allocation Message.
* SRM: Slot (CTOT) updated - Slot Revision Message.
* SLC: Slot (CTOT) Not applicable anymore - Slot Cancellation.
* ATC_ACTIV: Flight is already in movement. Automatically set when AOBT is set.