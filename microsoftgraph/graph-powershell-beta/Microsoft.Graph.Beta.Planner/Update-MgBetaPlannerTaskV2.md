---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Planner-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.planner/update-mgbetaplannertaskv2
Locale: en-US
Module Name: Microsoft.Graph.Beta.Planner
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Update-MgBetaPlannerTaskV2
---

# Update-MgBetaPlannerTaskV2

## SYNOPSIS

Update the properties of a task object.

## SYNTAX

### UpdateExpanded (Default)

```
Update-MgBetaPlannerTaskV2 -TaskId <string> [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]
 [-BucketId <string>] [-Capabilities <IMicrosoftGraphTaskCapability>]
 [-Checklist <IMicrosoftGraphChecklistItemV4[]>] [-CompletedBy <IMicrosoftGraphIdentitySet>]
 [-CompletedDateTime <datetime>] [-CreationInfo <IMicrosoftGraphCreationInfo>]
 [-CustomFieldValues <IMicrosoftGraphCustomFieldValue[]>] [-DisplayName <string>]
 [-DueDateTime <IMicrosoftGraphDateWithOptionalTime>] [-Extensions <hashtable>]
 [-FinishDateTime <IMicrosoftGraphDateWithOptionalTime>] [-GoalIds <string[]>] [-HasChat]
 [-HasChildren] [-Id <string>] [-IsCritical] [-LastModifiedBy <IMicrosoftGraphIdentitySet>]
 [-LastModifiedDateTime <datetime>] [-Links <IMicrosoftGraphContentLink[]>]
 [-Messages <IMicrosoftGraphPlannerChatMessage[]>] [-Notes <IMicrosoftGraphItemBody>]
 [-ParentTaskId <string>] [-PercentComplete <int>] [-PersonalView <IMicrosoftGraphTaskPersonalView>]
 [-PlanId <string>] [-PlanView <IMicrosoftGraphTaskPlanView>] [-Priority <int>]
 [-Recurrence <IMicrosoftGraphPlannerTaskRecurrence>]
 [-StartDateTime <IMicrosoftGraphDateWithOptionalTime>] [-Status <string>]
 [-UserAssignments <IMicrosoftGraphUserAssignment[]>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Update

```
Update-MgBetaPlannerTaskV2 -TaskId <string> -BodyParameter <IMicrosoftGraphTask>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### UpdateViaIdentityExpanded

```
Update-MgBetaPlannerTaskV2 -InputObject <IPlannerIdentity> [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]
 [-BucketId <string>] [-Capabilities <IMicrosoftGraphTaskCapability>]
 [-Checklist <IMicrosoftGraphChecklistItemV4[]>] [-CompletedBy <IMicrosoftGraphIdentitySet>]
 [-CompletedDateTime <datetime>] [-CreationInfo <IMicrosoftGraphCreationInfo>]
 [-CustomFieldValues <IMicrosoftGraphCustomFieldValue[]>] [-DisplayName <string>]
 [-DueDateTime <IMicrosoftGraphDateWithOptionalTime>] [-Extensions <hashtable>]
 [-FinishDateTime <IMicrosoftGraphDateWithOptionalTime>] [-GoalIds <string[]>] [-HasChat]
 [-HasChildren] [-Id <string>] [-IsCritical] [-LastModifiedBy <IMicrosoftGraphIdentitySet>]
 [-LastModifiedDateTime <datetime>] [-Links <IMicrosoftGraphContentLink[]>]
 [-Messages <IMicrosoftGraphPlannerChatMessage[]>] [-Notes <IMicrosoftGraphItemBody>]
 [-ParentTaskId <string>] [-PercentComplete <int>] [-PersonalView <IMicrosoftGraphTaskPersonalView>]
 [-PlanId <string>] [-PlanView <IMicrosoftGraphTaskPlanView>] [-Priority <int>]
 [-Recurrence <IMicrosoftGraphPlannerTaskRecurrence>]
 [-StartDateTime <IMicrosoftGraphDateWithOptionalTime>] [-Status <string>]
 [-UserAssignments <IMicrosoftGraphUserAssignment[]>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### UpdateViaIdentity

```
Update-MgBetaPlannerTaskV2 -InputObject <IPlannerIdentity> -BodyParameter <IMicrosoftGraphTask>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Update the properties of a task object.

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
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -ArchivalInfo

