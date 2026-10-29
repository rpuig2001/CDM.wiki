# vIFF API Documentation

- API Url: https://api.viffsys.com
- API Docs: https://api.viffsys.com/docs

# vIFF API: Developer FAQ

Answers for developers building radar displays, flight strips, pilot EFBs and airport CDM services.

**API base URL:** `https://api.viffsys.com`

## Which endpoint should I use to look up a flight?

Use `GET /ifps/callsign?callsign=DLH123`.

```http
GET /ifps/callsign?callsign=DLH123
Host: api.viffsys.com
```

If the response contains flight data, the flight has been processed by vIFF. Display the times and status actually provided; the existence of a record does not mean the flight has a CTOT.

## I display every departure at an airport. Do I need a request for each callsign?

No. Use `GET /ifps/depAirport?airport=EKCH`. It returns the airport's departures, including CTOT and available CDM information. Use `/ifps/arrAirport?airport=EKCH` for arrivals.

Reserve callsign lookups for individual flights or targeted refreshes rather than duplicating the whole airport poll.

## How often should I poll?

**Every 30 seconds is a suitable default.** Airport integrations can poll departures every 15-30 seconds. A 10-15 second interval can be used when faster updates are needed; coordinate high-volume usage with the project team.

Avoid overlapping requests. For a departure-status display, stop polling that flight once it is airborne.

## Should I ignore flights when ATC is offline?

No. vIFF processes flights with ATC online and offline. Pilots should still be able to view their status and update their intended off-block time without ATC.

Do not use ATC presence as the condition for displaying a CTOT or querying a flight.

## Should I query only airports returned by `/airport`?

No. `/airport` lists current master airports, not all airports whose departures can receive vIFF information. Do not use it as an eligibility list. Query departing flights on the ground even if their airport is absent.

## My API key is included, but the request returns 401. What should I check?

Check that the header is named **`x-api-key`**, not `x-cdm-apikey`, and that the key is valid for the endpoint you are calling.

```http
x-api-key: YOUR_API_KEY
```

If the header and key are correct, ask the project team to check your permissions. Do not keep retrying an authentication failure as if it were a temporary flight-data delay.

## Does an API key allow me to call every write endpoint?

No. Permissions are endpoint-specific. A key that can request an off-block update may not be allowed to publish CDM data, register a master or change operational state.

Describe your intended operations when requesting a key. Keep it on your backend; do not publish it in source code, browser JavaScript or logs.

## Do POST parameters go in the URL or in a JSON body?

The requests covered here use **URL query parameters with an empty POST body**. URL-encode the values, including slash-delimited DPI commands.

