# General

## Vaukt

### powerEvents

+ LogFile: `"C:\Users\coolorange.VTP20-E-00\AppData\Local\coolOrange\Projects\powerEvents.txt"`
+ Configure path inside following PowerShell file: _Vault.Custom\addinVault\powerGateinMain.ps1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Pr

### Datastandard

+ LogFile: `C:\Users\<USERNAME>\AppData\Local\coolOrange\Projects\VDS_Vault-powerGate.txt`
+ Configure path inside following PowerShell file: _C:\ProgramData\coolOrange\powerEvents\Modules\Import.Logging.psm1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Projects\powerEvents.txt"`

## Inventor

### Datastandard

+ LogFile: `C:\Users\<USERNAME>\AppData\Local\coolOrange\Projects\VDS_Inventor-powerGate.txt`
+ Configure path inside following PowerShell file: _CAD.Custom\addins\powerGateinMain.ps1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Projects\VDS_Inventor-powerGate.txt"`