# Local CDM - CDMServer Sync

## TOBT
Every time we update the TSAT or TOBT:
1. A request will be sent: `?callsign=EFW4YR&taxi=10&tobt=1901&cdmSts=''`.
2. A recalculation in the server will be triggered with a new TTOT (tobt+taxi).
3. Recalculation might take some time (more than 5 seconds, it would be considered too slow) that's why we see `....` after the 1st action.
4. The recalculation will do:
- Airspaces and Destination airport calculation.
- Move airspace data starting at the given TSAT+TAXI.
- Set cdmSts to '' if flight was 'SUSPENDED'.

## EOBT
Modifying the EOBT will modify the EOBT of the cdm Server (using the cdmSts ex. EOBT/1345) and will trigger a ctot re-calculation.

## AOBT
Together with ASAT, when ASAT is set, AOBT is sent to the server (using the cdmSts ex. AOBT/1345).

## Local CDM Status
When the flight is Suspended due to missing TSAT, TOBT, etc. Then:
1. A request will be sent: `?callsign=VLG49CR&cdmSts=SUSP
2. Flight will keep Suspended, and this aircraft will not be triggered anymore for new re-calculations until the status "SUSP" disappears.

## Network CDM Status
### PRIO
We can give TOP priority to a flight in order to avoid possible restrictions as much as possible by setting PRIO.
Request will be sent: `?callsign=VLG49CR&cdmSts=PRIO

### REA
In case of a flight with a CTOT, to avoid the CTOT to increase and look the earlier possible gap. Ready (REA) status can be sent.
Request will be sent: `?callsign=VLG49CR&cdmSts=REA

##Pilot TOBT update
In case a pilot updates their TOBT in: https://vats.im/vdgs, then the TOBT will be automatically updated in the Local CDM.