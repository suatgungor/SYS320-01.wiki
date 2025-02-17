function Get-FilteredIPs {
    param (
        [string]$Page,
        [string]$HttpCode,
        [string]$Browser
    )

    $logFile = "C:\xampp\apache\logs\access.log"

    $filteredLogs = Get-Content $logFile | Where-Object { 
        $_ -match $Page -and $_ -match $HttpCode -and $_ -match $Browser
    }

    $regex = "\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b"
    $ips = $filteredLogs | ForEach-Object { 
        if ($_ -match $regex) { $matches[0] }
    }

    $ipCounts = $ips | Group-Object | Select-Object Name, Count

    return $ipCounts
}
