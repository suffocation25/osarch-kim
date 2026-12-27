# Lab 9 — The Help-System Scavenger Hunt

Environment: **PowerShell 5.1.26100.8457** (`pwsh`) and **Windows CMD** (`cmd.exe`).

---

## Step 3 — The Fifteen Questions

### Q1 — stop a service
**Answer:** The cmdlet is `Stop-Service`, and its `-Force` parameter stops the service even when other services depend on it.
**Path:** `Get-Command -Verb Stop` → `Get-Help Stop-Service -Examples` → `Get-Help Stop-Service -Parameter Force`
**Note:** Reading the syntax block showed `[-Force]`, and `-Parameter Force` confirmed it overrides dependent services.

### Q2 — list folder contents and go into every subfolder
**Answer:** The cmdlet is `Get-ChildItem`, and the `-Recurse` parameter makes it go into every subfolder.
**Path:** `Get-Command *folder*` → `Get-Alias dir` → `Get-Help Get-ChildItem -Examples` → `Get-Help Get-ChildItem -Parameter Recurse`
**Note:** `Get-Command *folder*` was a dead end because PowerShell uses `Item`/`ChildItem` across different providers; checking `Get-Alias dir` immediately led to `Get-ChildItem`.

### Q3 — show hidden files with Get-ChildItem
**Answer:** Yes, there is more than one way:
1. `-Hidden` shows **only** hidden items.
2. `-Force` shows hidden and system items **alongside** normal items.
3. `-Attributes` filters by specific filesystem attributes (such as `-Attributes Hidden` or `-Attributes !Directory+Hidden`).
**Path:** `Get-Help Get-ChildItem -Parameter *Hid*` → `Get-Help Get-ChildItem -Parameter Force` → `Get-Help Get-ChildItem -Parameter Attributes`
**Note:** Passing a wildcard to `-Parameter *Hid*` found `-Hidden` right away, and checking `Force` and `Attributes` showed two more ways.

### Q4 — 20 newest events from the System log
**Answer:**
```powershell
Get-WinEvent -LogName System -MaxEvents 20
```
**Path:** `Get-Help Get-WinEvent -Parameter Newest` → `Get-Help Get-WinEvent -Examples` → `Get-Help Get-WinEvent -Parameter MaxEvents` → `Get-WinEvent -LogName System -MaxEvents 20`
**Note:** Guessing `-Newest` failed because `Get-WinEvent` uses `-MaxEvents` instead, returning newest events first unless `-Oldest` is set.

### Q5 — wildcards in Get-Process -Name
**Answer:** Yes, `-Name` accepts wildcards such as `svc*`. The line in the parameter help table that states this is:
> `Accept wildcard characters?  True`

**Path:** `Get-Help Get-Process` → `Get-Help Get-Process -Parameter Name`
**Note:** Basic `Get-Help Get-Process` only shows the syntax summary, so `-Parameter Name` (or `-Full`) is required to see the `Accept wildcard characters?` metadata line.

### Q6 — gci and every other alias of the same command
**Answer:** `gci` is an alias for `Get-ChildItem`. Every other alias for `Get-ChildItem` on this machine in PowerShell 7: `dir`, `ls`.
**Path:** `Get-Alias gci` → `Get-Alias -Definition Get-ChildItem`

### Q7 — every cmdlet whose noun is Item
**Answer:** There are **0** cmdlets whose noun is `Item`: ``.
**Path:** `Get-Command -Noun Item` → `Get-Command -Noun Item -CommandType Cmdlet` → `(Get-Command -Noun Item -CommandType Cmdlet).Count`

### Q8 — approved verb for creating a new user
**Answer:** Its verb should be **`New`** (`Create` is not an approved PowerShell verb). The command that lists approved verbs is `Get-Verb`.
**Path:** `Get-Help about_*verb*` → `Get-Command *Verb*` → `Get-Verb | Where-Object Verb -in 'Create','New'`
**Note:** Searching `about_*verb*` first did not exist as a topic name, so `Get-Command *Verb*` found `Get-Verb`.

### Q9 — properties of a process object holding memory use
**Answer:** At least three memory properties exposed on process objects are `WorkingSet64` (and `WorkingSet` / alias `WS`), `PrivateMemorySize64` (and `PrivateMemorySize` / alias `PM`), and `PagedMemorySize64` (along with `VirtualMemorySize64` and `PeakWorkingSet64`).
**Path:** `Get-Process | Get-Member` → `Get-Process | Get-Member *Memory*`

### Q10 — full type name of Get-Service objects
**Answer:** `System.ServiceProcess.ServiceController`
**Path:** `Get-Service | Get-Member`

### Q11 — about_ topic for comparison operators and case-sensitive string equality
**Answer:** The topic is `about_Comparison_Operators`, and the operator that compares two strings case-sensitively for equality is **`-ceq`**.
**Path:** `Get-Help about_*Comparison*` → `Get-Help about_Comparison_Operators`

