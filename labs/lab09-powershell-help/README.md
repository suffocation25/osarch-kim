# Lab 9 — The Help-System Scavenger Hunt
 Kim Amir 27.12.26

Environment: **PowerShell 7.7.1** (`pwsh`) and **Windows CMD** (`cmd.exe`).

---

## Step 3 — The Fifteen Questions

### Q1 — stop a service
**Answer:** The cmdlet is `Stop-Service`, and its `-Force` parameter stops the service even when other services depend on it.  
**Path:** `Get-Command -Verb Stop` → `Get-Help Stop-Service -Examples` → `Get-Help Stop-Service -Parameter Force`  
**Note:** Example 3 and `-Parameter Force` both confirm that `-Force` is required to stop a service that has dependent services.

### Q2 — list folder contents and go into every subfolder
**Answer:** The cmdlet is `Get-ChildItem`, and the `-Recurse` parameter makes it go into every subfolder.  
**Path:** `Get-Command *folder*` → `Get-Alias dir` → `Get-Help Get-ChildItem -Examples` → `Get-Help Get-ChildItem -Parameter Recurse`  
**Note:** `Get-Command *folder*` was a dead end because PowerShell uses `Item`/`ChildItem` across providers; checking `Get-Alias dir` immediately led to `Get-ChildItem`.

### Q3 — show hidden files with Get-ChildItem
**Answer:** Yes, there is more than one way:
1. `-Hidden` shows **only** hidden items.
2. `-Force` shows hidden and system items **alongside** normal items.
3. `-Attributes` filters by specific filesystem attributes (such as `-Attributes Hidden` or `-Attributes H`).

**Path:** `Get-Help Get-ChildItem -Parameter *Hid*` → `Get-Help Get-ChildItem -Parameter Force` → `Get-Help Get-ChildItem -Parameter Attributes`  
**Note:** Passing a wildcard to `-Parameter *Hid*` found `-Hidden` right away, and its description directly pointed to both `-Force` and `-Attributes`.

### Q4 — 20 newest events from the System log
**Answer:**
```powershell
Get-WinEvent -LogName System -MaxEvents 20
```
**Path:** `Get-Help Get-WinEvent -Parameter Newest` → `Get-Help Get-WinEvent -Examples` → `Get-Help Get-WinEvent -Parameter MaxEvents` → `Get-WinEvent -LogName System -MaxEvents 20`  
**Note:** Guessing `-Newest` returned no matching parameter; Example 13 showed `-MaxEvents` returns records from newest to oldest by default.

### Q5 — wildcards in Get-Process -Name
**Answer:** Yes, `-Name` accepts wildcards such as `svc*`. The line in the parameter help table that states this is:
> `Accept wildcard characters?  true`

**Path:** `Get-Help Get-Process` → `Get-Help Get-Process -Parameter Name`  
**Note:** Basic `Get-Help Get-Process` only shows the syntax block, so `-Parameter Name` (or `-Full`) is required to read the wildcard metadata line.

### Q6 — gci and every other alias of the same command
**Answer:** `gci` is an alias for `Get-ChildItem`. Every other alias for `Get-ChildItem` on this machine in PowerShell 7: `dir`, `ls`.  
**Path:** `Get-Alias gci` → `Get-Alias -Definition Get-ChildItem`

### Q7 — every cmdlet whose noun is Item
**Answer:** There are **9** cmdlets whose noun is `Item`: `Clear-Item`, `Copy-Item`, `Get-Item`, `Invoke-Item`, `Move-Item`, `New-Item`, `Remove-Item`, `Rename-Item`, `Set-Item`.  
**Path:** `Get-Command -Noun Item` → `(Get-Command -Noun Item | Where-Object CommandType -eq 'Cmdlet').Count`

### Q8 — approved verb for creating a new user
**Answer:** Its verb should be **`New`** (`Create` is not an approved PowerShell verb). The command that lists approved verbs is `Get-Verb`.  
**Path:** `Get-Help about_*verb*` → `Get-Command *Verb*` → `Get-Verb | Where-Object Verb -in 'Create','New'`  
**Note:** Searching `about_*verb*` returned nothing, so `Get-Command *Verb*` led to `Get-Verb`.

### Q9 — properties of a process object holding memory use
**Answer:** Memory-related properties on process objects include `WorkingSet64` (with `WorkingSet` and alias property `WS`), `PagedMemorySize64` (with `PagedMemorySize` and alias property `PM`), `PrivateMemorySize64` (with `PrivateMemorySize`), `VirtualMemorySize64` (alias `VM`), and `NonpagedSystemMemorySize64` (alias `NPM`).  
**Path:** `Get-Process | Get-Member` → `Get-Process | Get-Member *Memory*`

### Q10 — full type name of Get-Service objects
**Answer:** The underlying .NET type is **`System.ServiceProcess.ServiceController`** (displayed by `Get-Member` in PowerShell 7 with the extended view type name `System.Service.ServiceController#StartupType`).  
**Path:** `Get-Service | Get-Member` → `(Get-Service | Select-Object -First 1).GetType().FullName`

### Q11 — about_ topic for comparison operators and case-sensitive string equality
**Answer:** The topic is `about_Comparison_Operators`, and the operator that compares two strings case-sensitively for equality is **`-ceq`**.  
**Path:** `Get-Help about_*Comparison*` → `Get-Help about_Comparison_Operators`