plannerArchivalInfo
To construct, see NOTES section for ARCHIVALINFO properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerArchivalInfo
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

task
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTask
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentity
  Position: Named
  IsRequired: true
  ValueFromPipeline: true
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -BucketId

ID of the bucket that the task belongs to.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Capabilities

taskCapability
To construct, see NOTES section for CAPABILITIES properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTaskCapability
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Checklist

The collection of checklist items on the task.
Read-only.
Nullable.
To construct, see NOTES section for CHECKLIST properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphChecklistItemV4[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -CompletedBy

identitySet
To construct, see NOTES section for COMPLETEDBY properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentitySet
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -CompletedDateTime

Date and time the task was completed.

```yaml
Type: System.DateTime
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -CreationInfo

creationInfo
To construct, see NOTES section for CREATIONINFO properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphCreationInfo
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -CustomFieldValues

The collection of custom field values set on the task.
Read-only.
Nullable.
To construct, see NOTES section for CUSTOMFIELDVALUES properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphCustomFieldValue[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -DisplayName

Title of the task.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -DueDateTime

dateWithOptionalTime
To construct, see NOTES section for DUEDATETIME properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDateWithOptionalTime
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Extensions

extensionFieldCollection

```yaml
Type: System.Collections.Hashtable
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -FinishDateTime

dateWithOptionalTime
To construct, see NOTES section for FINISHDATETIME properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDateWithOptionalTime
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -GoalIds

IDs of the goals that the task is associated with.

```yaml
Type: System.String[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -HasChat

Indicates whether the task has an associated chat.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: False
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -HasChildren

Indicates whether the task has subtasks.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: False
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -InputObject

Identity Parameter
To construct, see NOTES section for INPUTOBJECT properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IPlannerIdentity
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: true
  ValueFromPipeline: true
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: UpdateViaIdentity
  Position: Named
  IsRequired: true
  ValueFromPipeline: true
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -IsCritical

Indicates whether the task is on the critical path, as computed from its dependencies.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: False
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -LastModifiedBy

identitySet
To construct, see NOTES section for LASTMODIFIEDBY properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentitySet
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -LastModifiedDateTime

Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.

```yaml
Type: System.DateTime
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Links

The collection of content links attached to the task.
Read-only.
Nullable.
To construct, see NOTES section for LINKS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphContentLink[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Messages

The collection of chat messages associated with the task.
Read-only.
Nullable.
To construct, see NOTES section for MESSAGES properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerChatMessage[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Notes

itemBody
To construct, see NOTES section for NOTES properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphItemBody
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -ParentTaskId

ID of the parent task, if this task is a subtask.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -PercentComplete

Percentage of the task's completion, ranging from 0 to 100.

```yaml
Type: System.Int32
DefaultValue: 0
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -PersonalView

taskPersonalView
To construct, see NOTES section for PERSONALVIEW properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTaskPersonalView
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -PlanId

ID of the plan that contains the task.
Immutable after creation.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -PlanView

taskPlanView
To construct, see NOTES section for PLANVIEW properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTaskPlanView
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Priority

Priority of the task.
Supported values range from 0 (urgent) to 10 (low).

```yaml
Type: System.Int32
DefaultValue: 0
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Recurrence

plannerTaskRecurrence
To construct, see NOTES section for RECURRENCE properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerTaskRecurrence
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -StartDateTime

dateWithOptionalTime
To construct, see NOTES section for STARTDATETIME properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDateWithOptionalTime
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -Status

plannerTaskStatus

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### -TaskId

The unique identifier of task

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateExpanded
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: Update
  Position: Named
  IsRequired: true
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -UserAssignments

The collection of user assignments on the task.
Read-only.
Nullable.
To construct, see NOTES section for USERASSIGNMENTS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphUserAssignment[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: UpdateViaIdentityExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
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

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTask

{{ Fill in the Description }}

### Microsoft.Graph.Beta.PowerShell.Models.IPlannerIdentity

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTask

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

ARCHIVALINFO `<IMicrosoftGraphPlannerArchivalInfo>`: plannerArchivalInfo
  [(Any) <Object>]: This indicates any property can be added to this object.
  [IsArchived <Boolean?>]: Read-only.
Indicates whether the entity is archived.
  [Justification <String>]: Read-only.
Reason why the entity was archived or unarchived.
  [ModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Application <IMicrosoftGraphIdentity>]: identity
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
    [Device <IMicrosoftGraphIdentity>]: identity
    [User <IMicrosoftGraphIdentity>]: identity
  [ModifiedDateTime <DateTime?>]: Read-only.
Date and time at which the entity's archive status changed.
  [StatusChangedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [StatusChangedDateTime <DateTime?>]: Read-only.
Date and time at which the entity's archive status changed.

BODYPARAMETER `<IMicrosoftGraphTask>`: task
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [(Any) <Object>]: This indicates any property can be added to this object.
    [IsArchived <Boolean?>]: Read-only.
Indicates whether the entity is archived.
    [Justification <String>]: Read-only.
Reason why the entity was archived or unarchived.
    [ModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Application <IMicrosoftGraphIdentity>]: identity
        [(Any) <Object>]: This indicates any property can be added to this object.
        [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
        [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
      [Device <IMicrosoftGraphIdentity>]: identity
      [User <IMicrosoftGraphIdentity>]: identity
    [ModifiedDateTime <DateTime?>]: Read-only.
Date and time at which the entity's archive status changed.
    [StatusChangedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [StatusChangedDateTime <DateTime?>]: Read-only.
Date and time at which the entity's archive status changed.
  [BucketId <String>]: ID of the bucket that the task belongs to.
  [Capabilities <IMicrosoftGraphTaskCapability>]: taskCapability
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AssignedPriorityForTaskPersonalView <Boolean?>]: Indicates whether assigned priority is shown in the task's personal view.
    [Dependencies <Boolean?>]: Indicates whether dependencies are enabled for the task.
    [History <Boolean?>]: Indicates whether history tracking is enabled for the task.
  [Checklist <IMicrosoftGraphChecklistItemV4[]>]: The collection of checklist items on the task.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Capabilities <IMicrosoftGraphChecklistCapability>]: checklistCapability
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the checklist item.
    [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [CompletedDateTime <DateTime?>]: Date and time the checklist item was checked.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [DisplayName <String>]: Title of the checklist item.
    [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
    [IsChecked <Boolean?>]: Indicates whether the checklist item is checked (completed).
    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CompletedDateTime <DateTime?>]: Date and time the task was completed.
  [CreationInfo <IMicrosoftGraphCreationInfo>]: creationInfo
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [CreatedDateTime <DateTime?>]: Date and time the entity was created.
    [ExternalId <String>]: Identifier of the entity in an external system, if it originated outside Planner.
    [ExternalUrl <String>]: URL of the entity in the external system, if applicable.
    [ExternalVersion <String>]: Version of the entity in the external system, if applicable.
    [ScenarioId <String>]: Identifier of the scenario or workflow that created the entity.
    [Scope <String>]: Scope the entity was created in.
  [CustomFieldValues <IMicrosoftGraphCustomFieldValue[]>]: The collection of custom field values set on the task.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CustomFieldDefinitionId <String>]: ID of the customFieldDefinition this value is for.
Immutable after creation.
    [Value <String>]: The value of the custom field, formatted according to the field's valueType.
  [DisplayName <String>]: Title of the task.
  [DueDateTime <IMicrosoftGraphDateWithOptionalTime>]: dateWithOptionalTime
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Date <DateTime?>]: The date component of the value.
    [IsTimeSpecified <Boolean?>]: Indicates whether a specific time (not just a date) was provided.
    [Time <String>]: The optional time-of-day component of the value.
    [TimeZone <String>]: Time zone the time value is expressed in, if time is set.
  [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
  [FinishDateTime <IMicrosoftGraphDateWithOptionalTime>]: dateWithOptionalTime
  [GoalIds <String[]>]: IDs of the goals that the task is associated with.
  [HasChat <Boolean?>]: Indicates whether the task has an associated chat.
  [HasChildren <Boolean?>]: Indicates whether the task has subtasks.
  [IsCritical <Boolean?>]: Indicates whether the task is on the critical path, as computed from its dependencies.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [Links <IMicrosoftGraphContentLink[]>]: The collection of content links attached to the task.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Capabilities <IMicrosoftGraphContentLinkCapability>]: contentLinkCapability
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the content link.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [DisplayName <String>]: Display label for the link.
    [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
    [LinkType <String>]: contentLinkType
    [WebUrl <String>]: URL the link points to.
  [Messages <IMicrosoftGraphPlannerChatMessage[]>]: The collection of chat messages associated with the task.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Content <String>]: Body content of the chat message.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [DeletedTime <DateTime?>]: Date and time the message was deleted.
    [EditedTime <DateTime?>]: Date and time the message was last edited.
    [IsDeleted <Boolean?>]: Indicates whether the message was deleted.
    [IsEdited <Boolean?>]: Indicates whether the message was edited after it was sent.
    [MessageType <String>]: plannerChatMessageType
    [ParentEntityId <String>]: ID of the task or plan the message belongs to.
    [Properties <IMicrosoftGraphChatMessageProperties>]: chatMessageProperties
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Mentions <IMicrosoftGraphChatMention[]>]: Collection of @mentions in the message.
        [Index <Int32?>]: Character position of the mention within the message content.
        [Mentioned <String>]: Identifier of the mentioned user or application.
        [Type <String>]: chatMentionType
      [Reactions <IMicrosoftGraphChatReaction[]>]: Collection of reactions applied to the message.
        [Key <String>]: Identifier of the reaction (for example, an emoji key).
        [Users <IMicrosoftGraphCreationTimestamp[]>]: Users who applied the reaction, and when.
          [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
          [CreatedDateTime <DateTime?>]: Date and time the action occurred.
    [ThreadType <String>]: plannerChatThreadType
  [Notes <IMicrosoftGraphItemBody>]: itemBody
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Content <String>]: The content of the item.
    [ContentType <String>]: bodyType
  [ParentTaskId <String>]: ID of the parent task, if this task is a subtask.
  [PercentComplete <Int32?>]: Percentage of the task's completion, ranging from 0 to 100.
  [PersonalView <IMicrosoftGraphTaskPersonalView>]: taskPersonalView
    [(Any) <Object>]: This indicates any property can be added to this object.
    [IsOnMyDay <Boolean?>]: Indicates whether the task is included in the user's My Day view.
  [PlanId <String>]: ID of the plan that contains the task.
Immutable after creation.
  [PlanView <IMicrosoftGraphTaskPlanView>]: taskPlanView
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AppliedCategoryIds <String[]>]: IDs of the categories applied to the task within this plan.
  [Priority <Int32?>]: Priority of the task.
Supported values range from 0 (urgent) to 10 (low).
  [Recurrence <IMicrosoftGraphPlannerTaskRecurrence>]: plannerTaskRecurrence
    [(Any) <Object>]: This indicates any property can be added to this object.
    [NextInSeriesTaskId <String>]: The taskId of the next task in this series.
This value is assigned at the time the next task in the series is created, and is null prior to that time.
    [OccurrenceId <Int32?>]: The 1-based index of this task within the recurrence series.
The first task in a series has the value 1, the next task in the series has the value 2, and so on.
    [PreviousInSeriesTaskId <String>]: The taskId of the previous task in this series.
null for the first task in a series since it has no predecessor.
All subsequent tasks in the series have a value that corresponds to their predecessors.
    [RecurrenceStartDateTime <DateTime?>]: The date and time when this recurrence series begin.
For the first task in a series (occurrenceId = 1) this value is copied from schedule.patternStartDateTime.
For subsequent tasks in the series (occurrenceId >= 2) this value is copied from the previous task and never changes; it preserves the start date of the recurring series.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
    [Schedule <IMicrosoftGraphPlannerRecurrenceSchedule>]: plannerRecurrenceSchedule
      [(Any) <Object>]: This indicates any property can be added to this object.
      [NextOccurrenceDateTime <DateTime?>]: The next date for this schedule.
When a new task is instantiated to continue the recurrence series, this date is used for the dueDateTime of the new plannerTask.
Auto-generated by the service.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
      [Pattern <IMicrosoftGraphRecurrencePattern>]: recurrencePattern
        [(Any) <Object>]: This indicates any property can be added to this object.
        [DayOfMonth <Int32?>]: The day of the month on which the event occurs.
Required if type is absoluteMonthly or absoluteYearly.
        [DaysOfWeek <String[]>]: A collection of the days of the week on which the event occurs.
The possible values are: sunday, monday, tuesday, wednesday, thursday, friday, saturday.
If type is relativeMonthly or relativeYearly, and daysOfWeek specifies more than one day, the event falls on the first day that satisfies the pattern.
 Required if type is weekly, relativeMonthly, or relativeYearly.
        [FirstDayOfWeek <String>]: dayOfWeek
        [Index <String>]: weekIndex
        [Interval <Int32?>]: The number of units between occurrences, where units can be in days, weeks, months, or years, depending on the type.
Required.
        [Month <Int32?>]: The month in which the event occurs.
 This is a number from 1 to 12.
        [Type <String>]: recurrencePatternType
      [PatternStartDateTime <DateTime?>]: The start date for the recurrence pattern.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Required.
    [SeriesId <String>]: The recurrence series this task belongs to.
A GUID-based value that serves as the unique identifier for a series.
  [StartDateTime <IMicrosoftGraphDateWithOptionalTime>]: dateWithOptionalTime
  [Status <String>]: plannerTaskStatus
  [UserAssignments <IMicrosoftGraphUserAssignment[]>]: The collection of user assignments on the task.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [AssignedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [AssignedDateTime <DateTime?>]: Date and time the assignment was made.
    [Capabilities <IMicrosoftGraphUserAssignmentCapability>]: userAssignmentCapability
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the user assignment.
    [User <IMicrosoftGraphIdentity>]: identity

CAPABILITIES `<IMicrosoftGraphTaskCapability>`: taskCapability
  [(Any) <Object>]: This indicates any property can be added to this object.
  [AssignedPriorityForTaskPersonalView <Boolean?>]: Indicates whether assigned priority is shown in the task's personal view.
  [Dependencies <Boolean?>]: Indicates whether dependencies are enabled for the task.
  [History <Boolean?>]: Indicates whether history tracking is enabled for the task.

CHECKLIST <IMicrosoftGraphChecklistItemV4[]>: The collection of checklist items on the task.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Capabilities <IMicrosoftGraphChecklistCapability>]: checklistCapability
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the checklist item.
  [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Application <IMicrosoftGraphIdentity>]: identity
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
    [Device <IMicrosoftGraphIdentity>]: identity
    [User <IMicrosoftGraphIdentity>]: identity
  [CompletedDateTime <DateTime?>]: Date and time the checklist item was checked.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [DisplayName <String>]: Title of the checklist item.
  [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [IsChecked <Boolean?>]: Indicates whether the checklist item is checked (completed).
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.

COMPLETEDBY `<IMicrosoftGraphIdentitySet>`: identitySet
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Application <IMicrosoftGraphIdentity>]: identity
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
    [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
  [Device <IMicrosoftGraphIdentity>]: identity
  [User <IMicrosoftGraphIdentity>]: identity

CREATIONINFO `<IMicrosoftGraphCreationInfo>`: creationInfo
  [(Any) <Object>]: This indicates any property can be added to this object.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Application <IMicrosoftGraphIdentity>]: identity
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
    [Device <IMicrosoftGraphIdentity>]: identity
    [User <IMicrosoftGraphIdentity>]: identity
  [CreatedDateTime <DateTime?>]: Date and time the entity was created.
  [ExternalId <String>]: Identifier of the entity in an external system, if it originated outside Planner.
  [ExternalUrl <String>]: URL of the entity in the external system, if applicable.
  [ExternalVersion <String>]: Version of the entity in the external system, if applicable.
  [ScenarioId <String>]: Identifier of the scenario or workflow that created the entity.
  [Scope <String>]: Scope the entity was created in.

CUSTOMFIELDVALUES <IMicrosoftGraphCustomFieldValue[]>: The collection of custom field values set on the task.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CustomFieldDefinitionId <String>]: ID of the customFieldDefinition this value is for.
Immutable after creation.
  [Value <String>]: The value of the custom field, formatted according to the field's valueType.

DUEDATETIME `<IMicrosoftGraphDateWithOptionalTime>`: dateWithOptionalTime
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Date <DateTime?>]: The date component of the value.
  [IsTimeSpecified <Boolean?>]: Indicates whether a specific time (not just a date) was provided.
  [Time <String>]: The optional time-of-day component of the value.
  [TimeZone <String>]: Time zone the time value is expressed in, if time is set.

FINISHDATETIME `<IMicrosoftGraphDateWithOptionalTime>`: dateWithOptionalTime
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Date <DateTime?>]: The date component of the value.
  [IsTimeSpecified <Boolean?>]: Indicates whether a specific time (not just a date) was provided.
  [Time <String>]: The optional time-of-day component of the value.
  [TimeZone <String>]: Time zone the time value is expressed in, if time is set.

