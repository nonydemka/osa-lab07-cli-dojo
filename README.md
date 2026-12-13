# Lab 7 -- CLI dojo

Pair: <Surname> / <Partner>  Driver first half: <Surname>
Machine: `osarch-win11` (Windows 11, build 26300), `cmd.exe` only -- no GUI, no PowerShell
for the answers
Session: 00:22-00:33 on the guest clock

> **How this was done.** The 20 challenges are the ones in the Lab 7 step-by-step guide
> in Canvas. They were solved at home, not in the timed class session: each one ran in
> `cmd.exe` on the guest over SSH from the host laptop, and the guest clock was read
> at the start of each challenge. The whole session, every command as typed with its
> output, is in [evidence/session.txt](evidence/session.txt).

## Result

20 of 20 solved. Time = guest clock when the challenge started.

| # | Challenge | Command | Time |
|---|---|---|---|
| 1 | Print the full path of the folder you are in | `cd` | 00:22:23 |
| 2 | Create `C:\dojo\a\b\c` with one command | `mkdir C:\dojo\a\b\c` | 00:22:35 |
| 3 | Write today's date into `C:\dojo\info.txt` | `date /t > C:\dojo\info.txt` | 00:22:49 |
| 4 | Add the computer name to the end of that file, then print it | `hostname >> C:\dojo\info.txt` then `type C:\dojo\info.txt` | 00:22:57 |
| 5 | Print your home folder and computer name from environment variables | `echo %USERPROFILE% %COMPUTERNAME%` | 00:23:05 |
| 6 | List every `.exe` in System32 starting with "net" | `dir /b C:\Windows\System32\net*.exe` | 00:23:13 |
| 7 | Count the `.dll` files in System32 -- one number | `dir /b C:\Windows\System32\*.dll \| find /c /v ""` → 3441 | 00:23:24 |
| 8 | Show only your IPv4 address and default gateway lines | `ipconfig \| findstr "IPv4 Gateway"` | 00:23:36 |
| 9 | Show the MAC address of your network adapter | `getmac` → `08-00-27-78-AD-E1` | 00:23:52 |
| 10 | Ping your default gateway exactly two times | `ping -n 2 10.0.50.1` | 00:24:04 |
| 11 | Find the IP of ubuntu.com and which DNS server answered | `nslookup ubuntu.com` → 185.125.190.20/21/29, answered by 192.168.0.1 | 00:24:18 |
| 12 | Show the route to 8.8.8.8 without name lookups | `tracert -d -h 12 -w 1000 8.8.8.8` | 00:24:29 |
| 13 | Show which PID is listening on port 135 | `netstat -ano \| findstr :135` → PID 392 | 00:24:46 |
| 14 | Turn that PID into a program name -- one command | `tasklist /fi "PID eq 392"` → `svchost.exe` | 00:24:59 |
| 15 | Start Notepad, then end it from the command line | `start notepad` then `taskkill /f /im notepad.exe` | 00:25:07 (solved 00:26:00) |
| 16 | List every `svchost.exe` with the services inside it | `tasklist /svc /fi "imagename eq svchost.exe"` | 00:25:45 |
| 17 | **Read the help.** Files in `C:\Windows\Logs` (and below) changed in the last 7 days | `forfiles /p C:\Windows\Logs /s /d +12/07/2026 /c "cmd /c if @isdir==FALSE echo @fdate @ftime @path"` | 00:26:16 |
| 18 | Show when this machine last booted -- one line (Administrator) | `systeminfo \| findstr /c:"System Boot Time"` | 00:26:57 |
| 19 | **Read the help.** Mirror `C:\dojo` to `C:\dojo-copy`, skip `*.txt`, write a log | `robocopy C:\dojo C:\dojo-copy /MIR /XF *.txt /LOG:C:\dojo-robocopy.log` | 00:27:15 |
| 20 | Check the protected system files without repairing them, say what the result means (Administrator) | `sfc /verifyonly` | 00:28:07 |

