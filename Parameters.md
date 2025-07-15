# PowerShell Parameters Wiki

PowerShell cmdlets, scripts, and functions use parameters to accept input and modify behavior. This wiki provides an overview of PowerShell parameters, their types, syntax, and usage.

## 1. Parameter Syntax

- Parameters are specified by name, preceded by a hyphen (`-`), followed by a value.
- Example:  
  ```powershell
  Get-Process -Name "notepad"
  ```

## 2. Common Parameter Types

| Type               | Example Usage                  | Description                                      |
|--------------------|-------------------------------|--------------------------------------------------|
| **Int**            | `-Count 5`                    | Integer input                                    |
| **String**         | `-Name "value"`               | Text input                                       |
| **Array**          | `-ComputerName "A","B"`       | String[]                                         |
| **Switch**         | `-Force`                      | present = `$true`, absent = `$false`             |
| **DateTime**       | `-Date (Get-Date)`            | Datetime                                         |
| **PSCredential**   | `-Credential (Get-Credential)`| User credentials                                 |
| **PSObject**       | `-InputObject (Get-Service)`  | Used to accept piped input                       |

## 3. Common Parameters

Always add the CmdletBinding keyword before declaring parameters

  ```powershell
[CmdletBinding()]
    param(...)
  ```

This unlocks the ability to use the common parameters below:

- `-Verbose`
- `-Debug`
- `-ErrorAction`
- `-ErrorVariable`
- `-OutVariable`
- `-OutBuffer`
- `-PipelineVariable`
- `-WarningAction`
- `-WarningVariable`

## 4. Mandatory and Optional Parameters

- Parameters can be required (`[Parameter(Mandatory)]`) or optional (default).
- Setting (Mandatory=$true) can be done but isn't needed
- Setting (Mandatory=$false) is bad practice and makes the code less readable
  
  ```powershell
  function Test-Mandatory {
      param(
          [Parameter(Mandatory)]
          [string]$Name
      )
  }
  ```

## 5. Named vs. Positional Parameters

- **Named:** Explicitly specify parameter name.
- **Positional:** Omit the name if the position matches.
  ```powershell
  function Test-Position {
      param(
          [Parameter(Position=0)]
          [string]$FirstName
          [Parameter(Position=1)]
          [String]$LastName
      )
  }
  # "John" is positional for -FirstName
  # "Doe" is positional for -LastName
  Test-Position "John" "Doe"   
  ```



## 6. Parameter Alias

You can  parameters in scripts/functions:

- Use `[Alias()]` to allow for alternative names for a parameter
- Using Alias names do not change the name of the parameter

```powershell
function Test-Alias {
    param(
        [Alias("PC","System")]
        [string]$ComputerName
    )
    "ComputerName = $ComputerName"
}
# The following are all equivalent and will produce the same results
Test-Alias -PC "PC01"
Test-Alias -System "PC01"
Test-Alias -ComputerName "PC01"
```

## 7. Parameter Validation

Some cmdlets add parameters dynamically at runtime, depending on context.
- `[ValidateSet()]`: Restrict values to a set.
- `[ValidateRange()]`: Restrict values to a range.
- `[ValidateScript({$_ ...})]`: Restrict values that match a script.  $_ is the value that is input
- `[ArgumentCompleter({...})]`: This goes with ValidateScript to enable tab completion for results of script

Example:
```powershell
function Test-Validation {
    param(
        [ValidateSet("System", "Application", "Security")]
        [string]$LogName,
        [ValidateRange(1, 100)]
        [int]$MaxEvents,
        
        [ValidateScript({$_ -in Get-Content .\servers.txt})]
        [ArgumentCompleter({Get-Content .\servers.txt})]
        [string]$ComputerName
    )
}
``` 

## 8. Parameter Sets

- Cmdlets can support multiple "parameter sets," each with a unique combination of parameters.
- Only parameters from one set can be used at a time.
- Example:
 ```powershell
  function Test-ParameterSets {
       [CmdletBinding(DefaultParameterSetName = 'Set1')]
       param(
          [Parameter(ParameterSetName = 'Set1', Position 0)]
          [String]$Var1
          [Parameter(ParameterSetName = 'Set2', Position 0)]
          [String]$Var2
          
          [String]$Var3  # Available to both Parameter Sets
      )
      "Using Parameter Set $($PSCmdlet.ParameterSetName)"
  }
  ```

  ## 9. Pipeline Input

- Cmdlets can support multiple "parameter sets," each with a unique combination of parameters.
- Only parameters from one set can be used at a time.
- Example:
 ```powershell
  function Test-ParameterSets {
       [CmdletBinding(DefaultParameterSetName = 'Set1')]
       param(
          [Parameter(ParameterSetName = 'Set1', Position 0)]
          [String]$Var1
          [Parameter(ParameterSetName = 'Set2', Position 0)]
          [String]$Var2
          
          [String]$Var3  # Available to both Parameter Sets
      )
      "Using Parameter Set $($PSCmdlet.ParameterSetName)"
  }
  ```

## 10. Help and Discovery

- Use `Get-Help <cmdlet>` for parameter info.
- Example:  
  ```powershell
  Get-Help Get-Process -Parameter *
  ```

## 11. Example: Writing a Function with Parameters

```powershell
function Get-Greeting {
    param(
        [Parameter(Mandatory)]
        [string]$Name,

        [switch]$Excited
    )
    if ($Excited) {
        "Hello, $Name!"
    } else {
        "Hello, $Name."
    }
}
```

---

**References:**
- [Microsoft Docs: Cmdlet Parameters](https://learn.microsoft.com/powershell/scripting/developer/cmdlet/cmdlet-parameters)
- [Get-Help](https://learn.microsoft.com/powershell/scripting/developer/help/get-help)
