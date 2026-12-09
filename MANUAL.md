# OmaCustos user manual

This manual covers installing OmaCustos for Proton Drive, managing backups,
and restoring your files. For a shorter walkthrough, see the [README](README.md).
For implementation details and developer commands, see [Technical Notes](TECHNICAL.md).

## Contents

- [Install and sign in](#install-and-sign-in)
- [Create and run a backup](#create-and-run-a-backup)
- [Schedule automatic backups](#schedule-automatic-backups)
- [Desktop theme](#desktop-theme)
- [Exclude files and folders](#exclude-files-and-folders)
- [Import and export backup sets](#import-and-export-backup-sets)
- [Restore](#restore)
- [Manage copies](#manage-copies)
- [Daily operation](#daily-operation)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)

## Install and sign in

### Install OmaCustos

On Arch Linux or Omarchy, build and install the package:

```bash
sudo pacman -S --needed base-devel git
git clone https://github.com/jcergolj/omacustos.git
cd omacustos/pkgbuild
makepkg -Csi
```

Open **OmaCustos for Proton Drive** from your app launcher, or run `omacustos`.

### Authenticate Proton Drive

Install the `proton-drive` CLI using the package or release source supported by
your system. Authenticate it as the same user who will run OmaCustos.

When OmaCustos cannot connect to Proton Drive, it shows a visible error with a
suggested fix. If the CLI is missing, install `proton-drive` and press **Retry**.
If you need to authenticate, press **Sign in to Proton** to open the CLI login
in your terminal, which launches your browser. Keep the terminal open until
authentication completes. OmaCustos checks the connection again automatically;
use **Retry** to check immediately. No connection status is shown when healthy.

You can also sign in from a terminal:

```bash
command -v proton-drive
proton-drive auth login
proton-drive filesystem info /my-files
```

OmaCustos uses this login session. It never asks for or stores your Proton password.
The sign-in button uses `xdg-terminal-exec`, available on Omarchy. If it cannot
open a terminal, use the commands above.

## Create and run a backup

1. Open **OmaCustos** and choose **New backup set** from the top-right **⋯** menu,
   or press **Create your first backup set** on an empty dashboard.
2. Name the set, such as **Documents** or **Projects**.
3. Use **+** under **Source files and folders** to choose what to back up.
4. Select exclusions with **+** under **Exclusions**, or enter names or paths,
   one per line.
5. Choose a schedule, or leave scheduling disabled for manual backups.
6. Press **Save**, return to the dashboard, and press **Back up now** on the set's card.

The bottom **Cancel** button returns to the dashboard. When creating a new backup
set, Cancel discards it unless Save succeeded. Preview alone does not create a
saved set.

Hidden paths such as `~/.config` are valid sources; select the folder or enter its
full path in a source field. Folder backups include hidden files and hidden
subdirectories by default, including `.env` and `.git`; use exclusions to omit
any you do not want backed up. Use **Preview** to review included, excluded,
skipped, and missing paths before running.

Preview shows separate **Included**, **Excluded**, **Skipped**, and **Missing**
sections with counts and an explanation when a section is empty. Scroll each
nonempty list to inspect its full paths; paths wrap and can be selected and copied.
The **Included** heading also shows the total size of files to back up across the
selected files and folders. Overlapping sources count each file once; excluded, skipped, and missing
paths do not contribute to the total. This is the source data size at preview time.
Only included files will be attempted. Preview does not save settings, start a
backup, or enable scheduling; press **Preview** again after editing the selection.

Each named backup set has its own files, exclusions, and schedule. Every run
starts a separate copy; recovery and Resume continue that unfinished copy.
By default, copies are stored under `/my-files/backups`
in Proton Drive, and the latest three verified successful copies are kept.

### Back up only specific files or folders inside a parent folder

Add the parent folder under **Source files and folders**, then enter rules in
**Include only (optional)**, one per line. For example, select your projects
folder and enter `.env` to back up only files named `.env`, including those in
subfolders. Use `.env*` to also include `.env.local`, `.env.production`, etc.

- A name such as `config` matches files or folders at any depth inside your sources.
  Matching folders include all their contents.
- A relative path such as `project-one/.env` selects that path inside each source
  folder. An absolute path selects only that specific file or folder. You can
  choose specific files or folders with **+** beside **Include only**.
- `*` matches zero or more characters and `?` matches one character within a path
  segment. Matching is case-sensitive; symbolic links are never followed.
- Multiple rules are alternatives. Exclusions still take priority.
- Leave **Include only** blank to keep the usual full-folder backup behavior.

Rules apply to all sources in that backup set and are re-evaluated on every run,
so new matching files are picked up automatically. Use **Preview** to check the
result: nonmatching files appear under **Excluded**. Save before running a backup.

### Dashboard and results

The dashboard shows a card for each backup set with its sources, latest attempt,
last successful backup when relevant, schedule, next scheduled run, and retention policy.
**Back up now** starts that set; click its name or **⋯ → Edit settings** to edit it.

A card summarizes the latest run, not every stored copy. **Restore copies…**
opens the copy picker so you can choose the latest or an older available copy.
See [Restore](#restore) for file selection and destination options.
“Retention: keep 3 successful copies” is the configured policy, not a live count
of copies in Proton Drive. Deleting the latest copy keeps the set's card and access
to older copies. **Open Proton Drive ↗** in the top navigation opens
Proton Drive in your browser; use **Restore copies…** to recover backed-up files.

Incremental results distinguish **New saved state** from **Successful check; no
saved change**. Run details show the last successful check, last saved change,
integrity status, capacity warning, and affected damaged history. A successful
daily reuse check is not a claim that every old archive was downloaded today.
**Manage saved backups…** lists dated incremental versions with their total file
size. Select one or more versions and press **Review deletion…**. The review lists
the exact backups to delete and estimated Proton storage recovered. File size
is not space freed by deletion: versions can share stored data. The estimate counts
stored archives that no remaining backup needs, once each. Partly used archives
stay whole; small metadata and Proton quota accounting may differ. Legacy cleanup
can show an unavailable estimate rather than a misleading partial total.
Shared archives remain while any saved version references them. Your
original files are not affected. After deleting the latest version, the newest
remaining version becomes the baseline. After deleting the last, the next backup
creates a fresh baseline. In the same screen, **Review suggested cleanup…**
previews bulk retention and unused data; nothing is removed until exact-scope confirmation.
The review warns if you select all saved backups. **Delete permanently** confirms
the exact reviewed scope; **Cancel** removes nothing.

If you accidentally backed up a large file:

1. Exclude it from the backup set and create a new backup without it.
2. Open **Manage saved backups…** and select older backups containing the file.
3. Review the estimated recovered storage, then confirm deletion.

If Proton Drive is already full, you may need to delete an older backup before
creating the new one. Keep a safe local copy of your files. Deleting one old
backup may recover no archive storage if other backups still need the same data.

Long-running management actions show an animated progress bar and an explanation
on the affected backup card. Disabled buttons have a grey striped surface, dimmed
text, and an unavailable badge; disabled
backup-menu actions explain why they cannot run. Feedback clears when the action
finishes or fails, with the result shown in a notification.

Historical results additionally distinguish **Successful**, **Incomplete** (some verified files, with
failures), and **Failed** (no verified restorable copy). Completed copies show the
verified-file count and failed-item count. Press **View issues** or open
**⋯ → View latest run details** for affected
paths, failure reasons, and the next automatic retry. An incomplete copy still
allows restoring its verified files; it does not replace an older successful copy
for retention purposes. Failed items can include missing or unreadable folders,
so they are counted as items rather than always as individual files.

### Backup progress

While a backup runs, its card shows its current phase: scanning, preparation,
uploading, verification, saving verified progress, or finalization. It shows
processed/total files, verified payloads, and verified data. The CLI does not
provide reliable live byte progress, so the app does not show live upload speed,
a byte percentage, or an ETA for these transfers.

The running backup's card shows a work-progress bar, processed and verified file
counts, and failures. **⋯ → View latest run details** shows the current file's path. Its phase distinguishes
reading, uploading, and verification. The bar advances as file attempts finish;
failed attempts count as processed work, never as verified files. A large file
may stay at its current step while being transferred.

### Advanced settings

**Advanced settings** lets you change the remote folder and number of copies
to keep, run only on AC power, or choose a **staging directory** and **staging
budget in bytes**. The default budget is **1 GB (1000000000 bytes)**.
Every fresh manual or scheduled run, including future runs of existing saved
backups, uses whole-file incremental storage in immutable, bounded **tar.gz
archives using gzip level 3**. There is no
storage-format or compression-level setting. Selected source roots remain
separate; small directories share archives rather than creating remote objects
for every directory or file.

The normal grouping target is approximately **1 GB of uncompressed contents**.
Groups are smaller when necessary to fit immutable snapshots, compressed output, a verification download,
and tar/gzip overhead together within the staging budget. Preparation/compression,
upload, verification, and saving verified progress finish for one archive before
the next is prepared. The progress counts describe original source files and
bytes; preparation is not completed upload. Total selection size does not
determine required temporary payload space. Final-index work also uses the
staging disk and requires additional free space.

Automatic staging uses disk-backed application storage outside your sources,
falling back to a private directory in `/var/tmp` when necessary. RAM-backed
storage such as `/tmp` on Omarchy, source overlaps, and unusable locations are
rejected. Leave the staging directory blank to select it automatically.

A file larger than the normal target or preparation allowance stays whole in its
own oversized archive. It is never split. This exception can exceed the normal
budget: the staging disk must accommodate the entire immutable snapshot plus
compressed output and overhead, without assuming useful compression. If space
or your disk quota is insufficient, the copy waits with completed
work preserved. Free space or choose another staging disk, save the settings,
then press **Resume**. Files are never silently omitted for being too large.

The first incremental run uploads a fresh baseline, without reusing payloads
inside old private copy folders. Its capacity warning accounts for existing
history plus selected uncompressed source bytes; compression and metadata change
actual usage, so this is not a quota guarantee. History is never deleted to make
room for an upload.

Later runs reuse unchanged contents, including renames. An unchanged check creates
no snapshot or retention slot. Edits retransmit the whole file, not changed blocks.
Capture is file-by-file, not an atomic application/filesystem snapshot. Partly live
archives retain obsolete members; they are not compacted. Daily existence/size
checks may miss same-sized remote corruption until a full integrity check or
restore. New uploads and restores still receive full verification.

Existing v1/v2 individual-file and v3 archive copies remain stored remotely, but
are no longer listed in the normal restore chooser. Legacy format readers remain
in the application internals. An unfinished older attempt resumes its original format and exact
namespace; its cleanup is deferred to a fresh baseline and exact mixed-format
review. Settings from before ownership binding, imports, and copied settings are
read-only until **Move backup responsibility to this computer…**. Confirm only after the previous
writer's processes, schedules, retries and access are permanently disabled.
This enrolls a verified-empty set or explicitly takes over existing ownership;
it is not a server lease, and starts no backup itself.

Private operation journals use disk-backed storage outside selected roots.
Volatile application queues/locks and private coordination state are intentionally
excluded and shown in Preview; the actual backup settings remain eligible.

### Pause, Resume, and Cancel

- **Pause** stops the current transfer and releases temporary payloads while
  preserving verified progress. The scheduler respects Pause until you press Resume.
- **Resume** re-scans sources, include-only rules, and exclusions and continues the same remote copy.
  New/changed files are included; deleted/excluded files are omitted from the final
  manifest. Reuse requires matching local content and fresh remote verification.
  Size-only remote metadata may require a verification download.
- **Cancel** permanently ends that attempt. The next requested or scheduled backup
  starts a new copy. Run details retain cancelled remote paths so you can explicitly
  remove partial data in Proton Drive when no longer needed.

Closing the window lets the systemd worker continue. Interruptions and transient
transfer failures keep the copy unfinished and retry with backoff through the
installed scheduler. Authentication and staging-space problems show actionable
waiting states. Payload checkpoints alone do not make a copy restorable: its final
manifest and payloads must also pass verification. Incomplete source-read outcomes
can expose their verified files for restore, without removing older successful copies.

### Resource usage

**Resource usage (all backups)** controls how much CPU and disk priority backups
receive. Leave **Use system defaults** checked for normal system scheduling,
or uncheck it and choose a preset. Lower presets reduce backup resource usage;
higher presets allow more CPU time.

Press **Save** to apply your choice to all manual and scheduled backups. A running
backup keeps its current limits; the next worker uses the new setting. Tick
**Use system defaults** and save to remove custom limits. The desktop interface
always uses normal system scheduling. For exact preset limits, see
[Services and packaging](TECHNICAL.md#services-and-packaging).

## Schedule automatic backups

Choose a **daily**, **weekly**, or **monthly** schedule and press **Save**.
OmaCustos automatically enables and starts its scheduler; no terminal setup is
needed. Imported sets retain their schedules but remain paused until explicitly resumed.
Manual-only backup sets do not activate it.

If a monthly day does not exist in the current month, the last day of that month
is used.

The scheduler area stays hidden when scheduling is working. If activation fails,
the timer is paused, or it is not enabled to start at login, a visible error
explains what to do. Your backup settings remain saved. Press **Enable scheduling**
to retry. OmaCustos checks scheduling automatically while the app is open.

The timer runs as your user while logged in and catches up overdue backups after
your next login. It does not run while the computer is off or require user
lingering for this login-session behavior. Make sure Proton Drive is signed in
before expecting scheduled backups to succeed.

You can close OmaCustos: systemd starts the scheduler automatically at login and
runs scheduled backups independently of the app. The app does not need to start
at login or stay running in the background.
If a backup detects that you need to sign in to Proton Drive again, the worker
sends a desktop notification. Automatic retries do not repeat the alert while
OmaCustos is waiting for sign-in.

## Desktop theme

OmaCustos follows your active Omarchy theme and updates its colors while open when
you switch themes. On other desktops, it uses the system's Qt color palette.

## Exclude files and folders

Enter exclusions one per line:

```text
node_modules
vendor
/home/you/projects/cache
```

A folder name excludes every matching folder at any depth. A full path excludes
only that file or folder. You can also select a specific path with **+**.

## Import and export backup sets

Open the top-right **⋯** menu and choose **Export** to save your backup sets as a
JSON file, or **Download template** to save an annotated example for editing.
Use **Import** to select a JSON file, then choose how to apply it:

- **Merge** keeps other existing sets, adds sets with new IDs, and updates sets
  whose IDs match the imported file. Matching names alone do not combine sets.
- **Replace** replaces the entire configured set list with the imported sets.

OmaCustos automatically validates the file before applying either choice. If it
is invalid, the app shows an error and keeps your existing settings.

The file contains sources, exclusions, schedules, and settings. Your backed-up
files, Proton login, and this computer's global resource preset are not included.

### Save settings in Proton Drive and recover on another computer

After signing in, choose **⋯ → Export settings to Proton Drive…**. This manually
exports all saved definitions in version-1 JSON format to
`/my-files/omacustos/settings/<computer>/<UTC timestamp>-<unique ID>.json`, outside
managed backup archives. OmaCustos downloads the uploaded JSON and compares its
contents before reporting success. Older versions are never overwritten or
automatically pruned. If verification fails, do not use that new version; earlier
exports remain untouched. Settings are not automatically synchronized.

On a fresh installation, sign into Proton and choose **⋯ → Import settings from
Proton Drive…**. Select the original computer and version, then **Preview import…**.
Review the definitions, matching IDs and missing sources before explicitly
choosing **Merge** or **Replace**. Replace changes local definitions only: it does
not remove remote backup files. Invalid, unsafe, ambiguous or oversized imports
(over 4 MiB) are rejected before changing local settings.

Both local-file and Proton imports retain original paths and schedule details,
but every imported set is paused and read-only, including after restarting the
app. Usernames and home directories are never silently rewritten. Missing source
paths do not prevent importing or using **Restore copies…**. That button can find
incremental snapshots and older full-copy backups from other computers without
local run history or an initial backup attempt.

To resume backing up, correct missing sources using **Edit settings**, permanently
disable the old writer (including its login timer and any ability to restart),
then perform **Move backup responsibility to this computer…** for each set. This is an offline
ownership agreement, not a server-enforced fence. It does not resume schedules:
press **Resume** separately for each set. Resumption requires valid source paths
and completed handoff. Interrupted operations, integrity work or cleanup records
can block takeover; OmaCustos reports the blocker rather than clearing those
records automatically. Keep recovery read-only and restore valid copies while
the blocker is investigated.

A settings export is **not a complete copy of local OmaCustos state**. Recovery
is limited to the last successfully exported definitions. Credentials, writer
authority, installation binding, run history and cleanup state are not exported.

### Create an import file

In OmaCustos, open **⋯ → Download template** and choose where to save the file.
The template is bundled with the app, so this works offline and before you have
created any backup sets.

You can also download the [annotated backup-set template](backup-sets.template.json)
([raw file](https://raw.githubusercontent.com/jcergolj/omacustos/HEAD/backup-sets.template.json))
and save a copy as `my-backup-sets.json`. On GitHub, open the template and use
**Download raw file**, or save the raw link from your browser.

1. Replace the example source paths with the full paths of your folders and files,
   such as `/home/alex/Documents` or `/home/alex/notes.txt`. Use your actual username;
   do not use `~` or environment variables such as `$HOME`.
2. Set the backup's `name` and `id`. Each set must have a nonempty, unique `id`.
   To create multiple sets, duplicate the object inside `sets` and edit each copy.
3. Choose exclusions, the remote folder, retention, and schedule. The template runs
   **daily at 02:00 in your computer's local time**. Set `frequency` to `disabled`
   for manual backups, or use `daily`, `weekly`, or `monthly`. Hours are 0–23 and
   minutes are 0–59; weekdays are 1–7 (Monday–Sunday), and monthly days are 1–31.
4. Save the file, press **Import** in OmaCustos, and select your file. Choose
   **Merge** to keep other existing sets or **Replace** to use only this file's
   sets. Export your current sets first if you want to keep a copy before replacing
   them. Enabled schedules activate automatic scheduling.
5. Open each imported set and use **Preview** to check its sources and exclusions.

The template includes `_comment` fields explaining the format and giving LLMs
instructions for generating a file. OmaCustos ignores these fields; you can keep
or remove them. JSON does not allow `//` or `/* … */` comments or trailing commas.

### Generate an import file with an LLM

Attach the downloaded template to your LLM conversation and use a prompt like
this, replacing the paths with your own:

```text
Using the attached OmaCustos template and its _comment instructions, create
one backup set named "Personal files" for the following folders and files.
Run it daily at 02:00 local time, keep 3 successful copies, use
/my-files/backups as the remote root, and allow backups on battery power.
Exclude folders named node_modules and vendor.

/home/alex/Documents
/home/alex/projects
/home/alex/.config/hypr/hyprland.conf

Return only the complete importable JSON, without Markdown code fences.
```

Save the response as `my-backup-sets.json`, review the paths and schedule, then
import it and check **Preview** as described above. Use **Merge** to keep other
existing sets. To modify an existing set, attach an export and ask the LLM to
preserve that set's ID so merging updates it.

### Automatic import validation

When you choose **Merge** or **Replace**, OmaCustos checks JSON syntax, the
application and version, required fields, unique IDs within the file, value
types, and schedule and retention ranges before saving any changes. Errors point
to the field to fix, such as `sets[0].schedule.hour`; incorrect values are rejected
rather than silently replaced with defaults. The template's `_comment` fields
are accepted.

Use **Preview** after importing to check local source paths, and authenticate
Proton Drive before running a backup. An empty `sets` array is valid: **Replace**
clears the configured set list, while **Merge** keeps it.

## Restore

1. Press **Restore copies…** on a backup set's card that has a recorded run.
2. The restore panel opens immediately and loads incremental restore points for
   that backup in the background. Points are initially marked **not verified**;
   select one to validate its metadata and load its available files. An incomplete
   or unavailable point may be listed, but cannot be restored. Before verification,
   the displayed date is the remote folder timestamp, not a verified backup
   timestamp.
3. All verified files are selected by default. Untick any files or folders you
   want to leave out. A folder checkbox includes its subfolders;
   **Select all files** selects or clears the whole copy.
4. Use **Choose folder…** to select a separate destination folder, or enter its
   full path.
5. Press **Start restore** at the bottom. The button is available when at least
    one file is selected and a destination folder is specified.

The chooser skips old-format v1–v3 copies and other backups' repositories to keep
loading focused. Skipped copies are not deleted from Proton Drive.

Copy labels show a local date in `dd/mm/yy` format and a 24-hour time including
seconds, for example `25/10/26 14:30:05`, with warnings for unverified or unavailable
copies.

Pressing **Start restore** replaces the selection panel with a progress screen.
It shows the backup, chosen copy, destination, required download, and completed-file
count. After success, the completion summary stays visible until you press **Done**
to return to the dashboard. Failure details stay visible; **View issues** shows the
affected file or archive, the failed step, and its reason. Restore stops at the
first error. **Back to selection** retains your original selection and destination
for retry; starting again restores the full selection, including completed files.

**Required download** updates as you change the selection. For archive copies it
shows compressed bytes and the number of unique archives required: selecting
several files from one archive downloads that archive only once. Only selected
files are restored, but downloading even one small file requires downloading its
entire containing compressed archive. This is the selective-restore download
amplification shown by **Required download**; it is not a transfer-time estimate.
Each archive's temporary workspace is released before the next archive is
downloaded. No download-time estimate is shown.

Incomplete copies expose only verified entries. Missing, failed, malformed, or
unverifiable items are not presented as successful restores.

### While restoring

The progress screen stays open while restoring; navigation to other screens is
locked. The bar counts verified files placed in the destination, rather than
downloaded bytes, so it may stay unchanged while a large file or archive downloads
or is verified. A working indicator shows that the operation is still active.

**Pause** waits for the current download or file operation to reach a safe boundary,
then shows **Paused**. **Resume** continues the same operation, retaining downloaded
data. Pause works within the current application session; it is not saved across
an application restart.

**Stop restore** also works while paused. It stops safely and cleans up unfinished
temporary work. Already restored files remain in the destination, and existing
files that have not been replaced remain intact. The stopped summary offers
**Back to selection** and **Done**. Closing the application requests a stop and
waits for cleanup before exiting. Cached file information is marked and must be
verified again before a new restore after returning to another backup context.

### Reinstall or move to another computer

For a reinstall or move to another computer, keep or transfer `~/.config/omacustos`
so the backup definitions and run history remain available, then install OmaCustos
and authenticate `proton-drive` as the new machine's user. The current UI opens
remote discovery through **Restore copies…** on a recorded backup; it does not yet have
a standalone remote-root discovery action for a fresh installation.

Default v4 shared-archive repositories can also be discovered and restored without
any original local configuration.
See [shared-archive recovery](docs/incremental-restore.md) for the read-only CLI
commands and explicit offline ownership handoff. These commands do not recreate
schedules or grant writes automatically. The normal history browser lists only
the selected backup's incremental snapshots; imported/copied settings do not grant writes.

V4 runs also advance full integrity checks every 30 days. Use **⋯ → Run full
integrity check** to check now or resume, or use
`--check-integrity` with the existing request and single-writer acknowledgement to
check now or resume; see [integrity and health reporting](docs/incremental-integrity.md)
for budgets, coverage and recovery. Daily existence/size-only checks can miss
same-sized corruption. Corruption reports name affected historical snapshots;
new replacement uploads do not repair those snapshots.

While a full check runs, its backup card shows **Checking backup integrity…** and
an animated activity bar, without a percentage or time estimate. A notification
reports completion or errors. The check does not create a new backup.

## Manage copies

Backup sets are stored under the computer name, for example
`/my-files/backups/my-computer/Downloads`. Existing configurations without a saved
folder name also use their backup-set name, starting a fresh repository in this
layout rather than continuing the old UUID repository.
Names must be unique within a remote backup location (ignoring
case) and safe as folder names: no slashes, control characters or `\:*?"<>|`,
leading/trailing spaces, trailing dots, or names over 200 UTF-8 bytes.
The editor shows the saved backup folder;
changing the display name does not move it. Exported settings preserve this folder
so importing them on another computer still finds the same history. A remote
folder belonging to another backup is never merged or overwritten by name.

- **Open Proton Drive ↗** in the top navigation opens Proton Drive in your browser.
- **⋯ → Manage saved backups… → Review deletion…** reviews selected versions and
  estimated recovered storage before permanent deletion, even for the last backup.
  Data used by remaining versions is preserved.
- **⋯ → Manage saved backups… → Review suggested cleanup…** previews bulk retention and unused data.
- **⋯ → Move backup responsibility to this computer…** appears for read-only sets.
  It replaces the backup-writing computer; it does not restore files or start a backup.
- **⋯ → Delete backup set** removes its configuration and schedule; remote copies remain.

## Daily operation

- Use **Preview** before a first backup or after changing sources and exclusions.
- After successful manual or scheduled backups, including unchanged checks,
  copies older than 72 hours are deleted automatically across supported formats.
  The newest copy is always kept, even if older than three days. Shared archives
  needed by any retained incremental snapshot are never deleted.
- Cleanup runs with successful backups, not on a separate timer. Integrity or
  ownership problems can block deletion.
- Failed or incomplete runs do not remove older successful copies.
- Additional manual cleanup uses the configured copy count (three by default)
  and requires individual exact-scope confirmation. A changed scope requires a new review;
  cancelling or losing a preview does not grant authority. Already-authorized
  interrupted cleanup resumes only that durable scope.
- To stop scheduling without uninstalling:

```bash
systemctl --user disable --now omacustos.timer
```

OmaCustos shows a scheduling-paused error. Use **Enable scheduling** to resume. Saving
backup settings while an enabled schedule exists also reactivates the timer.
To make a backup manual-only, choose **disabled** for its schedule and save.

## Troubleshooting

### Connection or scheduling errors

Follow the suggested fix shown in the app. Install `proton-drive` if it is missing,
use **Sign in to Proton** if authentication is needed, then press **Retry**.
For a paused or inactive scheduler, press **Enable scheduling**.

### Missing files or a waiting backup

Use **Preview** to check your sources and exclusions. After a run, use
**View issues** or **⋯ → View latest run details** for affected paths and reasons.
An AC-power requirement makes a backup wait while on battery power.

### Logs and command-line checks

Check the worker log:

```bash
journalctl --user -u omacustos.service
```

Check the timer and Proton CLI:

```bash
systemctl --user status omacustos.timer
command -v proton-drive
proton-drive filesystem info /my-files
```

### Slow transfers and timeouts

Uploads and downloads can run for up to 24 hours per CLI command. A large file
may remain at the same progress step during transfer. Timeout errors are shown
separately from start failures and crashes, and a timed-out backup does not
remove older successful copies. To adjust the limit, see
[Transfer timeout configuration](TECHNICAL.md#transfer-timeout-configuration).

## Uninstall

Stop scheduling first if it is enabled, then remove the package:

```bash
systemctl --user disable --now omacustos.timer
sudo pacman -Rns omacustos-git
```

Package removal does not delete `~/.config/omacustos`, the user-systemd resource
drop-in, or remote backups. Keep your configuration and backups if you may need
to restore later.
