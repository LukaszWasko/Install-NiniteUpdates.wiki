Welcome to the Install-NiniteUpdates wiki!

Install-NiniteUpdates.ps1 takes care of your installation/updating process in Active Directory Environment.

Main script's futures:
* Works in and outside internal network
* Supports multiple cache locations - selects the fastest one
* extended script's and ninite's log files (and custom rotation)
* Updating local copy of ninitepro.exe file
* With the help of Scheduler you can plan multiple tasks updating your company software

Examples:

`C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -file "C:\tools\ninite\Install-NiniteUpdates.ps1" -apps "Skype" -NiniteSourcePath "\\dcsrv01.contoso.com\netlogon\Ninite\NinitePro.exe" -CachePaths "\\fssrv01.contoso.com\Ninite\NiniteDownloads\files \\fssrv02.contoso.com\Ninite\NiniteDownloads\files" -updateonly -LogsAge "180"`

Output:

VERBOSE: ================== Start ==================<br />
VERBOSE: Received variables:<br />
VERBOSE:  NiniteSourcePath: \\\bauer-pl.bauermedia.group\netlogon\iaao\Ninite\NinitePro.exe<br />
VERBOSE:  Apps            : Skype<br />
VERBOSE:  LogsAge         : 180<br />
VERBOSE:  CachePaths      : \\\lxfile41.bauer-pl.bauermedia.group\zwt\programy\Ninite\NiniteDownloads\files 
\\mstool54.bauer-pl.bauermedia.group\gpo$\ninite\files<br />
VERBOSE:  UpdateOnly      : true<br />
VERBOSE:  RootDir         : c:\Tools\Ninite<br />
VERBOSE: Local ninitepro.exe file: exists and does not require an update.<br />
VERBOSE: Testing connection: lxfile41.bauer-pl.bauermedia.group ..<br />
VERBOSE:  Average ping: 34.5<br />
VERBOSE: Testing connection: mstool54.bauer-pl.bauermedia.group ..<br />
VERBOSE:  Average ping: 40<br />
VERBOSE: The fastest cache path: lxfile41.bauer-pl.bauermedia.group<br />
VERBOSE: Launching logs retention..<br />
VERBOSE: Deleted 0 log files from c:\Tools\Ninite\Log folder<br />
VERBOSE: Executed command : c:\Tools\Ninite\App\NinitePro.exe /disableshortcuts /disableautoupdate /allusers /silent . 
/updateonly /select Skype /cachepath \\\lxfile41.bauer-pl.bauermedia.group\zwt\programy\Ninite\NiniteDownloads\files<br />
VERBOSE: Ninite log file  : I160146_20161223163702_update.txt<br />
VERBOSE: Ninite status    : OK<br />
VERBOSE: =========== END [Elapsed time: 0h. 0m. 25s.] ===========<br />
VERBOSE:  <br />