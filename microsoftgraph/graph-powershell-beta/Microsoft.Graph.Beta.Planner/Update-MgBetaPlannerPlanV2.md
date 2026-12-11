---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Planner-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.planner/update-mgbetaplannerplanv2
Locale: en-US
Module Name: Microsoft.Graph.Beta.Planner
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Update-MgBetaPlannerPlanV2
---

# Update-MgBetaPlannerPlanV2

## SYNOPSIS

Update the properties of a plan object.

## SYNTAX

### UpdateExpanded (Default)

```
Update-MgBetaPlannerPlanV2 -PlanId <string> [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]
 [-Buckets <IMicrosoftGraphBucket[]>] [-Calendar <IMicrosoftGraphPlanCalendar>]
 [-Capabilities <IMicrosoftGraphPlanCapability>] [-Container <IMicrosoftGraphPlanContainer>]
 [-ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]
 [-Contexts <IMicrosoftGraphPlanContextLink[]>] [-CreationInfo <IMicrosoftGraphCreationInfo>]
 [-CustomFieldDefinitions <IMicrosoftGraphCustomFieldDefinition[]>]
 [-Dependencies <IMicrosoftGraphDependency[]>] [-DisplayName <string>] [-Duration <int>]
 [-Extensions <hashtable>] [-Goals <IMicrosoftGraphGoal[]>] [-HasChat]
 [-HistoryItems <IMicrosoftGraphHistoryItem[]>] [-Id <string>]
 [-LastModifiedBy <IMicrosoftGraphIdentitySet>] [-LastModifiedDateTime <datetime>]
 [-Links <IMicrosoftGraphContentLink[]>] [-PlanView <IMicrosoftGraphPlanView>]
 [-SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]
 [-Tasks <IMicrosoftGraphTask[]>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Update

```
Update-MgBetaPlannerPlanV2 -PlanId <string> -BodyParameter <IMicrosoftGraphPlan>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### UpdateViaIdentityExpanded

```
Update-MgBetaPlannerPlanV2 -InputObject <IPlannerIdentity> [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]
 [-Buckets <IMicrosoftGraphBucket[]>] [-Calendar <IMicrosoftGraphPlanCalendar>]
 [-Capabilities <IMicrosoftGraphPlanCapability>] [-Container <IMicrosoftGraphPlanContainer>]
 [-ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]
 [-Contexts <IMicrosoftGraphPlanContextLink[]>] [-CreationInfo <IMicrosoftGraphCreationInfo>]
 [-CustomFieldDefinitions <IMicrosoftGraphCustomFieldDefinition[]>]
 [-Dependencies <IMicrosoftGraphDependency[]>] [-DisplayName <string>] [-Duration <int>]
 [-Extensions <hashtable>] [-Goals <IMicrosoftGraphGoal[]>] [-HasChat]
 [-HistoryItems <IMicrosoftGraphHistoryItem[]>] [-Id <string>]
 [-LastModifiedBy <IMicrosoftGraphIdentitySet>] [-LastModifiedDateTime <datetime>]
 [-Links <IMicrosoftGraphContentLink[]>] [-PlanView <IMicrosoftGraphPlanView>]
 [-SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]
 [-Tasks <IMicrosoftGraphTask[]>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### UpdateViaIdentity

```
Update-MgBetaPlannerPlanV2 -InputObject <IPlannerIdentity> -BodyParameter <IMicrosoftGraphPlan>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Update the properties of a plan object.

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

plan
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlan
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

### -Buckets

The collection of buckets in the plan.
Read-only.
Nullable.
To construct, see NOTES section for BUCKETS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphBucket[]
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

### -Calendar

planCalendar
To construct, see NOTES section for CALENDAR properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlanCalendar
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

planCapability
To construct, see NOTES section for CAPABILITIES properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlanCapability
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

### -Container

planContainer
To construct, see NOTES section for CONTAINER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlanContainer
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

### -ContentSensitivityLabelAssignment

contentSensitivityLabelAssignment
To construct, see NOTES section for CONTENTSENSITIVITYLABELASSIGNMENT properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphContentSensitivityLabelAssignment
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

