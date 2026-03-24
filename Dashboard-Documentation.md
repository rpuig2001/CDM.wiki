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

