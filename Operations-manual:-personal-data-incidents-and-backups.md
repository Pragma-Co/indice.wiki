# Operations manual: personal data incidents and backups

Updated on 2026-11-20. Written for the person who will handle an incident in Índice without a programming background. What the system does and why is in [plan.md](https://github.com/Pragma-Co/backend-indice/blob/develop/docs/incident-response/plan.md); the short script for presenting the flow is in [demo.md](https://github.com/Pragma-Co/backend-indice/blob/develop/docs/incident-response/demo.md). This manual is the complete step by step: each stage says what to type, what will appear and what to do if it goes wrong.

## How it works, in one page

A personal data incident is any situation in which people's data (name, e-mail, job title, password, access history, document contents) leaked, was accessed by someone who should not have access or was lost. The LGPD (Brazil's General Data Protection Law) requires the company to record what happened, contain the problem, notify the ANPD (the national data protection authority) when the case is relevant and notify the affected people.

Índice keeps all of that in a register of its own, operated only by administrators (role ADMIN). There is no screen for it on the site: the register is operated through commands typed in a terminal and consulted in the Django administration panel. Every incident goes through five stages, always in this order:

| Stage | Name in the system | What happens |
| --- | --- | --- |
| 1. Registration | `REPORTED` | The administrator opens the incident. The system generates the reference (`INC-2026-0001`) and computes the ANPD deadline: 3 business days after detection. |
| 2. Containment | `CONTAINMENT` | The measures that stop the problem are recorded as actions. |
| 3. Analysis | `ANALYSIS` | The root cause is identified and recorded. |
| 4. Resolution | `RESOLVED` | The measures are complete. |
| 5. Closure | `CLOSED` | Accepted only with at least one recorded action, the affected people notified and the ANPD notified when required. After that nothing else can be changed. |

Two steps back are allowed: from analysis to containment (the containment was not enough) and from resolution to analysis (the problem came back). The system refuses any other jump.

The affected people are notified by the system itself, by e-mail, to the users listed in the incident. The ANPD is notified outside the system, through the authority's own channel, and the administrator records the date. Every read and every change goes to the audit trail, which cannot be edited or deleted.

