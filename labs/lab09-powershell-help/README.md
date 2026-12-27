# Lab 9 — The Help-System Scavenger Hunt

Shells used: **PowerShell 5.1.26100.8457** (`pwsh`) and **Windows Command Prompt** (`cmd.exe`).

---

## Part 1 — The Fifteen Questions (PowerShell 7)

### Q1 — stop a service
**Answer:** The cmdlet is `Stop-Service`, and the `-Force` parameter stops a service even when other services depend on it.
**Path:** `Get-Command -Verb Stop` → `Get-Help Stop-Service -Examples` → `Get-Help Stop-Service -Parameter Force`
**Note:** Seeing `[-Force]` in the syntax line prompted checking `-Parameter Force`, which explicitly states that it stops a service that has dependent services.

### Q2 — list folder contents and recurse into every subfolder
**Answer:** The cmdlet is `Get-ChildItem`, and its `-Recurse` parameter makes it go into every subfolder.
**Path:** `Get-Command *folder*` → `Get-Alias dir` → `Get-Help Get-ChildItem -Examples` → `Get-Help Get-ChildItem -Parameter Recurse`
**Note:** `Get-Command *folder*` was a dead end because PowerShell uses provider-generic nouns like `Item` and `ChildItem`; resolving `Get-Alias dir` immediately pointed to `Get-ChildItem`.

### Q3 — show hidden files with Get-ChildItem
**Answer:** Yes, there is more than one way:
1. `-Hidden` — displays **only** hidden items.
2. `-Force` — displays hidden and system items **alongside** normal items.
3. `-Attributes` — filters items by filesystem attributes (for example, `-Attributes Hidden` or `-Attributes !Directory+Hidden`).
**Path:** `Get-Help Get-ChildItem -Parameter *Hid*` → `Get-Help Get-ChildItem -Parameter Force` → `Get-Help Get-ChildItem -Parameter Attributes`
**Note:** Using a wildcard in `-Parameter *Hid*` surfaced `-Hidden` right away, while reading `-Parameter Force` and `-Parameter Attributes` revealed the other two approaches.

### Q4 — 20 newest events from the System log
**Answer:**
```powershell
Get-WinEvent -LogName System -MaxEvents 20
```
**Path:** `Get-Help Get-WinEvent -Examples` → `Get-Help Get-WinEvent -Parameter LogName` → `Get-Help Get-WinEvent -Parameter MaxEvents`
**Note:** Checking `-Parameter MaxEvents` and the examples confirmed that `Get-WinEvent` returns newest events first unless `-Oldest` is specified.

### Q5 — wildcards in Get-Process -Name
**Answer:** Yes, `-Name` accepts wildcards such as `svc*`. The metadata line in the parameter help states:
> `Accept wildcard characters?  True`

**Path:** `Get-Help Get-Process -Parameter Name`

### Q6 — gci and every other alias of the same command
**Answer:** `gci` is an alias for `Get-ChildItem`. Every other alias for `Get-ChildItem` on this Windows machine in PowerShell 7: `dir`, `ls`.
**Path:** `Get-Alias gci` → `Get-Alias -Definition Get-ChildItem`

### Q7 — every cmdlet whose noun is Item
**Answer:** There are **0** cmdlets whose noun is `Item`: ``.
**Path:** `Get-Command -Noun Item -CommandType Cmdlet` → `(Get-Command -Noun Item -CommandType Cmdlet).Count`

### Q8 — approved verb for creating a new user
**Answer:** Its verb should be **`New`** (`Create` is not an approved PowerShell verb). The command that lists approved verbs is `Get-Verb`.
**Path:** `Get-Command *Verb*` → `Get-Verb | Where-Object Verb -in 'Create','New'` → `Get-Help Get-Verb -Examples`

### Q9 — process object properties holding memory use
**Answer:** Piping `Get-Process` into `Get-Member` exposes several memory properties, including:
* `WorkingSet64` (plus `WorkingSet` and alias property `WS`)
* `PrivateMemorySize64` (plus `PrivateMemorySize` and alias property `PM`)
* `PagedMemorySize64` (plus `PagedMemorySize`)
* `VirtualMemorySize64` (plus `PeakWorkingSet64` and `NonpagedSystemMemorySize64`)

**Path:** `Get-Process | Get-Member -MemberType Property,AliasProperty` → `Get-Process | Get-Member *Memory*`

### Q10 — full type name of Get-Service output objects
**Answer:** `System.ServiceProcess.ServiceController`
**Path:** `Get-Service | Get-Member`

### Q11 — comparison operators about_ topic and case-sensitive string equality
**Answer:** The conceptual help topic is `about_Comparison_Operators`, and the operator that compares two strings case-sensitively for equality is **`-ceq`**.
**Path:** `Get-Help about_*Operator*` → `Get-Help about_Comparison_Operators`