### -Contexts

The collection of context links describing where the plan is surfaced.
Read-only.
Nullable.
To construct, see NOTES section for CONTEXTS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlanContextLink[]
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

### -CustomFieldDefinitions

The collection of custom field definitions in the plan.
Read-only.
Nullable.
To construct, see NOTES section for CUSTOMFIELDDEFINITIONS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphCustomFieldDefinition[]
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

### -Dependencies

The collection of dependencies between items in the plan.
Read-only.
Nullable.
To construct, see NOTES section for DEPENDENCIES properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDependency[]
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

Title of the plan.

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

### -Duration

Duration of the plan, in days.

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

### -Goals

The collection of goals in the plan.
Read-only.
Nullable.
To construct, see NOTES section for GOALS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphGoal[]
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

Indicates whether the plan has an associated chat.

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

### -HistoryItems

The collection of history (audit) items for the plan.
Read-only.
Nullable.
To construct, see NOTES section for HISTORYITEMS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphHistoryItem[]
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

The collection of content links attached to the plan.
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

### -PlanId

The unique identifier of plan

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

### -PlanView

planView
To construct, see NOTES section for PLANVIEW properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlanView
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

### -SharedWithContainers

The list of containers (for example, additional groups or channels) that the plan is shared with.
To construct, see NOTES section for SHAREDWITHCONTAINERS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerSharedWithContainer[]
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

### -Tasks

The collection of tasks in the plan.
Read-only.
Nullable.
To construct, see NOTES section for TASKS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTask[]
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

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlan

{{ Fill in the Description }}

### Microsoft.Graph.Beta.PowerShell.Models.IPlannerIdentity

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlan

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

BODYPARAMETER `<IMicrosoftGraphPlan>`: plan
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
  [Buckets <IMicrosoftGraphBucket[]>]: The collection of buckets in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Capabilities <IMicrosoftGraphBucketCapability>]: bucketCapability
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the bucket.
    [CreationInfo <IMicrosoftGraphCreationInfo>]: creationInfo
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CreatedDateTime <DateTime?>]: Date and time the entity was created.
      [ExternalId <String>]: Identifier of the entity in an external system, if it originated outside Planner.
      [ExternalUrl <String>]: URL of the entity in the external system, if applicable.
      [ExternalVersion <String>]: Version of the entity in the external system, if applicable.
      [ScenarioId <String>]: Identifier of the scenario or workflow that created the entity.
      [Scope <String>]: Scope the entity was created in.
    [DisplayName <String>]: Title of the bucket.
    [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
    [PlanId <String>]: ID of the plan that contains the bucket.
Immutable after creation.
  [Calendar <IMicrosoftGraphPlanCalendar>]: planCalendar
    [(Any) <Object>]: This indicates any property can be added to this object.
    [TimeZone <String>]: Time zone the plan's calendar is expressed in.
    [WorkDayDefaults <IMicrosoftGraphWorkDayDefaults>]: workDayDefaults
      [(Any) <Object>]: This indicates any property can be added to this object.
      [EndTime <String>]: Default end time of the working day.
      [StartTime <String>]: Default start time of the working day.
  [Capabilities <IMicrosoftGraphPlanCapability>]: planCapability
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Calendar <Boolean?>]: Indicates whether calendar features are enabled for the plan.
    [CustomFields <Boolean?>]: Indicates whether custom fields are enabled for the plan.
    [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the plan.
    [Goals <Boolean?>]: Indicates whether goals are enabled for the plan.
    [Undo <Boolean?>]: Indicates whether undo is enabled for the plan.
  [Container <IMicrosoftGraphPlanContainer>]: planContainer
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ContainerId <String>]: ID of the container (group ID, user ID, or Teams channel ID).
    [ContainerType <String>]: plannerContainerType
  [ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]: contentSensitivityLabelAssignment
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AssignmentMethod <String>]: sensitivityLabelAssignmentMethod
    [JustificationText <String>]: The justification text provided when you change the sensitivity label.
Used during label downgrade to document the reason.
Optional.
    [SensitivityLabelId <String>]: The unique identifier of the sensitivity label applied to the content.