### Q12 — check whether example.com answers on TCP port 443
**Answer:** Using PowerShell 7's `Test-Connection` cmdlet with `-TcpPort`:
```powershell
Test-Connection -TargetName example.com -TcpPort 443
```
**Path:** `Get-Command *Tcp*` → `Get-Command *Connection*` → `Get-Help Test-Connection -Parameter *Port*` → `Get-Help Test-Connection -Examples` → `Test-Connection -TargetName example.com -TcpPort 443`  
**Note:** `Get-Command *Tcp*` mostly returned `NetTCPIP` configuration functions, whereas `Get-Command *Connection*` surfaced `Test-Connection` (which returned `True` for `example.com` on port 443).

### Q13 — what -WhatIf does and which about_ topic explains it once
**Answer:** `-WhatIf` displays a message that describes the effect of the command instead of executing the command. The topic that explains it once for every command that supports it is **`about_CommonParameters`** (under Risk management / Risk mitigation parameters).  
**Path:** `Get-Help about_*WhatIf*` → `Get-Help Stop-Service -Parameter WhatIf` → `Get-Help about_*Common*` → `Get-Help about_CommonParameters`  
**Note:** Searching `Get-Help about_*WhatIf*` returned nothing, which led to checking `about_CommonParameters`.

### Q14 — write objects to a CSV file without overwriting an existing file
**Answer:** The cmdlet is `Export-Csv`, and the `-NoClobber` parameter stops it from overwriting a file that already exists.  
**Path:** `Get-Command *Csv*` → `Get-Help ConvertTo-Csv` → `Get-Help Export-Csv` → `Get-Help Export-Csv -Parameter *` → `Get-Help Export-Csv -Parameter NoClobber`  
**Note:** `ConvertTo-Csv` only converts objects into CSV strings in memory without saving to disk, and basic `Get-Help Export-Csv` does not explain individual switches until you run `-Parameter *` or `-Full`.

### Q15 — execution policy right now, cmdlet to change it, and user-only parameter value
**Answer:** The execution policy on this machine right now is **`Bypass`**. The cmdlet that changes it is **`Set-ExecutionPolicy`**, and passing **`-Scope CurrentUser`** changes it only for the current user.  
**Path:** `Get-Command *ExecutionPolicy*` → `Get-ExecutionPolicy` → `Get-Help Set-ExecutionPolicy -Parameter Scope`

---

## Step 4 — Three Questions Repeated in CMD (`cmd.exe`)

All help sessions from `cmd.exe` are saved in [`evidence/cmd-equivalents.txt`](evidence/cmd-equivalents.txt).

### CMD 1 (Q1 — Stopping a service and handling dependent services)
* **CMD command:** `sc stop <service>` or `net stop <service>`
* **Help read:** `help` → `sc /?` → `sc stop /?` (failed with error 123) → `sc stop` → `net help stop`
* **What could not be found:** While `SC` appears in CMD's top-level `help` list, `NET` is omitted from `help`, and running `sc stop /?` fails with `OpenService FAILED 123` because `sc` treats `/?` as a service name (you must run `sc stop` with no arguments to see usage). Most importantly, neither `sc stop` nor `net help stop` provides a non-interactive switch equivalent to PowerShell's `Stop-Service -Force` to automatically stop dependent services.

### CMD 2 (Q2 — Listing folder contents and going into every subfolder)
* **CMD command:** `dir /s`
* **Help read:** `help` → `dir /?` (same as `help dir`)
* **What could not be found:** `dir /?` documents `/S` (*Displays files in specified directory and all subdirectories*), so the switch is easy to locate, but `dir /?` provides zero concrete usage examples.

### CMD 3 (Q3 — Showing hidden files)
* **CMD command:** `dir /a:h` (shows only hidden files) or `dir /a` (shows all files, including hidden and system files)
* **Help read:** `dir /?`
* **What could not be found:** Attribute letters are listed under `/A[[:]attributes]` with `H` for hidden files, though `dir /?` does not include an explicit example showing that `dir /a` without letters reveals hidden files alongside normal files.

---

## Step 5 — Closing Paragraph

CMD's built-in help was much harder to use than PowerShell 7's, primarily because CMD has no unified search when you do not already know a command's name. In PowerShell, running `Get-Command -Verb Stop` or `Get-Command *Connection*` searched every module by action or keyword, whereas typing `help` in CMD printed a fixed list that omitted external tools like `net.exe`. Even after finding a tool in CMD, help syntax was inconsistent across commands: `dir /?` worked as expected, `net` required `net help stop`, and `sc stop /?` failed with `OpenService FAILED 123` because `sc` treated `/?` as a service name instead of a help flag. Most CMD pages also lacked concrete examples, unlike `Get-Help -Examples` in PowerShell after running `Update-Help`, and CMD had no uniform parameter metadata fields such as `Accept wildcard characters? true`. Inspecting command output was equally opaque in CMD because commands emit plain text, whereas piping `Get-Service | Get-Member` or `Get-Process | Get-Member *Memory*` immediately exposed the underlying `System.ServiceProcess.ServiceController` object members and process memory properties like `WorkingSet64`. Finally, PowerShell documents shared switches and language rules once in `about_` topics like `about_CommonParameters` (for `-WhatIf`) and `about_Comparison_Operators` (for `-ceq`), while CMD has neither conceptual help topics nor a universal dry-run switch.