### Q12 — check whether example.com answers on TCP port 443
**Answer:** Using PowerShell 7's built-in `Test-Connection` cmdlet with `-TcpPort`:
```powershell
Test-Connection -TargetName example.com -TcpPort 443
```
**Path:** `Get-Command *Connection*` → `Get-Help Test-Connection -Parameter *Port*` → `Get-Help Test-Connection -Examples` → `Test-Connection -TargetName example.com -TcpPort 443`
**Note:** On Windows, `Test-NetConnection example.com -Port 443` also appears in `Get-Command *Connection*`, whereas `Test-Connection -TcpPort` is native to PowerShell 7 Core.

### Q13 — what -WhatIf does and which about_ topic explains it
**Answer:** `-WhatIf` shows what would happen if the cmdlet ran without actually performing the operation. Because it applies uniformly to state-changing commands that support `ShouldProcess`, it is explained once in **`about_CommonParameters`** (under Risk Mitigation Parameters).
**Path:** `Get-Help Stop-Service -Parameter WhatIf` → `Get-Help about_*Common*` → `Get-Help about_CommonParameters`

### Q14 — write objects to a CSV file without overwriting an existing file
**Answer:** The cmdlet is `Export-Csv`, and the `-NoClobber` parameter (alias `-NoOverwrite`) stops it from overwriting an existing file.
**Path:** `Get-Command *Csv*` → `Get-Help Export-Csv -Full` → `Get-Help Export-Csv -Parameter NoClobber`
**Note:** `ConvertTo-Csv` also showed up in `Get-Command *Csv*`, but its synopsis showed it only converts objects to CSV strings in the pipeline rather than writing to a file.

### Q15 — current execution policy, cmdlet to change it, and user-only scope
**Answer:** The current execution policy on this machine is **`RemoteSigned`**. The cmdlet that changes it is **`Set-ExecutionPolicy`**, and passing **`-Scope CurrentUser`** changes it only for the current user.
**Path:** `Get-Command *ExecutionPolicy*` → `Get-ExecutionPolicy` → `Get-ExecutionPolicy -List` → `Get-Help Set-ExecutionPolicy -Parameter Scope`

---

## Part 2 — Three Questions in CMD (`cmd.exe`)

Raw help outputs from `cmd.exe` are stored in [`evidence/cmd-equivalents.txt`](evidence/cmd-equivalents.txt).

### CMD Q1 — Stopping a service and handling dependent services
* **CMD commands:** `sc stop <service>` or `net stop <service>`
* **Help read:** `help` → `sc /?` → `sc stop /?` → `net help stop`
* **What could not be found:** Neither `SC` nor `NET` is listed when typing `help` in CMD, so you cannot discover service commands from the main help index unless you already know their binary names. Furthermore, neither `sc stop /?` nor `net help stop` has a non-interactive switch equivalent to PowerShell's `Stop-Service -Force` that automatically stops dependent services (`sc stop` simply fails when dependent services are running, and `net stop` prompts interactively).

### CMD Q2 — Listing folder contents and going into every subfolder
* **CMD command:** `dir /s`
* **Help read:** `help` → `dir /?` (equivalent to `help dir`)
* **What could not be found:** `dir /?` clearly lists `/S` (*Displays files in specified directory and all subdirectories*), so the switch itself is easy to find, but unlike `Get-Help Get-ChildItem -Examples`, `dir /?` gives zero usage examples combining switches.

### CMD Q3 — Showing hidden files
* **CMD command:** `dir /a:h` (shows **only** hidden items, like `-Hidden`) or `dir /a` (shows **all** items including hidden and system items, like `-Force`)
* **Help read:** `dir /?`
* **Findings:** Under `/A[[:]attributes]`, `H` selects hidden files, while omitting attribute letters (`dir /a`) lists files with any attribute, including hidden and system files.

---

## Part 3 — Closing Comparison: CMD Help vs. PowerShell Help

CMD's built-in help was significantly harder to use than PowerShell 7's, starting with command discovery when you do not already know a tool's name. In PowerShell, `Get-Command -Verb Stop` and `Get-Command *Connection*` searched every installed module by verb or wildcard, whereas typing `help` in CMD printed only a short list of internal shell commands and completely omitted external utilities like `sc.exe` and `net.exe`. Even after knowing which CMD utility to run, the help syntax and structure varied wildly from tool to tool: `dir /?` printed everything at once, `sc /?` paused interactively before requiring `sc stop /?`, and `net` used `net help stop`, with none of them providing structured parameter metadata (such as `Accept wildcard characters? True`) or numbered examples like `Get-Help -Examples`. Output inspection showed an even sharper gap: CMD tools only print plain text, so there is no equivalent to `Get-Service | Get-Member` or `Get-Process | Get-Member *Memory*` to inspect return types (`System.ServiceProcess.ServiceController`) or discover properties like `WorkingSet64`. Finally, PowerShell documents cross-cutting concepts and universal flags in `about_` topics such as `about_CommonParameters` for `-WhatIf` and `about_Comparison_Operators` for `-ceq`, while CMD lacks both conceptual help pages and a shared dry-run switch.
