    $chromeProcess = Get-Process 'chrome' -ErrorAction SilentlyContinue
    
    if ($chromeProcess) {
        $chromeProcess | Stop-Process
    }
    else {
        Start-Process "chrome.exe" "https://www.champlain.edu"
    }