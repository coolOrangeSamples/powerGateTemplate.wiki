# General

## Vaukt

### powerEvents

### Datastandard

+ LogFile: `C:\Users\<USERNAME>\AppData\Local\coolOrange\Projects\VDS_Vault-powerGate.txt`
+ Configure path inside following PowerShell file: _Vault.Custom\addinVault\powerGateinMain.ps1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Projects\VDS_Vault-powerGate.txt"`

## Inventor

### Datastandard

+ LogFile: `C:\Users\<USERNAME>\AppData\Local\coolOrange\Projects\VDS_Inventor-powerGate.txt`
+ Configure path inside following PowerShell file: _CAD.Custom\addins\powerGateinMain.ps1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Projects\VDS_Inventor-powerGate.txt"`