INPUTOBJECT `<IPlannerIdentity>`: Identity Parameter
  [BucketId <String>]: The unique identifier of bucket
  [ChecklistItemV4Id <String>]: The unique identifier of checklistItemV4
  [ContentLinkId <String>]: The unique identifier of contentLink
  [CustomFieldDefinitionId <String>]: The unique identifier of customFieldDefinition
  [CustomFieldValueId <String>]: The unique identifier of customFieldValue
  [DependencyId <String>]: The unique identifier of dependency
  [GoalId <String>]: The unique identifier of goal
  [GroupId <String>]: The unique identifier of group
  [HistoryItemId <String>]: The unique identifier of historyItem
  [PlanContextLinkId <String>]: The unique identifier of planContextLink
  [PlanId <String>]: The unique identifier of plan
  [PlannerBucketId <String>]: The unique identifier of plannerBucket
  [PlannerChatMessageId <String>]: The unique identifier of plannerChatMessage
  [PlannerDeltaId <String>]: The unique identifier of plannerDelta
  [PlannerGoalId <String>]: The unique identifier of plannerGoal
  [PlannerHistoryItemId <String>]: The unique identifier of plannerHistoryItem
  [PlannerPlanId <String>]: The unique identifier of plannerPlan
  [PlannerRosterId <String>]: The unique identifier of plannerRoster
  [PlannerRosterMemberId <String>]: The unique identifier of plannerRosterMember
  [PlannerTaskChatMessageId <String>]: The unique identifier of plannerTaskChatMessage
  [PlannerTaskId <String>]: The unique identifier of plannerTask
  [TaskId <String>]: The unique identifier of task
  [UserAssignmentId <String>]: The unique identifier of userAssignment
  [UserId <String>]: The unique identifier of user