In parallel, the server produces encrypted backup copies (snapshots) of the two databases: PostgreSQL every 4 hours, kept for 7 days; MongoDB once a day, kept for 30 days. The [Backups](#backups) section explains how to check them and how to open a copy.

## Before you start

You will need:

- **Índice up and running.** On the machine where it is installed, the `backend` folder contains the file `docker-compose.yml`. If the system runs on a server, ask the infrastructure teammate for the access address and, for the commands that start with `docker compose`, for access to that server (or ask them to run those commands).
- **A terminal.** On Linux and macOS, the Terminal application. On Windows, the Ubuntu terminal (WSL), the same one used to install the system. The commands in this manual do not work in PowerShell or in the Command Prompt.
- **An administrator account.** Your Índice e-mail and password, with the ADMIN role. Any other role gets "permission denied" in every operation of this manual. In the demonstration environment the administrator is `marina.duarte@akaer.local`, with the password set by whoever loaded the sample data (`SEED_PASSWORD` in the `.env` file).
- **The infrastructure contact.** Only they hold the key that opens the backups (`BACKUP_ENCRYPTION_KEY`), configured in the server's `.env` file. You do not need it to handle an incident, only for the backups.

How to read the commands: everything inside a grey box is meant to be copied, pasted into the terminal one box at a time, and followed by Enter. Whatever is between `<` and `>` you replace with your own value, without the signs. Type the commands always in the same terminal window: closing the window ends the session, and you need to sign in again (section 1).

Check that the system is up. In the `backend` folder of the machine where it is installed:

```bash
docker compose ps
```

One line per service should appear (`api6-django`, `api6-postgres`, `api6-mongodb`, `api6-mailpit`) with `Up` in the status column. If nothing appears, or `Exit` appears, start the system with `docker compose up -d` and wait a minute. If it stays down, call the infrastructure teammate.

Check it in the browser as well: `http://127.0.0.1:8000/health/` (or the server address followed by `/health/`) must show `"status": "ok"` with both databases `"connected": true`.

## 1. Sign in from the terminal

Besides the login, the system requires a security code in every operation that changes data (the CSRF token). The block below asks for that code, signs in, reads the new code the login produces and creates the `api` shortcut, which from then on takes care of it by itself. Change the address if the system is not on your machine, and the e-mail and password to yours.

```bash
BASE=http://127.0.0.1:8000
curl -s -c cookies.txt "$BASE/auth/csrf"
CSRF=$(grep csrftoken cookies.txt | awk '{print $7}')
curl -s -b cookies.txt -c cookies.txt -H "X-CSRFToken: $CSRF" -H "Content-Type: application/json" \
  -X POST "$BASE/auth/login" -d '{"email": "<your e-mail>", "password": "<your password>"}'
CSRF=$(grep csrftoken cookies.txt | awk '{print $7}')
api() { curl -s -b cookies.txt -c cookies.txt -H "X-CSRFToken: $CSRF" -H "Content-Type: application/json" "$@"; }
```

The login answers with your data in one long line that starts with `{"id":`. Confirm it worked:

```bash
api "$BASE/users/me"
```

Your name and `"role": "ADMIN"` must appear.

If it goes wrong:

| What appeared | What it means | What to do |
| --- | --- | --- |
| `{"error": "InvalidCredentials"}` | Wrong e-mail or password, or a deactivated account | Check the data and repeat the whole block |
| `{"error": "LegalAcceptanceRequired"}` | Your account has not accepted the data processing terms yet | Sign in once through the Índice site and accept the terms on screen, or use the block below |
| `{"error": "AuthenticationRequired"}` | The session was not created or the window was closed | Repeat the whole block |
| `Connection refused` or nothing appears | The system is down or the address is wrong | See "Before you start" |

To accept the terms from the terminal (it accepts every clause of the current version, the same thing the screen does):

```bash
api -X POST "$BASE/users/me/legal-acceptances" -d "$(api "$BASE/users/me/legal-pending" | python3 -c "
import sys, json
v = json.load(sys.stdin)['results'][0]['current_version']
print(json.dumps({'version_id': v['id'], 'consents': [{'clause_id': c['id'], 'accepted': True} for c in v['clauses']]}))")"
```

The session lasts while the terminal window is open. To sign out: `api -X POST "$BASE/auth/logout"`, then delete the file `cookies.txt`, which holds the session (`rm cookies.txt`).

## 2. Register the incident

Gather the information before typing. The table says what the system asks for, in which field, and which values it accepts.

| What to inform | Field | Accepted values |
| --- | --- | --- |
| A short title | `title` | Free text, up to 200 characters |
| What happened, in detail (internal use, never sent to the affected people) | `description` | Free text |
| Incident type | `incident_type` | `UNAUTHORIZED_ACCESS` · `IMPROPER_DISCLOSURE` · `DATA_LOSS` (loss or destruction of data) · `CREDENTIAL_EXPOSURE` (passwords or credentials exposed) · `MISDIRECTED_DELIVERY` (sent to the wrong recipient) · `MALICIOUS_SOFTWARE` · `OTHER` |
| Severity | `severity` | `LOW` · `MEDIUM` · `HIGH` · `CRITICAL`. From `MEDIUM` up the system already marks the ANPD notification as required |
| When it happened | `occurred_at` | Date and time in the format `2026-11-16T14:00:00-03:00` (year-month-day, the letter T, hour:minute:second and the Brasília offset, `-03:00`). Cannot be in the future |
| When it was noticed | `detected_at` | Same format. Cannot be earlier than `occurred_at`. If omitted, the moment of registration is used |
| Which personal data are involved | `affected_data_categories` | List with one or more of: `IDENTIFICATION` (name and e-mail) · `CREDENTIALS` (passwords) · `PROFESSIONAL` (job title and area) · `ACCESS_HISTORY` (access history and audit trail) · `DOCUMENT_CONTENT` (contents of technical documents) · `OTHER` |
| How many people were affected | `affected_subjects_count` | Whole number. Optional |
| Who was affected (Índice users) | `affected_user_ids` | List of user numbers. These are the people who will receive the e-mail of section 6 |
| Which documents were involved | `affected_document_ids` | List of document numbers. Optional |
| Who will lead the handling | `assigned_to_id` | Number of an administrator user. Optional; can be set later |

To find a user's number, list every active user (number, name, e-mail):

```bash
api "$BASE/users" | python3 -c "import sys, json; [print(u['id'], u['name'], u['email']) for u in json.load(sys.stdin)]"
```

A document's number is the one in the address of its page on the site (`/documents/57` is document 57). You can also search from the terminal, changing the search word:

```bash
api "$BASE/documents?q=<word from the title>" | python3 -c "import sys, json; [print(d['id'], d['code'], d['title']) for d in json.load(sys.stdin)['results']]"
```

Now the registration. Edit the values before pasting; keep the quotes and commas as they are.

```bash
api -X POST "$BASE/security/incidents" -d '{
  "title": "Spreadsheet sent to the wrong supplier",
  "description": "Spreadsheet with the name, e-mail and job title of 12 employees attached to the wrong e-mail",
  "incident_type": "MISDIRECTED_DELIVERY",
  "severity": "HIGH",
  "occurred_at": "2026-11-16T14:00:00-03:00",
  "detected_at": "2026-11-17T09:30:00-03:00",
  "affected_data_categories": ["IDENTIFICATION", "PROFESSIONAL"],
  "affected_subjects_count": 12,
  "affected_user_ids": [3, 13],
  "affected_document_ids": [57]
}'
```

What you will see: a long answer with the complete incident. Find in it:

- `"id": 1`: the incident number. **Write it down: it goes into every following command** (in this manual, `<N>`).
- `"reference": "INC-2026-0001"`: the reference to quote in e-mails and reports.
- `"status": "REPORTED"`: stage 1.
- `"authority_notification": {"required": true, "due_at": "2026-11-20T..."}`: whether the ANPD must be notified and until when (3 business days after `detected_at`).

If it goes wrong: an answer that starts with `{"errors":` lists the fields with problems and a code. `required` the field is missing; `invalid` the value is in the wrong format (check dates and lists); `invalid_choice` the value is not among the accepted ones (check upper case); `in_the_future` the date is in the future; `before_occurrence` the detection is earlier than the occurrence; `not_found` a user or document number does not exist; `not_security_officer` the `assigned_to_id` is not an administrator. `{"error": "InvalidJSON"}` means missing quotes or commas in the block: copy it again and edit carefully.

## 3. Record the measures taken

Each measure becomes an action on the incident, with type, description, who did it and when. Record the measures as they happen; closure requires at least one.

| Type | When to use |
| --- | --- |
| `CONTAINMENT` | Stop the problem: revoke an access, ask for the deletion of the e-mail sent by mistake, block an account |
| `ERADICATION` | Remove the cause: fix the configuration, remove the malicious software |
| `RECOVERY` | Back to normal: restore data, bring the service back |
| `COMMUNICATION` | Notices given outside the system: meeting with the board, note to the client |
| `OTHER` | Anything else |

```bash
api -X POST "$BASE/security/incidents/<N>/actions" -d '{"kind": "CONTAINMENT", "description": "Asked the supplier to delete the e-mail, confirmed by phone"}'
```

If you omit `performed_at`, the moment of recording is used; to record a measure taken earlier, add `"performed_at": "2026-11-17T10:15:00-03:00"`. If someone else carried it out, add `"performed_by_id": <user number>`; without it, you are recorded.

What you will see: the created action, with `"id"`, `"kind"`, `"performed_by"` and `"recorded_by"`. If `{"error": "IncidentClosed"}` appears, the incident has already been closed and accepts nothing else.

## 4. Move to the next stage

A stage change is recorded with an optional note. The path is `REPORTED` → `CONTAINMENT` → `ANALYSIS` → `RESOLVED` → `CLOSED`; a simple incident may go from `REPORTED` straight to `ANALYSIS`.

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CONTAINMENT", "note": "Supplier confirmed the deletion"}'
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "ANALYSIS"}'
```

During the analysis, record the root cause on the incident (and, if you want, who leads the handling, the revised severity or the obligation to notify the ANPD):

```bash
api -X PATCH "$BASE/security/incidents/<N>" -d '{"root_cause": "Autocomplete of the e-mail client", "assigned_to_id": 1}'
```

The fields that can be changed this way are `severity`, `root_cause`, `assigned_to_id` (`null` removes the person in charge), `affected_subjects_count`, `affected_data_categories` and `authority_notification_required`. Changing the severity or the obligation recomputes the ANPD deadline. Title, description, dates and the lists of affected users and documents do not change after registration; if something was recorded wrong, note the correction in an action of type `OTHER`.

When the measures are complete:

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "RESOLVED"}'
```

