# Datalore Workspace API Reference

This document covers the current user/workspace-oriented public APIs used by the repository-local
`tools/skills/datalore-notebook/scripts/datalore` CLI.

## Base URLs

- User API: `https://<host>/api/user_public/v1`
- Workspace API: `https://<host>/api/workspaces/v1`
- Data App API: `https://<host>/api/data-apps/v1/app/<ownerId>/<appId>`

Derive `<host>` from any notebook or workspace URL in the same Datalore deployment.

## Authorization scopes

- `USER_BASIC`
  Required for `GET /api/user_public/v1/workspaces`. Any token whose scope covers `USER_BASIC` may call this endpoint, including `USER_BASIC`,
  `NOTEBOOK_API`, and `WORKSPACE`.
  The response always lists the caller's own workspaces; the token resource filter does not change the result set.

- `WORKSPACE`
  Required for Workspace API endpoints. `USER_FULL` also covers this scope. The required auth access depends on the endpoint: `READ` for reads,
  `CREATE` for folder/notebook creation, and `FULL` for destructive operations and database-query execution.

Every Workspace API endpoint requires an explicit `workspaceId=<ownerId>/<workspaceId>` query parameter. The server does not infer the target
workspace from the token resource filter; normal scope, auth-access, and workspace-access checks still apply.

## Identifier formats

- `workspaceId` query/auth values use the string form `<ownerId>/<workspaceId>`.
- `folderId` query values use the string form `<ownerId>/<folderId>`.
- `notebookId` query values use the string form `<ownerId>/<notebookId>`.

In JSON responses, IDs are returned as structured objects rather than slash-joined strings.

---

## `GET /workspaces` — List own workspaces

**Base URL:** `https://<host>/api/user_public/v1`

Returns the caller's own workspaces.

**Authorization**

- `USER_BASIC`
- any token whose scope covers `USER_BASIC` (`USER_BASIC`, `NOTEBOOK_API`, `WORKSPACE`, `USER_FULL`, `ADMIN_FULL`)
- resource filters do not narrow this response

**Response**

Returns a JSON array of workspace objects.

Top-level fields:

| Field              | Type             | Description                                         |
|--------------------|------------------|-----------------------------------------------------|
| `workspace`        | object           | Workspace properties                                |
| `owner`            | object           | Serialized `UserPublicInfo` for the workspace owner |
| `accessLevel`      | string           | Effective access level for the caller               |
| `accessorId`       | string or `null` | Caller user ID                                      |
| `isSharedWithTeam` | boolean          | Whether the workspace is team-shared                |
| `isCreatedFromGit` | boolean          | Whether the workspace is a Git workspace            |

`workspace` fields:

| Field               | Type          | Description                                   |
|---------------------|---------------|-----------------------------------------------|
| `id`                | object        | Workspace ID                                  |
| `homeFolderId`      | object        | Home folder ID                                |
| `trashFolderId`     | object        | Trash folder ID                               |
| `reportsFolderId`   | object        | Reports folder ID                             |
| `name`              | string        | Workspace name                                |
| `color`             | object/string | Serialized workspace color                    |
| `isDefault`         | boolean       | Whether this is the private/default workspace |
| `publicAccessLevel` | string        | Public access level                           |
| `isEmpty`           | boolean       | Whether the workspace is empty                |

Illustrative response:

```json
[
  {
    "workspace": {
      "id": {"ownerId": "alice", "internalId": "ws123"},
      "homeFolderId": {"ownerId": "alice", "id": "home123"},
      "trashFolderId": {"ownerId": "alice", "id": "trash123"},
      "reportsFolderId": {"ownerId": "alice", "id": "reports123"},
      "name": "Analysis",
      "isDefault": false,
      "publicAccessLevel": "NONE",
      "isEmpty": false
    },
    "owner": {
      "id": "alice",
      "name": "Alice"
    },
    "accessLevel": "OWNER",
    "accessorId": "alice",
    "isSharedWithTeam": false,
    "isCreatedFromGit": true
  }
]
```

---

## `GET /entries` — List direct entries in the workspace home folder

**Base URL:** `https://<host>/api/workspaces/v1`