LASTMODIFIEDBY `<IMicrosoftGraphIdentitySet>`: identitySet
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Application <IMicrosoftGraphIdentity>]: identity
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
    [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
  [Device <IMicrosoftGraphIdentity>]: identity
  [User <IMicrosoftGraphIdentity>]: identity

LINKS <IMicrosoftGraphContentLink[]>: The collection of content links attached to the task.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Capabilities <IMicrosoftGraphContentLinkCapability>]: contentLinkCapability
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the content link.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Application <IMicrosoftGraphIdentity>]: identity
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
    [Device <IMicrosoftGraphIdentity>]: identity
    [User <IMicrosoftGraphIdentity>]: identity
  [DisplayName <String>]: Display label for the link.
  [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [LinkType <String>]: contentLinkType
  [WebUrl <String>]: URL the link points to.

MESSAGES <IMicrosoftGraphPlannerChatMessage[]>: The collection of chat messages associated with the task.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Content <String>]: Body content of the chat message.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Application <IMicrosoftGraphIdentity>]: identity
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
    [Device <IMicrosoftGraphIdentity>]: identity
    [User <IMicrosoftGraphIdentity>]: identity
  [DeletedTime <DateTime?>]: Date and time the message was deleted.
  [EditedTime <DateTime?>]: Date and time the message was last edited.
  [IsDeleted <Boolean?>]: Indicates whether the message was deleted.
  [IsEdited <Boolean?>]: Indicates whether the message was edited after it was sent.
  [MessageType <String>]: plannerChatMessageType
  [ParentEntityId <String>]: ID of the task or plan the message belongs to.
  [Properties <IMicrosoftGraphChatMessageProperties>]: chatMessageProperties
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Mentions <IMicrosoftGraphChatMention[]>]: Collection of @mentions in the message.
      [Index <Int32?>]: Character position of the mention within the message content.
      [Mentioned <String>]: Identifier of the mentioned user or application.
      [Type <String>]: chatMentionType
    [Reactions <IMicrosoftGraphChatReaction[]>]: Collection of reactions applied to the message.
      [Key <String>]: Identifier of the reaction (for example, an emoji key).
      [Users <IMicrosoftGraphCreationTimestamp[]>]: Users who applied the reaction, and when.
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: Date and time the action occurred.
  [ThreadType <String>]: plannerChatThreadType

