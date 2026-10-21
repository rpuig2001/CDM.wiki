# Data Maintenance
## Airports
<img width="1211" height="682" alt="image" src="https://github.com/user-attachments/assets/024a5dfe-aeee-42d9-8afc-243952e99afb" />

Airports can be:

- Added:
<img width="131" height="54" alt="image" src="https://github.com/user-attachments/assets/0fc30379-d05a-4911-a00f-7309b893ad64" />

- Modified:
<img width="84" height="38" alt="image" src="https://github.com/user-attachments/assets/566cea8b-1173-4d05-9146-c80f6c44bc90" />

- Deleted:
<img width="68" height="38" alt="image" src="https://github.com/user-attachments/assets/71aebb40-fe4a-4e64-868e-153b9d3b94b8" />

Each airport has:

<img width="846" height="607" alt="image" src="https://github.com/user-attachments/assets/93fc1f4f-a579-4231-9baf-5dc597f4afc6" />


- ICAO: Non-editable field (Main key to identify the airport).
- Base Rate: Default Arrival Rate (per hour).
- TAXITIME: Default Taxi Time used when no CDM System Active.


- CDM airport: This enables or disables the CDM field in the pilot's VDGS Panel (CDM: TSAT and TOBT, non-CDM: EOBT).
- Report ready at TOBT: This enabled a new handling in the VDGS Panel which advises pilots to report ready for start-up earlier than TOBT+5 and thereafter TSAT is used as a reference.
- When ASRT set, disable VDGS updates: Edit TOBT and relevant actions to modify TOBT are disabled in the VDGS panel after ASRT being set for the airports with this checkbox checked.
- Progressive Regulate: By enabling this functionallity, ETFMS system will start regulating at 80% of the maximum capacity at the destination airport. This will create a progressive delay for the affetcted flights.
- Regulate Threshold: Percentage to define when the airport should start to regulate. It will be regulating with a delay 0 CTOT until the maximum capacity is exceed (Or in case "Progressive Regulate" is enabled, at 80% will start to delay) - Default is 100% (not regulating until 100%).
- Use ATIS Config: Enables/Disables to be used the ATIS config.
- Keep latest ATIS Config: Maintain latest known configuration from ATIS after the ATIS/ATC is disconnected.


- Selected Config: Selection of which configuration to be used (based on CAD config). Note: If designator is selected, the system will only look for the procedures for the specified runway (This means, that requires to setup correctly the procedures.txt).
- Latest ATIS Config: Displays latest provided VIFF config from ATIS (to be used, "Use ATIS config" must be enabled).

Additional remarks:
- ICAO can have exception LE** to define a default taxiTime and/or arrival rate for all LE starting airports (If not defined by the complete ICAO code).

After each modification, we should:
<img width="106" height="43" alt="image" src="https://github.com/user-attachments/assets/1e0dcc8d-d7c3-48bb-87e8-48f1e654c190" />

We can delete the airport by pressing:
<img width="69" height="38" alt="image" src="https://github.com/user-attachments/assets/9c7867f5-c53b-4f16-87a1-5bde8c8c9dcc" />


To create restrictions, we can use the lower part of the dialog:
<img width="899" height="220" alt="image" src="https://github.com/user-attachments/assets/230c4b0f-dd73-4c56-b932-98b537274bdb" />

We can enter the following values:
- Capacity: Rate to be used (per hour).
- Reason: Reason to create a restriction.
- Type: ARR for arrival rate or DEP for departure rate (Departure rate is only relevant to change the CDM rate if CDM Plugin in use).
- Runway: Set runway to apply the departure rate (If applicable, empty is ALL runways). It will sync directy with CDM Plugin (Starting with 2.2.8.26)
- Restriction ID: By default ICAO + day + 2 letters. Can be modified if required.
- Start time: Start of the regulation (max 5h between start and end).
- End time: End of the regulation (max 5h between start and end).
- Delete after 24h: The restriction will be automatically removed after 24h of creation. In not checked, needs to be manually removed after application.

When finished, press:

<img width="122" height="44" alt="image" src="https://github.com/user-attachments/assets/50616756-e7cb-41e8-acff-29307ef9d0a2" />

## Traffic Volumes
<img width="1074" height="501" alt="image" src="https://github.com/user-attachments/assets/75ce0648-0a67-4539-8874-2b69fa866a45" />

Traffic Volumes are seperated by:
- Activated: Traffic Volume is Activated and regulating.
- Disabled: Traffic Volume is disabled, can be monitored and ready to be activated at any moment. Therefore, is not regulating.
- Invisible: Traffic Volume is completely disabled and can't be monitored. To be used when TV not planned to be used in long term.

Additional remarks:
- When Disabled Traffic Volumes have restrictions, are considered as ACTIVE during the restriction applicable period.
- When planning to move a TV from Invisible to Active, set it the day before to allow some time to fetch all traffic.

Create or edit a new TV:

<img width="575" height="781" alt="image" src="https://github.com/user-attachments/assets/6f04653f-50c7-49a6-bb81-b83c4c0879a7" />

- ID: Identification of the Traffic Volume. Must be unique and starting with 2 letters of your FIR. Example LE-TEST
- Notes: Additional Information for your own clarifications. Generally for explanation of what the TV covers or its activation.
- Status: Status to be set (Active/Disabled/Invisible).
- Progressive Regulate: By enabling this functionallity, ETFMS system will start regulating at 80% of the maximum capacity at the selected Traffic Volume. This will create a progressive delay for the affetcted flights.
- Regulate Threshold: Percentage to define when the Traffic Volume should start to regulate. It will be regulating with a delay 0 CTOT until the maximum capacity is exceed (Or in case "Progressive Regulate" is enabled, at 80% will start to delay) - Default is 100% (not regulating until 100%).
- Entries: Default threshold of Entries per hour in the Traffic Volume.
- Occupancy: Default threshold of Flights at the same time in the Traffic Volume.
- Departure Airports:
   - ALL: Flights departing from any airport and crossing this Traffic Volume will be included in this TV.
   - NONE: Same as "not-applicable".
   - Airports: Select specific airports where planes can depart to be included.
