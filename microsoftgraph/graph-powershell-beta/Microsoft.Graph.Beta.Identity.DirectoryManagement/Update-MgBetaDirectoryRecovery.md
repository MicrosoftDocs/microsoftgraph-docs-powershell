---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Identity.DirectoryManagement-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.directorymanagement/update-mgbetadirectoryrecovery
Locale: en-US
Module Name: Microsoft.Graph.Beta.Identity.DirectoryManagement
ms.date: 12/25/2026
PlatyPS schema version: 2024-05-01
title: Update-MgBetaDirectoryRecovery
---

# Update-MgBetaDirectoryRecovery

## SYNOPSIS

Update the navigation property recovery in directory

> [!NOTE]
> To view the v1.0 release of this cmdlet, view [Update-MgDirectoryRecovery](/powershell/module/Microsoft.Graph.Identity.DirectoryManagement/Update-MgDirectoryRecovery?view=graph-powershell-1.0)

## SYNTAX

### UpdateExpanded (Default)

```
Update-MgBetaDirectoryRecovery [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-Id <string>]
 [-Jobs <IMicrosoftGraphEntraRecoveryServicesRecoveryJobBase[]>]
 [-Snapshots <IMicrosoftGraphEntraRecoveryServicesSnapshot[]>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Update

```
Update-MgBetaDirectoryRecovery -BodyParameter <IMicrosoftGraphEntraRecoveryServicesRecovery>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Update the navigation property recovery in directory

## EXAMPLES

### EXAMPLE 1

{{ Add code here }}

### EXAMPLE 2

{{ Add code here }}

## PARAMETERS

### -AdditionalProperties

Additional Parameters

```yaml
Type: System.Collections.Hashtable
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -BodyParameter

recovery
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphEntraRecoveryServicesRecovery
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: Update
  Position: Named
  IsRequired: true
  ValueFromPipeline: true
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Break

Wait for .NET debugger to attach

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: False
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Confirm

Prompts you for confirmation before running the cmdlet.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: ''
SupportsWildcards: false
Aliases:
- cf
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Headers

Optional headers that will be added to the request.

```yaml
Type: System.Collections.IDictionary
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: true
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -HttpPipelineAppend

