. .\EventLogFunctions.ps1  

$Days = 15

$logonLogoffData = Get-LogonLogoffEvents -Days $Days
Write-Host "Logon and Logoff Events:"
$logonLogoffData

$startupShutdownData = Get-StartupShutdownEvents -Days $Days
$startupShutdownData