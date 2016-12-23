Welcome to the Install-NiniteUpdates wiki!

Powershell Install-NiniteUpdates.ps1 script takes care of your installation/updating process in Active Directory Environment.

## Main script's futures:
* Works in and outside internal network
* Supports multiple cache locations - selects the fastest one
* extended script's and ninite's logs in separated files (with custom rotation)
* Updating local copy of ninitepro.exe file
* With the help of Scheduler you can plan multiple tasks updating your company software

### Example #1:

`C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -file "C:\tools\ninite\Install-NiniteUpdates.ps1" -apps "Skype" -NiniteSourcePath "\\dcsrv01.contoso.com\netlogon\Ninite\NinitePro.exe" -CachePaths "\\fssrv01.contoso.com\Ninite\NiniteDownloads\files \\fssrv02.contoso.com\Ninite\NiniteDownloads\files" -updateonly -LogsAge "180"`

c:\Tools\Ninite\Log\scriptLogs.txt output :

_================== Start ==================<br />_
_Received variables:<br />_
 _NiniteSourcePath: \\\bauer-pl.bauermedia.group\netlogon\iaao\Ninite\NinitePro.exe<br />_
 _Apps            : Skype<br />_
 _LogsAge         : 180<br />_
 _CachePaths      : \\\lxfile41.bauer-pl.bauermedia.group\zwt\programy\Ninite\NiniteDownloads\files _
_\\mstool54.bauer-pl.bauermedia.group\gpo$\ninite\files<br />_
 _UpdateOnly      : true<br />_
 _RootDir         : c:\Tools\Ninite<br />_
_Local ninitepro.exe file: exists and does not require an update.<br />_
_Testing connection: lxfile41.bauer-pl.bauermedia.group ..<br />_
 _Average ping: 34.5<br />_
_Testing connection: mstool54.bauer-pl.bauermedia.group ..<br />_
 _Average ping: 40<br />_
_The fastest cache path: lxfile41.bauer-pl.bauermedia.group<br />_
_Launching logs retention..<br />_
_Deleted 0 log files from c:\Tools\Ninite\Log folder<br />_
_Executed command : c:\Tools\Ninite\App\NinitePro.exe /disableshortcuts /disableautoupdate /allusers /silent . _
_/updateonly /select Skype /cachepath \\\lxfile41.bauer-pl.bauermedia.group\zwt\programy\Ninite\NiniteDownloads\files<br />_
_Ninite log file  : I160146_20161223163702_update.txt<br />_
_Ninite status    : OK<br />_
_=========== END [Elapsed time: 0h. 0m. 25s.] ===========<br />_
 <br />

c:\Tools\Ninite\Log\I160146_20161223163702_update.txt output:

_OK_<br />

### Example #2:<br />
[under Powershell ISE]:<br />
> C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -file "C:\tools\ninite\Install-NiniteUpdates.ps1" -apps "`"Flash (IE)`""<br />

[at Scheduler]:

> C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -file "C:\tools\ninite\Install-NiniteUpdates.ps1" -apps "\"Flash (IE)\""<br />