# Lab 7 - CLI dojo
Pair: Kim Amir (solo) - Started: 17:28 - Finished: 17:31

Done solo, outside of class. The times are the guest clock when each command finished.

| # | Challenge | Command | Time |
|---|-----------|---------|------|
| 1 | Print the current folder | `cd` | 17:28 |
| 2 | Create a b c in one command | `mkdir C:\dojo\a\b\c` | 17:28 |
| 3 | Date into info.txt | `date /t > C:\dojo\info.txt` | 17:28 |
| 4 | Append computer name and print file | `hostname >> C:\dojo\info.txt & type C:\dojo\info.txt` | 17:28 |
| 5 | Home folder and computer name | `echo %USERPROFILE% %COMPUTERNAME%` | 17:28 |
| 6 | exe files starting with net | `dir C:\Windows\System32\net*.exe` | 17:28 |
| 7 | Count dll files in System32 | `dir /b C:\Windows\System32\*.dll \| find /c /v ""` | 17:28 |
| 8 | IPv4 and default gateway | `ipconfig \| findstr "IPv4 Gateway"` | 17:28 |
| 9 | MAC address | `getmac` | 17:28 |
| 10 | Ping the gateway two times | `ping -n 2 10.0.2.1` | 17:28 |
| 11 | IP of ubuntu.com and DNS server | `nslookup ubuntu.com` | 17:28 |
| 12 | Route to 8.8.8.8 without names | `tracert -d -h 10 -w 1000 8.8.8.8` | 17:28 |
| 13 | PID listening on port 135 | `netstat -ano \| findstr :135` | 17:28 |
| 14 | PID to program name | `tasklist /fi "PID eq 1188"` | 17:28 |
| 15 | Start and kill Notepad | `start notepad & taskkill /im notepad.exe` | 17:28 |
| 16 | svchost with services | `tasklist /svc /fi "IMAGENAME eq svchost.exe"` | 17:28 |
| 17 | Files changed in last 7 days | `forfiles /p C:\Windows\Logs /s /d +11/26/2026 /c "cmd /c echo @path @fdate"` | 17:28 |
| 18 | Last boot time | `systeminfo \| findstr /c:"System Boot Time"` | 17:29 |
| 19 | Mirror dojo skip txt with log | `robocopy C:\dojo C:\dojo-copy /MIR /XF *.txt /LOG:C:\dojo-run\robocopy.log` | 17:29 |
| 20 | System file check without repair | `sfc /verifyonly` | 17:31 |

## Read the help
- 17: `forfiles /?` - `/p` sets the folder, `/s` goes into subfolders, `/d +date` selects files changed on or after that date. I used the date 7 days ago, because `/d -7` means files OLDER than 7 days. Help text is in `evidence/help-forfiles.txt`.
- 19: `robocopy /?` - `/MIR` mirrors the folder, `/XF *.txt` skips files by mask, `/LOG:file` writes a log file. Help text is in `evidence/help-robocopy.txt`.
- 20: `sfc /verifyonly` only checks the protected system files and does not repair them. Result: Windows Resource Protection did not find any integrity violations. - "did not find any integrity violations" means all protected files are intact; "found integrity violations" would mean some are damaged (details in CBS.log) and `sfc /scannow` would be needed to repair. Output is in `evidence/challenge20-sfc-admin.txt`.

## Five hardest
`evidence/output-for-five-hardest.txt` - output of challenges 13, 16, 17, 18, 19, made with `>>` (text, not screenshots). Output of all twenty is in `evidence/all-20-output.txt`.

## What did not work the first time
- Challenge 17: forfiles printed `ERROR: Access is denied for "C:\Windows\Logs\MeasuredBoot\".` That one folder could not be read from my account; all the other files were listed normally.
- Challenge 20: the first run of `sfc /verifyonly` (from a script, not elevated) said `You must be an administrator running a console session in order to use the sfc utility.` I opened a Command Prompt with Run as administrator in the guest and ran it again; the output of that run is in `evidence/challenge20-sfc-admin.txt`. The output of the failed first run is still in `evidence/all-20-output.txt`.

## AI use
Claude (Anthropic): explained the commands and wrote the script that ran them in the Windows guest through VBoxManage guestcontrol. All commands in the table are plain CMD commands.