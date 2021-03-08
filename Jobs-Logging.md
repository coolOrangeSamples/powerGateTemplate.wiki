# General

+ Library [PSFramework](https://github.com/PowershellFrameworkCollective/psframework) is used for Logging


+ LogFile: `"C:\Users\coolorange.VTP20-E-00\AppData\Local\coolOrange\Projects\powerJobs.txt"`
+ Configure path inside following PowerShell file: _C:\ProgramData\coolOrange\powerJobs\Modules\Import.Shared.Modules.psm1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Projects\powerJobs.txt"`

## PDF Job

+ LogFile: `C:\Users\coolorange.VTP20-E-00\AppData\Local\coolOrange\Projects\ErpService.Create.Pdf-Job.txt`
+ Configure path inside following PowerShell file: _C:\ProgramData\coolOrange\powerJobs\Jobs\ErpService.Create.PDF.ps1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Projects\ErpService.Create.Pdf-Job.txt"`