Returns only the direct children of the explicitly selected workspace's home folder.

**Authorization**

- `WORKSPACE` with at least `READ` auth access
- `USER_FULL` tokens are also supported

**Query parameters**

| Param         | Required | Description                                    |
|---------------|----------|------------------------------------------------|
| `workspaceId` | yes      | Workspace ID in `<ownerId>/<workspaceId>` form |

**Response**

Returns a JSON array of workspace entry objects.

Entries can be folders, notebooks and data apps. The CLI command `workspace entries --recursive` also lists the entries of every
folder through `GET /folder-entries`, indented under the folder, up to 500 entries in total.

Common top-level fields:

| Field | Type | Description |
|-------|------|-------------|
| `entity` | object | Serialized entity payload |
| `favorite` | boolean | Favorite marker |

For folder entries, the response also includes:

| Field | Type | Description |
|-------|------|-------------|
| `accessLevel` | string | Effective folder access |

For notebook entries, the response also includes:

| Field | Type | Description |
|-------|------|-------------|
| `personalAccessLevel` | string | Effective notebook access |
| `reportId` | object or `null` | Published report ID, if any |

Folder entity fields:

| Field              | Type             | Description      |
|--------------------|------------------|------------------|
| `entityId`         | object           | Entity ID        |
| `parentId`         | object or `null` | Parent folder ID |
| `workspaceId`      | object           | Workspace ID     |
| `name`             | string           | Folder name      |
| `modificationTime` | integer          | Unix millis      |
| `createdBy`        | string or `null` | Creator user ID  |

Notebook entity fields:

| Field                           | Type             | Description          |
|---------------------------------|------------------|----------------------|
| `id`                            | object           | Entity ID            |
| `parentId`                      | object           | Parent folder ID     |
| `workspaceId`                   | object           | Workspace ID         |
| `name`                          | string           | Notebook name        |
| `modificationTime`              | integer          | Unix millis          |
| `kernelType`                    | string           | Computation mode     |
| `instanceTypeId`                | string or `null` | Instance type        |
| `instanceStartupOptions`        | object or `null` | Startup options      |
| `runInBackgroundTimeoutSeconds` | integer          | Background timeout   |
| `language`                      | string           | Notebook language    |
| `languageVersion`               | string or `null` | Language version     |
| `kernelName`                    | string           | Kernel name          |
| `publicAccess`                  | string           | Public access level  |
| `createdBy`                     | string or `null` | Creator user ID      |
| `commentsEnabled`               | boolean          | Comments toggle      |
| `isSample`                      | boolean          | Sample notebook flag |

---

## `GET /reports?workspaceId=<ownerId>/<workspaceId>` — List all reports in the workspace

**Base URL:** `https://<host>/api/workspaces/v1`

Returns all published reports (both static and interactive) belonging to the specified workspace.

**Authorization**

- `WORKSPACE` with at least `READ` auth access
- `USER_FULL` tokens are also supported

**Query parameters**

| Param         | Required | Description                                    |
|---------------|----------|------------------------------------------------|
| `workspaceId` | yes      | Workspace ID in `<ownerId>/<workspaceId>` form |

**Response**

Returns a JSON array of report entity view models. Each report includes standard entity fields (id, name, modificationTime, etc.) along with
report-specific fields such as `fullWidth`, `reportFormat`, `isPublic`, and `publishedFrom`.

---

## `GET /report?workspaceId=<ownerId>/<workspaceId>&entityId=<ownerId>/<reportId>` — Read a report as its viewers see it

**Base URL:** `https://<host>/api/workspaces/v1`

Returns the cells of a published report with the outputs stored when it was published. Interactive reports are not run.

**Authorization**

- `WORKSPACE` with at least `READ` auth access
- `USER_FULL` tokens are also supported

**Query parameters**

| Param         | Required | Description                                    |
|---------------|----------|------------------------------------------------|
| `workspaceId` | yes      | Workspace ID in `<ownerId>/<workspaceId>` form |
| `entityId`    | yes      | Report ID in `<ownerId>/<reportId>` form       |

**Behavior**

- The entity must be a report that belongs to the explicitly selected workspace, and the caller must have read access to it; otherwise the
  response is `404`.
