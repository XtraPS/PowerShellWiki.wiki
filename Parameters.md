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
| **String**         | `-Name "value"`               | Text input                                       |
| **Int**            | `-Count 5`                    | Integer input                                    |
| **Switch**         | `-Force`                      | present = `$true`, absent = `$false`             |
| **Array**          | `-ComputerName "A","B"`       | String[]                                         |
| **PSCredential**   | `-Credential (Get-Credential)`| User credentials                                 |
| **PSObject**       | `-InputObject (Get-Service)`  | Used to accept piped input                       |

## 3. Parameter Sets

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

## 4. Mandatory and Optional Parameters

- Parameters can be required (`[Parameter(Mandatory=$true)]`) or optional (default).
- Example:
  ```powershell
  function Test-Mandatory {
      param(
          [Parameter(Mandatory=$true)]
          [string]$Name
      )
  }
  ```

## 5. Named vs. Positional Parameters

- **Named:** Explicitly specify parameter name.
- **Positional:** Omit the name if the position matches.
  ```powershell
  Get-Process "notepad"   # "notepad" is positional for -Name
  ```

## 6. Common Parameters

All cmdlets support these common parameters:

- `-Verbose`
- `-Debug`
- `-ErrorAction`
- `-ErrorVariable`
- `-OutVariable`
- `-OutBuffer`
- `-PipelineVariable`
- `-WarningAction`
- `-WarningVariable`

## 7. Parameter Attributes

You can decorate parameters in scripts/functions:

- `[Parameter()]`: Specify attributes (Mandatory, Position, ValueFromPipeline, etc.)
- `[ValidateSet()]`: Restrict values to a set.
- `[ValidateRange()]`: Restrict values to a range.
- `[Alias()]`: Set alternative names.

Example:
```powershell
function Demo {
    param(
        [Parameter(Mandatory=$true, Position=0)]
        [ValidateSet("Start", "Stop")]
        [string]$Action,

        [Alias("Server")]
        [string]$ComputerName
    )
}
```

## 8. Dynamic Parameters

Some cmdlets add parameters dynamically at runtime, depending on context.

## 9. Help and Discovery

- Use `Get-Help <cmdlet>` for parameter info.
- Example:  
  ```powershell
  Get-Help Get-Process -Parameter *
  ```

## 10. Example: Writing a Function with Parameters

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
