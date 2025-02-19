function ApacheLogs1() {
    $logsNotFormatted = Get-Content C:\xampp\apache\logs\access.log
    $stableRecords = @()

    for ($i=0; $i -lt $logsNotFormatted.Count; $i++) {
        $words = $logsNotFormatted[$i] -split " "

        $stableRecords += [PSCustomObject]@{
            "IP"        = $words[0]
            "Time"      = $words[3].Trim("[")
            "Method"    = $words[5].Trim('"')
            "Page"      = $words[6]
            "Protocol"  = $words[7].Trim('"')
            "Response"  = $words[8]
            "Referrer"  = $words[10].Trim('"')
            "Client"    = $words[11..($words.Count - 1)] -join " "
        }
    }

    return $stableRecords | Where-Object { $_.IP -like "10.*" }
}

$stableRecords = ApacheLogs1
$stableRecords | Format-Table -AutoSize -Wrap