- Only what a report viewer sees is returned, whether or not the report allows downloading and editing a copy: hidden code and hidden
  outputs are erased, cells the report layout does not show are left out, and cells come in layout order (tabs, then rows, then top to bottom
  and left to right within a row).
- A static report without a layout (for example, an imported notebook) shows all cells of all sheets in notebook order.
- Outputs have the same total size budget as `POST /api/notebook/v1/cells` with `includeOutputs`, and here it also counts stdout, stderr
  and errors: from the first cell that exceeds it, cells come without them and `outputsTruncatedFromCellId` names that cell.

**Response**

| Field                        | Type    | Description                                                                         |
|------------------------------|---------|-------------------------------------------------------------------------------------|
| `reportType`                 | string  | `STATIC` or `INTERACTIVE`                                                           |
| `reportId`                   | string  | Report ID in `<ownerId>/<reportId>` form                                            |
| `name`                       | string  | Report name                                                                         |
| `description`                | string  | Report description; omitted when empty                                              |
| `modifiedAt`                 | string  | Last modification time, ISO-8601 UTC                                                |
| `sourceNotebookId`           | string  | Notebook the report was published from; omitted for imported and chat-saved reports |
| `hiddenPartsRemoved`         | boolean | Whether cells, code, or outputs of the report content were left out                 |
| `cells`                      | array   | Cells in report order                                                               |
| `outputsTruncated`           | boolean | Whether the outputs budget was exceeded                                             |
| `outputsTruncatedFromCellId` | string  | First cell whose outputs were dropped; omitted when nothing was dropped             |

`cells` items:

| Field      | Type   | Description                                                                                     |
|------------|--------|-------------------------------------------------------------------------------------------------|
| `cellId`   | string | Cell ID                                                                                         |
| `cellType` | string | Cell type, for example `CODE`, `MD`, `SQL`, `CONTROL`, `PLOT`, `METRIC`, `TABLE`               |
| `source`   | string | Cell text; empty when the code is hidden or the report does not show it (charts, metrics)       |
| `outputs`  | object | Stored outputs in the shape of the Notebook API cell outputs response (`executionStatus`, `stdout`, `outputs`, ...) |
| `tabId`    | string | Report tab the cell is on; omitted in a static report without a layout                          |
| `tabName`  | string | Name of that tab                                                                                |
| `rowId`    | string | Layout row of the cell; cells with the same `rowId` are side by side                            |

Illustrative response:

```json
{
  "reportType": "STATIC",
  "reportId": "alice/report123",
  "name": "Quarterly sales",
  "modifiedAt": "2026-11-24T10:00:00Z",
  "sourceNotebookId": "alice/notebook123",
  "hiddenPartsRemoved": true,
  "cells": [
    {
      "cellId": "cell1",
      "cellType": "CODE",
      "source": "",
      "outputs": {
        "cellId": "cell1",
        "executionStatus": "VALID",
        "executionCount": 3,
        "outputs": [{"outputType": "LAST_EXPRESSION", "text": "42", "truncated": false}],
        "stdoutTruncated": false,
        "stderrTruncated": false,
        "errorTracebackTruncated": false
      }
    }
  ],
  "outputsTruncated": false
}
```

---

## `GET /folder-entries?workspaceId=<ownerId>/<workspaceId>&folderId=<ownerId>/<folderId>` — List direct entries in a folder

**Base URL:** `https://<host>/api/workspaces/v1`

Returns only the direct children of the specified folder.

**Authorization**

- `WORKSPACE` with at least `READ` auth access
- `USER_FULL` tokens are also supported

**Query parameters**

| Param         | Required | Description                                    |
|---------------|----------|------------------------------------------------|
| `workspaceId` | yes      | Workspace ID in `<ownerId>/<workspaceId>` form |
| `folderId`    | yes      | Folder ID in `<ownerId>/<folderId>` form       |

**Behavior**

- The folder must exist.
- The folder must belong to the explicitly selected workspace.
- The caller must have read access to the folder and workspace.

**Response**

Same workspace-entry shape as `GET /entries`.

---

## `POST /folder` — Create a folder

