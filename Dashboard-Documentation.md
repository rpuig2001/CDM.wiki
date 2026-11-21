# Data Maintenance
## Airports
<img width="1569" height="878" alt="image" src="https://github.com/user-attachments/assets/a89e31a0-866d-453a-b261-2335c9fcde53" />

Each airport has:

<img width="871" height="685" alt="image" src="https://github.com/user-attachments/assets/95b66acc-cc3e-448f-b49b-90a6957d1045" />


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
- Ignore SID altitude restrictions: Removes altitude restrictions from the SID when processing flights PTR can still be assigned.
- Ignore STAR altitude restrictions: Removes altitude restrictions from the STAR when processing flights PTR can still be assigned.


- Selected Config: Selection of which configuration to be used (based on CAD config). Note: If designator is selected, the system will only look for the procedures for the specified runway (This means, that requires to setup correctly the procedures.txt).
- Latest ATIS Config: Displays latest provided VIFF config from ATIS (to be used, "Use ATIS config" must be enabled).

Additional remarks:
- ICAO can have exception LE** to define a default taxiTime and/or arrival rate for all LE starting airports (If not defined by the complete ICAO code).

To create restrictions, we can use the lower part of the dialog:
<img width="879" height="359" alt="image" src="https://github.com/user-attachments/assets/f62c4420-0786-4b31-ba4a-8708cb80fc5d" />

We can enter the following values:
- Capacity: Rate to be used (per hour).
- Reason: Reason to create a restriction.
- Type: ARR for arrival rate or DEP for departure rate (Departure rate is only relevant to change the CDM rate if CDM Plugin in use).
- Runway: Set runway to apply the departure rate (If applicable, empty is ALL runways). It will sync directy with CDM Plugin (Starting with 2.2.8.26)
- Restriction ID: By default ICAO + day + 2 letters. Can be modified if required.
- Start time: Start date/time of the regulation.
- End time: End date/time of the regulation.
- Delete after 20h: The restriction will be automatically removed after 20h of creation. In not checked, needs to be manually removed after application.

## Traffic Volumes
<img width="1585" height="568" alt="image" src="https://github.com/user-attachments/assets/42f06a60-30ca-4b4b-b587-49b3a6f43930" />

Traffic Volumes are seperated by:
- Activated: Traffic Volume is Activated and regulating.
- Disabled: Traffic Volume is disabled, can be monitored and ready to be activated at any moment. Therefore, is not regulating.
- Invisible: Traffic Volume is completely disabled and can't be monitored. To be used when TV not planned to be used in long term.

Additional remarks:
- When Disabled Traffic Volumes have restrictions, are considered as ACTIVE during the restriction applicable period.
- When planning to move a TV from Invisible to Active, set it the day before to allow some time to fetch all traffic.

Create or edit a new TV:

<img width="942" height="1086" alt="image" src="https://github.com/user-attachments/assets/f96b1d51-1866-49f0-b551-cd3d30205588" />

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
   - Airports: Select specific airports where planes can depart to be included. It is possible to specify one or more "via" waypoints for that airport. Leave it empty to apply for all waypoints.
- Arrival Airports:
   - ALL: Flights arriving to any airport and crossing this Traffic Volume will be included in this TV.
   - NONE: Same as "not-applicable".
   - Airports: Select specific airports where planes can arrive to be included. It is possible to specify one or more "via" waypoints for that airport. Leave it empty to apply for all waypoints.
- No Departure airports:
   - NOT APPLICABLE: Filter is not applicable.
   - Airports: Select specific airports where planes can NOT depart to be included. It is possible to specify one or more "via" waypoints for that airport. Leave it empty to apply for all waypoints.
- No Arrival airports:
   - NOT APPLICABLE: Filter is not applicable.
   - Airports: Select specific airports where planes can NOT arrive to be included. It is possible to specify one or more "via" waypoints for that airport. Leave it empty to apply for all waypoints.
- Airblocks: Selected Airblocks that compose the Traffic Volume (Can be seen in the right side map for further reference) - It is possible to select maintained CAD and/or VatGlasses airblocks.

By selecting several Traffic Volumes, several option become available:
<img width="1438" height="453" alt="image" src="https://github.com/user-attachments/assets/d8c0a324-2d63-433d-816a-5dfb320634d2" />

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
<img width="1426" height="397" alt="image" src="https://github.com/user-attachments/assets/d6b4844e-6add-4269-b4cd-5afa696dd7e1" />

An scenario requires the following values:

<img width="807" height="855" alt="image" src="https://github.com/user-attachments/assets/95d2593e-f0ad-45ad-872b-0364b7e73b0c" />

- Scenario ID: Identification of the Scenario. Must be unique and starting with 2 letters of your FIR. Example LE-SCE1
- Time Frames: Selection of days and time-frames for the activation of the scenario. Several periods can be created.
(To create a simple non-recurrent interval, times can be set without the selection of days)
- Booking end buffer: When booked via booking, the activation time of the Scenario will automatically be extended to the amount of specified minutes.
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

An scenario can be tried to check what will happen within the network if it is activated:
<img width="25" height="23" alt="image" src="https://github.com/user-attachments/assets/2c129750-0927-40d7-b0c0-ab0f6bdde057" />
<img width="1222" height="924" alt="image" src="https://github.com/user-attachments/assets/320b4a16-417d-461c-8a97-0b17d856209d" />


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