NOTES `<IMicrosoftGraphItemBody>`: itemBody
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Content <String>]: The content of the item.
  [ContentType <String>]: bodyType

PERSONALVIEW `<IMicrosoftGraphTaskPersonalView>`: taskPersonalView
  [(Any) <Object>]: This indicates any property can be added to this object.
  [IsOnMyDay <Boolean?>]: Indicates whether the task is included in the user's My Day view.

PLANVIEW `<IMicrosoftGraphTaskPlanView>`: taskPlanView
  [(Any) <Object>]: This indicates any property can be added to this object.
  [AppliedCategoryIds <String[]>]: IDs of the categories applied to the task within this plan.

RECURRENCE `<IMicrosoftGraphPlannerTaskRecurrence>`: plannerTaskRecurrence
  [(Any) <Object>]: This indicates any property can be added to this object.
  [NextInSeriesTaskId <String>]: The taskId of the next task in this series.
This value is assigned at the time the next task in the series is created, and is null prior to that time.
  [OccurrenceId <Int32?>]: The 1-based index of this task within the recurrence series.
The first task in a series has the value 1, the next task in the series has the value 2, and so on.
  [PreviousInSeriesTaskId <String>]: The taskId of the previous task in this series.
null for the first task in a series since it has no predecessor.
All subsequent tasks in the series have a value that corresponds to their predecessors.
  [RecurrenceStartDateTime <DateTime?>]: The date and time when this recurrence series begin.