**Base URL:** `https://<host>/api/workspaces/v1`

Creates a new folder in the specified parent folder (or the workspace home folder if `parentId` is omitted).

**Authorization**

- `WORKSPACE` with at least `CREATE` auth access
- `USER_FULL` tokens are also supported

**Query parameters**

| Param         | Required | Description                                                                        |
|---------------|----------|------------------------------------------------------------------------------------|
| `workspaceId` | yes      | Workspace ID in `<ownerId>/<workspaceId>` form                                     |
| `name`        | yes      | Folder name                                                                        |
| `parentId`    | no       | Parent folder ID in `<ownerId>/<folderId>` form; defaults to workspace home folder |

**Response**

Returns a JSON entity ID object for the created folder.

---

## `POST /notebook` — Create a notebook

**Base URL:** `https://<host>/api/workspaces/v1`

Creates a new notebook in the specified parent folder (or the workspace home folder if `parentId` is omitted).
The API uses the configured default base environment if it supports the requested language. Otherwise, it selects a compatible base environment
when one is available.

**Authorization**

- `WORKSPACE` with at least `CREATE` auth access
- `USER_FULL` tokens are also supported

**Query parameters**

| Param         | Required | Description                                                                        |
|---------------|----------|------------------------------------------------------------------------------------|
| `workspaceId` | yes      | Workspace ID in `<ownerId>/<workspaceId>` form                                     |
| `name`        | yes      | Notebook name                                                                      |
| `language`    | yes      | Notebook language, such as `PYTHON`, `IR` (R), `KOTLIN`, or `SCALA`                   |
| `parentId`    | no       | Parent folder ID in `<ownerId>/<folderId>` form; defaults to workspace home folder |

**Response**

Returns a JSON entity ID object for the created notebook.

---

## `GET /report/output/image?workspaceId=<ownerId>/<workspaceId>&entityId=<ownerId>/<reportId>&cellId=<cellId>&outputIndex=<n>` — Get the image of a report output

**Base URL:** `https://<host>/api/workspaces/v1`

Returns the bytes of a `PLOT` output of a report cell with its `Content-Type` (`image/png`, `image/jpeg` or `image/gif`). `outputIndex` is the
zero-based position of the output in the cell's `outputs.outputs` of `GET /report`. The CLI command
`workspace report <report-id> image <cell-id> <output-index> [-o FILE]` saves it to a file, by default `<cell-id>-<output-index>.<ext>`.

With `sessionId=<id>` the image comes from the live results of that report session instead of the published report; `410` when the
session has expired.

Authorization is the same as for `GET /report`. Returns `404` when the report is not found, a report viewer does not see the cell or its
output, or the output at that position is not a `PLOT`.

---

## `GET /report/output/table?workspaceId=<ownerId>/<workspaceId>&entityId=<ownerId>/<reportId>&cellId=<cellId>&outputIndex=<n>` — Get the whole table of a report output

**Base URL:** `https://<host>/api/workspaces/v1`

Returns the table stored with the report for a `TABLE` output with `fullData: true` as `text/csv`: a header row with the column names,
then the rows. A report keeps the whole table of its Table and Chart cells (up to 100,000 rows); for a dataframe shown by a code cell
only the preview in `text` exists. The CLI command `workspace report <report-id> table <cell-id> <output-index> [-o FILE]` saves it to
a file, by default `<cell-id>-<output-index>.csv`.

With `sessionId=<id>` the table comes from the live results of that report session instead of the published report; `410` when the
session has expired.

Authorization is the same as for `GET /report`. Returns `404` when the report is not found, a report viewer does not see the cell or its
output, or the output at that position has no stored table.

---

## `/report/session/...` — Use an interactive report as a viewer

**Base URL:** `https://<host>/api/workspaces/v1`

A session is the viewer's own running copy of an interactive report: its kernel, its control values and its live results. It is what
the report page opens in a browser. The published report and the sessions of other viewers are not affected.

**Authorization**

- Bearer token with `workspace` scope and Read access for the requested workspace is enough, as for `GET /report`.
- The user must be able to read the report. A session can be used only by the user who opened it.

