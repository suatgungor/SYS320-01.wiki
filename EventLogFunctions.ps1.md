function Get-LogonLogoffEvents {
    param ($Days)

    $startTime = (Get-Date).AddDays(-$Days)
    $eventIds = @(4624, 4634)

    $events = Get-WinEvent -FilterHashtable @{LogName="Security"; Id=$eventIds; StartTime=$startTime} -ErrorAction SilentlyContinue
    $logRecords = @()

    foreach ($event in $events) {
        $user = "Unknown"
        if ($event.Properties.Count -gt 0) {
            $user = $event.Properties[0].Value
        }

        $eventType = if ($event.Id -eq 4624) { "Logon" } else { "Logoff" }

        $logRecords += [PSCustomObject]@{
            Time  = $event.TimeCreated
            Id    = $event.Id
            Event = $eventType
            User  = $user
        }
    }

    return $logRecords
}

function Get-StartupShutdownEvents {
    param ($Days)

    $startTime = (Get-Date).AddDays(-$Days)
    $eventIds = @(6005, 6006)

    $events = Get-WinEvent -FilterHashtable @{LogName="System"; Id=$eventIds; StartTime=$startTime} -ErrorAction SilentlyContinue
    $sysRecords = @()

    foreach ($event in $events) {
        $eventType = if ($event.Id -eq 6005) { "Startup" } else { "Shutdown" }

        $sysRecords += [PSCustomObject]@{
            Time  = $event.TimeCreated
            Id    = $event.Id
            Event = $eventType
            User  = "System"
        }
    }

    return $sysRecords
}
