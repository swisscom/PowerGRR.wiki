See [examples](#examples) or use the [script](#powershell-function-for-reading-registry-keys-from-sigma-rules) directly

## Requirement
The function requires the **PowerShell module [powershell-yaml](https://github.com/cloudbase/powershell-yaml)** to be installed for the YAML conversion. The powershell-yaml module requires the [YamlDotNet library](https://github.com/aaubry/YamlDotNet). Instead of using the provided binaries from the [powershell-yaml](https://github.com/cloudbase/powershell-yaml) repo, use the binaries from [AppVeyor](https://ci.appveyor.com/project/aaubry/yamldotnet/build/artifacts).

## Examples
The current [apt_chafer_mar18](https://github.com/Neo23x0/sigma/blob/master/rules/apt/apt_chafer_mar18.yml) is used as an example.

### Read all registry keys and transform wildcards into corresponding hives.
``` powershell
PS> Get-SigmaRegistryKeys ..\sigma-oilrig.yaml
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\UMe
HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\UMe
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\UT
HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\UT
HKEY_LOCAL_MACHINE\\Control\SecurityProviders\WDigest\UseLogonCredential
HKEY_CURRENT_USER\\Control\SecurityProviders\WDigest\UseLogonCredential
```

### Use PowerGRR to invoke a GRR flow directly from the given Sigma rule registry keys
``` powershell
Invoke-GRRFlow -Credential $cred -ComputerName $target -Flow RegistryFinder -Key (Get-SigmaRegistryKeys ..\sigma-oilrig.yaml)
```

### Use PowerGRR to invoke a GRR hunt directly from the given Sigma rule registry keys
``` powershell
$hunt = new-grrhunt -Credential $cred -Flow RegistryFinder -Key (Get-SigmaRegistryKeys ..\sigma-oilrig.yaml) -HuntDescription "Check OilRig sigma rule" -RuleType OS -ClientRate 500 -ClientLimit 0 -OnlyId -OS os_windows
```

## PowerShell function for reading registry keys from Sigma rules

See also https://gist.github.com/Karneades/967904b3a4aaac87def3710d5eb13490.

``` powershell
function Get-SigmaRegistryKeys ()
{
    param(
        [string]
        $FilePath
    )

    if (Test-Path $FilePath)
    {
        $fileContent = gc $FilePath
        $content = ''
        foreach ($line in $fileContent)
        {
            $content = $content + "`n" + $line
        }

        $ret = ConvertFrom-Yaml $content -AllDocuments

        $detection = $ret.detection

        foreach ($d in $detection)
        {
            foreach ($key in $d.keys)
            {
                if ($d[$key].eventid -eq 13)
                {
                    $regkeys = $d[$key].TargetObject

                    foreach ($regkey in $regkeys)
                    {
                        [regex]$pattern = "\*"

                        if ($regkey.contains("*"))
                        {
                            $regkey2 = $regkey
                            $pattern.Replace($regkey2,"HKEY_LOCAL_MACHINE\",1)

                            $regkey = $pattern.Replace($regkey,"HKEY_CURRENT_USER\",1)

                        }
                        $regkey
                    }
                }
            }
        }
    }
    else
    {
        write-error "File not found: $FilePath"
    }
}
```