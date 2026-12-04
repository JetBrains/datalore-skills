# Datalore Run API Reference

This document covers the public run API used by the `scripts/datalore notebook run ...`, `notebook runs`, `notebook schedule ...` and
`notebook schedules` commands. A run executes all cells of a notebook in a fresh computation, either started by hand or by a schedule.

## Base URL and authorization

- Run API: `https://<host>/api/run/v1`
- Bearer token with at least `NOTEBOOK_API` scope.
- Access is checked on the notebook: reading needs read access; starting and deleting runs and creating, changing and deleting schedules need
  write access (a workspace token with Create or Full access). A token restricted to one notebook cannot reach other notebooks.
- A notebook that does not exist or is not accessible gives HTTP 404; a readable notebook without write access gives HTTP 403.
- Invalid requests give HTTP 400 with a plain-text explanation.
- Times are epoch milliseconds as strings. Absent values are omitted.

## Runs

### `POST /notebook`

Starts a run and returns its ID. The run record exists when the response arrives.

```json
{
  "notebookId": "<ownerId>/<notebookId>",
  "updateReport": "never",
  "parameters": [{"name": "region", "value": "EU"}]
}
```

- `updateReport`: `"on success"` updates the published report when the run succeeds; `"never"` (default) does not.
- `parameters`: values for the notebook's single-value controls, by variable name. Names that match no control are accepted without an error.
- Optional `directFileStorageWrite` (boolean) and `runStartupOptions`
  (`{"allowOnDemandStartup": bool, "instanceWaitingTimeoutSeconds": int}`) are not set by the CLI.

Response: `{"runId": "<run-id>"}`.

### `GET /{runId}`

Returns the run:

```json
{
  "runId": "<run-id>",
  "userId": "<user-id>",
  "notebookId": "<ownerId>/<notebookId>",
  "startTime": "1764245403000",
  "endTime": "1764245460000",
  "runConfigurationId": "<schedule-id>",
  "success": false,
  "statusDescription": "Startup failed",
  "updateReport": "never",
  "artifacts": [{"name": "<name>", "path": "<path>", "isMainResult": true}],
  "readOnly": false,
  "parameters": [{"name": "region", "value": "EU"}],
  "status": "COMPLETED",
  "baseArtifactsPath": "runs/run_2025_11_27__12_10_03"
}
```

- `status`: `RUNNING`, `COMPLETED` or `LOST`. A finished run is `COMPLETED`; check `success` for its result. A run whose startup failed is
  `COMPLETED` with `success: false`. `LOST` is set when the server restarts during a run: it submits the notebook again as a new run with a
  new run ID and marks the old run `LOST` with `success: false`.
- `runConfigurationId` is the schedule that started the run; it is absent for a run started by hand.
- `readOnly` is true when the caller cannot write the notebook.

### `GET /runs?notebookId=<ownerId>/<notebookId>`

Returns the runs of the notebook, manual and scheduled, oldest first, as an array of the objects above.

### `DELETE /{runId}`

Stops the run if it is running, deletes its artifact files and deletes the run record. There is no way to stop a run and keep its record.

## Schedules

A schedule runs the notebook by a cron expression of 5 fields (minute, hour, day of month, month, day of week) in its time zone.

```json
{
  "scheduleId": "<schedule-id>",
  "notebookId": "<ownerId>/<notebookId>",
  "name": "Daily",
  "schedule": "0 9 * * 1-5",
  "timezone": "Europe/Berlin",
  "enabled": true,
  "nextRunTime": "1764320400000",
  "updateReport": "on success",
  "parameters": [{"name": "region", "value": "EU"}],
  "lastRunId": "<run-id>"
}
```

- `enabled` is false for a schedule that is switched off, and for every schedule when the plan of the user does not include scheduling.
- `nextRunTime` is absent for a schedule that is switched off.

### `GET /schedules?notebookId=<ownerId>/<notebookId>`

Returns the schedules of the notebook as an array.

### `POST /schedules`

Creates a schedule and returns it. `notebookId` and `schedule` are required. Defaults: `name` `""`, `timezone` `"UTC"`, `enabled` `true`,
`updateReport` `"never"`, no `parameters`.

```json
{
  "notebookId": "<ownerId>/<notebookId>",
  "schedule": "0 9 * * 1-5",
  "timezone": "Europe/Berlin",
  "name": "Daily",
  "enabled": true,
  "updateReport": "on success",
  "parameters": [{"name": "region", "value": "EU"}]
}
```

HTTP 400 when the cron expression, the time zone (a region ID such as `Europe/Berlin`, not an offset) or `updateReport` is invalid, and when the plan of the user forbids the schedule: it has
too many active schedules, the schedule runs too often, or scheduling is not available.

### `POST /schedules/{scheduleId}`

Changes a schedule and returns it. The body has the fields of `POST /schedules` except `notebookId`; a field that is absent keeps its value.
`"enabled": false` switches the schedule off without deleting it. Notifications, the startup options, the number of runs to keep and other
settings made in the Datalore UI are kept.

### `DELETE /schedules/{scheduleId}`

Stops the running runs of the schedule and deletes it.
