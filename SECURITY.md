# Security Policy

## Status

AdminToolKit has **not** been reviewed or approved by a CISO, a cyber security team or any
independent party. Versions 1.12 and 1.14 followed AI-assisted self-reviews. Earlier copies of
this file called the v1.12 review a "formal CISO-level security review". That was wrong and has
been removed.

Treat this document as input to your own review.

## Supported versions

| Version | Supported |
|---------|-----------|
| 1.20    | Yes |
| 1.14    | Yes. Upgrade when you can |
| 1.13 and earlier | No. Do not use: see [Fixed in v1.14](#fixed-in-v114) |

If you used alternate credentials with Remote Desktop in v1.13 or earlier, the password may still
be in Windows Credential Manager. Run `cmdkey /list` and remove any `TERMSRV/` entries you do not
want with `cmdkey /delete:TERMSRV/<pc>`.

---

## How it works

### Elevation

The app requires Administrator rights (`app.manifest`) and does not bypass UAC. Anyone who can
run it can use every button: there are no roles yet.

### Operator input

- Computer names: ASCII letters, digits, hyphens, dots and underscores, 253 characters at most.
- Everything typed into a prompt reaches the script as a PowerShell **variable**
  (`SessionStateProxy.SetVariable`). It is never pasted into script text, so it cannot run as code.
- Each parameter has a rule (`ParameterRule`). The prompt checks it, and `PowerShellRunner` checks
  it again before anything runs.

### Destructive actions

- Scripts that delete, reset or restart something ask for confirmation, naming the target. The
  default answer is No.
- **Delete Old Users** accepts 7 to 3650 days. The minimum is enforced by the prompt, by the
  runner and by the script itself. It always shows a preview first. It skips profiles that are in
  use and those whose folder name starts with `administrator`, `admin`, `adm`, `wadm` or a
  built-in account name.
- **Clone User** skips groups that Active Directory marks as privileged (`adminCount = 1`).

### Credentials

- The alternate password is held as a `SecureString`, handed to PowerShell as a `PSCredential`,
  and cleared from memory and from the password box after each run.
- If "Alternate credentials" is ticked and the username or password is blank, the run is blocked.
  It never falls back to the signed-in account.
- AD password resets use a masked prompt and pass a `SecureString` to the script.
- **Remote Desktop:** the credential is written through the Credential Manager API, so it is not on
  a command line. The app removes it after 30 seconds and when it closes. It is stored for the
  current sign-in session only, so Windows discards it at sign-out if the app is killed. A
  credential you saved yourself is never overwritten.
- Saved target profiles hold computer name, domain and username. They never hold a password.
- Passwords exist briefly as plain text in memory while WPF and PowerShell handle them.

### Health Dashboard

Read-only. Each run is written to the audit log like any other script. It reads the types of BitLocker
protector on the system drive, and never returns the recovery password. The HTML export lists weaknesses
by PC name, so store it as you would a vulnerability report.

### Links

The Links tab opens fixed `https` addresses from `MainWindow.xaml` and adds nothing to them. They open
through Windows Explorer, so the browser does not start elevated. If you elevate with a separate admin
account, check which account's browser opens. Opening a link is not written to the audit log.

### Execution policy

`Bypass` is set for the app's own process only. Machine and user policy are not changed.

### Remote execution

Remote scripts use WinRM as the signed-in or alternate account, and gain no extra rights on the
target. Traffic uses port 5985 by default.

---

## Audit log

Location: `%ProgramData%\AdminToolKit\audit.log`, readable by Administrators and SYSTEM only.
Every line is also written to the **AdminToolKit** Windows event log (event ID 1000), which a SIEM
can collect.

Each run writes a `START` line before the script runs and an `END` line after it. A `START` with no
`END` means the app closed part-way. Refused runs are logged as `BLOCKED`.

| Field | Meaning |
|-------|---------|
| timestamp | UTC, ISO-8601 |
| seq | Line number in the chain |
| event | `START`, `END`, `BLOCKED`, `LOG_STARTED`, `LOG_MISSING` |
| run | Links a START to its END |
| user | Account running the app |
| runas | Account the script ran as |
| machine, app | Admin PC, and app version |
| category | `Local`, `Remote` or `ActiveDirectory` |
| script, sha256 | Script name, and the hash of the exact text that ran |
| target | Remote PC, or `LOCAL` |
| params | Values entered, such as the affected username. Secrets show as `***` |
| mode | `RUN` or `PREVIEW` |
| result | `SUCCESS`, `FAILURE`, `TIMEOUT`, `CANCELLED` or `BLOCKED` |
| duration, error | Seconds, and the first error |
| prev, hash | The chain (below) |

If the `START` line cannot be written, scripts that change something are blocked. Read-only scripts
run with a warning on screen.

### Tamper detection

`hash` is the SHA-256 of the UTF-8 text of the line up to, but not including, ` | hash=`. That text
includes `prev`, which is the previous line's hash (64 zeros on the first line). Editing, removing,
inserting or reordering lines breaks the chain. Lines cut from the end are caught by comparing the
file with the Windows event log.

The app checks the log each time it starts. **File → Verify Audit Log** checks it on demand.

**Limit:** this detects tampering, it does not prevent it. A local Administrator could rewrite both
the file and the event log. Forward the event log to a central collector to close that gap.

---

## Fixed in v1.14

| Severity | Problem in v1.13 | Fix |
|----------|------------------|-----|
| Critical | Text typed into a prompt could run as code, using curly quotes | Values are passed as variables |
| Critical | Delete Old Users with a blank, zero or negative number targeted every unprotected profile | 7-day minimum, preview, confirmation |
| Critical | RDP passwords stayed in Credential Manager | App-managed removal, session-only storage |
| Critical | Unlock Account never ran (syntax error) | Fixed |
| High | Audit log could be edited without detection | Hash chain, event log copy, restricted folder |
| High | Log left out the affected user and the account used | `params` and `runas` fields |
| High | Missing scripts and unreachable PCs logged as SUCCESS | The error stream decides the result |
| High | Logging failures were hidden | Changes are blocked, failures are shown |
| High | A blank alternate password silently used the signed-in admin account | Run is blocked |
| High | New AD passwords were visible on screen and in script text | Masked prompt, `SecureString` |
| High | RDP password was on the `cmdkey` command line | Credential Manager API |
| High | 30-second limit could stop DISM, updates or profile deletion part-way | Time limit per script and per PC |

---

## Known limitations

| Area | Limitation |
|------|------------|
| Roles | Every operator can use every script. There is no role-based access |
| Script integrity | `.ps1` files are not signed or checked before running. The log records their hash. Protection relies on the `Program Files` permissions |
| Audit log | Tampering is detected, not prevented (see above) |
| MFA | Alternate credentials are username and password only |
| WinRM | HTTP on port 5985 by default |
| Stopped scripts | A script that is cancelled or times out may leave its work half done |
| Exports | Saved output, HTML and CSV files are not encrypted and can hold personal information |

---

## Hardening

1. Restrict WinRM `TrustedHosts` to named PCs or a management subnet. Do not use `*` in production.
2. Use WinRM over HTTPS (port 5986).
3. Forward the **AdminToolKit** event log to your SIEM. Alert on `LOG_MISSING`, `BLOCKED` and
   out-of-hours use.
4. Limit who can run the app, with AppLocker or WDAC.
5. Use a dedicated admin account, not a personal domain admin account.
6. Keep `C:\Program Files\AdminToolKit\` writable by Administrators only.
7. Enable AD auditing separately. The app's log does not replace it.
8. Sign the installer: set `SIGN_CERT` in `Build-Installer.bat`.

---

## Reporting a vulnerability

Please do not open a public issue. Use a GitHub Security Advisory (Security → Advisories → New draft
security advisory), or contact the repository owner through their GitHub profile. Include the
version, the steps to reproduce it and the impact.
