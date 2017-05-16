# Get-MVObject
## Synopsis
Gets one or more objects from the metaverse
## Syntax
    Get-MVObject [-ObjectType] <String> [<CommonParameters>]

    Get-MVObject [-ObjectType] <String> [-Attribute] <String> [-Value] <Object> [<CommonParameters>]

    Get-MVObject [-ID] <Guid> [<CommonParameters>]

    Get-MVObject [[-ObjectType] <String>] [[-Queries] <MVAttributeQuery[]>] [[-Collation] <String>] [<CommonParameters>]

## Description
The [[Get-MVObject]] cmdlet allows you to get one or more objects from the metaverse using either search criteria or a known metaverse object ID

## Parameters
#### -ObjectType \<string>
The object class to query for

| | |
| --- | --- |
| Required? | true |
| Position? | 1 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

#### -Attribute \<string>
The name of the attribute to search with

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

#### -ID <Guid>
The object ID of the metaverse object to retrieve

| | |
| --- | --- |
| Required? | true |
| Position? | 1 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

#### -Queries <MVAttributeQuery[]>
One or more queries to use for advanced searching. The query is constructed using AND conditions between the query items

| | |
| --- | --- |
| Required? | false |
| Position? | 2 |
| Default value |
| Accept pipeline input? | true |
| Accept wildcard characters? | false |

#### -Collation <String>
The database collation to use in the search

| | |
| --- | --- |
| Required? | false |
| Position? | 3 |
| Default value | SQL_Latin1_General_CP1_CI_AS |
| Accept pipeline input? | false |
| Accept wildcard characters? | false |

#### \<CommonParameters>
This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see
[about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## Examples
### Get a metaverse object by ID
```
PS C:\> Get-PendingImportUpdates -MA ADMA
CSMVLinks          : {ADMA}
Attributes         : {}
PrimaryObjectClass : placeholder
ObjectClasses      : {placeholder}
DN                 : ea2a2a25-ad02-e611-8020-005056b50bb9
DNAttributes       : {}
ID                 : ea2a2a25-ad02-e611-8020-005056b50bb9
```
### Get metaverse objects of type 'user'
```
PS C:\> Get-MVObject -ObjectClass user 
```
### Get metaverse objects matching a specific account name
The following example searches the metaverse for an object of type 'user' with an accountName of 'jsmith'
```
PS C:\> Get-MVObject -ObjectClass user -Attribute accountName -Value jsmith
```
### Get all metaverse objects matching an attribute value
The following example gets all metaverse objects of the 'user' object class with an accountType attribute value of 'custom'
```
PS C:\> Get-MVObject -ObjectClass user -Attribute accountType -Value custom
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