All endpoints take `workspaceId=<ownerId>/<workspaceId>` and `entityId=<ownerId>/<reportId>` as query parameters, and all but `open` take
`sessionId`. Each call keeps the session alive for 5 more minutes; after 5 minutes without calls the server stops it.

| Endpoint                               | Extra parameters                                         | What it does                                                                                   |
|----------------------------------------|----------------------------------------------------------|------------------------------------------------------------------------------------------------|
| `POST /report/session/open`            | `sessionId` (optional, the session used before)          | Continues that session if it is still running, otherwise starts a new one and its kernel.      |
| `GET /report/session/status`           |                                                          | Returns the session.                                                                           |
| `POST /report/session/run`             | `timeoutMs` (optional)                                   | Recalculates the whole report with the current control values.                                 |
| `POST /report/session/interrupt`       |                                                          | Interrupts the running recalculation.                                                          |
| `POST /report/session/close`           |                                                          | Stops the session and releases its machine; answers `204`.                                     |
| `GET /report/session/outputs`          |                                                          | Returns the live results in the shape of `GET /report`.                                        |
| `GET /report/session/controls`         |                                                          | Lists the visible controls and run buttons with their current values.                          |
| `GET /report/session/control/options`  | `cellId`, `index`                                        | Returns `items` of a drop-down or `min`, `max`, `step` of a slider as the kernel evaluates them. |
| `POST /report/session/control/set`     | `cellId`, `index`, `value` (repeatable), `endValue`, `timeoutMs` | Stores a new value; in a `REACTIVE` report also recalculates the cells that depend on it. |
| `POST /report/session/press`           | `cellId`, `timeoutMs` (optional)                         | Presses a run button.                                                                          |

`open`, `status`, `run`, `interrupt`, `control/set` and `press` return the session:

```json
{
  "sessionId": "oremxdkLtAUeWhJrNDwyPx",
  "reportId": "<ownerId>/<reportId>",
  "computationMode": "REACTIVE",
  "kernelState": "READY",
  "restored": null,
  "run": {
    "state": "FINISHED",
    "runningCellIds": [],
    "errorCellIds": [],
    "message": null
  }
}
```

- `kernelState`: `NOT_READY` (the machine is starting or has stopped), `READY`, `BUSY`.
- `restored`: only in the response of `open` — `true` when the session given in `sessionId` continues, `false` for a new one.
- `run`: the last recalculation started through the API in this session, `null` when there was none. `state` is `STARTING` (waits for the
  kernel), `RUNNING`, `FINISHED`, `ERROR` (a cell failed; `errorCellIds` lists the failed cells a viewer sees, none when only hidden cells failed) or `FAILED` (it could not be started;
  `message` says why).
- `timeoutMs` (0–30000, default 30000) is how long `run`, `control/set` and `press` wait for the recalculation before answering; the
  recalculation goes on after that, and `status` shows how it ended.

A control in `GET /report/session/controls` and its value in `POST /report/session/control/set`:

| `type`     | In `controls`                                             | `control/set` parameters                         |
|------------|-----------------------------------------------------------|--------------------------------------------------|
| `text`     | `value`                                                   | `value`                                          |
| `checkbox` | `value`: `"true"` or `"false"`                            | `value=true` or `value=false`                    |
| `slider`   | `value`: a number as a string                             | `value`, within the slider bounds                |
| `dropdown` | `value`, or `values` and `multiselect: true`              | `value`; repeat `value` for a multiselect        |
| `date`     | `value`, plus `endValue` and `range: true` for a range    | `value`; `value` and `endValue` for a range      |
| `button`   | no value                                                  | use `POST /report/session/press`                 |

Each control also has `cellId`, `index` (its position in the cell) and `label`.

A new session starts with the published results and control values. Errors: `400` for a static report, an unknown or hidden cell or
control, or a value the control does not accept; `404` when the report is not found in the workspace; `409` when the kernel is not ready
for `control/options` or `interrupt`; `410` when the session has expired or does not belong to the user and the report — open a new one.

---

## `POST /database/query` — Execute a workspace database query

**Base URL:** `https://<host>/api/workspaces/v1`