Pass needs at least 15 solved.

Notes on what some results mean:

- **#12** -- the trace has **one hop**: 8.8.8.8 itself at ~90 ms. The guest is on a
  VirtualBox NAT network, and the NAT engine answers the trace on behalf of the whole
  path, so the real routers between the laptop and Google are hidden. `-d` skips the
  reverse-DNS lookup of every hop, which is what makes `tracert` slow.
- **#11** -- "Server: UnKnown, Address 192.168.0.1": the home router answered; it has no
  reverse-DNS name for itself, so `nslookup` prints "UnKnown". "Non-authoritative" means
  it answered from its cache, it does not own ubuntu.com.
- **#18** -- the session was elevated: `net session` (works only for an administrator)
  succeeded first. Boot time 00:21:03 -- the guest had been started minutes
  before.
- **#19** -- robocopy exit code **1** = "files were copied, no failure" (codes below 8
  are success). `C:\dojo-copy` got the folders and `keep.dat` but not `info.txt`; the log
  says Files: 2 total, 1 copied, **1 skipped** -- the excluded `.txt`.
- **#20** -- "Windows Resource Protection did not find any integrity violations", exit
  code 0: every protected system file matches the copy Windows keeps in the component
  store; nothing needed repair. `/verifyonly` only reports; `/scannow` would also repair.

## Two that needed the documentation

