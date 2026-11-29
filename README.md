# BMS Ticket Notifier

Automatically monitors [BookMyShow](https://in.bookmyshow.com) for
ticket availability and sends an email alert through
[Resend](https://resend.com) when a monitored show or its availability
changes.

The checker can run in either of these ways:

-   **GitHub Actions:** scheduled workflow, with configuration stored in
    GitHub Secrets and Variables.
-   **Windows PC:** run manually or automatically every 10 minutes using
    Windows Task Scheduler (the local setup documented below).

> **Important:** A scheduled local task only runs while the PC is
> powered on, awake, connected to the internet, and (with the
> configuration in this guide) the Windows user is logged in.

## How It Works

1.  Fetches showtime information from the BookMyShow API using the
    supplied movie booking URL.
2.  Applies the configured date, theatre-name, and time-period filters.
3.  Compares the filtered results with the previous check, stored in
    `bms_state.json`.
4.  Sends an HTML email through Resend when the checker detects a
    supported change.
5.  Saves the latest state so the next run can compare against it.

The state file is important. Keep `bms_state.json` between runs;
deleting or resetting it can make the checker treat the next run as a
fresh baseline.

## Requirements

-   Python **3.14 or later**
-   [uv](https://docs.astral.sh/uv/) for Python environment and
    dependency management
-   A [Resend](https://resend.com) account and API key
-   A BookMyShow movie booking URL

------------------------------------------------------------------------

## Configuration

The checker reads its settings from environment variables.

  -----------------------------------------------------------------------------
  Variable                                  Required Description
  --------------------- ---------------------------- --------------------------
  `BMS_URL`                                      Yes BookMyShow ticket page URL
                                                     for the movie/event

  `BMS_DATES`                                     No Dates to monitor in
                                                     `YYYYMMDD` format,
                                                     comma-separated. Leave
                                                     blank to use the date
                                                     information available from
                                                     the URL/API.

  `BMS_THEATRE`                                   No Theatre-name filter.
                                                     Supports comma-separated
                                                     substrings. For example,
                                                     `AGS` or `PVR,INOX`. Leave
                                                     blank to monitor all
                                                     returned theatres.

  `BMS_TIME`                                      No Time-period filter.
                                                     Supports comma-separated
                                                     values: `morning`,
                                                     `afternoon`, `evening`,
                                                     `night`. Leave blank for
                                                     all times.

  `RESEND_API_KEY`              Yes for email alerts Resend API key. Keep this
                                                     secret.

  `RESEND_FROM_EMAIL`           Yes for email alerts Verified sender address or
                                                     an eligible Resend test
                                                     sender, such as
                                                     `onboarding@resend.dev`.

  `RESEND_TO_EMAIL`             Yes for email alerts Recipient email address.
  -----------------------------------------------------------------------------

### Time-period filters

  Filter        Time range
  ------------- --------------
  `morning`     06:00--12:00
  `afternoon`   12:00--16:00
  `evening`     16:00--19:00
  `night`       19:00--24:00

The theatre filter is a **substring match**. For example, `AGS` matches
returned theatre names containing `AGS`. Multiple theatre filters can be
comma-separated.

### Example configuration

The following is an example for monitoring Avengers: Doomsday at AGS
theatres in Chennai:

``` text
BMS_URL=https://in.bookmyshow.com/movies/chennai/avengers-doomsday/buytickets/ET00526306
BMS_DATES=
BMS_THEATRE=AGS
BMS_TIME=
RESEND_FROM_EMAIL=onboarding@resend.dev
RESEND_TO_EMAIL=you@example.com
```

Replace the recipient address with your own. Do not put your Resend API
key in this file, in source control, or in a README.

------------------------------------------------------------------------

# Option 1: Run with GitHub Actions

## 1. Fork the repository

Fork this repository to your GitHub account.

## 2. Add GitHub Secrets

Open your fork and go to:

**Settings → Secrets and variables → Actions → Secrets**

Create these repository secrets:

  Secret                Description
  --------------------- ------------------------------------------
  `RESEND_API_KEY`      API key generated in your Resend account
  `RESEND_FROM_EMAIL`   Sender email address
  `RESEND_TO_EMAIL`     Recipient email address

## 3. Add GitHub Variables

Go to:

**Settings → Secrets and variables → Actions → Variables**

Create these repository variables:

  -----------------------------------------------------------------------------------------------------------
  Variable                Description             Example
  ----------------------- ----------------------- -----------------------------------------------------------
  `BMS_URL`               BookMyShow ticket page  `https://in.bookmyshow.com/movies/chennai/.../ET00123456`
                          URL                     

  `BMS_DATES`             Comma-separated dates   `20261205,20261206`
                          in `YYYYMMDD` format    

  `BMS_THEATRE`           Comma-separated         `AGS` or `PVR,INOX`
                          theatre-name substrings 

  `BMS_TIME`              Comma-separated time    `evening,night`
                          periods                 
  -----------------------------------------------------------------------------------------------------------

Leave a variable blank when you do not want that filter.

## 4. Run the workflow

Open:

**Actions → BMS Ticket Checker**

Select **Run workflow** to start a manual run. The workflow is also
configured to run every 30 minutes.

The workflow commits an updated `bms_state.json` when the state changes.
GitHub Actions state and a local PC's state file are separate; they do
not automatically synchronize.

------------------------------------------------------------------------

# Option 2: Run Locally on Windows

These steps describe a Windows PowerShell setup using `uv`, a locally
stored Resend credential, a PowerShell launcher, and Windows Task
Scheduler.

## 1. Install the prerequisites

### Install Git

Install Git for Windows from:

https://git-scm.com/download/win

Open a new PowerShell window and verify:

``` powershell
git --version
```

### Install Python

Install Python 3.14 or later:

https://www.python.org/downloads/windows/

During installation, enable **Add Python to PATH** if the installer
offers that option.

Verify:

``` powershell
python --version
```

### Install uv

Follow the Windows installation instructions:

https://docs.astral.sh/uv/getting-started/installation/

If using WinGet:

``` powershell
winget install --id astral-sh.uv -e
```

Close and reopen PowerShell, then verify:

``` powershell
uv --version
```

## 2. Clone the repository

Choose a folder where you want to keep the project. For example:

``` powershell
cd $HOME
git clone https://github.com/Elankavi-Pommon/bms-ticket-notifier.git
cd .\bms-ticket-notifier
```

If you are using your own fork, replace the repository URL with your
fork's clone URL.

## 3. Install the project dependencies

From the repository folder, run:

``` powershell
uv sync --frozen
```

This installs the dependencies specified by the project lock file.

## 4. Store the Resend API key securely

Do not hard-code the API key in `main.py`, `run_bms.ps1`, or a committed
`.env` file.

The following commands store it in a Windows credential XML file
protected using the current Windows user account's DPAPI encryption:

``` powershell
$secureKey = Read-Host "Enter your Resend API key" -AsSecureString
$credential = [PSCredential]::new("RESEND_API_KEY", $secureKey)
$credential | Export-Clixml "$env:USERPROFILE\bms-resend-key.xml"
```

Enter the complete API key at the secure prompt. The characters are
masked while typing.

The credential file is tied to the Windows user account and machine
context that created it. The same Windows user should run the scheduled
task. Do not share the XML file or the API key.

You can verify that the saved key can be read without printing the key
itself:

``` powershell
$credential = Import-Clixml "$env:USERPROFILE\bms-resend-key.xml"
$apiKey = $credential.GetNetworkCredential().Password
"Saved API key length: $($apiKey.Length)"
Remove-Variable apiKey, credential
```

A non-zero length confirms that a value was saved. Never paste the key
into a chat, issue, screenshot, or log.

## 5. Test the checker manually

In the repository folder, set the non-secret configuration for the
current PowerShell session. Change the URL and filters to suit your
event:

``` powershell
$env:BMS_URL = "https://in.bookmyshow.com/movies/chennai/avengers-doomsday/buytickets/ET00526306"
$env:BMS_THEATRE = "AGS"
$env:BMS_DATES = ""
$env:BMS_TIME = ""
```

Load the saved Resend key and set the email variables:

``` powershell
$credential = Import-Clixml "$env:USERPROFILE\bms-resend-key.xml"
$env:RESEND_API_KEY = $credential.GetNetworkCredential().Password

$env:RESEND_FROM_EMAIL = "onboarding@resend.dev"
$env:RESEND_TO_EMAIL = "you@example.com"
```

Replace `you@example.com` with the address where you want to receive
alerts. Use a sender address permitted by your Resend account.

Run the checker:

``` powershell
uv run main.py
```

Review the output for the event, number of raw showtimes parsed,
returned venues, configured filters, and number of showtimes remaining
after filtering.

When finished, clear the sensitive value from the current PowerShell
session:

``` powershell
Remove-Item Env:RESEND_API_KEY -ErrorAction SilentlyContinue
Remove-Variable credential -ErrorAction SilentlyContinue
```

**Note:** A successful run does not necessarily send an email. The
checker sends alerts only when it detects a supported change. If there
are no matching theatres or no changes, it can finish successfully
without sending an email. A separate Resend test email can be used to
verify email delivery.

## 6. Create the Windows launcher script

The launcher loads the encrypted Resend key, sets the configuration,
runs the checker, and writes output to a log file. This avoids having to
enter the API key each time the scheduled task runs.

In the repository folder, create a file named exactly:

``` text
run_bms.ps1
```

Be careful that Notepad does not save it as `run_bms.ps1.ps1`. In
Notepad's Save dialog, select **Save as type: All files** and enter the
exact filename.

Use the following contents. Update the event URL, theatre filter,
sender, and recipient as required:

``` powershell
$ErrorActionPreference = "Stop"
$exitCode = 1

Set-Location $PSScriptRoot

# Use UTF-8 so Python can print characters such as emojis without encoding errors.
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$env:PYTHONUTF8 = "1"
$env:PYTHONIOENCODING = "utf-8"

try {
    # Load the Resend API key protected for the current Windows user.
    $credential = Import-Clixml "$env:USERPROFILE\bms-resend-key.xml"
    $env:RESEND_API_KEY = $credential.GetNetworkCredential().Password

    # Email configuration
    $env:RESEND_FROM_EMAIL = "onboarding@resend.dev"
    $env:RESEND_TO_EMAIL = "you@example.com"

    # BookMyShow configuration
    $env:BMS_URL = "https://in.bookmyshow.com/movies/chennai/avengers-doomsday/buytickets/ET00526306"
    $env:BMS_THEATRE = "AGS"
    $env:BMS_DATES = ""
    $env:BMS_TIME = ""

    # Find uv. If Task Scheduler cannot find it through PATH, set $uv
    # to the full path of uv.exe installed on this PC.
    $uvCommand = Get-Command uv -ErrorAction SilentlyContinue
    if ($uvCommand) {
        $uv = $uvCommand.Source
    }
    else {
        $uv = "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\astral-sh.uv_Microsoft.Winget.Source_8wekyb3d8bbwe\uv.exe"
    }

    if (-not (Test-Path $uv)) {
        throw "uv.exe not found. Update the uv path in run_bms.ps1."
    }

    # Create the log directory and append each run's output.
    $logDir = Join-Path $PSScriptRoot "logs"
    New-Item -ItemType Directory -Force -Path $logDir | Out-Null
    $logFile = Join-Path $logDir "bms-checker.log"

    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] Starting BMS checker" |
        Out-File $logFile -Append -Encoding utf8

    # Allow native command output to be captured without stopping the launcher.
    $ErrorActionPreference = "Continue"
    & $uv run main.py *>> $logFile
    $exitCode = $LASTEXITCODE
    $ErrorActionPreference = "Stop"

    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] Checker finished with exit code $exitCode" |
        Out-File $logFile -Append -Encoding utf8
}
catch {
    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] Launcher error: $_" |
        Out-File (Join-Path $PSScriptRoot "logs\bms-checker.log") -Append -Encoding utf8
    $exitCode = 1
}
finally {
    # Remove the API key from this PowerShell process environment.
    Remove-Item Env:RESEND_API_KEY -ErrorAction SilentlyContinue
    Remove-Variable credential -ErrorAction SilentlyContinue
}

exit $exitCode
```

Before scheduling it, update `you@example.com` and the BookMyShow
configuration in the script. If `uv` is not found when the task runs,
open PowerShell, run `(Get-Command uv).Source`, and put that full path
in `$uv`.

### Test the launcher

From the repository folder, run:

``` powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\run_bms.ps1"
```

Check the log:

``` powershell
Get-Content .\logs\bms-checker.log -Tail 30
```

The log should show the checker starting and finishing. An exit code of
`0` indicates that the launcher and checker process completed
successfully.

## 7. Schedule automatic checks with Windows Task Scheduler

### Open Task Scheduler

Press **Win + R**, enter:

``` text
taskschd.msc
```

and press Enter.

Choose **Create Task** (not Basic Task).

### General tab

-   Name: `BMS Ticket Notifier`
-   Select **Run only when user is logged on**.
-   Use the same Windows account that created `bms-resend-key.xml`.

This is important because the encrypted credential is protected for that
Windows user.

### Triggers tab

1.  Click **New**.
2.  Begin the task: **On a schedule**.
3.  Select **Daily**.
4.  Set the start date and a suitable start time.
5.  Enable **Repeat task every:** `10 minutes`.
6.  Set **for a duration of:** `1 day` (or the equivalent one-day duration
    offered by your Windows version).
7.  Ensure **Enabled** is checked.
8.  Click **OK**.

> **Scheduling note:** The working local configuration uses a daily trigger
> starting at 7:00 PM, repeating every 10 minutes with a one-day repetition
> duration. The exact start time is user-configurable. Keep the PC powered on,
> awake, online, and logged in. GitHub Actions has its own separate schedule.

### Actions tab

Click **New** and configure:

**Program/script:**

``` text
powershell.exe
```

**Add arguments:**

``` text
-NoProfile -ExecutionPolicy Bypass -File "C:\Users\YOUR_WINDOWS_USERNAME\bms-ticket-notifier\run_bms.ps1"
```

Replace `YOUR_WINDOWS_USERNAME` with your Windows account folder name.

**Start in:**

``` text
C:\Users\YOUR_WINDOWS_USERNAME\bms-ticket-notifier
```

Replace the example path with the actual repository folder.

### Conditions tab

Review the conditions to ensure they do not prevent the task from
running. For example, if you want it to run on battery, clear the
AC-power restriction.

### Settings tab

Recommended settings:

-   Allow task to be run on demand.
-   Run task as soon as possible after a scheduled start is missed.
-   If the task is already running, do not start a new instance.

Save the task. If Windows asks for confirmation, complete the prompt.

## 8. Test the scheduled task

In Task Scheduler:

1.  Find **BMS Ticket Notifier** in the Task Scheduler Library.
2.  Right-click it and select **Run**.
3.  Wait for it to finish.
4.  Check the result in PowerShell:

``` powershell
Get-ScheduledTaskInfo -TaskName "BMS Ticket Notifier" |
    Format-List LastRunTime, LastTaskResult, NextRunTime
```

A `LastTaskResult` of `0` indicates that the task process completed
successfully.

You can also inspect the latest log entries:

``` powershell
Get-Content .\logs\bms-checker.log -Tail 30
```

### Verify the repeating trigger

Inspect the saved trigger interval and duration:

``` powershell
$task = Get-ScheduledTask -TaskName "BMS Ticket Notifier"
$task.Triggers.Repetition | Format-List Interval, Duration, StopAtDurationEnd

Get-ScheduledTaskInfo -TaskName "BMS Ticket Notifier" |
    Format-List LastRunTime, LastTaskResult, NextRunTime
```

For the documented 10-minute setup, expect `Interval` to be `PT10M` and
`Duration` to be `P1D`. `P1D` means one day. The next run time should
advance by roughly 10 minutes after each successful scheduled execution.
A manually started run updates `LastRunTime`, so compare the next run
against the scheduler's displayed `NextRunTime` rather than assuming a
manual run resets the repeating schedule.

### If the GUI shows 10 minutes but automatic runs are skipped

In one troubleshooting session, Task Scheduler reported a 10-minute
interval (`PT10M`) but the repetition duration was empty. The task did not
launch at the expected intervals. Explicitly setting the repetition
duration to one day (`P1D`) in the task XML, then re-registering the task,
was followed by successful automatic launches every 10 minutes. This is
a documented workaround for that observed setup, not proof that an empty
duration is always the cause of missed runs on every Windows system.

1. Export the existing task before changing it:

   ``` powershell
   Export-ScheduledTask -TaskName "BMS Ticket Notifier" |
       Out-File "$env:TEMP\BMS-Ticket-Notifier.xml" -Encoding utf8
   ```

2. Open the exported XML and inspect the `<Repetition>` section. If it
   contains an interval but no duration, for example:

   ``` xml
   <Repetition>
     <Interval>PT10M</Interval>
   </Repetition>
   ```

   add a one-day duration. The following PowerShell uses a namespace-aware
   XML lookup, because Task Scheduler XML uses a default namespace:

   ``` powershell
   $xmlPath = "$env:TEMP\BMS-Ticket-Notifier.xml"
   [xml]$xml = Get-Content $xmlPath

   $ns = New-Object System.Xml.XmlNamespaceManager($xml.NameTable)
   $ns.AddNamespace("t", "http://schemas.microsoft.com/windows/2004/02/mit/task")
   $repetition = $xml.SelectSingleNode("//t:Repetition", $ns)

   if ($null -eq $repetition) {
       throw "No Repetition element found. Do not register this XML until inspected."
   }

   if ($null -eq $repetition.SelectSingleNode("t:Duration", $ns)) {
       $duration = $xml.CreateElement("Duration", $ns.LookupNamespace("t"))
       $duration.InnerText = "P1D"
       $repetition.AppendChild($duration) | Out-Null
   }

   $xml.Save($xmlPath)
   ```

   The resulting section should contain both `<Interval>PT10M</Interval>`
   and `<Duration>P1D</Duration>`. If the interval or trigger is different,
   stop and inspect the XML rather than blindly applying this example.

3. Re-register the updated task (this replaces the existing task definition):

   ``` powershell
   Register-ScheduledTask `
       -TaskName "BMS Ticket Notifier" `
       -Xml (Get-Content "$env:TEMP\BMS-Ticket-Notifier.xml" -Raw) `
       -Force
   ```

4. Verify the live task immediately:

   ``` powershell
   $task = Get-ScheduledTask -TaskName "BMS Ticket Notifier"
   $task.Triggers.Repetition | Format-List Interval, Duration, StopAtDurationEnd

   Get-ScheduledTaskInfo -TaskName "BMS Ticket Notifier" |
       Format-List LastRunTime, LastTaskResult, NextRunTime
   ```

   Confirm `PT10M` and `P1D`, then check that `NextRunTime` is in the
   expected upcoming window. If it points to the next day's start time,
   inspect the trigger's `StartBoundary` and current time before changing
   anything else. A manual **Run** from Task Scheduler can be used as a
   temporary check, but it does not prove the repeating trigger works.

5. Keep a private backup of the final task XML if you want to restore this
   machine-specific task later. The XML can contain local paths and account
   information, so do not commit it to a public repository.

### Inspect Task Scheduler event history

If the task still does not launch, check whether Windows recorded an
automatic start or failure. In Event Viewer, open
**Applications and Services Logs → Microsoft → Windows → TaskScheduler →
Operational** and filter for the task name. Or use PowerShell:

``` powershell
Get-WinEvent -LogName "Microsoft-Windows-TaskScheduler/Operational" -MaxEvents 100 |
    Where-Object { $_.Message -like "*BMS Ticket Notifier*" } |
    Select-Object TimeCreated, Id, Message | Format-List
```

Common event IDs include 100 (task started), 200 (action started),
201 (action completed), and 102 (task completed). A result code of `0`
means the action completed successfully; it does not confirm that a
matching showtime was found or that an email was sent.

To check the log file's last update time:

``` powershell
Get-Item .\logs\bms-checker.log |
    Select-Object LastWriteTime, Length
```

### What success means

-   `LastTaskResult = 0` confirms successful task execution.
-   It does **not** mean that a matching showtime was found or that an
    email was sent.
-   An email is sent only when the checker detects a supported change
    for the configured filters.
-   If no AGS showtimes appear in the API response, the checker can
    still complete successfully with zero matching showtimes.

------------------------------------------------------------------------

## Troubleshooting

  -----------------------------------------------------------------------
  Problem                             What to check
  ----------------------------------- -----------------------------------
  `uv.exe not found`                  Run `(Get-Command uv).Source` and
                                      update the `$uv` path in
                                      `run_bms.ps1`.

  `run_bms.ps1` cannot be found       Confirm the filename is exactly
                                      `run_bms.ps1`, not
                                      `run_bms.ps1.ps1`.

  Python encoding or                  Keep `PYTHONUTF8=1`,
  `UnicodeEncodeError`                `PYTHONIOENCODING=utf-8`, and the
                                      PowerShell UTF-8 output encoding
                                      lines in the launcher.

  Credential XML cannot be decrypted  Run the task under the same Windows
                                      user account that created the XML
                                      file. Recreate the credential under
                                      that account if necessary.

  `LastTaskResult` is not `0`         Check the task's action path,
                                      **Start in** folder, launcher
                                      filename, credential file, `uv`
                                      path, and the log file.

  No email arrives                    Check the Resend API key, sender,
                                      recipient, Resend account status,
                                      and whether the checker detected a
                                      change.

  Zero showtimes after filtering      Check the raw showtime count,
                                      returned venue names, theatre
                                      filter, date filter, and time
                                      filter in the log.

  Task does not repeat every 10 min   Inspect `Interval` and `Duration`
                                      with `Get-ScheduledTask`. If the
                                      interval is `PT10M` but duration is
                                      empty and runs are skipped, follow
                                      the XML workaround above.

  Task does not run while away        The PC may be off, asleep,
                                      disconnected, or the user may be
                                      logged out. Review the General and
                                      Conditions tabs.
  -----------------------------------------------------------------------

## Notifications

The checker is designed to send an email when it detects supported
changes, such as:

-   A new showtime being added.
-   A date opening for booking.
-   A supported seat-availability change, such as sold out to available.

Emails contain a summary of the detected changes and the current status
of monitored shows, grouped by theatre.

## Important Notes

-   Keep `bms_state.json`; it stores the previous check's state.
-   Back up `bms_state.json` before manually resetting or replacing it.
-   Local Windows runs update the local state file. GitHub Actions runs
    use the repository's checked-out state. These are separate unless
    you deliberately synchronize them.
-   Do not commit API keys, credential XML files, or other secrets.
-   A successful script run does not guarantee that BookMyShow has
    returned every theatre or that tickets are available. The checker
    can only report the data returned by the service at the time of the
    request.
-   BookMyShow's API responses and access behavior can change. If the
    checker starts returning errors, inspect the log before changing
    filters or state.