Creates a database query using the supplied name and SQL text, then executes it immediately. The query content type is fixed to `text/plain` and the
result format is fixed to CSV.

**Authorization**

- `WORKSPACE` with `FULL` auth access
- `USER_FULL` tokens are also supported
- the caller must have write access to the selected workspace

**Query parameters**

| Param         | Required | Description                                    |
|---------------|----------|------------------------------------------------|
| `workspaceId` | yes      | Workspace ID in `<ownerId>/<workspaceId>` form |
| `databaseId`  | yes      | ID of a database scoped to that workspace      |
| `name`        | yes      | Name stored for the created database query     |

**Request body**

Send the SQL query as a raw string with `Content-Type: text/plain`.

```http
POST /api/workspaces/v1/database/query?workspaceId=alice/ws123&databaseId=db123&name=Recent%20orders
Content-Type: text/plain
Accept: text/csv

SELECT * FROM orders LIMIT 10
```

**Response**

Returns the query result as `text/csv`. It is streamed directly rather than wrapped in JSON.

**Behavior**

- Returns `404` when the database does not exist in the requested workspace.
- Creates a query record under the caller before executing it.
- Executes with `content_type=text/plain` and `response_content_type=csv`.

---

## `GET /api/data-apps/v1/app/<ownerId>/<appId>` — Show a data app

**Base URL:** `https://<host>/api/data-apps/v1/app/<ownerId>/<appId>`

Returns the app settings and runtime state. The CLI command is `workspace app <ownerId>/<appId>`.

**Authorization**

- any token or session; the caller must have read access to the app, otherwise the response is `403`

**Response**

`VfsDataAppDetails` JSON. Fields the CLI prints:

| Field                           | Type    | Description                                                    |
|---------------------------------|---------|----------------------------------------------------------------|
| `id`                            | object  | App ID                                                         |
| `name`                          | string  | App name                                                       |
| `attributes.startCommand`       | string  | Command that starts the app; empty without write access to the app or read access to its workspace |
| `attributes.httpPort`           | number  | Port the app listens on                                        |
| `attributes.enabled`            | boolean | Whether the app is meant to be running                         |
| `runtimeState.status`           | string  | `RUNNING`, `STARTING`, `STOPPED`, or `CRASHED`                 |
| `runtimeState.stateDescription` | string  | Explanation of the state, for example why the app crashed      |
| `runtimeState.errorCode`        | number  | Exit code of a crashed app                                     |
| `artifactExists`                | boolean | Whether the app has content (`content.zip`)                    |
| `accessLevel`                   | string  | The user's access to the app; a token may be granted less      |

---

## `POST /api/data-apps/v1/app/<ownerId>/<appId>/start`, `POST .../stop` — Start or stop a data app

`start` marks the app as enabled and starts it; an app that is already running is restarted, which disconnects its viewers.
`stop` marks it as disabled and stops it for everyone. Both return at once with the app details of
`GET /api/data-apps/v1/app/<ownerId>/<appId>`; a start takes up to a few minutes and runs on the machine of the app, at the
expense of its owner. The CLI commands are `workspace app <app-id> start` and `workspace app <app-id> stop`; check the
result with `workspace app <app-id>` until the status is `RUNNING` or `CRASHED`.

**Authorization**

- `WORKSPACE` scope with `FULL` auth access; `USER_FULL` tokens are also supported; a browser session is refused
- the caller must have write access to the app, otherwise the response is `403`
- a Datalore AI agent cannot start a stopped app: `409`

Returns `404` when the app is in the trash.

---

## `POST /api/workspaces/v1/data-app` — Create a data app

Creates a stopped data app without content and returns its ID; `PUT /api/data-apps/v1/app/<ownerId>/<appId>` then uploads the
content and starts the app. The CLI command `workspace create-app <name> --dir <dir>` does both and moves the app to the trash
when the upload fails.

**Authorization**

- `WORKSPACE` scope with `FULL` auth access; a Datalore AI agent is refused: it saves an app of its chat instead
- the caller must have write access to the workspace and to the parent folder

**Parameters**