This ID corresponds to a label defined in the Microsoft Information Protection policy.
    [TenantId <String>]: The unique identifier of the tenant where the sensitivity label is defined and applied.
  [Contexts <IMicrosoftGraphPlanContextLink[]>]: The collection of context links describing where the plan is surfaced.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [AssociationType <String>]: Describes how the plan is associated with the surface.
    [CustomLinkText <String>]: Custom text used to render the link, if provided.
    [DisplayAs <String>]: plannerPlanContextType
    [DisplayNameSegments <String[]>]: Display name segments used to render where the plan is surfaced.
    [IsActive <Boolean?>]: Indicates whether the context link is currently active.
    [IsCreation <Boolean?>]: Indicates whether this context link represents the original creation surface for the plan.
    [Key <String>]: Identifier for the context the plan is surfaced in.
    [OwnerAppId <String>]: Application ID of the app that owns the surface the plan is linked from.
    [WebUrl <String>]: URL of the surface where the plan is displayed.
  [CreationInfo <IMicrosoftGraphCreationInfo>]: creationInfo
  [CustomFieldDefinitions <IMicrosoftGraphCustomFieldDefinition[]>]: The collection of custom field definitions in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [ChoiceOptions <IMicrosoftGraphCustomChoiceOption[]>]: The collection of selectable choice options for a single-choice or multiple-choice custom field.