What you will see: the complete incident with the new `"status"` and, in `"status_changes"`, the stage history with author and date. If `{"error": "InvalidStatusTransition", "status": "REPORTED"}` appears, the requested jump is not allowed from the current stage (which comes in `status`); follow the order. Going back is allowed only from `ANALYSIS` to `CONTAINMENT` and from `RESOLVED` to `ANALYSIS`.

## 5. Try to close too early (to understand the block)

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CLOSED"}'
```

While something is missing, the answer is `{"error": "IncidentClosureBlocked", "reasons": [...]}`. Each reason says what is missing:

| Reason | What is missing | Where to fix it |
| --- | --- | --- |
| `no_actions_recorded` | No action recorded | Section 3 |
| `data_subjects_not_notified` | The affected people have not been notified yet | Section 6 |
| `authority_not_notified` | The ANPD is required and has not been recorded yet | Section 7 |

## 6. Notify the affected people by e-mail

The system sends an official e-mail to every user listed in `affected_user_ids`. Before sending, see who will receive it and read the exact message:

```bash
api "$BASE/security/incidents/<N>/subject-notifications"
```

What you will see: `"recipients"` with one line per person (name and `"status": "PENDING"`) and `"preview"` with the subject and the full text of the e-mail. The text carries what happened (title, type, dates), which categories of data may have been affected, the actions already recorded, whether the ANPD was or will be notified, guidance per kind of data (change the password when `CREDENTIALS` is involved, watch out for scams when `IDENTIFICATION` is) and the e-mail of the data protection officer for questions. The internal description and the root cause never leave. The list of affected users does not change after registration: whoever was left out is notified outside the system (end of this section). If an action is missing from the message, record it (section 3) and ask for the preview again.

Happy with the preview, send it:

```bash
api -X POST "$BASE/security/incidents/<N>/subject-notifications"
```

What you will see: `"result": {"sent": 2, "failed": 0, "skipped": 0}`, every recipient with `"status": "SENT"` and `"sent_at"`, and the incident with `"subjects_notified_at"` filled in. This unblocks the closure. Sending again does not repeat the e-mail to anyone who already received it (`skipped`).

In the demonstration environment the e-mails do not really go out: they land in Mailpit, a test inbox at `http://127.0.0.1:8025`. Open it in the browser to see the message as the recipient would. In production the e-mail goes out through the client's mail service, configured by the infrastructure teammate.