| Param         | Required | Description                                             |
|---------------|----------|---------------------------------------------------------|
| `workspaceId` | yes      | Workspace ID (`<ownerId>/<workspaceId>`)                |
| `name`        | yes      | App name; made unique in the folder                     |
| `parentId`    | no       | Parent folder ID, default the workspace's home folder   |

Returns `404` when data apps are disabled on the server.

---

## `PUT /api/data-apps/v1/app/<ownerId>/<appId>` — Change a data app's settings and content

Takes a `multipart/form-data` body, also when it has no file, and returns the app details of
`GET /api/data-apps/v1/app/<ownerId>/<appId>`. The CLI commands are `workspace app <app-id> update` for the settings and
`workspace app <app-id> push` for the content.

**Authorization**

- `WORKSPACE` scope with `FULL` auth access; `USER_FULL` tokens are also supported
- the caller must have write access to the app, otherwise the response is `403`

**Form fields**, all optional; a field that is left out keeps its value

| Field                  | Description                                                                                       |
|------------------------|---------------------------------------------------------------------------------------------------|
| `name`                 | App name                                                                                          |
| `startCommand`         | Command that starts the app. Blank or left out together with `file` while the app has no content and keeps the command it was created with: chosen by the files, with `httpPort` when it is left out |
| `httpPort`             | Port the app listens on, 1–65535                                                                  |
| `enabled`              | `true` starts the app, `false` stops it; `true` for a stopped app is `409` for a Datalore AI agent |
| `instanceTypeId`       | Machine type of the app                                                                           |
| `workspaceFilesAccess` | `NONE`, `READ` or `WRITE`: the app's access to the files of its workspace; `403` when it is more than the caller's access to the workspace |
| `file`                 | Zip archive with the new content, at most 500,000,000 bytes (`413` beyond that); replaces the whole content; `403` for a Datalore AI agent |

**Behavior**

- A change of anything but the name restarts a running app, which disconnects its viewers.
- When the update fails, the settings and the content stay as they were.
- Returns `404` when the app is in the trash.

---

## `GET /api/data-apps/v1/app/<ownerId>/<appId>/logs` — Read data app logs

Returns the app logs as `text/plain`. The CLI command `workspace app <app-id> logs` prints the last 200 lines; `--tail N` changes the
count, `--tail 0` prints everything.

**Authorization**

- `WORKSPACE` scope; `USER_FULL` tokens are also supported
- the caller must have write access to the app, otherwise the response is `403`

---

## `GET` / `PUT /api/data-apps/v1/app/<ownerId>/<appId>/variables` — Read or replace a data app's environment variables

The app's own environment variables. The app gets them at its next start or restart, together with the variables of the
environments and integrations attached to it; an app variable overrides one of theirs with the same name. The reserved
`DATALORE_*` variables that Datalore sets for the app cannot be overridden. There is no CLI command to change them;
`workspace app <app-id> pull` reads them.

`GET` returns the variables as a JSON array ordered by name, `[]` when there are none. `PUT` takes the same array as an
`application/json` body, replaces the whole list and returns an empty `200`.

```json
[
  {"key": "MODEL", "value": "small"},
  {"key": "API_KEY", "value": ""}
]
```

**Authorization**

- `WORKSPACE` scope, `PUT` with `FULL` auth access; `USER_FULL` tokens are also supported
- the caller must have write access to the app, otherwise the response is `403`

**Behavior**

- A value may be empty. A name must not be blank, used twice, longer than 250 characters, or contain `=` or NUL; `PUT` refuses
  such a list with `400` and a plain-text message that names the variable, and the variables stay as they were.
- `PUT` does not restart a running app.
- `PUT` returns `404` when the app is in the trash.

---

## `GET /api/data-apps/v1/app/<ownerId>/<appId>/sources` — Download a data app's sources

Returns the files of the app content as a zip archive. The CLI command
`workspace app <app-id> pull [--dir <dir>]` extracts it into a new or empty directory, by default `apps/<app name>` with every
run of characters other than letters, digits, `_` and `-` replaced by `-`, and writes `<dir>/.datalore/data-app.json` and the
app's variables, from `GET .../variables`, to `<dir>/.datalore/variables.json` as one JSON object of names to values, which an AI
chat starts its preview of the directory with. `workspace app <app-id> push` uploads the directory back, without `.datalore`,
and refuses a directory pulled from another app. When the user saves that directory as a data app from an AI chat that was
started from the app, the app is updated: its sources, start command and port change, its variables and attached resources do
not. From any other chat a new app is created.

