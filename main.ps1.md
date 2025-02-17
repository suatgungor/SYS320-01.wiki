. "$PSScriptRoot\Apache-Logs.ps1"

$results = Get-FilteredIPs -Page "index.html" -HttpCode "404" -Browser "Chrome"

$results | Format-Table -AutoSize