If it goes wrong: a recipient with `"status": "FAILED"` and `"last_error"` did not receive it (invalid address, mail server down). Nothing is lost: repeat the `POST`, which resends only to those who failed, up to three attempts per person. If the infrastructure teammate scheduled the `send_incident_notifications` routine on the server (ready-made line in the README, every 30 minutes), it also resends on its own. After three failures the person appears in `"summary"` as `exhausted`: fix the address with the infrastructure teammate or notify the person outside the system. `{"error": "NoAffectedUsers"}` means the incident lists no active user.

If the notification was done outside the system (letter, meeting, manual e-mail), record the date to unblock the closure:

```bash
api -X POST "$BASE/security/incidents/<N>/notifications" -d '{"recipient": "DATA_SUBJECTS", "notified_at": "2026-11-18T16:00:00-03:00"}'
```

## 7. Notify the ANPD

The ANPD is notified outside Índice, through the authority's own form, by the company's data protection officer. The deadline is 3 business days from detection; the incident shows the due date in `authority_notification.due_at`. Once notified, record it (without `notified_at`, the moment of the command is used):

```bash
api -X POST "$BASE/security/incidents/<N>/notifications" -d '{"recipient": "AUTHORITY"}'
```

What you will see: `"authority_notification"` with `"notified_at"` filled in and `"overdue": false`. To see the incidents past the deadline without a record:

```bash
api "$BASE/security/incidents?overdue=true"
```

If the severity was `LOW` and the ANPD is not required, skip this section. If the assessment changes, turn the obligation on with `api -X PATCH "$BASE/security/incidents/<N>" -d '{"authority_notification_required": true}'`.

## 8. Close

```bash
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CLOSED"}'
```

What you will see: the incident with `"status": "CLOSED"` and `"closed_at"`. From then on it is frozen: any attempt to record an action, change the stage or alter fields answers `{"error": "IncidentClosed"}`. The complete history stays available for consultation (section 9).

## 9. Look things up

List of incidents, newest first. The filters are optional and can be combined with `&`:

```bash
api "$BASE/security/incidents"
api "$BASE/security/incidents?status=REPORTED"
api "$BASE/security/incidents?severity=HIGH&type=MISDIRECTED_DELIVERY"
api "$BASE/security/incidents?overdue=true"
```