**Authorization**

- `WORKSPACE` scope
- the caller must have write access to the app, otherwise the response is `403`

**Behavior**

- Directories and entries with an absolute path, a backslash or empty, `.` or `..` segments are left out.
- Returns `404` when the app is in the trash or has no content. The response breaks off when the content unpacks to more than
  500,000,000 bytes.

---

## `GET` / `POST /api/data-apps/v1/app/<ownerId>/<appId>/http?path=<path>` — Call a page or endpoint of the running app

Sends one `GET <path>` or `POST <path>` to the running app, the way the data app gateway forwards a viewer's request, and returns
what the app answered. The CLI commands are `workspace app <app-id> get [<path>]` and
`workspace app <app-id> post <path> [--data <text> | --data-file <file>] [--content-type <type>]`.

It is recommended, though not required, that an app describes itself at `/llms.txt` (what it does, its endpoints; `text/plain`
or `text/markdown`) and, when it has an HTTP API, at `/openapi.json` (the schema of the API; `application/json`): agents read
these two paths first and can then use the app without its sources. Agents ignore an answer with any other content type.

**Authorization**

- `WORKSPACE` scope; `USER_FULL` tokens are also supported
- the caller must have read access to the app, otherwise the response is `403`

**Parameters**

| Param  | Required | Description                                                                 |
|--------|----------|-----------------------------------------------------------------------------|
| `path` | no       | Path on the app with an optional query, default `/`; in the CLI quote it: `get '/api/data?x=1'` |

**Behavior**

- The request carries no cookies and none of the caller's headers: only `Host` (the app's public host), `X-Forwarded-Proto`,
  `Accept: */*`, `Accept-Encoding: identity` and `Connection: close`.
- A `POST` forwards the request body, at most 1,000,000 bytes (`413` beyond that), and its `Content-Type`.
- Redirects are not followed: the response gives the status and `location`.
- The app is not started: returns `409` when it is not running; start it with `POST .../start`.
- Returns `400` for a path that does not start with a single `/`, has a fragment, or is not a valid URI (spaces, control
  characters); `404` when the app is in the trash.
- Connecting and the whole response share one limit: 10 seconds for a `GET`, 60 seconds for a `POST`. When the response head arrived in time but the body did not
  finish (an event stream, a slow body), the response holds what arrived with `truncated: true`; when no response head
  arrived, the status is `504`.
- Returns `502` when the app does not accept the connection, the request cannot be sent, the connection is reset before the
  response is complete, or the answer is not HTTP.
- At most 8 of these requests run at once on the server; beyond that the response is `503`, try again shortly.
- A plain GET shows server-rendered pages and JSON endpoints; the page of an app that draws its content in the
  browser is only its HTML shell, so such an app is readable only through the endpoints it describes.

**Response**

```json
{
  "status": 200,
  "contentType": "application/json",
  "location": null,
  "body": "{\"total\": 3}",
  "bodySize": 12,
  "truncated": false
}
```

`body` is the decoded text for `text/*`, JSON, XML and JavaScript content types, and `null` for other types and for a response
with a `Content-Encoding`. At most 1,000,000 body bytes are kept; `bodySize` is the number of bytes kept and `truncated` tells
whether the app sent more or did not finish in time. The app's response headers, including `Set-Cookie`, are not returned.

---

## Error handling

| HTTP Status | Meaning                                                                       |
|-------------|-------------------------------------------------------------------------------|
| 200         | Success                                                                       |
| 400         | Malformed workspace query parameter such as `folderId`                        |
| 401         | Missing or invalid bearer token                                               |
| 403         | Valid token, but insufficient scope or access                                 |
| 404         | Workspace/folder/entity not found, or entity is outside the token's workspace |

For scope failures, the server may include:

```http
WWW-Authenticate: Bearer scope="WORKSPACE", access="FULL"
```

This is the value used by the repository-local CLI to suggest a new authorization flow with the required scope.