For `/ifps/dpi`, confirm the command parameter against the [current API documentation](https://github.com/rpuig2001/CDM/wiki/CDM-API-Documentation): integration examples use both `cdmSts` and `value`, and support for both names has not been established. Do not send both or assume they are interchangeable.

## What is OBT?

**OBT is Off Block Time -> vIFF's value for the internal processing (considering a Take Of Time of OBT+taxi - In case CTOT is not available).
If OBT is empty, "EOBT" should be used instead.

Use the updated OBT supplied by vIFF for network timing. Do not depend on the legacy top-level `tobt` read field. This does not remove the separate `tobt` parameter used when publishing airport CDM data through `/ifps/setCdmData`.

## When should my application display a CTOT?

When the flight response supplies one. CTOT is the **Calculated Take-Off Time**: the flight should take off between **5 minutes before and 10 minutes after** it.

For example, a CTOT of `1200` gives a take-off window of **11:55-12:10 UTC**. It is not a pushback time. A processed flight without a CTOT should not be shown as having a slot.

Also show suspensions and available start-up/off-block information so the pilot knows what action is needed.

## How to get the off block time for my application/tool?

(If isCdm == TRUE) use cdm.tsat.

(If isCdm == FALSE AND ctot != “”) use CTOT-taxi.

(If isCdm == FALSE AND ctot == “” AND obt != “”) use OBT.

(If isCdm == FALSE AND ctot == “” AND obt == “”) use EOBT.

## How does a pilot submit a new off-block time from my EFB?

Send a `POST /ifps/dpi` request for the callsign, using the command **`REQTOBT/<HHMM>/PILOT`** and your API key. For example, `REQTOBT/1015/PILOT` requests **10:15 UTC**.

This operation applies at CDM and non-CDM airports, with ATC online or offline.

Read the flight state before and after the request using `/ifps/callsign`. Display returned values as confirmed state; do not replace a TSAT with the pilot's typed off-block time.

## Should I allow off-block editing only when OBT is missing or the flight is FLS?

No. **Keep it editable.** Pilots may need to move their time earlier or later even when their flight is not suspended.

## What does FLS mean, and what should I tell the pilot?

FLS means **flight suspension**. If the flight has not moved as expected and its off-block time is no longer realistic, prompt the pilot to submit an updated time as soon as possible.

Check the suspension reason as well: a route-related suspension requires a route correction, not just an off-block update. See the [ATFCM status reference](https://github.com/rpuig2001/CDM/wiki/vIFF-%E2%80%90-(IFPS)-Process-of-the-flight-Path#atfcm-status).

## Why does an off-block update sometimes take longer to appear?

When **`isCdm` is true**, the airport has active ATC A-CDM handling. The request must pass through the airport CDM process, so updated CDM times can arrive later.

For non-CDM flights, or when airport CDM handling is not active, vIFF updates the off-block time directly. Keep polling for server state rather than treating a local edit as confirmation that all CDM times have been recalculated.

## I am replacing the plugin with my own CDM backend. What do I need to implement?

Your backend must calculate airport sequencing and publish the results, not just request new off-block times. Arrange the necessary write permissions and airport configuration with the project team.

| Task | Endpoint |
| --- | --- |
| Register and release the master using `airport` and `position` | `POST /airport/setMaster`, `POST /airport/removeMaster` |
| Read departures, CTOTs and pilot requests | `GET /ifps/depAirport?airport=EKCH` |
| Read departure capacity restrictions | `GET /etfms/restrictions?type=DEP` |
| Publish calculated times | `POST /ifps/setCdmData` |
| Send permitted operational updates | `POST /ifps/dpi` |

`/etfms/restrictions` returns capacity restrictions, not the list of flights that have been restricted.

## What format should I send to `/ifps/setCdmData`?

Send query parameters for `callsign`, `tobt`, `tsat`, `ttot`, `ctot`, `reason`, `asrt` and `depInfo`, using the endpoint's time formats:

| Parameters | Format | Example |
| --- | --- | --- |
| `tobt`, `tsat`, `ttot` | `HHMMSS` UTC | `101500` for 10:15:00 UTC |
| `ctot`, `asrt` | `HHMM` UTC | `1015` for 10:15 UTC |
| `depInfo` | `<runway>/<SID>` | Use the actual runway and SID. |

Do not apply six-digit formatting to every field. DPI time commands use `HHMM`, not `HHMMSS`.

## Where should the `reason` value come from?

Use **`atfcmData.mostPenalisingRegulation`** from the vIFF flight data and publish the latest vIFF CTOT alongside it. `cdmData.reason` normally mirrors this regulation, but the ATFCM field is the source to use.

Do not send empty `ctot` or `reason` values expecting them to preserve existing data. Empty-value clearing/preservation behavior is not confirmed here; agree the no-slot case with the API owner before shipping it.

## Which DPI command values do airport integrations use?

The following commands apply to appropriately authorized airport integrations, not automatically to pilot keys:

See the [DPI reference](https://github.com/rpuig2001/CDM/wiki/vIFF-%E2%80%90-(ETFMS)-Calculate-restrictions#dpis) for the supported operations. Do not invent clearing commands by extrapolating from another command's format.

## Why does my airport master registration keep disappearing?

Use an **online controller callsign** as the position by default. A position that is not online can be removed automatically.

If your backend needs a persistent service name, arrange an exception and take responsibility for releasing the master. `FlightStrips` has a specific exception; it does not mean every arbitrary service name is exempt.

## Can I manually create a CTOT to test my client?

Not a **vIFF network-assigned CTOT**. A manual time in the CDM plugin is a local sequencing value, not a network slot generated by vIFF's flow-management calculation.

Ask Roger to arrange a suitable slot scenario. Do not use a local manual time as proof that your client correctly retrieves network CTOTs.

## A write returns `false` just after the pilot connects. Is my request wrong?

**Not necessarily. The flight may not exist in vIFF yet.** vIFF ingests the VATSIM feed every minute, so your application can see a newly connected aircraft before vIFF has processed it.

Check whether the flight is readable from vIFF. If it is still connected but not processed yet, retry the latest applicable update on your normal polling cycle rather than immediately looping. This initial delay is commonly around a minute, not a guaranteed deadline.

Do not treat every `false` as a missing flight. If the flight is already processed and the failure persists, retain the request details and report it. Distinguish a boolean rejection from an HTTP or authentication error.

## Should I retry failed writes until they succeed?

Retry temporary missing-flight failures at a paced interval while the update remains relevant. Keep only the latest intended value: an old OBT retry must not overwrite a newer edit.

Stop or escalate if the aircraft disconnects, the operation becomes obsolete, authentication fails, or the failure persists. Do not replay operational events indefinitely against a callsign that might later belong to another flight.

## Why does the API still return a disconnected aircraft?

Flight records can remain for **15 minutes after disconnection**. A returned record is not proof that the aircraft is still online.

Use your live VATSIM data source for aircraft presence. Do not update your own `LastSeenUTCDateTime` merely because a vIFF lookup succeeds; otherwise, polling can keep disconnected aircraft in your cache.

## How can I explain why a flight received a CTOT?

Read **`atfcmData.mostPenalisingRegulation`**. It identifies the regulation driving the principal constraint. Use `atfcmData.regulations` when you need the full list of applicable regulations rather than just the most penalising one.

Do not infer the cause solely from the departure airport: a flight can be affected by en-route capacity or other applicable measures.

## I already read ECFMP measures. Why would I also need vIFF?

**ECFMP gives you the measures; vIFF gives you their supported flight-specific effects.** vIFF processes flight plans, applies supported capacity measures and route restrictions, and returns CTOTs, status and applicable regulations for a flight.

Use the [ECFMP calculation reference](https://github.com/rpuig2001/CDM/wiki/vIFF-%E2%80%90-(ETFMS)-Calculate-restrictions#ecfmp-calculations) and [route-restriction reference](https://github.com/rpuig2001/CDM/wiki/vIFF-%E2%80%90-(IFPS)-Process-of-the-flight-Path#ecfmp-restrictions) to distinguish those cases.

## How can I monitor the health of vIFF?

Query GET /healthz (or /health). No API key is required.

HTTP 200: the API responds and successfully retrieves the current timestamp from MongoDB.
HTTP 503: the database check failed, returned an invalid response, or exceeded three seconds.
No response or connection error: the service may be unreachable.
For more detail, query GET /health/stats. It includes current issues, check success rates, response latency, and recent incidents with recovery times. Background checks run every 30 seconds.

We recommend an external uptime monitor polling /healthz every 30–60 seconds. Built-in history resets when the instance restarts and covers API/database checks, not every background task or upstream service.