Detail of one incident, with description, root cause, affected users and documents, actions and stage history:

```bash
api "$BASE/security/incidents/<N>"
```

To read the answers more comfortably, add ` | python3 -m json.tool` at the end of any `api` command: the text comes out organized in lines.

In the browser: the administration panel at `http://127.0.0.1:8000/admin/` (same e-mail and password) shows, read-only, "Data incidents" with actions and history, "Backup runs" with the snapshots and "Audit log" with the complete trail (`INCIDENT_REGISTERED`, `INCIDENT_STATUS_CHANGED`, `INCIDENT_SUBJECTS_NOTIFIED`...). Every read from the terminal also enters the trail.

## Backups

The snapshots are produced automatically by a schedule (cron) on the server, set up by the infrastructure teammate. Every run is recorded with status, file, size, SHA-256 fingerprint and number of records. The files are encrypted: without the `BACKUP_ENCRYPTION_KEY`, which lives in the server's `.env` and in the team password manager, they are unreadable.

Check that the backups are being made (from the terminal, with the session of section 1, or in "Backup runs" in the administration panel):

```bash
api "$BASE/security/backups"
api "$BASE/security/backups?target=postgres"
```

What you will see: a list with `"target"` (`POSTGRES` or `MONGODB`), `"status"` (`SUCCEEDED` or `FAILED`), `"started_at"`, `"file_name"`, `"size_bytes"`, `"record_count"` and, when it failed, `"error"` with the name of the problem. If the latest PostgreSQL run is more than 4 hours old or the latest MongoDB run more than 24 hours old, the schedule stopped: tell the infrastructure teammate.

