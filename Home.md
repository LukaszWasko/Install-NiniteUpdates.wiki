Welcome to the Install-NiniteUpdates wiki!

Powershell [Install-NiniteUpdates.ps1](https://github.com/LukaszWasko/Install-NiniteUpdates/blob/master/Install-NiniteUpdates.ps1) script takes care of your installation/updating process in Active Directory Environment.

## Main script's futures:
* Works inside and outside internal network (it decides whether to use caches or not if provided)
* Supports multiple cache locations - selects the fastest one
* extended script's and ninite's logs in separated files (with custom rotation)
* Updating local copy of ninitepro.exe file
* With the help of Scheduler you can plan multiple tasks updating your company software
* Tested on Windows 7 (Powershell 2.0 minimum) and Windows 10.

## Hint for GPO with scheduler:
### GPO Settings:
* Security Filtering: _Authenticated Users_
* GPO Content with scheduler's two tasks creating (before and after user's logon):
![](https://github.com/LukaszWasko/LukaszWasko.github.io/blob/master/ninite-gpo-screenshots.png)

## Examples of manual use
### Example #1:

`C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -file "C:\tools\ninite\Install-NiniteUpdates.ps1" -apps "Skype" -NiniteSourcePath "\\dcsrv01.contoso.com\netlogon\Ninite\NinitePro.exe" -CachePaths "\\fssrv01.contoso.com\Ninite\NiniteDownloads\files \\fssrv02.contoso.com\Ninite\NiniteDownloads\files" -updateonly -LogsAge "180"`

c:\Tools\Ninite\Log\scriptLogs.txt output :

<sub><sup>_================== Start ==================<br />_
_Received variables:<br />_
 _NiniteSourcePath: \\\dcsrv01.contoso.com\netlogon\Ninite\NinitePro.exe<br />_
 _Apps            : Skype<br />_
 _LogsAge         : 180<br />_
 _CachePaths      : \\\fssrv01.contoso.com\Ninite\NiniteDownloads\files \\\fssrv02.contoso.com\Ninite\NiniteDownloads\files<br />_
 _UpdateOnly      : true<br />_
 _RootDir         : c:\Tools\Ninite<br />_
_Local ninitepro.exe file: exists and does not require an update.<br />_
_Testing connection: fssrv01.contoso.com ..<br />_
 _Average ping: 34.5<br />_
_Testing connection: fssrv02.contoso.com ..<br />_
 _Average ping: 40<br />_
_The fastest cache path: fssrv01.contoso.com<br />_
_Launching logs retention..<br />_
_Deleted 0 log files from c:\Tools\Ninite\Log folder<br />_
_Executed command : c:\Tools\Ninite\App\NinitePro.exe /disableshortcuts /disableautoupdate /allusers /silent . /updateonly /select Skype /cachepath \\\fssrv01.contoso.com\Ninite\NiniteDownloads\files<br />_
_Ninite log file  : COMPUTERNAME_20161223163702_update.txt<br />_
_Ninite status    : OK<br />_
_=========== END [Elapsed time: 0h. 0m. 25s.] ===========</sub></sup><br />_
 <br />

c:\Tools\Ninite\Log\COMPUTERNAME_20161223163702_update.txt output:

<sub><sup>_OK_</sub></sup><br />

### Example #2:<br />
[under Powershell ISE]:<br />
> C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -file "C:\tools\ninite\Install-NiniteUpdates.ps1" -apps "\`"Flash (IE)\`""<br />

[at Scheduler]:

> C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -file "C:\tools\ninite\Install-NiniteUpdates.ps1" -apps "\"Flash (IE)\""<br />

c:\Tools\Ninite\Log\scriptLogs.txt output :

<sub><sup>[23.12.2016 17:00:55]: ================== Start ==================<br />
[23.12.2016 17:00:55]: Received variables:<br />
[23.12.2016 17:00:55]:  NiniteSourcePath: \\\dcsrv01.contoso.com\netlogon\Ninite\NinitePro.exe<br />
[23.12.2016 17:00:55]:  Apps            : Flash (IE)<br />
[23.12.2016 17:00:55]:  UpdateOnly      : false<br />
[23.12.2016 17:00:55]:  RootDir         : c:\Tools\Ninite<br />
[23.12.2016 17:00:58]: ninite.com returned expected status: 200<br />
[23.12.2016 17:00:58]: Cache path are unavailable or did not entered. Apps will be downloaded from ninite.com.<br />
[23.12.2016 17:00:58]: Executed command : c:\Tools\Ninite\App\NinitePro.exe /disableshortcuts /disableautoupdate /allusers /silent . /select Flash (IE)<br />
[23.12.2016 17:01:01]: Ninite log file  : COMPUTERNAME_20161223170101_install.txt<br />
[23.12.2016 17:01:01]: Ninite status    : Failed - Could not find specified application: (IE) - 12442<br />
[23.12.2016 17:01:01]: =========== END [Elapsed time: 0h. 0m. 6s.] ===========<br />
[23.12.2016 17:01:01]:  </sub></sup><br />
