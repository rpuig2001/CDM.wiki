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

<img width="931" height="512" alt="image" src="https://github.com/user-attachments/assets/a48bec3e-173e-49dd-b2dc-306861238436" />

- ICAO: Non-editable field (Main key to identify the airport).
- Base Rate: Default Arrival Rate (per hour).
- TAXITIME: Default Taxi Time used when no CDM System Active.

Additional remarks:
- ICAO can have exception LE** to define a default taxiTime and/or arrival rate for all LE starting airports (If not defined by the complete ICAO code).

After each modification, we should:
<img width="106" height="43" alt="image" src="https://github.com/user-attachments/assets/1e0dcc8d-d7c3-48bb-87e8-48f1e654c190" />

We can delete the airport by pressing:
<img width="69" height="38" alt="image" src="https://github.com/user-attachments/assets/9c7867f5-c53b-4f16-87a1-5bde8c8c9dcc" />


To create restrictions, we can use the lower part of the dialog:
<img width="905" height="295" alt="image" src="https://github.com/user-attachments/assets/0cd1e40a-b287-4b85-b8f1-8db3a80c9538" />

We can enter the following values:
- Capacity: Rate to be used (per hour).
- Reason: Reason to create a restriction.
- Type: ARR for arrival rate or DEP for departure rate (Departure rate is only relevant to change the CDM rate if CDM Plugin in use).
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

<img width="575" height="795" alt="image" src="https://github.com/user-attachments/assets/fa5d3a51-40ec-4f22-abb1-4e9474bdfa39" />

- ID: Identification of the Traffic Volume. Must be unique and starting with 2 letters of your FIR. Example LE-TEST
- Booking Position: Unique position which will activate the TV when booked in the VATSIM booking system (NOT recommended while using Scenarios).
- Notes: Additional Information for your own clarifications. Generally for explanation of what the TV covers or its activation.
- Status: Status to be set (Active/Disabled/Invisible).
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


## Scenarios
<img width="1354" height="414" alt="image" src="https://github.com/user-attachments/assets/04a07c6d-4f54-41a2-b726-80aa7cc2cf73" />

An scenario requires the following values:

<img width="850" height="704" alt="image" src="https://github.com/user-attachments/assets/2cbb1b1d-a816-4811-9df1-1a28f02322b4" />

- Scenario ID: Identification of the Scenario. Must be unique and starting with 2 letters of your FIR. Example LE-SCE1
- Active: Yes or not Active after creation/edit.
- Time Frames: Selection of days and time-frames for the activation of the scenario. Several periods can be created.
- Positions (MUST): All the positions here MUST be booked to automatically activate the scenario based on the official VATSIM booking system.
- Positions (ONE OR MORE): One or more positions here should be booked to automatically activate the scenario based on the official VATSIM booking system.
- NO Positions (MUST NOT): All the positions here MUST NOT be booked to automatically activate the scenario based on the official VATSIM booking system.
- Use bookable positions: Bookable positions functionallity enabled/disabled.
- Description: Internal description of what the Scenario does or other relevant notes/remarks.
- Traffic Volumes:
   - Check the required Traffic Volumes to be used for the scenario with the left checkbox.
   - Set required Entries/Occupancy capacities values or disable them.
- Airports:
   - Check the required Airports to be used for the scenario with the left checkbox.
   - Set required capacity value or disable them.

When finished, Save the scenario by pressing:

<img width="125" height="43" alt="image" src="https://github.com/user-attachments/assets/c0ec019d-9c98-435f-b9ad-6cdff2f4d5cc" />
