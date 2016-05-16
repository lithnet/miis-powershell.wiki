# Set-MVProvisioningRulesExtension
## Synopsis
Turns the provisioning rules extension on or off

## Syntax
    Set-MVProvisioningRulesExtension [-Enabled] <Boolean> [<CommonParameters>]

## Description
The [[Set-MVProvisioningRulesExtension]] allows you to programmatically turn the metaverse provisioning rules extension on or off

## Parameters
#### -Enabled \<Boolean>
Specifies if the provisioning rules extension should be enabled or disabled

| | |
| --- | --- |
| Required? | true|
| Position? | 1 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

#### \<CommonParameters>
This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see
[about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## Examples
### Turn the provisioning rules extension on
    PS C:\> Set-MVProvisioningRulesExtension -Enabled $true

### Turn the provisioning rules extension off
    PS C:\> Set-MVProvisioningRulesExtension -Enabled $false