SendAsync Pipeline Steps to be appended to the front of the pipeline

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Runtime.SendAsyncStep[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -HttpPipelinePrepend

SendAsync Pipeline Steps to be prepended to the front of the pipeline

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Runtime.SendAsyncStep[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Id

The unique identifier for an entity.
Read-only.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Jobs

Collection of all recovery jobs (both preview and recovery) for the tenant.
To construct, see NOTES section for JOBS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphEntraRecoveryServicesRecoveryJobBase[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Proxy

The URI for the proxy server to use

```yaml
Type: System.Uri
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -ProxyCredential

Credentials for a proxy server to use for the remote call

```yaml
Type: System.Management.Automation.PSCredential
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -ProxyUseDefaultCredentials

Use the default credentials for the proxy

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: False
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -ResponseHeadersVariable

Optional Response Headers Variable.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases:
- RHV
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Snapshots

Collection of backup snapshots available for the tenant.
To construct, see NOTES section for SNAPSHOTS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphEntraRecoveryServicesSnapshot[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -WhatIf

Runs the command in a mode that only reports what would happen without performing the actions.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: ''
SupportsWildcards: false
Aliases:
- wi
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable,
-InformationAction, -InformationVariable, -OutBuffer, -OutVariable, -PipelineVariable,
-ProgressAction, -Verbose, -WarningAction, and -WarningVariable. For more information, see
[about_CommonParameters](https://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphEntraRecoveryServicesRecovery

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphEntraRecoveryServicesRecovery

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

BODYPARAMETER `<IMicrosoftGraphEntraRecoveryServicesRecovery>`: recovery
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Jobs <IMicrosoftGraphEntraRecoveryServicesRecoveryJobBase[]>]: Collection of all recovery jobs (both preview and recovery) for the tenant.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [FilteringCriteria <IMicrosoftGraphEntraRecoveryServicesRecoveryJobFilteringCriteriaBase>]: recoveryJobFilteringCriteriaBase
      [(Any) <Object>]: This indicates any property can be added to this object.
    [JobCompletionDateTime <DateTime?>]: The date and time when the job completed.
Null if the job is still running.
    [JobStartDateTime <DateTime?>]: The date and time when the job started.
    [Status <RecoveryStatus?>]: recoveryStatus
    [TargetStateDateTime <DateTime?>]: The target snapshot timestamp to which the tenant is being restored.
Supports $filter (eq, ne).
    [TotalChangedLinksCalculated <Int32?>]: The total count of changed directory object links (relationships) calculated by the job.
null until the job completes calculation.
Not all calculated link changes may be successfully applied; see totalLinksModified on derived types for the count of links that were actually modified.
    [TotalChangedObjectsCalculated <Int32?>]: The total count of changed directory objects calculated by the job.
null until the job completes calculation.
Not all calculated object changes may be successfully applied; see totalObjectsModified on derived types for the count of objects that were actually modified.
  [Snapshots <IMicrosoftGraphEntraRecoveryServicesSnapshot[]>]: Collection of backup snapshots available for the tenant.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: The date and time when the snapshot was created.
    [RecoveryJobs <IMicrosoftGraphEntraRecoveryServicesRecoveryJob[]>]: Collection of recovery jobs created for this snapshot.
      [FilteringCriteria <IMicrosoftGraphEntraRecoveryServicesRecoveryJobFilteringCriteriaBase>]: recoveryJobFilteringCriteriaBase
      [JobCompletionDateTime <DateTime?>]: The date and time when the job completed.
Null if the job is still running.
      [JobStartDateTime <DateTime?>]: The date and time when the job started.
      [Status <RecoveryStatus?>]: recoveryStatus
      [TargetStateDateTime <DateTime?>]: The target snapshot timestamp to which the tenant is being restored.
Supports $filter (eq, ne).
      [TotalChangedLinksCalculated <Int32?>]: The total count of changed directory object links (relationships) calculated by the job.
null until the job completes calculation.
Not all calculated link changes may be successfully applied; see totalLinksModified on derived types for the count of links that were actually modified.
      [TotalChangedObjectsCalculated <Int32?>]: The total count of changed directory objects calculated by the job.
null until the job completes calculation.
Not all calculated object changes may be successfully applied; see totalObjectsModified on derived types for the count of objects that were actually modified.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [TotalFailedChanges <Int32?>]: The count of changes (including both objects and links) that failed to apply during recovery.
      [TotalLinksModified <Int32?>]: The count of directory object links (relationships) that were successfully modified during recovery.
This value may be less than totalChangedLinksCalculated if some link changes failed.
      [TotalObjectsModified <Int32?>]: The count of directory objects that were successfully modified during recovery.
This value may be less than totalChangedObjectsCalculated if some object changes failed.
    [RecoveryPreviewJobs <IMicrosoftGraphEntraRecoveryServicesRecoveryPreviewJob[]>]: Collection of preview jobs created for this snapshot.
      [FilteringCriteria <IMicrosoftGraphEntraRecoveryServicesRecoveryJobFilteringCriteriaBase>]: recoveryJobFilteringCriteriaBase
      [JobCompletionDateTime <DateTime?>]: The date and time when the job completed.
Null if the job is still running.
      [JobStartDateTime <DateTime?>]: The date and time when the job started.
      [Status <RecoveryStatus?>]: recoveryStatus
      [TargetStateDateTime <DateTime?>]: The target snapshot timestamp to which the tenant is being restored.
Supports $filter (eq, ne).
      [TotalChangedLinksCalculated <Int32?>]: The total count of changed directory object links (relationships) calculated by the job.
null until the job completes calculation.
Not all calculated link changes may be successfully applied; see totalLinksModified on derived types for the count of links that were actually modified.
      [TotalChangedObjectsCalculated <Int32?>]: The total count of changed directory objects calculated by the job.
null until the job completes calculation.
Not all calculated object changes may be successfully applied; see totalObjectsModified on derived types for the count of objects that were actually modified.
      [Id <String>]: The unique identifier for an entity.
Read-only.
    [TotalChangedObjects <Int32?>]: The total number of changed objects identified in this snapshot.

JOBS <IMicrosoftGraphEntraRecoveryServicesRecoveryJobBase[]>: Collection of all recovery jobs (both preview and recovery) for the tenant.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [FilteringCriteria <IMicrosoftGraphEntraRecoveryServicesRecoveryJobFilteringCriteriaBase>]: recoveryJobFilteringCriteriaBase
    [(Any) <Object>]: This indicates any property can be added to this object.
  [JobCompletionDateTime <DateTime?>]: The date and time when the job completed.
Null if the job is still running.
  [JobStartDateTime <DateTime?>]: The date and time when the job started.
  [Status <RecoveryStatus?>]: recoveryStatus
  [TargetStateDateTime <DateTime?>]: The target snapshot timestamp to which the tenant is being restored.
Supports $filter (eq, ne).
  [TotalChangedLinksCalculated <Int32?>]: The total count of changed directory object links (relationships) calculated by the job.
null until the job completes calculation.
Not all calculated link changes may be successfully applied; see totalLinksModified on derived types for the count of links that were actually modified.
  [TotalChangedObjectsCalculated <Int32?>]: The total count of changed directory objects calculated by the job.
null until the job completes calculation.
Not all calculated object changes may be successfully applied; see totalObjectsModified on derived types for the count of objects that were actually modified.

SNAPSHOTS <IMicrosoftGraphEntraRecoveryServicesSnapshot[]>: Collection of backup snapshots available for the tenant.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CreatedDateTime <DateTime?>]: The date and time when the snapshot was created.
  [RecoveryJobs <IMicrosoftGraphEntraRecoveryServicesRecoveryJob[]>]: Collection of recovery jobs created for this snapshot.
    [FilteringCriteria <IMicrosoftGraphEntraRecoveryServicesRecoveryJobFilteringCriteriaBase>]: recoveryJobFilteringCriteriaBase
      [(Any) <Object>]: This indicates any property can be added to this object.
    [JobCompletionDateTime <DateTime?>]: The date and time when the job completed.
Null if the job is still running.
    [JobStartDateTime <DateTime?>]: The date and time when the job started.
    [Status <RecoveryStatus?>]: recoveryStatus
    [TargetStateDateTime <DateTime?>]: The target snapshot timestamp to which the tenant is being restored.
Supports $filter (eq, ne).
    [TotalChangedLinksCalculated <Int32?>]: The total count of changed directory object links (relationships) calculated by the job.
null until the job completes calculation.
Not all calculated link changes may be successfully applied; see totalLinksModified on derived types for the count of links that were actually modified.
    [TotalChangedObjectsCalculated <Int32?>]: The total count of changed directory objects calculated by the job.
null until the job completes calculation.
Not all calculated object changes may be successfully applied; see totalObjectsModified on derived types for the count of objects that were actually modified.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [TotalFailedChanges <Int32?>]: The count of changes (including both objects and links) that failed to apply during recovery.
    [TotalLinksModified <Int32?>]: The count of directory object links (relationships) that were successfully modified during recovery.
This value may be less than totalChangedLinksCalculated if some link changes failed.
    [TotalObjectsModified <Int32?>]: The count of directory objects that were successfully modified during recovery.
This value may be less than totalChangedObjectsCalculated if some object changes failed.
  [RecoveryPreviewJobs <IMicrosoftGraphEntraRecoveryServicesRecoveryPreviewJob[]>]: Collection of preview jobs created for this snapshot.
    [FilteringCriteria <IMicrosoftGraphEntraRecoveryServicesRecoveryJobFilteringCriteriaBase>]: recoveryJobFilteringCriteriaBase
    [JobCompletionDateTime <DateTime?>]: The date and time when the job completed.
Null if the job is still running.
    [JobStartDateTime <DateTime?>]: The date and time when the job started.
    [Status <RecoveryStatus?>]: recoveryStatus
    [TargetStateDateTime <DateTime?>]: The target snapshot timestamp to which the tenant is being restored.
Supports $filter (eq, ne).
    [TotalChangedLinksCalculated <Int32?>]: The total count of changed directory object links (relationships) calculated by the job.
null until the job completes calculation.
Not all calculated link changes may be successfully applied; see totalLinksModified on derived types for the count of links that were actually modified.
    [TotalChangedObjectsCalculated <Int32?>]: The total count of changed directory objects calculated by the job.
null until the job completes calculation.
Not all calculated object changes may be successfully applied; see totalObjectsModified on derived types for the count of objects that were actually modified.
    [Id <String>]: The unique identifier for an entity.
Read-only.
  [TotalChangedObjects <Int32?>]: The total number of changed objects identified in this snapshot.


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.directorymanagement/update-mgbetadirectoryrecovery)






















