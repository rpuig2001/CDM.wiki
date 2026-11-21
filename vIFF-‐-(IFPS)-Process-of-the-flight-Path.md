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
2. FPL departs or arrives from specied zone `BI,CY,DA,DC,DG,DI,DN,DT,DX,EB,ED,EE,EF,EG,EH,EI,EK,EL,EN,EP,ES,ET,EV,EY,FA,FC,FI,FK,FL,FM,FO,FP,FS,FW,FX,FZ,GA,GC,GL,GM,GO,GQ,GV,HK,HT,HU,LC,LD,LE,LF,LG,LH,LI,LJ,LK,LM,LO,LP,LR,LS,LT,LZ,OB,OK,VH,VM,WS` - Expected **YES**.

## Process the flight-path
ITEM15 is processed
`EDDF ULKIG Y180 DIK UN857 GIMER UT300 BSN/N0448F370 UT300 PON UN872 ERIGA UN741 AZFIC DCT LOTEE/N0449F390 DCT AGADO DCT ASMAR DCT VERAM DCT TELMU DCT PECKY DCT LIDRO LPMA`

0. We calculate based on the time EOBT + Taxi time or if existing OBT, OBT + Taxi time (Taxi time is 15 if not sent by the CDM - During later calculations it will be updated).
1. Fetch the route based on waypoints and airways. Keeping speed and level changes.
2. Create a point every minute. Starting at the constant Speed and level (`cruise_tas`, `altitude`). In case of a level/speed change the speed/level is changed accordinlgy to continue the creation of the following points.
4. Use 20% speed reduction from the depAirport until the first waypoint (direct path) adding extra miles based on the configured [sidStarDistances.txt](https://github.com/rpuig2001/Capacity-Availability-Document-CDM/blob/main/sidStarDistances.txt), then 20% speed reduction from last waypoint until the airport (direct path) adding extra miles based on the configured [sidStarDistances.txt](https://github.com/rpuig2001/Capacity-Availability-Document-CDM/blob/main/sidStarDistances.txt)
5. With this information, we then get all the airblocks data:

- For airblocks starting with "vg-" we fetch the vatglasses information from the source: https://github.com/rpuig2001/vIFF-Capacity-Availability-Document/blob/main/global/vatglasses-data.json

- Others, are fetched from: https://github.com/rpuig2001/Capacity-Availability-Document-CDM/blob/main/volumes.geojson.

And we can see at which point we enter and exit each volume. We will then only store the TrafficVolumes on a way that the entry time will be the earlies entry time of all the airblocks forming the TV and the exit time the greatest exit time of all the airblocks forming the TV.
6. As the values are with the given TAS, we will use the difference between provided `enroute_time` and the `calulated_enroute_time` and we will trigger again the re-calculation using GS instead of TAS.
7. A climb and descent profile will be calculated based on Euroscope's profile data for each aircraft type. This will be created following the selected SID/STAR altitude restrictions and/or using the profile restrictions maintained by each vACC: https://github.com/rpuig2001/Capacity-Availability-Document-CDM/blob/main/profile_restrictions.txt. Configured levels will always have priority over SID/STAR restrictions.

With all the above we can calculate a path

```
{
    "airspaces": [
        {
            "airspace": "ED-HAM",
            "reqEntryTime": "1115",
            "reqExitTime": "1123",
            "calcEntryTime": "1049",
            "calcExitTime": "1057",
            "actualEntryTime": "1054",
            "actualExitTime": "1057"
        },
        {
            "airspace": "ED-ALRHEI",
            "reqEntryTime": "1123",
            "reqExitTime": "1127",
            "calcEntryTime": "1058",
            "calcExitTime": "1102",
            "actualEntryTime": "1057",
            "actualExitTime": "1102"
        },
        {
            "airspace": "ED-EDWW-ALR",
            "reqEntryTime": "1123",
            "reqExitTime": "1127",
            "calcEntryTime": "1058",
            "calcExitTime": "1102",
            "actualEntryTime": "1057",
            "actualExitTime": "1102"
        },
        {
            "airspace": "ED-EDWW-EMS",
            "reqEntryTime": "1127",
            "reqExitTime": "1129",
            "calcEntryTime": "1102",
            "calcExitTime": "1104",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-EMSHRZ",
            "reqEntryTime": "1127",
            "reqExitTime": "1129",
            "calcEntryTime": "1102",
            "calcExitTime": "1104",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-CELSOL",
            "reqEntryTime": "1129",
            "reqExitTime": "1142",
            "calcEntryTime": "1104",
            "calcExitTime": "1117",
            "actualEntryTime": "1102",
            "actualExitTime": "1117"
        },
        {
            "airspace": "ED-EDUUC",
            "reqEntryTime": "1142",
            "reqExitTime": "1157",
            "calcEntryTime": "1117",
            "calcExitTime": "1132",
            "actualEntryTime": "1117",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-FUFFNT",
            "reqEntryTime": "1142",
            "reqExitTime": "1157",
            "calcEntryTime": "1117",
            "calcExitTime": "1132",
            "actualEntryTime": "1117",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-GG35H",
            "reqEntryTime": "1142",
            "reqExitTime": "1157",
            "calcEntryTime": "1117",
            "calcExitTime": "1132",
            "actualEntryTime": "1117",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-GG3H",
            "reqEntryTime": "1142",
            "reqExitTime": "1157",
            "calcEntryTime": "1117",
            "calcExitTime": "1132",
            "actualEntryTime": "1117",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-FUL",
            "reqEntryTime": "1142",
            "reqExitTime": "1149",
            "calcEntryTime": "1115",
            "calcExitTime": "1122",
            "actualEntryTime": "1117",
            "actualExitTime": "1122"
        },
        {
            "airspace": "ED-FFM",
            "reqEntryTime": "1149",
            "reqExitTime": "1157",
            "calcEntryTime": "1122",
            "calcExitTime": "1130",
            "actualEntryTime": "1122",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-GG24H",
            "reqEntryTime": "1157",
            "reqExitTime": "1210",
            "calcEntryTime": "1130",
            "calcExitTime": "1143",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-GG2H",
            "reqEntryTime": "1157",
            "reqExitTime": "1210",
            "calcEntryTime": "1130",
            "calcExitTime": "1143",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-EDUUW",
            "reqEntryTime": "1157",
            "reqExitTime": "1203",
            "calcEntryTime": "1130",
            "calcExitTime": "1136",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-SLN",
            "reqEntryTime": "1157",
            "reqExitTime": "1203",
            "calcEntryTime": "1130",
            "calcExitTime": "1136",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-WUTASL",
            "reqEntryTime": "1157",
            "reqExitTime": "1203",
            "calcEntryTime": "1130",
            "calcExitTime": "1136",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-BAD",
            "reqEntryTime": "1203",
            "reqExitTime": "1210",
            "calcEntryTime": "1136",
            "calcExitTime": "1143",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-GG2",
            "reqEntryTime": "1203",
            "reqExitTime": "1210",
            "calcEntryTime": "1136",
            "calcExitTime": "1143",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "ED-GG24",
            "reqEntryTime": "1203",
            "reqExitTime": "1210",
            "calcEntryTime": "1136",
            "calcExitTime": "1143",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "LS-ZALL",
            "reqEntryTime": "1210",
            "reqExitTime": "1218",
            "calcEntryTime": "1143",
            "calcExitTime": "1151",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "LS-ZNE",
            "reqEntryTime": "1210",
            "reqExitTime": "1218",
            "calcEntryTime": "1143",
            "calcExitTime": "1151",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "LS-ZSWNE",
            "reqEntryTime": "1210",
            "reqExitTime": "1218",
            "calcEntryTime": "1143",
            "calcExitTime": "1151",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "LS-ZN",
            "reqEntryTime": "1210",
            "reqExitTime": "1216",
            "calcEntryTime": "1143",
            "calcExitTime": "1149",
            "actualEntryTime": "",
            "actualExitTime": ""
        },
        {
            "airspace": "LS-ZE",
            "reqEntryTime": "1216",
            "reqExitTime": "1218",
            "calcEntryTime": "1149",
            "calcExitTime": "1151",
            "actualEntryTime": "",
            "actualExitTime": ""
        }
    ]
}
```

## Process the ETA
In case the path could not be correctly calculated for any internal issue, then the ETA will be calculated based on the departure time and we increase the flight time to get the ETA. Otherwise, if path can be generated correctly, then the calculated ETA is used.

## Re-process
In case, the pilot updates the flightplan with **new route**, **new depAirport** or **new arrAirport**, the processing will be re-calculated.

## ATIS Runway usage
In the Dashboard/Data Maintenance/Airports, it is posdible to define the runway to be used. Check https://github.com/rpuig2001/CDM/wiki/Dashboard-Documentation#airports for the relevant configurations usage.

vIFF reads the ATIS information and parses the data from the corresponding runway usage and/or configurations:

**Example1**

ATIS saying RWY 07C 18

CONFIGs 07 and 25
```
EDDF:SID::STAR:KERA%A/25,DEBH%B/25,SPES%B/25,EMPA%B/25,IMCO%A/25,RASV%A/25,ROLI%A/25,DIXA%A/25,KERA%D/07,DEBH%C/07,SPES%C/07,EMPA%C/07,IMCO%D/07,RASV%D/07,ROLI%D/07,DIXA%D/07
```
-> CONFIG 07 will be used (First found, first used)

**Example2**

ATIS saying RWY 30

CONFIGs WEST and EAST
```
OMDW:SID:J/EAST,L/WEST,N/EAST,P/WEST:STAR:Y/EAST,Z/WEST
```
-> CONFIG WEST will be used (as L, P and Z SIDs are defined for rwy 30, it automatically uses WEST)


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

* Prohibit - Level Capping:
If a Prohibit regulation is in place with a Level Above, Below or At (with the possibility of additionally set a waypoint for the applicable regulaion), the system will:
- PROHIBIT LEVEL ABOVE -> If RFL > Level specified, RFL will be ammended the regulated FL.
- PROHIBIT LEVEL BELOW -> If RFL < Level specified, RFL will be ammended the regulated FL.
- PROHIBIT LEVEL AT -> If RFL == Level specified, RFL will be ammended to the regulated FL -10. If more than one applies it will keep going down until a possible level is found.

Note: Notified FIR field is only used when there is only 1 ADEP and this is "****"!

## When?
Automatic complete processings run every 2 minutes.

## Flight Plan Disconnection/Removal from the vIFF system
The removal of the flightplan from the system will depend on the latest status of the flight.
If the flight was latest detected as landed, it will be removed 10min after disconnection.
If the flight was latest detected as airborne, The Flight Plan will be removed from the system after 15 min of disconnection.

## cdmSts Values
* REA: Ready for improvement. With this Status, an Allocated CTOT can never be worst.
* FLS-***: Flight is suspended, all possible codes in "ATFCM Status" section.
* COMPLY: Check [Departure Compilance Checks](https://github.com/rpuig2001/CDM/wiki/vIFF-%E2%80%90-(IFPS)-Process-of-the-flight-Path#departure-compilance-check)
* AIRB: Flight was processed when was already airborne (Meaning that the pilot connected when airborne).

(Check /ifps/setCdmSts for more information about input values by API endpoint)

## Departure Compilance Checks
- Flight departed with FLS status (except FLS-NRA or FLS-CDM), consider as NOT-COMPLY
- Departed within window (OBT+EXOT/CTOT -10 to +15), consider as COMPLY.

(For the following cases, a CTOT evaluation/predictionis triggered to check if would need a CTOT based on ATOT)
- Departed Outside Window (OBT+EXOT/CTOT -10 to +15) but evaluated CTOT within window (ATOT between -10 to +15 of evaluated CTOT), consider as COMPLY.
- Departed Outside Window (OBT+EXOT/CTOT -10 to +15) but no new CTOT, consider as COMPLY.
- Departed Outside Window (OBT+EXOT/CTOT -10 to +15) and evaluated CTOT not within window (ATOT not between -10 to +15 of evaluated CTOT), consider as not comply

## ATFCM Status
* FLS-NRA: Flight Suspended due to Not Reported As Airborne.
* FLS-CDM: Flight Suspended Triggered by CDM.
* FLS-MR: Glight Suspended due to Mandatory Route.
* FLS-GS: Flight Suspended due to Ground Stop.
* FLS-P: Flight Suspended due to Prohibit rule. For example, a prohibited included waypoint in the route.
* DES: Flight is De-Suspended
* SAM: Slot (CTOT) Allocated - Slot Allocation Message.
* SRM: Slot (CTOT) updated - Slot Revision Message.
* SLC: Slot (CTOT) Not applicable anymore - Slot Cancellation.
* ATC_ACTIV: Flight is already in movement. Automatically set when AOBT is set.