- Arrival Airports:
   - ALL: Flights arriving to any airport and crossing this Traffic Volume will be included in this TV.
   - NONE: Same as "not-applicable".
   - Airports: Select specific airports where planes can arrive to be included.
- No Departure airports:
   - NOT APPLICABLE: Filter is not applicable.
   - Airports: Select specific airports where planes can NOT depart to be included.
- No Arrival airports:
   - NOT APPLICABLE: Filter is not applicable.
   - Airports: Select specific airports where planes can NOT arrive to be included.
- Airblocks: Selected Airblocks that compose the Traffic Volume (Can be seen in the right side map for further reference).

When finished, press the lower button to Save:

<img width="91" height="63" alt="image" src="https://github.com/user-attachments/assets/5a28616f-f9cb-46dd-8aa4-aea36f886539" />

By selecting several Traffic Volumes, a new TV can be created:
<img width="1365" height="598" alt="image" src="https://github.com/user-attachments/assets/9b4353a0-2a7d-4189-94c5-377201e5281b" />

Additionally, it is possible to import a json with the Traffic Volumes as below. Please Remove already created Traffic Volumes before importing.
```
[
  {
    "id": "LE-TEST1",
    "volumes": "LECBFIR1,LECBFIR2",
    "entries": 20,
    "occupancy": 15,
    "notes": "Example imported volume",
    "dep": "",
    "arr": "LEMD,LEBL",
    "noDep": "NONE",
    "noArr": "NONE",
    "status": 1,
    "progressiveRegulate": false,
    "percentageStartRegulating": 100
  },
  {
    "id": "LE-TEST2",
    "volumes": "LECBFIR3",
    "entries": 999,
    "occupancy": 30,
    "notes": "",
    "dep": "NONE",
    "arr": "ALL",
    "noDep": "LEMD",
    "noArr": "NONE",
    "status": 0,
    "progressiveRegulate": true,
    "percentageStartRegulating": 80
  }
]
```

## Scenarios
<img width="841" height="400" alt="image" src="https://github.com/user-attachments/assets/f12dd57b-f251-4b63-933f-1ce984845c62" />

An scenario requires the following values:

<img width="767" height="687" alt="image" src="https://github.com/user-attachments/assets/3833f2d0-3536-4a4f-8e19-1bfb50d9f136" />

- Scenario ID: Identification of the Scenario. Must be unique and starting with 2 letters of your FIR. Example LE-SCE1
- Time Frames: Selection of days and time-frames for the activation of the scenario. Several periods can be created.
(To create a simple non-recurrent interval, times can be set without the selection of days)
- Positions (MUST): All the positions here MUST be booked to automatically activate the scenario based on the official VATSIM booking system.
- Positions (ONE OR MORE): One or more positions here should be booked to automatically activate the scenario based on the official VATSIM booking system.
- NO Positions (MUST NOT): All the positions here MUST NOT be booked to automatically activate the scenario based on the official VATSIM booking system.
- Use bookable positions: Bookable positions functionallity enabled/disabled.
- Description: Internal description of what the Scenario does or other relevant notes/remarks.
- Traffic Volumes:
   - Check the required Traffic Volumes to be used for the scenario with the left checkbox.
   - Set required Entries/Occupancy capacities values or disable them.
- Airports:
   - Add scenarios with they required ICAO, Type, Runway (If applicable, empty is ALL) and capacity.

When finished, Save the scenario by pressing:

<img width="125" height="43" alt="image" src="https://github.com/user-attachments/assets/c0ec019d-9c98-435f-b9ad-6cdff2f4d5cc" />

## PTRs
<img width="1144" height="883" alt="image" src="https://github.com/user-attachments/assets/dd45c397-d6c5-4819-9b28-ce37bdf337bb" />
Types:
- Named WPT: Waypoint to be at the specified level.

- Between: If the flight contains the defined "WPTbefore" and defined "WPTafter". Between the defined wpt as coordinates will be added to the profile will have the specified level.

- After coord: If the flight contains the defined "WPTafter", the defined wpt as coordinates will be added to the profile BEFORE the "WPTafter" with have the specified level.

- Before coord: If the flight contains the defined "WPTbefore", the defined wpt as coordinates will be added to the profile AFTER the "WPTbefore" with have the specified level.

- Offset after: If the flight contains the defined waypoint, a new wpt will be added to the profile <specified NM> AFTER the wpt with the specified level.

- Offset before: If the flight contains the defined waypoint, a new wpt will be added to the profile <specified NM> BEFORE the wpt with the specified level.


Additionally, it is possible to import a json with the PTRs as below. Please Remove PTRs that would be duplicated before importing.
```
{
  "ptrs": [
    {
      "id": "PTR<dateAndTimeWhenImporting><random increasing numbers>", //Example: PTR2026102113520001,PTR2026102113520002,PTR2026102113520003, etc.
      "regions": "ED,LO",
      "departure": "EDDF,EDDM",
      "destination": "*",
      "waypoint": "DKB|DKB/47.6676,14.8851/MORED|DKB/47.6676,14.8851|47.6676,14.8851/MORED|DKB/+20|DKB/-20",
      "fl": 350,
      "active": true
    }
  ]
}
```