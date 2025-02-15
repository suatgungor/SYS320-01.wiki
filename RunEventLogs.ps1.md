. .\EventLogFunctions.ps1  

$Days = 15

$logonLogoffData = Get-LogonLogoffEvents -Days $Days
Write-Host "Logon and Logoff Events:"
$logonLogoffData | Format-Table -AutoSize

$startupShutdownData = Get-StartupShutdownEvents -Days $Days
$startupShutdownData | Format-Table -AutoSize