# New-MVQuery
## Synopsis
Defines a search criteria for use in a metaverse search
## Syntax
    New-MVQuery [-Attribute] <String> [[-Operator] <MVSearchFilterOperator>] [[-Value] <Object>] 

## Description
The New-MVQuery cmdlet creates an object that stores the criteria to use in a metaverse search. This cmdlet is used in conjunction with the [[Get-MVObject]] cmdlet

## Parameters
#### -Attribute \<string>
The name of the attribute to query

| | |
| --- | --- |
| Required? | true |
| Position? | 1 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

#### -Operator \<string>
The operator to apply to the query. This must be on of the supported Metaverse seach operators for the data type of the attribute specified. Allowed values are `Equals`, `Contains`, `NotContains`, `IsPresent`, `IsNotPresent`, `StartsWith`, and `EndsWith`

| | |
| --- | --- |
| Required? | true |
| Position? | 2 |
| Default value | 
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

#### -Value <Object>
The value to search for

| | |
| --- | --- |
| Required? | true |
| Position? | 3 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

#### \<CommonParameters>
This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see
[about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## Examples
### Passing an MVQuery using the pipeline
This example gets any object in the metaverse that has an accountName attribute starting with 'test'
```
PS C:\> New-MVQuery -Attribute accountName -Operator StartsWith -Value "test" | Get-MVObject
```
### Passing multiple MVQuery objects using the pipeline
This example gets all objects that have a value in their department attribute, and have an accountName that starts with 'test'
```
PS C:\> New-MVQuery -Attribute accountName -Operator StartsWith -Value "test" | New-MVQuery -Attribute department -Operator IsPresent | Get-MVObject
```
### Passing an MVQuery objects as parameters
This example also gets all objects that have a value in their department attribute, and have an accountName that starts with 'test'
```
PS C:\> $queries = @();
$queries += New-MVQuery -Attribute accountName -Operator StartsWith -Value "test" 
$queries += New-MVQuery -Attribute department -Operator IsPresent 
Get-MVObject -Queries $queries
```
### Gets metaverse objects using a search type other than 'equals'
Use the [[New-MVQuery]] cmdlet to create advanced search parameters, and pass the resulting object to [[Get-MVObject]]
```
PS C:\> New-MVQuery -Attribute accountName -Operator StartsWith -Value "test" | Get-MVObject
```
### Get metaverse objects matching advanced criteria
Gets all metaverse objects that have accountNames starting with 'test' and have a department attribute present. This example shows two ways of performing the query, using the pipeline, as well as using an array. See [[New-MVQuery]] cmdlet for more information on defining advanced search parameters
```
PS C:\> New-MVQuery -Attribute accountName -Operator StartsWith -Value "test" | New-MVQuery -Attribute department -Operator IsPresent | Get-MVObject

$queries = @();
$queries += New-MVQuery -Attribute accountName -Operator StartsWith -Value "test" 
$queries += New-MVQuery -Attribute department -Operator IsPresent 
Get-MVObject -Queries $queries
```