Read-only.
Nullable.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [DisplayName <String>]: Display text of the choice option.
      [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [DeletedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [DisplayName <String>]: Name of the custom field.
    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
    [PlanId <String>]: ID of the plan the custom field is defined on.
Required, and immutable after creation.
    [RollupType <String>]: customFieldRollupType
    [ValueType <String>]: customFieldValueType
  [Dependencies <IMicrosoftGraphDependency[]>]: The collection of dependencies between items in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [Constraint <String>]: dependencyType
    [CreationInfo <IMicrosoftGraphCreationInfo>]: creationInfo
    [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
    [SourceItemId <String>]: ID of the source item in the dependency.
    [TargetItemId <String>]: ID of the target item in the dependency.
  [DisplayName <String>]: Title of the plan.
  [Duration <Int32?>]: Duration of the plan, in days.
  [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
  [Goals <IMicrosoftGraphGoal[]>]: The collection of goals in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [Capabilities <IMicrosoftGraphGoalCapability>]: goalCapability
      [(Any) <Object>]: This indicates any property can be added to this object.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [DisplayName <String>]: Title of the goal.
    [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [FinishDate <DateTime?>]: Date the goal is targeted to finish.
    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
    [Notes <IMicrosoftGraphItemBody>]: itemBody
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Content <String>]: The content of the item.
      [ContentType <String>]: bodyType
    [PlanId <String>]: ID of the plan that contains the goal.
Required, and immutable after creation.
    [Priority <Int32?>]: Priority of the goal.
    [StartDate <DateTime?>]: Date the goal starts.
    [Status <String>]: plannerGoalStatus
    [Tasks <IMicrosoftGraphTask[]>]: The collection of tasks associated with the goal.
Read-only.
Nullable.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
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
        [IsChecked <Boolean?>]: Indicates whether the checklist item is checked (completed).
        [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
      [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CompletedDateTime <DateTime?>]: Date and time the task was completed.
      [CreationInfo <IMicrosoftGraphCreationInfo>]: creationInfo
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
  [HasChat <Boolean?>]: Indicates whether the plan has an associated chat.
  [HistoryItems <IMicrosoftGraphHistoryItem[]>]: The collection of history (audit) items for the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Actor <IMicrosoftGraphIdentitySet>]: identitySet
    [EntityId <String>]: ID of the entity the history item describes.
    [EntityType <String>]: historyEntityType
    [EventType <String>]: historyEventType
    [NewData <String>]: Serialized representation of the entity state after the change.
    [OldData <String>]: Serialized representation of the entity state before the change.
    [PlanId <String>]: ID of the plan the change occurred in.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [Links <IMicrosoftGraphContentLink[]>]: The collection of content links attached to the plan.
Read-only.
Nullable.
  [PlanView <IMicrosoftGraphPlanView>]: planView
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Categories <IMicrosoftGraphCategoryDefinition[]>]: 
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [Capabilities <IMicrosoftGraphCategoryDefinitionCapability>]: categoryDefinitionCapability
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the category definition.
      [DisplayName <String>]: Name of the category.
      [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
  [SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]: The list of containers (for example, additional groups or channels) that the plan is shared with.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
    [AccessLevel <String>]: plannerPlanAccessLevel
  [Tasks <IMicrosoftGraphTask[]>]: The collection of tasks in the plan.
Read-only.
Nullable.

BUCKETS <IMicrosoftGraphBucket[]>: The collection of buckets in the plan.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Capabilities <IMicrosoftGraphBucketCapability>]: bucketCapability
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the bucket.
  [CreationInfo <IMicrosoftGraphCreationInfo>]: creationInfo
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
  [DisplayName <String>]: Title of the bucket.
  [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [PlanId <String>]: ID of the plan that contains the bucket.
Immutable after creation.

CALENDAR `<IMicrosoftGraphPlanCalendar>`: planCalendar
  [(Any) <Object>]: This indicates any property can be added to this object.
  [TimeZone <String>]: Time zone the plan's calendar is expressed in.
  [WorkDayDefaults <IMicrosoftGraphWorkDayDefaults>]: workDayDefaults
    [(Any) <Object>]: This indicates any property can be added to this object.
    [EndTime <String>]: Default end time of the working day.
    [StartTime <String>]: Default start time of the working day.

CAPABILITIES `<IMicrosoftGraphPlanCapability>`: planCapability
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Calendar <Boolean?>]: Indicates whether calendar features are enabled for the plan.
  [CustomFields <Boolean?>]: Indicates whether custom fields are enabled for the plan.
  [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the plan.
  [Goals <Boolean?>]: Indicates whether goals are enabled for the plan.
  [Undo <Boolean?>]: Indicates whether undo is enabled for the plan.

CONTAINER `<IMicrosoftGraphPlanContainer>`: planContainer
  [(Any) <Object>]: This indicates any property can be added to this object.
  [ContainerId <String>]: ID of the container (group ID, user ID, or Teams channel ID).
  [ContainerType <String>]: plannerContainerType

CONTENTSENSITIVITYLABELASSIGNMENT `<IMicrosoftGraphContentSensitivityLabelAssignment>`: contentSensitivityLabelAssignment
  [(Any) <Object>]: This indicates any property can be added to this object.
  [AssignmentMethod <String>]: sensitivityLabelAssignmentMethod
  [JustificationText <String>]: The justification text provided when you change the sensitivity label.
Used during label downgrade to document the reason.
Optional.
  [SensitivityLabelId <String>]: The unique identifier of the sensitivity label applied to the content.
This ID corresponds to a label defined in the Microsoft Information Protection policy.
  [TenantId <String>]: The unique identifier of the tenant where the sensitivity label is defined and applied.

CONTEXTS <IMicrosoftGraphPlanContextLink[]>: The collection of context links describing where the plan is surfaced.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [AssociationType <String>]: Describes how the plan is associated with the surface.
  [CustomLinkText <String>]: Custom text used to render the link, if provided.
  [DisplayAs <String>]: plannerPlanContextType
  [DisplayNameSegments <String[]>]: Display name segments used to render where the plan is surfaced.
  [IsActive <Boolean?>]: Indicates whether the context link is currently active.
  [IsCreation <Boolean?>]: Indicates whether this context link represents the original creation surface for the plan.
  [Key <String>]: Identifier for the context the plan is surfaced in.
  [OwnerAppId <String>]: Application ID of the app that owns the surface the plan is linked from.
  [WebUrl <String>]: URL of the surface where the plan is displayed.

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

CUSTOMFIELDDEFINITIONS <IMicrosoftGraphCustomFieldDefinition[]>: The collection of custom field definitions in the plan.
Read-only.
Nullable.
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
  [ChoiceOptions <IMicrosoftGraphCustomChoiceOption[]>]: The collection of selectable choice options for a single-choice or multiple-choice custom field.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Display text of the choice option.
    [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [DeletedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [DisplayName <String>]: Name of the custom field.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [PlanId <String>]: ID of the plan the custom field is defined on.
Required, and immutable after creation.
  [RollupType <String>]: customFieldRollupType
  [ValueType <String>]: customFieldValueType

DEPENDENCIES <IMicrosoftGraphDependency[]>: The collection of dependencies between items in the plan.
Read-only.
Nullable.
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
  [Constraint <String>]: dependencyType
  [CreationInfo <IMicrosoftGraphCreationInfo>]: creationInfo
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [CreatedDateTime <DateTime?>]: Date and time the entity was created.
    [ExternalId <String>]: Identifier of the entity in an external system, if it originated outside Planner.
    [ExternalUrl <String>]: URL of the entity in the external system, if applicable.
    [ExternalVersion <String>]: Version of the entity in the external system, if applicable.
    [ScenarioId <String>]: Identifier of the scenario or workflow that created the entity.
    [Scope <String>]: Scope the entity was created in.
  [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [SourceItemId <String>]: ID of the source item in the dependency.
  [TargetItemId <String>]: ID of the target item in the dependency.

GOALS <IMicrosoftGraphGoal[]>: The collection of goals in the plan.
Read-only.
Nullable.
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
  [Capabilities <IMicrosoftGraphGoalCapability>]: goalCapability
    [(Any) <Object>]: This indicates any property can be added to this object.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [DisplayName <String>]: Title of the goal.
  [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [FinishDate <DateTime?>]: Date the goal is targeted to finish.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Date and time the entity was last modified.
The value is represented in ISO 8601 format and is always in UTC time.
Read-only.
  [Notes <IMicrosoftGraphItemBody>]: itemBody
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Content <String>]: The content of the item.
    [ContentType <String>]: bodyType
  [PlanId <String>]: ID of the plan that contains the goal.
Required, and immutable after creation.
  [Priority <Int32?>]: Priority of the goal.
  [StartDate <DateTime?>]: Date the goal starts.
  [Status <String>]: plannerGoalStatus
  [Tasks <IMicrosoftGraphTask[]>]: The collection of tasks associated with the goal.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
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

HISTORYITEMS <IMicrosoftGraphHistoryItem[]>: The collection of history (audit) items for the plan.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Actor <IMicrosoftGraphIdentitySet>]: identitySet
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
  [EntityId <String>]: ID of the entity the history item describes.
  [EntityType <String>]: historyEntityType
  [EventType <String>]: historyEventType
  [NewData <String>]: Serialized representation of the entity state after the change.
  [OldData <String>]: Serialized representation of the entity state before the change.
  [PlanId <String>]: ID of the plan the change occurred in.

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

LINKS <IMicrosoftGraphContentLink[]>: The collection of content links attached to the plan.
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

PLANVIEW `<IMicrosoftGraphPlanView>`: planView
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Categories <IMicrosoftGraphCategoryDefinition[]>]: 
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Capabilities <IMicrosoftGraphCategoryDefinitionCapability>]: categoryDefinitionCapability
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Extensions <Boolean?>]: Indicates whether custom extension fields are enabled for the category definition.
    [DisplayName <String>]: Name of the category.
    [Extensions <IMicrosoftGraphExtensionFieldCollection>]: extensionFieldCollection
      [(Any) <Object>]: This indicates any property can be added to this object.

SHAREDWITHCONTAINERS <IMicrosoftGraphPlannerSharedWithContainer[]>: The list of containers (for example, additional groups or channels) that the plan is shared with.
  [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
  [Type <String>]: plannerContainerType
  [Url <String>]: The full canonical URL of the container.
Optional.
  [AccessLevel <String>]: plannerPlanAccessLevel

TASKS <IMicrosoftGraphTask[]>: The collection of tasks in the plan.
Read-only.
Nullable.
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


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.planner/update-mgbetaplannerplanv2)
- [](https://learn.microsoft.com/graph/api/plan-update?view=graph-rest-beta)






















