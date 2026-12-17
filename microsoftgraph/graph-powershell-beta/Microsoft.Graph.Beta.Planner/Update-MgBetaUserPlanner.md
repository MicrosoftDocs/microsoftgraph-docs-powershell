---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Planner-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.planner/update-mgbetauserplanner
Locale: en-US
Module Name: Microsoft.Graph.Beta.Planner
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Update-MgBetaUserPlanner
---

# Update-MgBetaUserPlanner

## SYNOPSIS

Update the navigation property planner in users

> [!NOTE]
> To view the v1.0 release of this cmdlet, view [Update-MgUserPlanner](/powershell/module/Microsoft.Graph.Planner/Update-MgUserPlanner?view=graph-powershell-1.0)

## SYNTAX

### UpdateExpanded (Default)

```
Update-MgBetaUserPlanner -UserId <string> -IfMatch <string> [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-All <IMicrosoftGraphPlannerDelta[]>]
 [-FavoritePlanReferences <hashtable>] [-FavoritePlans <IMicrosoftGraphPlannerPlan[]>]
 [-Id <string>] [-MyDayTasks <IMicrosoftGraphPlannerTask[]>] [-Plans <IMicrosoftGraphPlannerPlan[]>]
 [-PlansV2 <IMicrosoftGraphPlan[]>] [-RecentPlanReferences <hashtable>]
 [-RecentPlans <IMicrosoftGraphPlannerPlan[]>] [-RosterPlans <IMicrosoftGraphPlannerPlan[]>]
 [-Tasks <IMicrosoftGraphPlannerTask[]>] [-TasksV2 <IMicrosoftGraphTask[]>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Update

```
Update-MgBetaUserPlanner -UserId <string> -IfMatch <string>
 -BodyParameter <IMicrosoftGraphPlannerUser> [-ResponseHeadersVariable <string>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### UpdateViaIdentityExpanded

```
Update-MgBetaUserPlanner -InputObject <IPlannerIdentity> -IfMatch <string>
 [-ResponseHeadersVariable <string>] [-AdditionalProperties <hashtable>]
 [-All <IMicrosoftGraphPlannerDelta[]>] [-FavoritePlanReferences <hashtable>]
 [-FavoritePlans <IMicrosoftGraphPlannerPlan[]>] [-Id <string>]
 [-MyDayTasks <IMicrosoftGraphPlannerTask[]>] [-Plans <IMicrosoftGraphPlannerPlan[]>]
 [-PlansV2 <IMicrosoftGraphPlan[]>] [-RecentPlanReferences <hashtable>]
 [-RecentPlans <IMicrosoftGraphPlannerPlan[]>] [-RosterPlans <IMicrosoftGraphPlannerPlan[]>]
 [-Tasks <IMicrosoftGraphPlannerTask[]>] [-TasksV2 <IMicrosoftGraphTask[]>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### UpdateViaIdentity

```
Update-MgBetaUserPlanner -InputObject <IPlannerIdentity> -IfMatch <string>
 -BodyParameter <IMicrosoftGraphPlannerUser> [-ResponseHeadersVariable <string>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Update the navigation property planner in users

**Permissions**

| Permission type | Permissions (from least to most privileged) |
| --------------- | ------------------------------------------  |
| Delegated (work or school account) | Tasks.ReadWrite, Group.ReadWrite.All,  |
| Delegated (personal Microsoft account) | Not supported |
| Application | Not supported |

## EXAMPLES
### Example 1: Code snippet

```powershell

Import-Module Microsoft.Graph.Beta.Planner

$params = @{
	favoritePlanReferences = @{
		jd8S5gOaFk2S8aWCIAJz42QAAxtD = @{
			"@odata.type" = "#microsoft.graph.plannerFavoritePlanReference"
			orderHint = " !"
			planTitle = "Next Release Discussion"
		}
		"7oTB5aMIAE2rVo-1N-L7RmQAGX2q" = $null
	}
	recentPlanReferences = @{
		jd8S5gOaFk2S8aWCIAJz42QAAxtD = @{
			"@odata.type" = "#microsoft.graph.plannerRecentPlanReference"
			lastAccessedDateTime = "2018-01-02T22:49:46.155Z"
			planTitle = "Next Release Discussion"
		}
	}
}

# A UPN can also be used as -UserId.
Update-MgBetaUserPlanner -UserId $userId -BodyParameter $params -IfMatch W/'"JzEtVXNlckRldGFpbHMgQEBAQEBAQEBAQEBAQEBIWCc="' 


```
This example shows how to use the Update-MgBetaUserPlanner Cmdlet.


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

### -All


To construct, see NOTES section for ALL properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerDelta[]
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

plannerUser
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerUser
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

### -FavoritePlanReferences

plannerFavoritePlanReferenceCollection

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

### -FavoritePlans

Read-only.
Nullable.
Returns the plannerPlans that the user marked as favorites.
To construct, see NOTES section for FAVORITEPLANS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerPlan[]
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

### -IfMatch

ETag value.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: (All)
  Position: Named
  IsRequired: true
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

### -MyDayTasks

Read-only.
Nullable.
Returns the plannerTasks to be shown in the My Day view of the user.
To construct, see NOTES section for MYDAYTASKS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerTask[]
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

### -Plans


To construct, see NOTES section for PLANS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerPlan[]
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

### -PlansV2

Read-only.
Nullable.
The collection of Planner Graph V4 plans associated with the user.
To construct, see NOTES section for PLANSV2 properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlan[]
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

### -RecentPlanReferences

plannerRecentPlanReferenceCollection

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

### -RecentPlans

Read-only.
Nullable.
Returns the plannerPlans that the user recently viewed in apps that support recent plans.
To construct, see NOTES section for RECENTPLANS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerPlan[]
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

### -RosterPlans

Read-only.
Nullable.
Returns the plannerPlans contained by the plannerRosters the user is a member.
To construct, see NOTES section for ROSTERPLANS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerPlan[]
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

Read-only.
Nullable.
Returns the plannerTasks assigned to the user.
To construct, see NOTES section for TASKS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerTask[]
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

### -TasksV2

Read-only.
Nullable.
The collection of Planner Graph V4 tasks assigned to the user.
To construct, see NOTES section for TASKSV2 properties and create a hash table.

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

### -UserId

The unique identifier of user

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

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerUser

{{ Fill in the Description }}

### Microsoft.Graph.Beta.PowerShell.Models.IPlannerIdentity

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphPlannerUser

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

ALL <IMicrosoftGraphPlannerDelta[]>: .
  [Id <String>]: The unique identifier for an entity.
Read-only.

BODYPARAMETER `<IMicrosoftGraphPlannerUser>`: plannerUser
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [All <IMicrosoftGraphPlannerDelta[]>]: 
    [Id <String>]: The unique identifier for an entity.
Read-only.
  [FavoritePlanReferences <IMicrosoftGraphPlannerFavoritePlanReferenceCollection>]: plannerFavoritePlanReferenceCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [FavoritePlans <IMicrosoftGraphPlannerPlan[]>]: Read-only.
Nullable.
Returns the plannerPlans that the user marked as favorites.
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
    [Buckets <IMicrosoftGraphPlannerBucket[]>]: Collection of buckets in the plan.
Read-only.
Nullable.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
      [CreationSource <IMicrosoftGraphPlannerBucketCreation>]: plannerBucketCreation
        [(Any) <Object>]: This indicates any property can be added to this object.
        [CreationSourceKind <String>]: plannerCreationSourceKind
      [IsArchived <Boolean?>]: Read-only.
If set totrue, the bucket is archived.
An archived bucket is read-only.
      [Name <String>]: Name of the bucket.
      [OrderHint <String>]: Hint used to order items of this type in a list view.
For details about the supported format, see Using order hints in Planner.
      [PlanId <String>]: Plan ID to which the bucket belongs.
      [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The collection of tasks in the bucket.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [ActiveChecklistItemCount <Int32?>]: The number of checklist items with value set to false, representing incomplete items.
        [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
          [(Any) <Object>]: This indicates any property can be added to this object.
        [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
        [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
            [(Any) <Object>]: This indicates any property can be added to this object.
          [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
        [AssigneePriority <String>]: A hint that is used to order items of this type in a list view.
For more information, see Using order hints in planner.
        [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
          [(Any) <Object>]: This indicates any property can be added to this object.
        [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the same plan as the task.
The value of the bucketId property is 28 characters long and case-sensitive.
Format validation is done on the service.
        [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
        [ChecklistItemCount <Int32?>]: The number of checklist items that are present on the task.
        [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CompletedDateTime <DateTime?>]: Read-only.
The date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
        [ConversationThreadId <String>]: The thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: Read-only.
The date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
        [CreationSource <IMicrosoftGraphPlannerTaskCreation>]: plannerTaskCreation
          [(Any) <Object>]: This indicates any property can be added to this object.
          [CreationSourceKind <String>]: plannerCreationSourceKind
          [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
            [(Any) <Object>]: This indicates any property can be added to this object.
            [CreationSourceKind <String>]: plannerCreationSourceKind
            [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
            [LastModifiedDateTime <DateTime?>]: The date and time when this task was last modified by the publication process.
Read-only.
            [PublicationId <String>]: The identifier of the publication.
Read-only.
            [PublicationName <String>]: The name of the published task list.
Read-only.
            [PublishedToPlanId <String>]: The identifier of the plannerPlan this task was originally placed in.
Read-only.
            [PublishingTeamId <String>]: The identifier of the team that initiated the publication process.
Read-only.
            [PublishingTeamName <String>]: The display name of the team that initiated the publication process.
This display name is for reference only, and might not represent the most up-to-date name of the team.
Read-only.
        [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [ApprovalAttachment <IMicrosoftGraphPlannerBaseApprovalAttachment>]: plannerBaseApprovalAttachment
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Status <String>]: plannerApprovalStatus
          [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
            [(Any) <Object>]: This indicates any property can be added to this object.
          [CompletionRequirements <IMicrosoftGraphPlannerTaskCompletionRequirementDetails>]: plannerTaskCompletionRequirementDetails
            [(Any) <Object>]: This indicates any property can be added to this object.
            [ApprovalRequirement <IMicrosoftGraphPlannerApprovalRequirement>]: plannerApprovalRequirement
              [(Any) <Object>]: This indicates any property can be added to this object.
              [IsApprovalRequired <Boolean?>]: Specifies whether approval is required to complete the plannerTask.
If set to true, the task can only be marked as complete if an approval is created for the task and approved.
            [ChecklistRequirement <IMicrosoftGraphPlannerChecklistRequirement>]: plannerChecklistRequirement
              [(Any) <Object>]: This indicates any property can be added to this object.
              [RequiredChecklistItemIds <String[]>]: A collection of required plannerChecklistItems identifiers to complete the plannerTask.
            [FormsRequirement <IMicrosoftGraphPlannerFormsRequirement>]: plannerFormsRequirement
              [(Any) <Object>]: This indicates any property can be added to this object.
              [RequiredForms <String[]>]: Read-only.
A collection of keys from the plannerFormsDictionary that identify the plannerFormReference objects that specify the requirements to complete the plannerTask.
          [Description <String>]: Description of the task.
          [Forms <IMicrosoftGraphPlannerFormsDictionary>]: plannerFormsDictionary
            [(Any) <Object>]: This indicates any property can be added to this object.
          [Notes <IMicrosoftGraphItemBody>]: itemBody
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Content <String>]: The content of the item.
            [ContentType <String>]: bodyType
          [PreviewType <String>]: plannerPreviewType
          [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
            [(Any) <Object>]: This indicates any property can be added to this object.
        [DueDateTime <DateTime?>]: The date and time at which the task is due.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
        [GoalIds <String[]>]: Read-only.
The IDs of the goals associated with the task.
        [HasChat <Boolean?>]: Read-only.
This value is true if the task has chat messages associated with it.
Otherwise, false.
        [HasDescription <Boolean?>]: Read-only.
This value is true if the details object of the task has a nonempty description.
Otherwise, false.
        [IsArchived <Boolean?>]: Read-only.
If set to true, the task is archived.
An archived task is read-only.
        [IsOnMyDay <Boolean?>]: Indicates whether to show this task in the MyDay view.
If true, it shows the task.
        [IsOnMyDayLastModifiedDate <DateTime?>]: Read-only.
The date on which task is added to or removed from MyDay.
        [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [LastModifiedDateTime <DateTime?>]: Read-only.
Date and time at which this is last modified.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
        [Messages <IMicrosoftGraphPlannerTaskChatMessage[]>]: Read-only.
Nullable.
Chat messages associated with the task.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [Content <String>]: The content of the chat message.
Supports plain text and sanitized HTML.
          [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
          [CreatedDateTime <DateTime?>]: The date and time when the message was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
          [DeletedDateTime <DateTime?>]: 
          [EditedDateTime <DateTime?>]: 
          [Mentions <IMicrosoftGraphPlannerTaskChatMention[]>]: The list of mentions in the message.
            [MentionType <String>]: plannerTaskChatMentionType
            [Mentioned <String>]: The ID of the mentioned user.
            [Position <Int32?>]: The zero-based position of the mention in the message content.
          [MessageType <String>]: plannerTaskChatMessageType
          [ParentEntityId <String>]: The ID of the parent plannerTask that this message belongs to.
          [Reactions <IMicrosoftGraphPlannerTaskChatReaction[]>]: The reactions on the message.
            [ReactionEvents <IMicrosoftGraphPlannerTaskChatReactionEvent[]>]: 
              [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
              [CreatedDateTime <DateTime?>]: The date and time when the reaction was added.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
            [ReactionType <String>]: The type of reaction, such as like, heart, or emoji characters.
        [OrderHint <String>]: The hint used to order items of this type in a list view.
For more information, see Using order hints in planner.
        [PercentComplete <Int32?>]: The percentage of task completion.
When set to 100, the task is completed.
        [PlanId <String>]: Plan ID to which the task belongs.
        [PreviewType <String>]: plannerPreviewType
        [Priority <Int32?>]: The priority of the task.
Valid values are between 0 and 10, inclusive.
Larger values indicate lower priority.
For example, 0 has the highest priority and 10 has the lowest priority.
Currently, planner interprets values 0 and 1 as 'urgent', 2 and 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
Currently, planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
        [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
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
        [ReferenceCount <Int32?>]: Number of external references that exist on the task.
        [SpecifiedCompletionRequirements <String>]: plannerTaskCompletionRequirements
        [StartDateTime <DateTime?>]: Date and time at which the task starts.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
        [Title <String>]: Title of the task.
    [Container <IMicrosoftGraphPlannerPlanContainer>]: plannerPlanContainer
      [(Any) <Object>]: This indicates any property can be added to this object.
      [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
      [Type <String>]: plannerContainerType
      [Url <String>]: The full canonical URL of the container.
Optional.
    [ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]: contentSensitivityLabelAssignment
      [(Any) <Object>]: This indicates any property can be added to this object.
      [AssignmentMethod <String>]: sensitivityLabelAssignmentMethod
      [JustificationText <String>]: The justification text provided when you change the sensitivity label.
Used during label downgrade to document the reason.
Optional.
      [SensitivityLabelId <String>]: The unique identifier of the sensitivity label applied to the content.
This ID corresponds to a label defined in the Microsoft Information Protection policy.
      [TenantId <String>]: The unique identifier of the tenant where the sensitivity label is defined and applied.
    [Contexts <IMicrosoftGraphPlannerPlanContextCollection>]: plannerPlanContextCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the plan is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
    [CreationSource <IMicrosoftGraphPlannerPlanCreation>]: plannerPlanCreation
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreationSourceKind <String>]: plannerCreationSourceKind
    [Details <IMicrosoftGraphPlannerPlanDetails>]: plannerPlanDetails
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CategoryDescriptions <IMicrosoftGraphPlannerCategoryDescriptions>]: plannerCategoryDescriptions
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Category1 <String>]: The label associated with Category 1
        [Category10 <String>]: The label associated with Category 10
        [Category11 <String>]: The label associated with Category 11
        [Category12 <String>]: The label associated with Category 12
        [Category13 <String>]: The label associated with Category 13
        [Category14 <String>]: The label associated with Category 14
        [Category15 <String>]: The label associated with Category 15
        [Category16 <String>]: The label associated with Category 16
        [Category17 <String>]: The label associated with Category 17
        [Category18 <String>]: The label associated with Category 18
        [Category19 <String>]: The label associated with Category 19
        [Category2 <String>]: The label associated with Category 2
        [Category20 <String>]: The label associated with Category 20
        [Category21 <String>]: The label associated with Category 21
        [Category22 <String>]: The label associated with Category 22
        [Category23 <String>]: The label associated with Category 23
        [Category24 <String>]: The label associated with Category 24
        [Category25 <String>]: The label associated with Category 25
        [Category3 <String>]: The label associated with Category 3
        [Category4 <String>]: The label associated with Category 4
        [Category5 <String>]: The label associated with Category 5
        [Category6 <String>]: The label associated with Category 6
        [Category7 <String>]: The label associated with Category 7
        [Category8 <String>]: The label associated with Category 8
        [Category9 <String>]: The label associated with Category 9
      [ContextDetails <IMicrosoftGraphPlannerPlanContextDetailsCollection>]: plannerPlanContextDetailsCollection
        [(Any) <Object>]: This indicates any property can be added to this object.
      [SharedWith <IMicrosoftGraphPlannerUserIds>]: plannerUserIds
        [(Any) <Object>]: This indicates any property can be added to this object.
    [Goals <IMicrosoftGraphPlannerGoal[]>]: Collection of goals in the plan.
Read-only.
Nullable.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [DisplayName <String>]: Required.
The display name of the goal.
      [FinishDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to finish.
      [Notes <IMicrosoftGraphItemBody>]: itemBody
      [PlanId <String>]: Required.
The ID of the plan that contains the goal.
      [Priority <Int32?>]: Optional.
The relative priority of the goal.
Valid values range from 0 to 10, inclusive.
The default value is 5.
      [StartDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to start.
      [Status <String>]: plannerGoalStatus
      [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The tasks associated with the goal.
This relationship doesn't support direct retrieval or $expand.
To identify the goals associated with a task, read the goalIds property of the plannerTask resource.
    [HistoryItems <IMicrosoftGraphPlannerHistoryItem[]>]: Collection of history items for entities in the plan.
Read-only.
Nullable.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [Actor <IMicrosoftGraphIdentitySet>]: identitySet
      [EntityId <String>]: The ID of the entity that was changed.
      [EntityType <String>]: historyEntityType
      [EventType <String>]: historyEventType
      [OccurredDateTime <DateTime?>]: The date and time when the change occurred.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2024, is 2024-01-01T00:00:00Z.
      [PlanId <String>]: The ID of the plan that contains the changed entity.
    [IsArchived <Boolean?>]: Read-only.
If set to true, the plan is archived.
An archived plan is read-only.
    [Owner <String>]: Use the container property instead.
ID of the group that owns the plan.
After it's set, this property can’t be updated.
This property doesn't return a valid group ID if the container of the plan isn't a group.
    [SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]: List of containers the plan is shared with.
      [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
      [Type <String>]: plannerContainerType
      [Url <String>]: The full canonical URL of the container.
Optional.
      [AccessLevel <String>]: plannerPlanAccessLevel
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Collection of tasks in the plan.
Read-only.
Nullable.
    [Title <String>]: Required.
Title of the plan.
  [MyDayTasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
Returns the plannerTasks to be shown in the My Day view of the user.
  [Plans <IMicrosoftGraphPlannerPlan[]>]: 
  [PlansV2 <IMicrosoftGraphPlan[]>]: Read-only.
Nullable.
The collection of Planner Graph V4 plans associated with the user.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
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
    [Tasks <IMicrosoftGraphTask[]>]: The collection of tasks in the plan.
Read-only.
Nullable.
  [RecentPlanReferences <IMicrosoftGraphPlannerRecentPlanReferenceCollection>]: plannerRecentPlanReferenceCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [RecentPlans <IMicrosoftGraphPlannerPlan[]>]: Read-only.
Nullable.
Returns the plannerPlans that the user recently viewed in apps that support recent plans.
  [RosterPlans <IMicrosoftGraphPlannerPlan[]>]: Read-only.
Nullable.
Returns the plannerPlans contained by the plannerRosters the user is a member.
  [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
Returns the plannerTasks assigned to the user.
  [TasksV2 <IMicrosoftGraphTask[]>]: Read-only.
Nullable.
The collection of Planner Graph V4 tasks assigned to the user.

FAVORITEPLANS <IMicrosoftGraphPlannerPlan[]>: Read-only.
Nullable.
Returns the plannerPlans that the user marked as favorites.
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
  [Buckets <IMicrosoftGraphPlannerBucket[]>]: Collection of buckets in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [CreationSource <IMicrosoftGraphPlannerBucketCreation>]: plannerBucketCreation
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreationSourceKind <String>]: plannerCreationSourceKind
    [IsArchived <Boolean?>]: Read-only.
If set totrue, the bucket is archived.
An archived bucket is read-only.
    [Name <String>]: Name of the bucket.
    [OrderHint <String>]: Hint used to order items of this type in a list view.
For details about the supported format, see Using order hints in Planner.
    [PlanId <String>]: Plan ID to which the bucket belongs.
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The collection of tasks in the bucket.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [ActiveChecklistItemCount <Int32?>]: The number of checklist items with value set to false, representing incomplete items.
      [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
        [(Any) <Object>]: This indicates any property can be added to this object.
      [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
      [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
          [(Any) <Object>]: This indicates any property can be added to this object.
        [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
      [AssigneePriority <String>]: A hint that is used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
        [(Any) <Object>]: This indicates any property can be added to this object.
      [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the same plan as the task.
The value of the bucketId property is 28 characters long and case-sensitive.
Format validation is done on the service.
      [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
      [ChecklistItemCount <Int32?>]: The number of checklist items that are present on the task.
      [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CompletedDateTime <DateTime?>]: Read-only.
The date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [ConversationThreadId <String>]: The thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CreatedDateTime <DateTime?>]: Read-only.
The date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [CreationSource <IMicrosoftGraphPlannerTaskCreation>]: plannerTaskCreation
        [(Any) <Object>]: This indicates any property can be added to this object.
        [CreationSourceKind <String>]: plannerCreationSourceKind
        [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [(Any) <Object>]: This indicates any property can be added to this object.
          [CreationSourceKind <String>]: plannerCreationSourceKind
          [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [LastModifiedDateTime <DateTime?>]: The date and time when this task was last modified by the publication process.
Read-only.
          [PublicationId <String>]: The identifier of the publication.
Read-only.
          [PublicationName <String>]: The name of the published task list.
Read-only.
          [PublishedToPlanId <String>]: The identifier of the plannerPlan this task was originally placed in.
Read-only.
          [PublishingTeamId <String>]: The identifier of the team that initiated the publication process.
Read-only.
          [PublishingTeamName <String>]: The display name of the team that initiated the publication process.
This display name is for reference only, and might not represent the most up-to-date name of the team.
Read-only.
      [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [ApprovalAttachment <IMicrosoftGraphPlannerBaseApprovalAttachment>]: plannerBaseApprovalAttachment
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Status <String>]: plannerApprovalStatus
        [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
          [(Any) <Object>]: This indicates any property can be added to this object.
        [CompletionRequirements <IMicrosoftGraphPlannerTaskCompletionRequirementDetails>]: plannerTaskCompletionRequirementDetails
          [(Any) <Object>]: This indicates any property can be added to this object.
          [ApprovalRequirement <IMicrosoftGraphPlannerApprovalRequirement>]: plannerApprovalRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [IsApprovalRequired <Boolean?>]: Specifies whether approval is required to complete the plannerTask.
If set to true, the task can only be marked as complete if an approval is created for the task and approved.
          [ChecklistRequirement <IMicrosoftGraphPlannerChecklistRequirement>]: plannerChecklistRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredChecklistItemIds <String[]>]: A collection of required plannerChecklistItems identifiers to complete the plannerTask.
          [FormsRequirement <IMicrosoftGraphPlannerFormsRequirement>]: plannerFormsRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredForms <String[]>]: Read-only.
A collection of keys from the plannerFormsDictionary that identify the plannerFormReference objects that specify the requirements to complete the plannerTask.
        [Description <String>]: Description of the task.
        [Forms <IMicrosoftGraphPlannerFormsDictionary>]: plannerFormsDictionary
          [(Any) <Object>]: This indicates any property can be added to this object.
        [Notes <IMicrosoftGraphItemBody>]: itemBody
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Content <String>]: The content of the item.
          [ContentType <String>]: bodyType
        [PreviewType <String>]: plannerPreviewType
        [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
          [(Any) <Object>]: This indicates any property can be added to this object.
      [DueDateTime <DateTime?>]: The date and time at which the task is due.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [GoalIds <String[]>]: Read-only.
The IDs of the goals associated with the task.
      [HasChat <Boolean?>]: Read-only.
This value is true if the task has chat messages associated with it.
Otherwise, false.
      [HasDescription <Boolean?>]: Read-only.
This value is true if the details object of the task has a nonempty description.
Otherwise, false.
      [IsArchived <Boolean?>]: Read-only.
If set to true, the task is archived.
An archived task is read-only.
      [IsOnMyDay <Boolean?>]: Indicates whether to show this task in the MyDay view.
If true, it shows the task.
      [IsOnMyDayLastModifiedDate <DateTime?>]: Read-only.
The date on which task is added to or removed from MyDay.
      [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [LastModifiedDateTime <DateTime?>]: Read-only.
Date and time at which this is last modified.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Messages <IMicrosoftGraphPlannerTaskChatMessage[]>]: Read-only.
Nullable.
Chat messages associated with the task.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [Content <String>]: The content of the chat message.
Supports plain text and sanitized HTML.
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: The date and time when the message was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
        [DeletedDateTime <DateTime?>]: 
        [EditedDateTime <DateTime?>]: 
        [Mentions <IMicrosoftGraphPlannerTaskChatMention[]>]: The list of mentions in the message.
          [MentionType <String>]: plannerTaskChatMentionType
          [Mentioned <String>]: The ID of the mentioned user.
          [Position <Int32?>]: The zero-based position of the mention in the message content.
        [MessageType <String>]: plannerTaskChatMessageType
        [ParentEntityId <String>]: The ID of the parent plannerTask that this message belongs to.
        [Reactions <IMicrosoftGraphPlannerTaskChatReaction[]>]: The reactions on the message.
          [ReactionEvents <IMicrosoftGraphPlannerTaskChatReactionEvent[]>]: 
            [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
            [CreatedDateTime <DateTime?>]: The date and time when the reaction was added.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
          [ReactionType <String>]: The type of reaction, such as like, heart, or emoji characters.
      [OrderHint <String>]: The hint used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [PercentComplete <Int32?>]: The percentage of task completion.
When set to 100, the task is completed.
      [PlanId <String>]: Plan ID to which the task belongs.
      [PreviewType <String>]: plannerPreviewType
      [Priority <Int32?>]: The priority of the task.
Valid values are between 0 and 10, inclusive.
Larger values indicate lower priority.
For example, 0 has the highest priority and 10 has the lowest priority.
Currently, planner interprets values 0 and 1 as 'urgent', 2 and 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
Currently, planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
      [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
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
      [ReferenceCount <Int32?>]: Number of external references that exist on the task.
      [SpecifiedCompletionRequirements <String>]: plannerTaskCompletionRequirements
      [StartDateTime <DateTime?>]: Date and time at which the task starts.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Title <String>]: Title of the task.
  [Container <IMicrosoftGraphPlannerPlanContainer>]: plannerPlanContainer
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
  [ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]: contentSensitivityLabelAssignment
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AssignmentMethod <String>]: sensitivityLabelAssignmentMethod
    [JustificationText <String>]: The justification text provided when you change the sensitivity label.
Used during label downgrade to document the reason.
Optional.
    [SensitivityLabelId <String>]: The unique identifier of the sensitivity label applied to the content.
This ID corresponds to a label defined in the Microsoft Information Protection policy.
    [TenantId <String>]: The unique identifier of the tenant where the sensitivity label is defined and applied.
  [Contexts <IMicrosoftGraphPlannerPlanContextCollection>]: plannerPlanContextCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the plan is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [CreationSource <IMicrosoftGraphPlannerPlanCreation>]: plannerPlanCreation
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreationSourceKind <String>]: plannerCreationSourceKind
  [Details <IMicrosoftGraphPlannerPlanDetails>]: plannerPlanDetails
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CategoryDescriptions <IMicrosoftGraphPlannerCategoryDescriptions>]: plannerCategoryDescriptions
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Category1 <String>]: The label associated with Category 1
      [Category10 <String>]: The label associated with Category 10
      [Category11 <String>]: The label associated with Category 11
      [Category12 <String>]: The label associated with Category 12
      [Category13 <String>]: The label associated with Category 13
      [Category14 <String>]: The label associated with Category 14
      [Category15 <String>]: The label associated with Category 15
      [Category16 <String>]: The label associated with Category 16
      [Category17 <String>]: The label associated with Category 17
      [Category18 <String>]: The label associated with Category 18
      [Category19 <String>]: The label associated with Category 19
      [Category2 <String>]: The label associated with Category 2
      [Category20 <String>]: The label associated with Category 20
      [Category21 <String>]: The label associated with Category 21
      [Category22 <String>]: The label associated with Category 22
      [Category23 <String>]: The label associated with Category 23
      [Category24 <String>]: The label associated with Category 24
      [Category25 <String>]: The label associated with Category 25
      [Category3 <String>]: The label associated with Category 3
      [Category4 <String>]: The label associated with Category 4
      [Category5 <String>]: The label associated with Category 5
      [Category6 <String>]: The label associated with Category 6
      [Category7 <String>]: The label associated with Category 7
      [Category8 <String>]: The label associated with Category 8
      [Category9 <String>]: The label associated with Category 9
    [ContextDetails <IMicrosoftGraphPlannerPlanContextDetailsCollection>]: plannerPlanContextDetailsCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
    [SharedWith <IMicrosoftGraphPlannerUserIds>]: plannerUserIds
      [(Any) <Object>]: This indicates any property can be added to this object.
  [Goals <IMicrosoftGraphPlannerGoal[]>]: Collection of goals in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Required.
The display name of the goal.
    [FinishDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to finish.
    [Notes <IMicrosoftGraphItemBody>]: itemBody
    [PlanId <String>]: Required.
The ID of the plan that contains the goal.
    [Priority <Int32?>]: Optional.
The relative priority of the goal.
Valid values range from 0 to 10, inclusive.
The default value is 5.
    [StartDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to start.
    [Status <String>]: plannerGoalStatus
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The tasks associated with the goal.
This relationship doesn't support direct retrieval or $expand.
To identify the goals associated with a task, read the goalIds property of the plannerTask resource.
  [HistoryItems <IMicrosoftGraphPlannerHistoryItem[]>]: Collection of history items for entities in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Actor <IMicrosoftGraphIdentitySet>]: identitySet
    [EntityId <String>]: The ID of the entity that was changed.
    [EntityType <String>]: historyEntityType
    [EventType <String>]: historyEventType
    [OccurredDateTime <DateTime?>]: The date and time when the change occurred.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2024, is 2024-01-01T00:00:00Z.
    [PlanId <String>]: The ID of the plan that contains the changed entity.
  [IsArchived <Boolean?>]: Read-only.
If set to true, the plan is archived.
An archived plan is read-only.
  [Owner <String>]: Use the container property instead.
ID of the group that owns the plan.
After it's set, this property can’t be updated.
This property doesn't return a valid group ID if the container of the plan isn't a group.
  [SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]: List of containers the plan is shared with.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
    [AccessLevel <String>]: plannerPlanAccessLevel
  [Tasks <IMicrosoftGraphPlannerTask[]>]: Collection of tasks in the plan.
Read-only.
Nullable.
  [Title <String>]: Required.
Title of the plan.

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

MYDAYTASKS <IMicrosoftGraphPlannerTask[]>: Read-only.
Nullable.
Returns the plannerTasks to be shown in the My Day view of the user.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [ActiveChecklistItemCount <Int32?>]: The number of checklist items with value set to false, representing incomplete items.
  [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
    [(Any) <Object>]: This indicates any property can be added to this object.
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
  [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
      [(Any) <Object>]: This indicates any property can be added to this object.
    [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
  [AssigneePriority <String>]: A hint that is used to order items of this type in a list view.
For more information, see Using order hints in planner.
  [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
    [(Any) <Object>]: This indicates any property can be added to this object.
  [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the same plan as the task.
The value of the bucketId property is 28 characters long and case-sensitive.
Format validation is done on the service.
  [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
  [ChecklistItemCount <Int32?>]: The number of checklist items that are present on the task.
  [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CompletedDateTime <DateTime?>]: Read-only.
The date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [ConversationThreadId <String>]: The thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CreatedDateTime <DateTime?>]: Read-only.
The date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [CreationSource <IMicrosoftGraphPlannerTaskCreation>]: plannerTaskCreation
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreationSourceKind <String>]: plannerCreationSourceKind
    [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreationSourceKind <String>]: plannerCreationSourceKind
      [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
      [LastModifiedDateTime <DateTime?>]: The date and time when this task was last modified by the publication process.
Read-only.
      [PublicationId <String>]: The identifier of the publication.
Read-only.
      [PublicationName <String>]: The name of the published task list.
Read-only.
      [PublishedToPlanId <String>]: The identifier of the plannerPlan this task was originally placed in.
Read-only.
      [PublishingTeamId <String>]: The identifier of the team that initiated the publication process.
Read-only.
      [PublishingTeamName <String>]: The display name of the team that initiated the publication process.
This display name is for reference only, and might not represent the most up-to-date name of the team.
Read-only.
  [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ApprovalAttachment <IMicrosoftGraphPlannerBaseApprovalAttachment>]: plannerBaseApprovalAttachment
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Status <String>]: plannerApprovalStatus
    [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
      [(Any) <Object>]: This indicates any property can be added to this object.
    [CompletionRequirements <IMicrosoftGraphPlannerTaskCompletionRequirementDetails>]: plannerTaskCompletionRequirementDetails
      [(Any) <Object>]: This indicates any property can be added to this object.
      [ApprovalRequirement <IMicrosoftGraphPlannerApprovalRequirement>]: plannerApprovalRequirement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [IsApprovalRequired <Boolean?>]: Specifies whether approval is required to complete the plannerTask.
If set to true, the task can only be marked as complete if an approval is created for the task and approved.
      [ChecklistRequirement <IMicrosoftGraphPlannerChecklistRequirement>]: plannerChecklistRequirement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [RequiredChecklistItemIds <String[]>]: A collection of required plannerChecklistItems identifiers to complete the plannerTask.
      [FormsRequirement <IMicrosoftGraphPlannerFormsRequirement>]: plannerFormsRequirement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [RequiredForms <String[]>]: Read-only.
A collection of keys from the plannerFormsDictionary that identify the plannerFormReference objects that specify the requirements to complete the plannerTask.
    [Description <String>]: Description of the task.
    [Forms <IMicrosoftGraphPlannerFormsDictionary>]: plannerFormsDictionary
      [(Any) <Object>]: This indicates any property can be added to this object.
    [Notes <IMicrosoftGraphItemBody>]: itemBody
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Content <String>]: The content of the item.
      [ContentType <String>]: bodyType
    [PreviewType <String>]: plannerPreviewType
    [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
      [(Any) <Object>]: This indicates any property can be added to this object.
  [DueDateTime <DateTime?>]: The date and time at which the task is due.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [GoalIds <String[]>]: Read-only.
The IDs of the goals associated with the task.
  [HasChat <Boolean?>]: Read-only.
This value is true if the task has chat messages associated with it.
Otherwise, false.
  [HasDescription <Boolean?>]: Read-only.
This value is true if the details object of the task has a nonempty description.
Otherwise, false.
  [IsArchived <Boolean?>]: Read-only.
If set to true, the task is archived.
An archived task is read-only.
  [IsOnMyDay <Boolean?>]: Indicates whether to show this task in the MyDay view.
If true, it shows the task.
  [IsOnMyDayLastModifiedDate <DateTime?>]: Read-only.
The date on which task is added to or removed from MyDay.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Read-only.
Date and time at which this is last modified.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [Messages <IMicrosoftGraphPlannerTaskChatMessage[]>]: Read-only.
Nullable.
Chat messages associated with the task.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Content <String>]: The content of the chat message.
Supports plain text and sanitized HTML.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [CreatedDateTime <DateTime?>]: The date and time when the message was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
    [DeletedDateTime <DateTime?>]: 
    [EditedDateTime <DateTime?>]: 
    [Mentions <IMicrosoftGraphPlannerTaskChatMention[]>]: The list of mentions in the message.
      [MentionType <String>]: plannerTaskChatMentionType
      [Mentioned <String>]: The ID of the mentioned user.
      [Position <Int32?>]: The zero-based position of the mention in the message content.
    [MessageType <String>]: plannerTaskChatMessageType
    [ParentEntityId <String>]: The ID of the parent plannerTask that this message belongs to.
    [Reactions <IMicrosoftGraphPlannerTaskChatReaction[]>]: The reactions on the message.
      [ReactionEvents <IMicrosoftGraphPlannerTaskChatReactionEvent[]>]: 
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: The date and time when the reaction was added.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
      [ReactionType <String>]: The type of reaction, such as like, heart, or emoji characters.
  [OrderHint <String>]: The hint used to order items of this type in a list view.
For more information, see Using order hints in planner.
  [PercentComplete <Int32?>]: The percentage of task completion.
When set to 100, the task is completed.
  [PlanId <String>]: Plan ID to which the task belongs.
  [PreviewType <String>]: plannerPreviewType
  [Priority <Int32?>]: The priority of the task.
Valid values are between 0 and 10, inclusive.
Larger values indicate lower priority.
For example, 0 has the highest priority and 10 has the lowest priority.
Currently, planner interprets values 0 and 1 as 'urgent', 2 and 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
Currently, planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
  [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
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
  [ReferenceCount <Int32?>]: Number of external references that exist on the task.
  [SpecifiedCompletionRequirements <String>]: plannerTaskCompletionRequirements
  [StartDateTime <DateTime?>]: Date and time at which the task starts.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [Title <String>]: Title of the task.

PLANS <IMicrosoftGraphPlannerPlan[]>: .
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
  [Buckets <IMicrosoftGraphPlannerBucket[]>]: Collection of buckets in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [CreationSource <IMicrosoftGraphPlannerBucketCreation>]: plannerBucketCreation
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreationSourceKind <String>]: plannerCreationSourceKind
    [IsArchived <Boolean?>]: Read-only.
If set totrue, the bucket is archived.
An archived bucket is read-only.
    [Name <String>]: Name of the bucket.
    [OrderHint <String>]: Hint used to order items of this type in a list view.
For details about the supported format, see Using order hints in Planner.
    [PlanId <String>]: Plan ID to which the bucket belongs.
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The collection of tasks in the bucket.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [ActiveChecklistItemCount <Int32?>]: The number of checklist items with value set to false, representing incomplete items.
      [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
        [(Any) <Object>]: This indicates any property can be added to this object.
      [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
      [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
          [(Any) <Object>]: This indicates any property can be added to this object.
        [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
      [AssigneePriority <String>]: A hint that is used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
        [(Any) <Object>]: This indicates any property can be added to this object.
      [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the same plan as the task.
The value of the bucketId property is 28 characters long and case-sensitive.
Format validation is done on the service.
      [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
      [ChecklistItemCount <Int32?>]: The number of checklist items that are present on the task.
      [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CompletedDateTime <DateTime?>]: Read-only.
The date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [ConversationThreadId <String>]: The thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CreatedDateTime <DateTime?>]: Read-only.
The date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [CreationSource <IMicrosoftGraphPlannerTaskCreation>]: plannerTaskCreation
        [(Any) <Object>]: This indicates any property can be added to this object.
        [CreationSourceKind <String>]: plannerCreationSourceKind
        [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [(Any) <Object>]: This indicates any property can be added to this object.
          [CreationSourceKind <String>]: plannerCreationSourceKind
          [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [LastModifiedDateTime <DateTime?>]: The date and time when this task was last modified by the publication process.
Read-only.
          [PublicationId <String>]: The identifier of the publication.
Read-only.
          [PublicationName <String>]: The name of the published task list.
Read-only.
          [PublishedToPlanId <String>]: The identifier of the plannerPlan this task was originally placed in.
Read-only.
          [PublishingTeamId <String>]: The identifier of the team that initiated the publication process.
Read-only.
          [PublishingTeamName <String>]: The display name of the team that initiated the publication process.
This display name is for reference only, and might not represent the most up-to-date name of the team.
Read-only.
      [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [ApprovalAttachment <IMicrosoftGraphPlannerBaseApprovalAttachment>]: plannerBaseApprovalAttachment
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Status <String>]: plannerApprovalStatus
        [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
          [(Any) <Object>]: This indicates any property can be added to this object.
        [CompletionRequirements <IMicrosoftGraphPlannerTaskCompletionRequirementDetails>]: plannerTaskCompletionRequirementDetails
          [(Any) <Object>]: This indicates any property can be added to this object.
          [ApprovalRequirement <IMicrosoftGraphPlannerApprovalRequirement>]: plannerApprovalRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [IsApprovalRequired <Boolean?>]: Specifies whether approval is required to complete the plannerTask.
If set to true, the task can only be marked as complete if an approval is created for the task and approved.
          [ChecklistRequirement <IMicrosoftGraphPlannerChecklistRequirement>]: plannerChecklistRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredChecklistItemIds <String[]>]: A collection of required plannerChecklistItems identifiers to complete the plannerTask.
          [FormsRequirement <IMicrosoftGraphPlannerFormsRequirement>]: plannerFormsRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredForms <String[]>]: Read-only.
A collection of keys from the plannerFormsDictionary that identify the plannerFormReference objects that specify the requirements to complete the plannerTask.
        [Description <String>]: Description of the task.
        [Forms <IMicrosoftGraphPlannerFormsDictionary>]: plannerFormsDictionary
          [(Any) <Object>]: This indicates any property can be added to this object.
        [Notes <IMicrosoftGraphItemBody>]: itemBody
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Content <String>]: The content of the item.
          [ContentType <String>]: bodyType
        [PreviewType <String>]: plannerPreviewType
        [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
          [(Any) <Object>]: This indicates any property can be added to this object.
      [DueDateTime <DateTime?>]: The date and time at which the task is due.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [GoalIds <String[]>]: Read-only.
The IDs of the goals associated with the task.
      [HasChat <Boolean?>]: Read-only.
This value is true if the task has chat messages associated with it.
Otherwise, false.
      [HasDescription <Boolean?>]: Read-only.
This value is true if the details object of the task has a nonempty description.
Otherwise, false.
      [IsArchived <Boolean?>]: Read-only.
If set to true, the task is archived.
An archived task is read-only.
      [IsOnMyDay <Boolean?>]: Indicates whether to show this task in the MyDay view.
If true, it shows the task.
      [IsOnMyDayLastModifiedDate <DateTime?>]: Read-only.
The date on which task is added to or removed from MyDay.
      [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [LastModifiedDateTime <DateTime?>]: Read-only.
Date and time at which this is last modified.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Messages <IMicrosoftGraphPlannerTaskChatMessage[]>]: Read-only.
Nullable.
Chat messages associated with the task.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [Content <String>]: The content of the chat message.
Supports plain text and sanitized HTML.
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: The date and time when the message was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
        [DeletedDateTime <DateTime?>]: 
        [EditedDateTime <DateTime?>]: 
        [Mentions <IMicrosoftGraphPlannerTaskChatMention[]>]: The list of mentions in the message.
          [MentionType <String>]: plannerTaskChatMentionType
          [Mentioned <String>]: The ID of the mentioned user.
          [Position <Int32?>]: The zero-based position of the mention in the message content.
        [MessageType <String>]: plannerTaskChatMessageType
        [ParentEntityId <String>]: The ID of the parent plannerTask that this message belongs to.
        [Reactions <IMicrosoftGraphPlannerTaskChatReaction[]>]: The reactions on the message.
          [ReactionEvents <IMicrosoftGraphPlannerTaskChatReactionEvent[]>]: 
            [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
            [CreatedDateTime <DateTime?>]: The date and time when the reaction was added.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
          [ReactionType <String>]: The type of reaction, such as like, heart, or emoji characters.
      [OrderHint <String>]: The hint used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [PercentComplete <Int32?>]: The percentage of task completion.
When set to 100, the task is completed.
      [PlanId <String>]: Plan ID to which the task belongs.
      [PreviewType <String>]: plannerPreviewType
      [Priority <Int32?>]: The priority of the task.
Valid values are between 0 and 10, inclusive.
Larger values indicate lower priority.
For example, 0 has the highest priority and 10 has the lowest priority.
Currently, planner interprets values 0 and 1 as 'urgent', 2 and 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
Currently, planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
      [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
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
      [ReferenceCount <Int32?>]: Number of external references that exist on the task.
      [SpecifiedCompletionRequirements <String>]: plannerTaskCompletionRequirements
      [StartDateTime <DateTime?>]: Date and time at which the task starts.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Title <String>]: Title of the task.
  [Container <IMicrosoftGraphPlannerPlanContainer>]: plannerPlanContainer
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
  [ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]: contentSensitivityLabelAssignment
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AssignmentMethod <String>]: sensitivityLabelAssignmentMethod
    [JustificationText <String>]: The justification text provided when you change the sensitivity label.
Used during label downgrade to document the reason.
Optional.
    [SensitivityLabelId <String>]: The unique identifier of the sensitivity label applied to the content.
This ID corresponds to a label defined in the Microsoft Information Protection policy.
    [TenantId <String>]: The unique identifier of the tenant where the sensitivity label is defined and applied.
  [Contexts <IMicrosoftGraphPlannerPlanContextCollection>]: plannerPlanContextCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the plan is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [CreationSource <IMicrosoftGraphPlannerPlanCreation>]: plannerPlanCreation
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreationSourceKind <String>]: plannerCreationSourceKind
  [Details <IMicrosoftGraphPlannerPlanDetails>]: plannerPlanDetails
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CategoryDescriptions <IMicrosoftGraphPlannerCategoryDescriptions>]: plannerCategoryDescriptions
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Category1 <String>]: The label associated with Category 1
      [Category10 <String>]: The label associated with Category 10
      [Category11 <String>]: The label associated with Category 11
      [Category12 <String>]: The label associated with Category 12
      [Category13 <String>]: The label associated with Category 13
      [Category14 <String>]: The label associated with Category 14
      [Category15 <String>]: The label associated with Category 15
      [Category16 <String>]: The label associated with Category 16
      [Category17 <String>]: The label associated with Category 17
      [Category18 <String>]: The label associated with Category 18
      [Category19 <String>]: The label associated with Category 19
      [Category2 <String>]: The label associated with Category 2
      [Category20 <String>]: The label associated with Category 20
      [Category21 <String>]: The label associated with Category 21
      [Category22 <String>]: The label associated with Category 22
      [Category23 <String>]: The label associated with Category 23
      [Category24 <String>]: The label associated with Category 24
      [Category25 <String>]: The label associated with Category 25
      [Category3 <String>]: The label associated with Category 3
      [Category4 <String>]: The label associated with Category 4
      [Category5 <String>]: The label associated with Category 5
      [Category6 <String>]: The label associated with Category 6
      [Category7 <String>]: The label associated with Category 7
      [Category8 <String>]: The label associated with Category 8
      [Category9 <String>]: The label associated with Category 9
    [ContextDetails <IMicrosoftGraphPlannerPlanContextDetailsCollection>]: plannerPlanContextDetailsCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
    [SharedWith <IMicrosoftGraphPlannerUserIds>]: plannerUserIds
      [(Any) <Object>]: This indicates any property can be added to this object.
  [Goals <IMicrosoftGraphPlannerGoal[]>]: Collection of goals in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Required.
The display name of the goal.
    [FinishDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to finish.
    [Notes <IMicrosoftGraphItemBody>]: itemBody
    [PlanId <String>]: Required.
The ID of the plan that contains the goal.
    [Priority <Int32?>]: Optional.
The relative priority of the goal.
Valid values range from 0 to 10, inclusive.
The default value is 5.
    [StartDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to start.
    [Status <String>]: plannerGoalStatus
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The tasks associated with the goal.
This relationship doesn't support direct retrieval or $expand.
To identify the goals associated with a task, read the goalIds property of the plannerTask resource.
  [HistoryItems <IMicrosoftGraphPlannerHistoryItem[]>]: Collection of history items for entities in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Actor <IMicrosoftGraphIdentitySet>]: identitySet
    [EntityId <String>]: The ID of the entity that was changed.
    [EntityType <String>]: historyEntityType
    [EventType <String>]: historyEventType
    [OccurredDateTime <DateTime?>]: The date and time when the change occurred.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2024, is 2024-01-01T00:00:00Z.
    [PlanId <String>]: The ID of the plan that contains the changed entity.
  [IsArchived <Boolean?>]: Read-only.
If set to true, the plan is archived.
An archived plan is read-only.
  [Owner <String>]: Use the container property instead.
ID of the group that owns the plan.
After it's set, this property can’t be updated.
This property doesn't return a valid group ID if the container of the plan isn't a group.
  [SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]: List of containers the plan is shared with.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
    [AccessLevel <String>]: plannerPlanAccessLevel
  [Tasks <IMicrosoftGraphPlannerTask[]>]: Collection of tasks in the plan.
Read-only.
Nullable.
  [Title <String>]: Required.
Title of the plan.

PLANSV2 <IMicrosoftGraphPlan[]>: Read-only.
Nullable.
The collection of Planner Graph V4 plans associated with the user.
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

RECENTPLANS <IMicrosoftGraphPlannerPlan[]>: Read-only.
Nullable.
Returns the plannerPlans that the user recently viewed in apps that support recent plans.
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
  [Buckets <IMicrosoftGraphPlannerBucket[]>]: Collection of buckets in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [CreationSource <IMicrosoftGraphPlannerBucketCreation>]: plannerBucketCreation
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreationSourceKind <String>]: plannerCreationSourceKind
    [IsArchived <Boolean?>]: Read-only.
If set totrue, the bucket is archived.
An archived bucket is read-only.
    [Name <String>]: Name of the bucket.
    [OrderHint <String>]: Hint used to order items of this type in a list view.
For details about the supported format, see Using order hints in Planner.
    [PlanId <String>]: Plan ID to which the bucket belongs.
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The collection of tasks in the bucket.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [ActiveChecklistItemCount <Int32?>]: The number of checklist items with value set to false, representing incomplete items.
      [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
        [(Any) <Object>]: This indicates any property can be added to this object.
      [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
      [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
          [(Any) <Object>]: This indicates any property can be added to this object.
        [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
      [AssigneePriority <String>]: A hint that is used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
        [(Any) <Object>]: This indicates any property can be added to this object.
      [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the same plan as the task.
The value of the bucketId property is 28 characters long and case-sensitive.
Format validation is done on the service.
      [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
      [ChecklistItemCount <Int32?>]: The number of checklist items that are present on the task.
      [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CompletedDateTime <DateTime?>]: Read-only.
The date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [ConversationThreadId <String>]: The thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CreatedDateTime <DateTime?>]: Read-only.
The date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [CreationSource <IMicrosoftGraphPlannerTaskCreation>]: plannerTaskCreation
        [(Any) <Object>]: This indicates any property can be added to this object.
        [CreationSourceKind <String>]: plannerCreationSourceKind
        [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [(Any) <Object>]: This indicates any property can be added to this object.
          [CreationSourceKind <String>]: plannerCreationSourceKind
          [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [LastModifiedDateTime <DateTime?>]: The date and time when this task was last modified by the publication process.
Read-only.
          [PublicationId <String>]: The identifier of the publication.
Read-only.
          [PublicationName <String>]: The name of the published task list.
Read-only.
          [PublishedToPlanId <String>]: The identifier of the plannerPlan this task was originally placed in.
Read-only.
          [PublishingTeamId <String>]: The identifier of the team that initiated the publication process.
Read-only.
          [PublishingTeamName <String>]: The display name of the team that initiated the publication process.
This display name is for reference only, and might not represent the most up-to-date name of the team.
Read-only.
      [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [ApprovalAttachment <IMicrosoftGraphPlannerBaseApprovalAttachment>]: plannerBaseApprovalAttachment
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Status <String>]: plannerApprovalStatus
        [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
          [(Any) <Object>]: This indicates any property can be added to this object.
        [CompletionRequirements <IMicrosoftGraphPlannerTaskCompletionRequirementDetails>]: plannerTaskCompletionRequirementDetails
          [(Any) <Object>]: This indicates any property can be added to this object.
          [ApprovalRequirement <IMicrosoftGraphPlannerApprovalRequirement>]: plannerApprovalRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [IsApprovalRequired <Boolean?>]: Specifies whether approval is required to complete the plannerTask.
If set to true, the task can only be marked as complete if an approval is created for the task and approved.
          [ChecklistRequirement <IMicrosoftGraphPlannerChecklistRequirement>]: plannerChecklistRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredChecklistItemIds <String[]>]: A collection of required plannerChecklistItems identifiers to complete the plannerTask.
          [FormsRequirement <IMicrosoftGraphPlannerFormsRequirement>]: plannerFormsRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredForms <String[]>]: Read-only.
A collection of keys from the plannerFormsDictionary that identify the plannerFormReference objects that specify the requirements to complete the plannerTask.
        [Description <String>]: Description of the task.
        [Forms <IMicrosoftGraphPlannerFormsDictionary>]: plannerFormsDictionary
          [(Any) <Object>]: This indicates any property can be added to this object.
        [Notes <IMicrosoftGraphItemBody>]: itemBody
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Content <String>]: The content of the item.
          [ContentType <String>]: bodyType
        [PreviewType <String>]: plannerPreviewType
        [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
          [(Any) <Object>]: This indicates any property can be added to this object.
      [DueDateTime <DateTime?>]: The date and time at which the task is due.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [GoalIds <String[]>]: Read-only.
The IDs of the goals associated with the task.
      [HasChat <Boolean?>]: Read-only.
This value is true if the task has chat messages associated with it.
Otherwise, false.
      [HasDescription <Boolean?>]: Read-only.
This value is true if the details object of the task has a nonempty description.
Otherwise, false.
      [IsArchived <Boolean?>]: Read-only.
If set to true, the task is archived.
An archived task is read-only.
      [IsOnMyDay <Boolean?>]: Indicates whether to show this task in the MyDay view.
If true, it shows the task.
      [IsOnMyDayLastModifiedDate <DateTime?>]: Read-only.
The date on which task is added to or removed from MyDay.
      [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [LastModifiedDateTime <DateTime?>]: Read-only.
Date and time at which this is last modified.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Messages <IMicrosoftGraphPlannerTaskChatMessage[]>]: Read-only.
Nullable.
Chat messages associated with the task.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [Content <String>]: The content of the chat message.
Supports plain text and sanitized HTML.
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: The date and time when the message was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
        [DeletedDateTime <DateTime?>]: 
        [EditedDateTime <DateTime?>]: 
        [Mentions <IMicrosoftGraphPlannerTaskChatMention[]>]: The list of mentions in the message.
          [MentionType <String>]: plannerTaskChatMentionType
          [Mentioned <String>]: The ID of the mentioned user.
          [Position <Int32?>]: The zero-based position of the mention in the message content.
        [MessageType <String>]: plannerTaskChatMessageType
        [ParentEntityId <String>]: The ID of the parent plannerTask that this message belongs to.
        [Reactions <IMicrosoftGraphPlannerTaskChatReaction[]>]: The reactions on the message.
          [ReactionEvents <IMicrosoftGraphPlannerTaskChatReactionEvent[]>]: 
            [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
            [CreatedDateTime <DateTime?>]: The date and time when the reaction was added.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
          [ReactionType <String>]: The type of reaction, such as like, heart, or emoji characters.
      [OrderHint <String>]: The hint used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [PercentComplete <Int32?>]: The percentage of task completion.
When set to 100, the task is completed.
      [PlanId <String>]: Plan ID to which the task belongs.
      [PreviewType <String>]: plannerPreviewType
      [Priority <Int32?>]: The priority of the task.
Valid values are between 0 and 10, inclusive.
Larger values indicate lower priority.
For example, 0 has the highest priority and 10 has the lowest priority.
Currently, planner interprets values 0 and 1 as 'urgent', 2 and 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
Currently, planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
      [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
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
      [ReferenceCount <Int32?>]: Number of external references that exist on the task.
      [SpecifiedCompletionRequirements <String>]: plannerTaskCompletionRequirements
      [StartDateTime <DateTime?>]: Date and time at which the task starts.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Title <String>]: Title of the task.
  [Container <IMicrosoftGraphPlannerPlanContainer>]: plannerPlanContainer
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
  [ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]: contentSensitivityLabelAssignment
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AssignmentMethod <String>]: sensitivityLabelAssignmentMethod
    [JustificationText <String>]: The justification text provided when you change the sensitivity label.
Used during label downgrade to document the reason.
Optional.
    [SensitivityLabelId <String>]: The unique identifier of the sensitivity label applied to the content.
This ID corresponds to a label defined in the Microsoft Information Protection policy.
    [TenantId <String>]: The unique identifier of the tenant where the sensitivity label is defined and applied.
  [Contexts <IMicrosoftGraphPlannerPlanContextCollection>]: plannerPlanContextCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the plan is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [CreationSource <IMicrosoftGraphPlannerPlanCreation>]: plannerPlanCreation
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreationSourceKind <String>]: plannerCreationSourceKind
  [Details <IMicrosoftGraphPlannerPlanDetails>]: plannerPlanDetails
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CategoryDescriptions <IMicrosoftGraphPlannerCategoryDescriptions>]: plannerCategoryDescriptions
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Category1 <String>]: The label associated with Category 1
      [Category10 <String>]: The label associated with Category 10
      [Category11 <String>]: The label associated with Category 11
      [Category12 <String>]: The label associated with Category 12
      [Category13 <String>]: The label associated with Category 13
      [Category14 <String>]: The label associated with Category 14
      [Category15 <String>]: The label associated with Category 15
      [Category16 <String>]: The label associated with Category 16
      [Category17 <String>]: The label associated with Category 17
      [Category18 <String>]: The label associated with Category 18
      [Category19 <String>]: The label associated with Category 19
      [Category2 <String>]: The label associated with Category 2
      [Category20 <String>]: The label associated with Category 20
      [Category21 <String>]: The label associated with Category 21
      [Category22 <String>]: The label associated with Category 22
      [Category23 <String>]: The label associated with Category 23
      [Category24 <String>]: The label associated with Category 24
      [Category25 <String>]: The label associated with Category 25
      [Category3 <String>]: The label associated with Category 3
      [Category4 <String>]: The label associated with Category 4
      [Category5 <String>]: The label associated with Category 5
      [Category6 <String>]: The label associated with Category 6
      [Category7 <String>]: The label associated with Category 7
      [Category8 <String>]: The label associated with Category 8
      [Category9 <String>]: The label associated with Category 9
    [ContextDetails <IMicrosoftGraphPlannerPlanContextDetailsCollection>]: plannerPlanContextDetailsCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
    [SharedWith <IMicrosoftGraphPlannerUserIds>]: plannerUserIds
      [(Any) <Object>]: This indicates any property can be added to this object.
  [Goals <IMicrosoftGraphPlannerGoal[]>]: Collection of goals in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Required.
The display name of the goal.
    [FinishDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to finish.
    [Notes <IMicrosoftGraphItemBody>]: itemBody
    [PlanId <String>]: Required.
The ID of the plan that contains the goal.
    [Priority <Int32?>]: Optional.
The relative priority of the goal.
Valid values range from 0 to 10, inclusive.
The default value is 5.
    [StartDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to start.
    [Status <String>]: plannerGoalStatus
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The tasks associated with the goal.
This relationship doesn't support direct retrieval or $expand.
To identify the goals associated with a task, read the goalIds property of the plannerTask resource.
  [HistoryItems <IMicrosoftGraphPlannerHistoryItem[]>]: Collection of history items for entities in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Actor <IMicrosoftGraphIdentitySet>]: identitySet
    [EntityId <String>]: The ID of the entity that was changed.
    [EntityType <String>]: historyEntityType
    [EventType <String>]: historyEventType
    [OccurredDateTime <DateTime?>]: The date and time when the change occurred.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2024, is 2024-01-01T00:00:00Z.
    [PlanId <String>]: The ID of the plan that contains the changed entity.
  [IsArchived <Boolean?>]: Read-only.
If set to true, the plan is archived.
An archived plan is read-only.
  [Owner <String>]: Use the container property instead.
ID of the group that owns the plan.
After it's set, this property can’t be updated.
This property doesn't return a valid group ID if the container of the plan isn't a group.
  [SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]: List of containers the plan is shared with.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
    [AccessLevel <String>]: plannerPlanAccessLevel
  [Tasks <IMicrosoftGraphPlannerTask[]>]: Collection of tasks in the plan.
Read-only.
Nullable.
  [Title <String>]: Required.
Title of the plan.

ROSTERPLANS <IMicrosoftGraphPlannerPlan[]>: Read-only.
Nullable.
Returns the plannerPlans contained by the plannerRosters the user is a member.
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
  [Buckets <IMicrosoftGraphPlannerBucket[]>]: Collection of buckets in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
    [CreationSource <IMicrosoftGraphPlannerBucketCreation>]: plannerBucketCreation
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreationSourceKind <String>]: plannerCreationSourceKind
    [IsArchived <Boolean?>]: Read-only.
If set totrue, the bucket is archived.
An archived bucket is read-only.
    [Name <String>]: Name of the bucket.
    [OrderHint <String>]: Hint used to order items of this type in a list view.
For details about the supported format, see Using order hints in Planner.
    [PlanId <String>]: Plan ID to which the bucket belongs.
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The collection of tasks in the bucket.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [ActiveChecklistItemCount <Int32?>]: The number of checklist items with value set to false, representing incomplete items.
      [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
        [(Any) <Object>]: This indicates any property can be added to this object.
      [ArchivalInfo <IMicrosoftGraphPlannerArchivalInfo>]: plannerArchivalInfo
      [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
          [(Any) <Object>]: This indicates any property can be added to this object.
        [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
      [AssigneePriority <String>]: A hint that is used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
        [(Any) <Object>]: This indicates any property can be added to this object.
      [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the same plan as the task.
The value of the bucketId property is 28 characters long and case-sensitive.
Format validation is done on the service.
      [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
      [ChecklistItemCount <Int32?>]: The number of checklist items that are present on the task.
      [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CompletedDateTime <DateTime?>]: Read-only.
The date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [ConversationThreadId <String>]: The thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [CreatedDateTime <DateTime?>]: Read-only.
The date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [CreationSource <IMicrosoftGraphPlannerTaskCreation>]: plannerTaskCreation
        [(Any) <Object>]: This indicates any property can be added to this object.
        [CreationSourceKind <String>]: plannerCreationSourceKind
        [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [(Any) <Object>]: This indicates any property can be added to this object.
          [CreationSourceKind <String>]: plannerCreationSourceKind
          [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
          [LastModifiedDateTime <DateTime?>]: The date and time when this task was last modified by the publication process.
Read-only.
          [PublicationId <String>]: The identifier of the publication.
Read-only.
          [PublicationName <String>]: The name of the published task list.
Read-only.
          [PublishedToPlanId <String>]: The identifier of the plannerPlan this task was originally placed in.
Read-only.
          [PublishingTeamId <String>]: The identifier of the team that initiated the publication process.
Read-only.
          [PublishingTeamName <String>]: The display name of the team that initiated the publication process.
This display name is for reference only, and might not represent the most up-to-date name of the team.
Read-only.
      [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [ApprovalAttachment <IMicrosoftGraphPlannerBaseApprovalAttachment>]: plannerBaseApprovalAttachment
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Status <String>]: plannerApprovalStatus
        [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
          [(Any) <Object>]: This indicates any property can be added to this object.
        [CompletionRequirements <IMicrosoftGraphPlannerTaskCompletionRequirementDetails>]: plannerTaskCompletionRequirementDetails
          [(Any) <Object>]: This indicates any property can be added to this object.
          [ApprovalRequirement <IMicrosoftGraphPlannerApprovalRequirement>]: plannerApprovalRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [IsApprovalRequired <Boolean?>]: Specifies whether approval is required to complete the plannerTask.
If set to true, the task can only be marked as complete if an approval is created for the task and approved.
          [ChecklistRequirement <IMicrosoftGraphPlannerChecklistRequirement>]: plannerChecklistRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredChecklistItemIds <String[]>]: A collection of required plannerChecklistItems identifiers to complete the plannerTask.
          [FormsRequirement <IMicrosoftGraphPlannerFormsRequirement>]: plannerFormsRequirement
            [(Any) <Object>]: This indicates any property can be added to this object.
            [RequiredForms <String[]>]: Read-only.
A collection of keys from the plannerFormsDictionary that identify the plannerFormReference objects that specify the requirements to complete the plannerTask.
        [Description <String>]: Description of the task.
        [Forms <IMicrosoftGraphPlannerFormsDictionary>]: plannerFormsDictionary
          [(Any) <Object>]: This indicates any property can be added to this object.
        [Notes <IMicrosoftGraphItemBody>]: itemBody
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Content <String>]: The content of the item.
          [ContentType <String>]: bodyType
        [PreviewType <String>]: plannerPreviewType
        [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
          [(Any) <Object>]: This indicates any property can be added to this object.
      [DueDateTime <DateTime?>]: The date and time at which the task is due.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [GoalIds <String[]>]: Read-only.
The IDs of the goals associated with the task.
      [HasChat <Boolean?>]: Read-only.
This value is true if the task has chat messages associated with it.
Otherwise, false.
      [HasDescription <Boolean?>]: Read-only.
This value is true if the details object of the task has a nonempty description.
Otherwise, false.
      [IsArchived <Boolean?>]: Read-only.
If set to true, the task is archived.
An archived task is read-only.
      [IsOnMyDay <Boolean?>]: Indicates whether to show this task in the MyDay view.
If true, it shows the task.
      [IsOnMyDayLastModifiedDate <DateTime?>]: Read-only.
The date on which task is added to or removed from MyDay.
      [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
      [LastModifiedDateTime <DateTime?>]: Read-only.
Date and time at which this is last modified.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Messages <IMicrosoftGraphPlannerTaskChatMessage[]>]: Read-only.
Nullable.
Chat messages associated with the task.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [Content <String>]: The content of the chat message.
Supports plain text and sanitized HTML.
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: The date and time when the message was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
        [DeletedDateTime <DateTime?>]: 
        [EditedDateTime <DateTime?>]: 
        [Mentions <IMicrosoftGraphPlannerTaskChatMention[]>]: The list of mentions in the message.
          [MentionType <String>]: plannerTaskChatMentionType
          [Mentioned <String>]: The ID of the mentioned user.
          [Position <Int32?>]: The zero-based position of the mention in the message content.
        [MessageType <String>]: plannerTaskChatMessageType
        [ParentEntityId <String>]: The ID of the parent plannerTask that this message belongs to.
        [Reactions <IMicrosoftGraphPlannerTaskChatReaction[]>]: The reactions on the message.
          [ReactionEvents <IMicrosoftGraphPlannerTaskChatReactionEvent[]>]: 
            [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
            [CreatedDateTime <DateTime?>]: The date and time when the reaction was added.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
          [ReactionType <String>]: The type of reaction, such as like, heart, or emoji characters.
      [OrderHint <String>]: The hint used to order items of this type in a list view.
For more information, see Using order hints in planner.
      [PercentComplete <Int32?>]: The percentage of task completion.
When set to 100, the task is completed.
      [PlanId <String>]: Plan ID to which the task belongs.
      [PreviewType <String>]: plannerPreviewType
      [Priority <Int32?>]: The priority of the task.
Valid values are between 0 and 10, inclusive.
Larger values indicate lower priority.
For example, 0 has the highest priority and 10 has the lowest priority.
Currently, planner interprets values 0 and 1 as 'urgent', 2 and 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
Currently, planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
      [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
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
      [ReferenceCount <Int32?>]: Number of external references that exist on the task.
      [SpecifiedCompletionRequirements <String>]: plannerTaskCompletionRequirements
      [StartDateTime <DateTime?>]: Date and time at which the task starts.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
      [Title <String>]: Title of the task.
  [Container <IMicrosoftGraphPlannerPlanContainer>]: plannerPlanContainer
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
  [ContentSensitivityLabelAssignment <IMicrosoftGraphContentSensitivityLabelAssignment>]: contentSensitivityLabelAssignment
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AssignmentMethod <String>]: sensitivityLabelAssignmentMethod
    [JustificationText <String>]: The justification text provided when you change the sensitivity label.
Used during label downgrade to document the reason.
Optional.
    [SensitivityLabelId <String>]: The unique identifier of the sensitivity label applied to the content.
This ID corresponds to a label defined in the Microsoft Information Protection policy.
    [TenantId <String>]: The unique identifier of the tenant where the sensitivity label is defined and applied.
  [Contexts <IMicrosoftGraphPlannerPlanContextCollection>]: plannerPlanContextCollection
    [(Any) <Object>]: This indicates any property can be added to this object.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the plan is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [CreationSource <IMicrosoftGraphPlannerPlanCreation>]: plannerPlanCreation
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreationSourceKind <String>]: plannerCreationSourceKind
  [Details <IMicrosoftGraphPlannerPlanDetails>]: plannerPlanDetails
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CategoryDescriptions <IMicrosoftGraphPlannerCategoryDescriptions>]: plannerCategoryDescriptions
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Category1 <String>]: The label associated with Category 1
      [Category10 <String>]: The label associated with Category 10
      [Category11 <String>]: The label associated with Category 11
      [Category12 <String>]: The label associated with Category 12
      [Category13 <String>]: The label associated with Category 13
      [Category14 <String>]: The label associated with Category 14
      [Category15 <String>]: The label associated with Category 15
      [Category16 <String>]: The label associated with Category 16
      [Category17 <String>]: The label associated with Category 17
      [Category18 <String>]: The label associated with Category 18
      [Category19 <String>]: The label associated with Category 19
      [Category2 <String>]: The label associated with Category 2
      [Category20 <String>]: The label associated with Category 20
      [Category21 <String>]: The label associated with Category 21
      [Category22 <String>]: The label associated with Category 22
      [Category23 <String>]: The label associated with Category 23
      [Category24 <String>]: The label associated with Category 24
      [Category25 <String>]: The label associated with Category 25
      [Category3 <String>]: The label associated with Category 3
      [Category4 <String>]: The label associated with Category 4
      [Category5 <String>]: The label associated with Category 5
      [Category6 <String>]: The label associated with Category 6
      [Category7 <String>]: The label associated with Category 7
      [Category8 <String>]: The label associated with Category 8
      [Category9 <String>]: The label associated with Category 9
    [ContextDetails <IMicrosoftGraphPlannerPlanContextDetailsCollection>]: plannerPlanContextDetailsCollection
      [(Any) <Object>]: This indicates any property can be added to this object.
    [SharedWith <IMicrosoftGraphPlannerUserIds>]: plannerUserIds
      [(Any) <Object>]: This indicates any property can be added to this object.
  [Goals <IMicrosoftGraphPlannerGoal[]>]: Collection of goals in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Required.
The display name of the goal.
    [FinishDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to finish.
    [Notes <IMicrosoftGraphItemBody>]: itemBody
    [PlanId <String>]: Required.
The ID of the plan that contains the goal.
    [Priority <Int32?>]: Optional.
The relative priority of the goal.
Valid values range from 0 to 10, inclusive.
The default value is 5.
    [StartDate <DateTime?>]: Nullable.
The date on which the goal is scheduled to start.
    [Status <String>]: plannerGoalStatus
    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The tasks associated with the goal.
This relationship doesn't support direct retrieval or $expand.
To identify the goals associated with a task, read the goalIds property of the plannerTask resource.
  [HistoryItems <IMicrosoftGraphPlannerHistoryItem[]>]: Collection of history items for entities in the plan.
Read-only.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Actor <IMicrosoftGraphIdentitySet>]: identitySet
    [EntityId <String>]: The ID of the entity that was changed.
    [EntityType <String>]: historyEntityType
    [EventType <String>]: historyEventType
    [OccurredDateTime <DateTime?>]: The date and time when the change occurred.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2024, is 2024-01-01T00:00:00Z.
    [PlanId <String>]: The ID of the plan that contains the changed entity.
  [IsArchived <Boolean?>]: Read-only.
If set to true, the plan is archived.
An archived plan is read-only.
  [Owner <String>]: Use the container property instead.
ID of the group that owns the plan.
After it's set, this property can’t be updated.
This property doesn't return a valid group ID if the container of the plan isn't a group.
  [SharedWithContainers <IMicrosoftGraphPlannerSharedWithContainer[]>]: List of containers the plan is shared with.
    [ContainerId <String>]: The identifier of the resource that contains the plan.
Optional.
    [Type <String>]: plannerContainerType
    [Url <String>]: The full canonical URL of the container.
Optional.
    [AccessLevel <String>]: plannerPlanAccessLevel
  [Tasks <IMicrosoftGraphPlannerTask[]>]: Collection of tasks in the plan.
Read-only.
Nullable.
  [Title <String>]: Required.
Title of the plan.

TASKS <IMicrosoftGraphPlannerTask[]>: Read-only.
Nullable.
Returns the plannerTasks assigned to the user.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [ActiveChecklistItemCount <Int32?>]: The number of checklist items with value set to false, representing incomplete items.
  [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
    [(Any) <Object>]: This indicates any property can be added to this object.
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
  [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
      [(Any) <Object>]: This indicates any property can be added to this object.
    [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
  [AssigneePriority <String>]: A hint that is used to order items of this type in a list view.
For more information, see Using order hints in planner.
  [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
    [(Any) <Object>]: This indicates any property can be added to this object.
  [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the same plan as the task.
The value of the bucketId property is 28 characters long and case-sensitive.
Format validation is done on the service.
  [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
  [ChecklistItemCount <Int32?>]: The number of checklist items that are present on the task.
  [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CompletedDateTime <DateTime?>]: Read-only.
The date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [ConversationThreadId <String>]: The thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [CreatedDateTime <DateTime?>]: Read-only.
The date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [CreationSource <IMicrosoftGraphPlannerTaskCreation>]: plannerTaskCreation
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CreationSourceKind <String>]: plannerCreationSourceKind
    [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CreationSourceKind <String>]: plannerCreationSourceKind
      [TeamsPublicationInfo <IMicrosoftGraphPlannerTeamsPublicationInfo>]: plannerTeamsPublicationInfo
      [LastModifiedDateTime <DateTime?>]: The date and time when this task was last modified by the publication process.
Read-only.
      [PublicationId <String>]: The identifier of the publication.
Read-only.
      [PublicationName <String>]: The name of the published task list.
Read-only.
      [PublishedToPlanId <String>]: The identifier of the plannerPlan this task was originally placed in.
Read-only.
      [PublishingTeamId <String>]: The identifier of the team that initiated the publication process.
Read-only.
      [PublishingTeamName <String>]: The display name of the team that initiated the publication process.
This display name is for reference only, and might not represent the most up-to-date name of the team.
Read-only.
  [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ApprovalAttachment <IMicrosoftGraphPlannerBaseApprovalAttachment>]: plannerBaseApprovalAttachment
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Status <String>]: plannerApprovalStatus
    [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
      [(Any) <Object>]: This indicates any property can be added to this object.
    [CompletionRequirements <IMicrosoftGraphPlannerTaskCompletionRequirementDetails>]: plannerTaskCompletionRequirementDetails
      [(Any) <Object>]: This indicates any property can be added to this object.
      [ApprovalRequirement <IMicrosoftGraphPlannerApprovalRequirement>]: plannerApprovalRequirement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [IsApprovalRequired <Boolean?>]: Specifies whether approval is required to complete the plannerTask.
If set to true, the task can only be marked as complete if an approval is created for the task and approved.
      [ChecklistRequirement <IMicrosoftGraphPlannerChecklistRequirement>]: plannerChecklistRequirement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [RequiredChecklistItemIds <String[]>]: A collection of required plannerChecklistItems identifiers to complete the plannerTask.
      [FormsRequirement <IMicrosoftGraphPlannerFormsRequirement>]: plannerFormsRequirement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [RequiredForms <String[]>]: Read-only.
A collection of keys from the plannerFormsDictionary that identify the plannerFormReference objects that specify the requirements to complete the plannerTask.
    [Description <String>]: Description of the task.
    [Forms <IMicrosoftGraphPlannerFormsDictionary>]: plannerFormsDictionary
      [(Any) <Object>]: This indicates any property can be added to this object.
    [Notes <IMicrosoftGraphItemBody>]: itemBody
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Content <String>]: The content of the item.
      [ContentType <String>]: bodyType
    [PreviewType <String>]: plannerPreviewType
    [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
      [(Any) <Object>]: This indicates any property can be added to this object.
  [DueDateTime <DateTime?>]: The date and time at which the task is due.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [GoalIds <String[]>]: Read-only.
The IDs of the goals associated with the task.
  [HasChat <Boolean?>]: Read-only.
This value is true if the task has chat messages associated with it.
Otherwise, false.
  [HasDescription <Boolean?>]: Read-only.
This value is true if the details object of the task has a nonempty description.
Otherwise, false.
  [IsArchived <Boolean?>]: Read-only.
If set to true, the task is archived.
An archived task is read-only.
  [IsOnMyDay <Boolean?>]: Indicates whether to show this task in the MyDay view.
If true, it shows the task.
  [IsOnMyDayLastModifiedDate <DateTime?>]: Read-only.
The date on which task is added to or removed from MyDay.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: Read-only.
Date and time at which this is last modified.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [Messages <IMicrosoftGraphPlannerTaskChatMessage[]>]: Read-only.
Nullable.
Chat messages associated with the task.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Content <String>]: The content of the chat message.
Supports plain text and sanitized HTML.
    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
    [CreatedDateTime <DateTime?>]: The date and time when the message was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
    [DeletedDateTime <DateTime?>]: 
    [EditedDateTime <DateTime?>]: 
    [Mentions <IMicrosoftGraphPlannerTaskChatMention[]>]: The list of mentions in the message.
      [MentionType <String>]: plannerTaskChatMentionType
      [Mentioned <String>]: The ID of the mentioned user.
      [Position <Int32?>]: The zero-based position of the mention in the message content.
    [MessageType <String>]: plannerTaskChatMessageType
    [ParentEntityId <String>]: The ID of the parent plannerTask that this message belongs to.
    [Reactions <IMicrosoftGraphPlannerTaskChatReaction[]>]: The reactions on the message.
      [ReactionEvents <IMicrosoftGraphPlannerTaskChatReactionEvent[]>]: 
        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
        [CreatedDateTime <DateTime?>]: The date and time when the reaction was added.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
      [ReactionType <String>]: The type of reaction, such as like, heart, or emoji characters.
  [OrderHint <String>]: The hint used to order items of this type in a list view.
For more information, see Using order hints in planner.
  [PercentComplete <Int32?>]: The percentage of task completion.
When set to 100, the task is completed.
  [PlanId <String>]: Plan ID to which the task belongs.
  [PreviewType <String>]: plannerPreviewType
  [Priority <Int32?>]: The priority of the task.
Valid values are between 0 and 10, inclusive.
Larger values indicate lower priority.
For example, 0 has the highest priority and 10 has the lowest priority.
Currently, planner interprets values 0 and 1 as 'urgent', 2 and 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
Currently, planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
  [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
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
  [ReferenceCount <Int32?>]: Number of external references that exist on the task.
  [SpecifiedCompletionRequirements <String>]: plannerTaskCompletionRequirements
  [StartDateTime <DateTime?>]: Date and time at which the task starts.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
  [Title <String>]: Title of the task.

TASKSV2 <IMicrosoftGraphTask[]>: Read-only.
Nullable.
The collection of Planner Graph V4 tasks assigned to the user.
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

- [Update-MgBetaUserPlanner](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.planner/update-mgbetauserplanner)






