For the first task in a series (occurrenceId = 1) this value is copied from schedule.patternStartDateTime.
For subsequent tasks in the series (occurrenceId >= 2) this value is copied from the previous task and never changes; it preserves the start date of the recurring series.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
  [Schedule <IMicrosoftGraphPlannerRecurrenceSchedule>]: plannerRecurrenceSchedule
    [(Any) <Object>]: This indicates any property can be added to this object.
    [NextOccurrenceDateTime <DateTime?>]: The next date for this schedule.
When a new task is instantiated to continue the recurrence series, this date is used for the dueDateTime of the new plannerTask.
Auto-generated by the service.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
    [Pattern <IMicrosoftGraphRecurrencePattern>]: recurrencePattern
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DayOfMonth <Int32?>]: The day of the month on which the event occurs.
Required if type is absoluteMonthly or absoluteYearly.
      [DaysOfWeek <String[]>]: A collection of the days of the week on which the event occurs.
The possible values are: sunday, monday, tuesday, wednesday, thursday, friday, saturday.
If type is relativeMonthly or relativeYearly, and daysOfWeek specifies more than one day, the event falls on the first day that satisfies the pattern.
 Required if type is weekly, relativeMonthly, or relativeYearly.
      [FirstDayOfWeek <String>]: dayOfWeek
      [Index <String>]: weekIndex
      [Interval <Int32?>]: The number of units between occurrences, where units can be in days, weeks, months, or years, depending on the type.