Produce a snapshot now (on the system's machine, `backend` folder):

```bash
docker compose exec api python manage.py backup_snapshot
docker compose exec api python manage.py backup_snapshot --target postgres
docker compose exec api python manage.py backup_snapshot --target mongodb
```

What you will see: one line per database, `POSTGRES: SUCCEEDED <file>` and `MONGODB: SUCCEEDED <file>`. The files are stored in `backups/postgres/` and `backups/mongodb/`, with names like `postgres-20261117T153325Z-7.json.gz.enc` (date and time in UTC and the run number). The oldest ones are deleted automatically: 42 PostgreSQL files are kept (7 days) and 30 MongoDB files (30 days).

If it goes wrong: `POSTGRES: FAILED BackupConfigurationError` means the key is not configured or does not have 64 hexadecimal characters; the infrastructure teammate must fix the `.env` and restart the api. Until then the command accepts the key on the line itself: `docker compose exec -e BACKUP_ENCRYPTION_KEY=<key> api python manage.py backup_snapshot`.

Open a snapshot (only when its contents must be read, for example before a restore):

```bash
docker compose exec api python manage.py backup_decrypt backups/postgres/<file>.json.gz.enc
```

What you will see: `Decrypted to backups/postgres/<file>.json`, a readable text file next to the original. **It contains unprotected personal data: delete it as soon as you finish** (`rm backups/postgres/<file>.json`). With the wrong key the command fails with `Could not decrypt the snapshot: InvalidTag`; a file from before a key rotation opens by passing the previous key: `docker compose exec -e BACKUP_ENCRYPTION_KEY=<previous key> api python manage.py backup_decrypt ...`.

## Restore a backup

A restore is a rare procedure, done together with the infrastructure teammate, preferably rehearsed first in a test environment. The order matters because of the LGPD: an old snapshot still contains, with name and e-mail, the people who asked for their account to be deleted after it was taken. Step 3 removes them again and is mandatory.

1. Decrypt the chosen snapshot (previous section).
2. Load the data. PostgreSQL, into an empty, already migrated database:

   ```bash
   docker compose exec api python manage.py migrate
   docker compose exec api python manage.py loaddata backups/postgres/<file>.json
   ```

   MongoDB: one `mongoimport` per collection of the decrypted file, done by the infrastructure teammate.
3. Re-apply the erasures, pointing at the **most recent** PostgreSQL snapshot, which carries the up-to-date erasure register:

   ```bash
   docker compose exec api python manage.py reapply_user_erasures --from-snapshot backups/postgres/<most recent file>.json.gz.enc
   ```

   What you will see: `Register entries merged from the snapshot: <count>` and `Anonymized <a>, deleted <b>, failed <c>.` Every person anonymized or deleted again gets a `USER_ERASURE_REAPPLIED` entry in the audit trail. If `failed` is greater than zero, the command ends with an error listing the users that could not be handled because there is no other manager to take over their work: resolve it with an administrator and run the command again.
4. Delete the decrypted `.json` file.

## Common problems

| What appeared | What it means | What to do |
| --- | --- | --- |
| `{"error": "AuthenticationRequired"}` | No session: the window was closed, the login failed or the `api` shortcut does not exist in this window | Repeat section 1 |
| `{"error": "PermissionDenied"}` | Your account is not ADMIN | Ask an administrator |
| `{"error": "LegalAcceptanceRequired"}` | Data processing terms not accepted | Section 1 |
| A page with `CSRF verification failed` | The security code was not sent (command typed without the `api` shortcut) | Always use `api ...`; if it persists, repeat section 1 |
| `{"error": "InvalidJSON"}` | The text between `-d '{ ... }'` is malformed | Check quotes, commas and brackets; copy the block again |
| `{"errors": {...}}` | One or more invalid fields; the code says which rule failed | Table of section 2 |
| `{"error": "IncidentNotFound"}` | The number `<N>` does not exist | `api "$BASE/security/incidents"` to find the number |
| `{"error": "InvalidStatusTransition", "status": ...}` | Stage jump not allowed | Section 4 |
| `{"error": "IncidentClosureBlocked", "reasons": [...]}` | Something is missing before closing | Section 5 |
| `{"error": "IncidentClosed"}` | The incident has already been closed | Nothing can be changed; register a new incident if it is a new fact |
| `{"error": "NoAffectedUsers"}` | No active user listed in the incident | Notify outside the system and record it with `DATA_SUBJECTS` (section 6) |
| `{"error": "AuditUnavailable"}` | The audit trail could not be written; nothing was changed | Call the infrastructure teammate; the database may be down |
| `POSTGRES: FAILED BackupConfigurationError` | Backup key missing or invalid | Infrastructure fixes the `.env` |
| `Could not decrypt the snapshot: InvalidTag` | Wrong key for this file | Use the key of the file's period |

## Glossary

- **ANPD**: Autoridade Nacional de Proteção de Dados, Brazil's national data protection authority, which enforces the LGPD and receives incident notifications.
- **LGPD**: Lei Geral de Proteção de Dados Pessoais, Brazil's General Data Protection Law (Law 13.709/2018).
- **Data subject**: the person the personal data refers to. In this manual, "affected person".
- **Data protection officer**: the person in the company responsible for the communication with the ANPD and with the data subjects; their e-mail appears in the messages sent (`INCIDENT_CONTACT_EMAIL`).
- **Terminal**: the program where commands are typed as text. The commands in this manual are for the Linux, macOS or Ubuntu-on-Windows (WSL) terminal.
- **API**: the way programs talk to Índice. The `api ...` commands of this manual talk to it directly, in place of a screen.
- **CSRF token**: security code required in every operation that changes data; the `api` shortcut sends it automatically.
- **Session**: the period during which you are signed in. It is kept in the file `cookies.txt` in the folder where you ran section 1.
- **Snapshot**: a backup copy of the database at one moment, compressed and encrypted.
- **Cron**: the server's scheduler, which runs the backups at the agreed times.
- **Audit trail**: the record of who did what and when, which the database prevents from being edited or deleted.
- **Mailpit**: the test inbox of the demonstration environment, which captures the e-mails instead of sending them.

## Command summary

After section 1 (login and the `api` shortcut), in the order of a real incident:

```bash
api -X POST "$BASE/security/incidents" -d '{ ...incident data... }'                               # register (write down the id)
api -X POST "$BASE/security/incidents/<N>/actions" -d '{"kind": "CONTAINMENT", "description": "..."}'   # measures
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CONTAINMENT"}'                # stages, in order
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "ANALYSIS"}'
api -X PATCH "$BASE/security/incidents/<N>" -d '{"root_cause": "..."}'                            # root cause
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "RESOLVED"}'
api "$BASE/security/incidents/<N>/subject-notifications"                                          # e-mail preview
api -X POST "$BASE/security/incidents/<N>/subject-notifications"                                  # send to the affected people
api -X POST "$BASE/security/incidents/<N>/notifications" -d '{"recipient": "AUTHORITY"}'          # ANPD notified
api -X POST "$BASE/security/incidents/<N>/status" -d '{"status": "CLOSED"}'                      # close
api "$BASE/security/incidents/<N>"                                                                # look up
api "$BASE/security/backups"                                                                      # backup history
```
