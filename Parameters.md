```PowerShell
[CmdletBinding()]
param (
    [Alias("ServerName")]
    [Parameter(Mandatory = $true, Position = 0)]
    [String]$ComputerName

    [ValidateSet("Server 2012", "Server 2019", "Server 2022","Server 2025")]
    [String[]]$OS
    [Switch]$IncludeCPUInfo
    [Int]$Max
)
```
 