# General

## powerGateServer

powerGate Server has already a standard Logging, [read here for more details](https://www.coolorange.com/wiki/doku.php?id=powergateserver:logging)

### ERP Plugin

+ Logs into the [EventLog](https://www.coolorange.com/wiki/doku.php?id=powergateserver:logging)
+ LogFile: `C:\Users\coolorange.VTP20-E-00\AppData\Local\coolOrange\Projects\ERP_Plugin-powergateServer.txt`
+ Configure path inside following PowerShell file: _Vault.Custom\addinVault\powerGateinMain.ps1_
   + `$global:loggingSettings.LogFile = Join-Path $env:LOCALAPPDATA "coolOrange\Pr