### Q12 — check whether example.com answers on TCP port 443
**Answer:** Using PowerShell 7's `Test-Connection` cmdlet with `-TcpPort`:
```powershell
Test-Connection -TargetName example.com -TcpPort 443
```
**Path:** `Get-Command *Tcp*` → `Get-Command *Connection*` → `Get-Help Test-Connection -Parameter *Port*` → `Get-Help Test-Connection -Examples` → `Test-Connection -TargetName example.com -TcpPort 443`
**Note:** `Get-Command *Tcp*` mostly returned low-level `NetTCPIP` functions, whereas `Get-Command *Connection*` led to `Test-Connection` (and `Test-NetConnection` on Windows).

### Q13 — what -WhatIf does and which about_ topic explains it once
**Answer:** `-WhatIf` displays a message describing the effect of the command instead of actually executing it. The topic that explains it once for all commands that support it is **`about_CommonParameters`** (in the Risk Mitigation Parameters section).
**Path:** `Get-Help about_*WhatIf*` → `Get-Help Stop-Service -Parameter WhatIf` → `Get-Help about_*Common*` → `Get-Help about_CommonParameters`
**Note:** Searching `Get-Help about_*WhatIf*` returned nothing, which hinted that `-WhatIf` is grouped under `about_CommonParameters`.

### Q14 — write objects to a CSV file without overwriting an existing file
**Answer:** The cmdlet is `Export-Csv`, and the `-NoClobber` parameter (alias `-NoOverwrite`) prevents overwriting an existing file.
**Path:** `Get-Command *Csv*` → `Get-Help ConvertTo-Csv` → `Get-Help Export-Csv` → `Get-Help Export-Csv -Parameter *` → `Get-Help Export-Csv -Parameter NoClobber`
**Note:** `ConvertTo-Csv` only produces CSV strings in memory rather than saving a file, and basic `Get-Help Export-Csv` does not explain parameters until you inspect `-Parameter *` or `-Full`.

### Q15 — execution policy right now, cmdlet to change it, and user-only parameter value
**Answer:** The execution policy on this machine right now is **`RemoteSigned`**. The cmdlet that changes it is **`Set-ExecutionPolicy`**, and the parameter value **`-Scope CurrentUser`** changes it only for the current user.
**Path:** `Get-Command *ExecutionPolicy*` → `Get-ExecutionPolicy` → `Get-Help Set-ExecutionPolicy -Parameter Scope`

---

## Step 4 — Three Questions Repeated in CMD (`cmd.exe`)

All help sessions from `cmd.exe` are saved in [`evidence/cmd-equivalents.txt`](evidence/cmd-equivalents.txt).

### CMD 1 (Q1 — Stopping a service and handling dependent services)
* **CMD command:** `sc stop <service>` or `net stop <service>`
* **Help read:** `help` → `sc /?` → `sc stop /?` → `net help stop`
* **What could not be found:** Neither `SC` nor `NET` appears in the top-level `help` output, so you cannot discover them from CMD's built-in index if you do not already know their names. Moreover, neither `sc stop /?` nor `net help stop` offers a flag equivalent to PowerShell's `-Force` to stop dependent services automatically without failing or prompting.

### CMD 2 (Q2 — Listing folder contents and going into every subfolder)
* **CMD command:** `dir /s`
* **Help read:** `help` → `dir /?` (same as `help dir`)
* **What could not be found:** `dir /?` documents `/S` (*Displays files in specified directory and all subdirectories*), so the switch is present, but `dir /?` provides no practical usage examples at all.

### CMD 3 (Q3 — Showing hidden files)
* **CMD command:** `dir /a:h` (shows only hidden files) or `dir /a` (shows all files, including hidden and system files)
* **Help read:** `dir /?`
* **What could not be found:** Everything needed for attributes is listed under `/A[[:]attributes]` with `H` for hidden files, though finding that `dir /a` without letters includes hidden alongside normal files requires carefully reading the sub-notes rather than scanning dedicated parameter blocks.

---

## Step 5 — Closing Paragraph

CMD's built-in help was much harder to use than PowerShell 7's, primarily because CMD offers no way to search for commands when you do not already know their exact names. In PowerShell, running `Get-Command -Verb Stop` or `Get-Command *Connection*` searched every module by action or keyword, whereas typing `help` in CMD listed only internal shell commands and completely left out external administrative tools like `sc.exe` and `net.exe`. Even after guessing those tool names in CMD, every utility invented its own help syntax and layout—`dir /?` dumped switches in one screen, `sc /?` paused with an interactive prompt before needing `sc stop /?`, and `net` required `net help stop`. None of those CMD pages offered concrete examples, unlike `Get-Help -Examples` in PowerShell after running `Update-Help`, nor did CMD expose uniform metadata fields like `Accept wildcard characters? True`. Inspecting command output was also impossible through CMD help because CMD commands emit plain text, whereas piping `Get-Service | Get-Member` or `Get-Process | Get-Member *Memory*` immediately revealed the `System.ServiceProcess.ServiceController` object type and properties such as `WorkingSet64`. Finally, PowerShell explains shared switches and language rules once in `about_` topics like `about_CommonParameters` (for `-WhatIf`) and `about_Comparison_Operators` (for `-ceq`), while CMD has neither conceptual help topics nor a universal dry-run flag.