Required.
      [Month <Int32?>]: The month in which the event occurs.
 This is a number from 1 to 12.
      [Type <String>]: recurrencePatternType
    [PatternStartDateTime <DateTime?>]: The start date for the recurrence pattern.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Required.
  [SeriesId <String>]: The recurrence series this task belongs to.
A GUID-based value that serves as the unique identifier for a series.

STARTDATETIME `<IMicrosoftGraphDateWithOptionalTime>`: dateWithOptionalTime
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Date <DateTime?>]: The date component of the value.
  [IsTimeSpecified <Boolean?>]: Indicates whether a specific time (not just a date) was provided.
  [Time <String>]: The optional time-of-day component of the value.
  [TimeZone <String>]: Time zone the time value is expressed in, if time is set.

USERASSIGNMENTS <IMicrosoftGraphUserAssignment[]>: The collection of user assignments on the task.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [AssignedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Application <IMicrosoftGraphIdentity>]: identity
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: The display name of the identity.
For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
    [Device <IMicrosoftGraphIdentity>]: identity
    [User <IMicrosoftGraphIdentity>]: identity
  [AssignedDateTime <DateTime?>]: Date and time the assignment was made.
  [Capabilities <IMicrosoftGraphUserAssignmentCapability>]: userAssignmentCapability
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the user assignment.
  [User <IMicrosoftGraphIdentity>]: identity


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.planner/update-mgbetaplannertaskv2)
- [](https://learn.microsoft.com/graph/api/task-update?view=graph-rest-beta)






