**#17 -- `forfiles /?`.** I knew "a command with *files* in its name" only from the
hint. The help page gave three switches: `/P` (start folder), `/S` (recurse, "Like DIR
/S") and `/D`. The `/D` paragraph is the trap: `-dd` selects files modified **"less than
or equal to (-) the current date minus dd days"** -- that is *older than* 7 days, not
*within* them. My first try, `/d -7`, printed one empty line: no file in the folder is
older than a week (this Windows had been installed two days before). `+dd` does not help either -- it
means "today **plus** dd days", the future. What worked is the date form from the same
paragraph, `+MM/dd/yyyy`: `/d +12/07/2026` = changed on or after 7 December. 117 files.
The help's Examples section (`FORFILES /D +12/14/2026 /C "cmd /c echo @fname is new
today"`) showed the date format, and the `@isdir==FALSE` test came from the
`/C` variables list.

**#19 -- `robocopy /?`.** The help is long, so I filtered it to the three switches I
needed: `robocopy /? | findstr /i /c:"/MIR " /c:"/XF " /c:"/LOG:"`:
`/MIR` = "MIRror a directory tree (equivalent to /E plus /PURGE)", `/XF file [file]...`
= "eXclude Files matching given names/paths/wildcards", `/LOG:file` = "output status to
LOG file (overwrite existing log)". The same filter also caught the warning that `/MIR`
on the root of a volume deletes things -- which is why the target is a named folder.

## What did not work the first time

- **#15, Notepad would not die.** `taskkill /im notepad.exe` answered *"This process can
  only be terminated forcefully (with /F option)"*. Plain `taskkill` asks the program to
  close its window; Notepad started from an SSH session runs in session 0 ("Services"),
  with no window on any desktop, so there is nothing to ask. `/f` kills it outright.
  The second try then hit the opposite problem: each SSH connection is a new `cmd.exe`,
  and the Notepad from the previous connection had been closed together with it, so `/f` said "not found". The third try ran
  `start`, `tasklist` and `taskkill /f` in one session: "SUCCESS ... terminated" for all
  three copies left from the earlier tries.
- **#15, `timeout` refused to run:** `timeout /t 2` stopped with *"Input redirection is
  not supported"* -- over SSH, `cmd.exe` has no console keyboard for `timeout` to watch.
  Not needed in the end: `tasklist` ran fast enough.
- **#17, `/d -7`** -- above: the minus means "older than", and it found nothing.
- **#20 took a few minutes** (started 00:28:07, done before 00:33; 4.5 minutes in the screenshot run, 00:51:52-00:56:29) of `Verification n% complete` -- the hint warned; in the
  evidence that progress line is trimmed.
- **Re-checking #17 afterwards,** to see what that one line from `/d -7` was, I first
  sent `cmd /d /c "forfiles ... /c \"cmd /c ...\""` straight from PowerShell over SSH:
  *"Invalid argument/option - 'cmd'"* -- the nested quotes of `/c "cmd /c ..."` were
  eaten by the outer quoting. From a `.cmd` file (as the whole session ran) it printed
  one empty line, exit code 0: zero files.
- **`sfc` showed nothing in the screenshot window.** In a console reached over SSH the
  first attempt printed a lone `n`, the second nothing at all: `sfc` writes UTF-16
  straight to the console, and the SSH console does not pass it on. Redirected to a
  file (`sfc /verifyonly > sfc.txt`) and printed with `more < sfc.txt`, the text was
  there -- `type` shows the same file as letters with gaps, `more` and `find` read UTF-16.
- **The #17 count in the screenshot is 121, not 117.** Two reasons: Windows wrote new
  logs between 00:26 and 00:39, and `forfiles` prints an empty first line, which
  `find /c /v ""` counts too.

## Evidence

- [x] [evidence/output-for-five-hardest.txt](evidence/output-for-five-hardest.txt) -- #12, #15 (all three tries), #17, #19, #20
- [x] [evidence/session.txt](evidence/session.txt) -- all 20, each command as typed and its output, guest clock per challenge

Screenshots. The session above was text over SSH, so for the pictures I ran the same
commands again from a `.cmd` file in a console window on the host laptop, SSH'd into the
guest, 00:37-00:56 on the guest clock. The prompt was set to `$D $T $P$G`, so every command
carries the guest's date and time. Same answers; only PIDs and log counts moved on:

- [x] [evidence/challenges-01-07.png](evidence/challenges-01-07.png) -- `cd`, `mkdir`, `date /t >`, `hostname >>` + `type`, `%USERPROFILE%`, `net*.exe`, 3441 DLLs (`C:\dojo` from the first run was deleted first, so `mkdir` creates it again)
- [x] [evidence/challenges-08-12.png](evidence/challenges-08-12.png) -- `ipconfig | findstr`, `getmac`, `ping -n 2`, `nslookup`, `tracert -d`
- [x] [evidence/challenges-13-15.png](evidence/challenges-13-15.png) -- PID 392 on :135 = svchost; Notepad: plain `taskkill` refused, `/f` killed it
- [x] [evidence/challenges-16-17.png](evidence/challenges-16-17.png) -- `tasklist /svc` (first 25 lines), `forfiles /d -7` (nothing), `/d +12/07/2026` counted, and today's files listed
- [x] [evidence/challenges-18-19.png](evidence/challenges-18-19.png) -- elevated check, boot time, the three robocopy switches from `/?`, the mirror and its log
- [x] [evidence/challenge-20-sfc.png](evidence/challenge-20-sfc.png) -- `sfc /verifyonly`: exit code 0, "did not find any integrity violations"

## Preparation -- one-liners worth knowing before the session

```powershell
Get-ChildItem -Recurse -File | Sort-Object Length -Descending | Select-Object -First 5 FullName, Length
Get-Process | Sort-Object WS -Descending | Select-Object -First 5
Get-Service | Where-Object Status -eq Running | Measure-Object
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias, IPAddress
Get-NetTCPConnection -State Listen | Sort-Object LocalPort
Get-WinEvent -LogName System -MaxEvents 10
Get-CimInstance Win32_OperatingSystem | Select-Object LastBootUpTime
Get-LocalUser; Get-LocalGroupMember Administrators
Get-FileHash file -Algorithm SHA256
Select-String -Path *.log -Pattern error -CaseSensitive:$false
Get-ScheduledTask | Where-Object State -eq Ready
Test-NetConnection host -Port 443
(Get-Content file).Count
Compress-Archive / Expand-Archive
```
