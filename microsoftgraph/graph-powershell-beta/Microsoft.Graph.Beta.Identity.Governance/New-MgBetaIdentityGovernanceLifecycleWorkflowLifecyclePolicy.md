---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Identity.Governance-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.governance/new-mgbetaidentitygovernancelifecycleworkflowlifecyclepolicy
Locale: en-US
Module Name: Microsoft.Graph.Beta.Identity.Governance
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: New-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy
---

# New-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy

## SYNOPSIS

Create a new lifecyclePolicy object in the lifecycle workflows container.
A policy is created for a specific subject type and takes effect according to its priority order.

## SYNTAX

### CreateExpanded (Default)

```
New-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-CreatedBy <IMicrosoftGraphDirectoryObject>]
 [-CreatedDateTime <datetime>] [-Description <string>] [-DisplayName <string>]
 [-EnforcementAction <hashtable>] [-GracePeriodInDays <int>] [-Id <string>] [-IsEnabled]
 [-LastModifiedBy <IMicrosoftGraphDirectoryObject>] [-LastModifiedDateTime <datetime>]
 [-NotificationSchedule <IMicrosoftGraphIdentityGovernanceLifecyclePolicyNotificationSettings>]
 [-PolicySource <string>] [-Report <IMicrosoftGraphIdentityGovernanceLifecyclePolicyReport>]
 [-Rules <IMicrosoftGraphIdentityGovernanceLifecyclePolicyRule[]>] [-Scope <hashtable>]
 [-VersionNumber <int>] [-Versions <IMicrosoftGraphIdentityGovernanceLifecyclePolicy[]>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Create

```
New-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy
 -BodyParameter <IMicrosoftGraphIdentityGovernanceLifecyclePolicy>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Create a new lifecyclePolicy object in the lifecycle workflows container.
A policy is created for a specific subject type and takes effect according to its priority order.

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
- Name: CreateExpanded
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

lifecyclePolicy
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentityGovernanceLifecyclePolicy
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: Create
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

### -CreatedBy

directoryObject
To construct, see NOTES section for CREATEDBY properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDirectoryObject
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -CreatedDateTime

The date and time when the policy was created.

```yaml
Type: System.DateTime
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Description

The description of the policy.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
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

The display name of the policy.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -EnforcementAction

lifecyclePolicyEnforcementAction

```yaml
Type: System.Collections.Hashtable
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -GracePeriodInDays

The number of days after an identity becomes non-compliant before the enforcement action is applied.

```yaml
Type: System.Int32
DefaultValue: 0
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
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
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -IsEnabled

Indicates whether the policy is enabled and actively evaluated.

```yaml
Type: System.Management.Automation.SwitchParameter
DefaultValue: False
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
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

directoryObject
To construct, see NOTES section for LASTMODIFIEDBY properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDirectoryObject
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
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

The date and time when the policy was last modified.

```yaml
Type: System.DateTime
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -NotificationSchedule

lifecyclePolicyNotificationSettings
To construct, see NOTES section for NOTIFICATIONSCHEDULE properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentityGovernanceLifecyclePolicyNotificationSettings
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -PolicySource

lifecyclePolicySource

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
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

### -Report

lifecyclePolicyReport
To construct, see NOTES section for REPORT properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentityGovernanceLifecyclePolicyReport
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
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

### -Rules

The collection of inline compliance rules evaluated for the policy.
Rules are combined with AND logic.
A maximum of 10 rules are allowed per policy.
To construct, see NOTES section for RULES properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentityGovernanceLifecyclePolicyRule[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Scope

subjectSet

```yaml
Type: System.Collections.Hashtable
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -VersionNumber

The version number of the policy, which increments each time the policy is updated.

```yaml
Type: System.Int32
DefaultValue: 0
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Versions

The collection of previous versions of the policy.
To construct, see NOTES section for VERSIONS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentityGovernanceLifecyclePolicy[]
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: CreateExpanded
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

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentityGovernanceLifecyclePolicy

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphIdentityGovernanceLifecyclePolicy

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

BODYPARAMETER `<IMicrosoftGraphIdentityGovernanceLifecyclePolicy>`: lifecyclePolicy
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CreatedBy <IMicrosoftGraphDirectoryObject>]: directoryObject
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
  [CreatedDateTime <DateTime?>]: The date and time when the policy was created.
  [Description <String>]: The description of the policy.
  [DisplayName <String>]: The display name of the policy.
  [EnforcementAction <IMicrosoftGraphIdentityGovernanceLifecyclePolicyEnforcementAction>]: lifecyclePolicyEnforcementAction
    [(Any) <Object>]: This indicates any property can be added to this object.
  [GracePeriodInDays <Int32?>]: The number of days after an identity becomes non-compliant before the enforcement action is applied.
  [IsEnabled <Boolean?>]: Indicates whether the policy is enabled and actively evaluated.
  [LastModifiedBy <IMicrosoftGraphDirectoryObject>]: directoryObject
  [LastModifiedDateTime <DateTime?>]: The date and time when the policy was last modified.
  [NotificationSchedule <IMicrosoftGraphIdentityGovernanceLifecyclePolicyNotificationSettings>]: lifecyclePolicyNotificationSettings
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AdditionalFallbackRecipients <String[]>]: The email addresses used when no targeted notification recipient has a valid email address.
These addresses aren't copied on every notification or used alongside a valid targeted recipient.
    [OffsetsAfterNonComplianceInDays <Int32[]>]: The offsets, in days after an identity becomes non-compliant, at which notifications are sent.
  [PolicySource <String>]: lifecyclePolicySource
  [Report <IMicrosoftGraphIdentityGovernanceLifecyclePolicyReport>]: lifecyclePolicyReport
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [PolicyVersion <Int32?>]: The version of the lifecycle policy represented by the report.
    [ScopeProcessing <IMicrosoftGraphIdentityGovernanceLifecyclePolicyScopeProcessing>]: lifecyclePolicyScopeProcessing
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CurrentStartedDateTime <DateTime?>]: The date and time when the current scope-processing operation started.
      [CurrentStatus <String>]: lifecyclePolicyScopeProcessingStatus
      [LastSuccessfulProcessingDateTime <DateTime?>]: The date and time when scope processing last completed successfully.
      [LatestAttempt <IMicrosoftGraphIdentityGovernanceLifecyclePolicyScopeProcessingAttempt>]: lifecyclePolicyScopeProcessingAttempt
        [(Any) <Object>]: This indicates any property can be added to this object.
        [CompletedDateTime <DateTime?>]: The date and time when the attempt completed.
        [Error <IMicrosoftGraphPublicError>]: publicError
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Code <String>]: Represents the error code.
          [Details <IMicrosoftGraphPublicErrorDetail[]>]: Details of the error.
            [Code <String>]: The error code.
            [Message <String>]: The error message.
            [Target <String>]: The target of the error.
          [InnerError <IMicrosoftGraphPublicInnerError>]: publicInnerError
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Code <String>]: The error code.
            [Details <IMicrosoftGraphPublicErrorDetail[]>]: A collection of error details.
            [Message <String>]: The error message.
            [Target <String>]: The target of the error.
          [Message <String>]: A non-localized message for the developer.
          [Target <String>]: The target of the error.
        [StartedDateTime <DateTime?>]: The date and time when the attempt started.
        [Status <String>]: lifecyclePolicyScopeProcessingAttemptStatus
    [Subjects <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectReport[]>]: The processing results for subjects included in the report.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [Compliance <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectCompliance>]: lifecyclePolicySubjectCompliance
        [(Any) <Object>]: This indicates any property can be added to this object.
        [EvaluatedDateTime <DateTime?>]: The date and time when the subject's compliance was evaluated.
        [Status <String>]: lifecyclePolicyComplianceStatus
      [EffectivePolicy <IMicrosoftGraphIdentityGovernanceLifecyclePolicyReference>]: lifecyclePolicyReference
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier of the referenced lifecycle policy.
        [Version <Int32?>]: The version of the referenced lifecycle policy.
      [Enforcement <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectEnforcement>]: lifecyclePolicySubjectEnforcement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [IsLocked <Boolean?>]: Indicates whether enforcement is locked.
        [IsTerminal <Boolean?>]: Indicates whether enforcement reached a terminal state.
        [LastAction <String>]: lifecyclePolicyEnforcementActionState
        [LastActionDateTime <DateTime?>]: The date and time when the last enforcement action completed.
        [NextAction <String>]: lifecyclePolicyNextEnforcementAction
        [NextActionDateTime <DateTime?>]: The date and time when the next enforcement action is scheduled.
        [Status <String>]: lifecyclePolicyEnforcementStatus
      [Relationship <String>]: lifecyclePolicyRelationship
      [Subject <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectReference>]: lifecyclePolicySubjectReference
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier of the subject.
    [SubjectsInScopeCount <Int32?>]: The number of subjects currently in scope for the policy.
  [Rules <IMicrosoftGraphIdentityGovernanceLifecyclePolicyRule[]>]: The collection of inline compliance rules evaluated for the policy.
Rules are combined with AND logic.
A maximum of 10 rules are allowed per policy.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [IsEnabled <Boolean?>]: Indicates whether the rule is enabled and evaluated as part of its policy.
  [Scope <IMicrosoftGraphSubjectSet>]: subjectSet
    [(Any) <Object>]: This indicates any property can be added to this object.
  [VersionNumber <Int32?>]: The version number of the policy, which increments each time the policy is updated.
  [Versions <IMicrosoftGraphIdentityGovernanceLifecyclePolicy[]>]: The collection of previous versions of the policy.

CREATEDBY `<IMicrosoftGraphDirectoryObject>`: directoryObject
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.

LASTMODIFIEDBY `<IMicrosoftGraphDirectoryObject>`: directoryObject
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.

NOTIFICATIONSCHEDULE `<IMicrosoftGraphIdentityGovernanceLifecyclePolicyNotificationSettings>`: lifecyclePolicyNotificationSettings
  [(Any) <Object>]: This indicates any property can be added to this object.
  [AdditionalFallbackRecipients <String[]>]: The email addresses used when no targeted notification recipient has a valid email address.
These addresses aren't copied on every notification or used alongside a valid targeted recipient.
  [OffsetsAfterNonComplianceInDays <Int32[]>]: The offsets, in days after an identity becomes non-compliant, at which notifications are sent.

REPORT `<IMicrosoftGraphIdentityGovernanceLifecyclePolicyReport>`: lifecyclePolicyReport
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [PolicyVersion <Int32?>]: The version of the lifecycle policy represented by the report.
  [ScopeProcessing <IMicrosoftGraphIdentityGovernanceLifecyclePolicyScopeProcessing>]: lifecyclePolicyScopeProcessing
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CurrentStartedDateTime <DateTime?>]: The date and time when the current scope-processing operation started.
    [CurrentStatus <String>]: lifecyclePolicyScopeProcessingStatus
    [LastSuccessfulProcessingDateTime <DateTime?>]: The date and time when scope processing last completed successfully.
    [LatestAttempt <IMicrosoftGraphIdentityGovernanceLifecyclePolicyScopeProcessingAttempt>]: lifecyclePolicyScopeProcessingAttempt
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CompletedDateTime <DateTime?>]: The date and time when the attempt completed.
      [Error <IMicrosoftGraphPublicError>]: publicError
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Code <String>]: Represents the error code.
        [Details <IMicrosoftGraphPublicErrorDetail[]>]: Details of the error.
          [Code <String>]: The error code.
          [Message <String>]: The error message.
          [Target <String>]: The target of the error.
        [InnerError <IMicrosoftGraphPublicInnerError>]: publicInnerError
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Code <String>]: The error code.
          [Details <IMicrosoftGraphPublicErrorDetail[]>]: A collection of error details.
          [Message <String>]: The error message.
          [Target <String>]: The target of the error.
        [Message <String>]: A non-localized message for the developer.
        [Target <String>]: The target of the error.
      [StartedDateTime <DateTime?>]: The date and time when the attempt started.
      [Status <String>]: lifecyclePolicyScopeProcessingAttemptStatus
  [Subjects <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectReport[]>]: The processing results for subjects included in the report.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Compliance <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectCompliance>]: lifecyclePolicySubjectCompliance
      [(Any) <Object>]: This indicates any property can be added to this object.
      [EvaluatedDateTime <DateTime?>]: The date and time when the subject's compliance was evaluated.
      [Status <String>]: lifecyclePolicyComplianceStatus
    [EffectivePolicy <IMicrosoftGraphIdentityGovernanceLifecyclePolicyReference>]: lifecyclePolicyReference
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Id <String>]: The unique identifier of the referenced lifecycle policy.
      [Version <Int32?>]: The version of the referenced lifecycle policy.
    [Enforcement <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectEnforcement>]: lifecyclePolicySubjectEnforcement
      [(Any) <Object>]: This indicates any property can be added to this object.
      [IsLocked <Boolean?>]: Indicates whether enforcement is locked.
      [IsTerminal <Boolean?>]: Indicates whether enforcement reached a terminal state.
      [LastAction <String>]: lifecyclePolicyEnforcementActionState
      [LastActionDateTime <DateTime?>]: The date and time when the last enforcement action completed.
      [NextAction <String>]: lifecyclePolicyNextEnforcementAction
      [NextActionDateTime <DateTime?>]: The date and time when the next enforcement action is scheduled.
      [Status <String>]: lifecyclePolicyEnforcementStatus
    [Relationship <String>]: lifecyclePolicyRelationship
    [Subject <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectReference>]: lifecyclePolicySubjectReference
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Id <String>]: The unique identifier of the subject.
  [SubjectsInScopeCount <Int32?>]: The number of subjects currently in scope for the policy.

RULES <IMicrosoftGraphIdentityGovernanceLifecyclePolicyRule[]>: The collection of inline compliance rules evaluated for the policy.
Rules are combined with AND logic.
A maximum of 10 rules are allowed per policy.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [IsEnabled <Boolean?>]: Indicates whether the rule is enabled and evaluated as part of its policy.

VERSIONS <IMicrosoftGraphIdentityGovernanceLifecyclePolicy[]>: The collection of previous versions of the policy.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CreatedBy <IMicrosoftGraphDirectoryObject>]: directoryObject
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
  [CreatedDateTime <DateTime?>]: The date and time when the policy was created.
  [Description <String>]: The description of the policy.
  [DisplayName <String>]: The display name of the policy.
  [EnforcementAction <IMicrosoftGraphIdentityGovernanceLifecyclePolicyEnforcementAction>]: lifecyclePolicyEnforcementAction
    [(Any) <Object>]: This indicates any property can be added to this object.
  [GracePeriodInDays <Int32?>]: The number of days after an identity becomes non-compliant before the enforcement action is applied.
  [IsEnabled <Boolean?>]: Indicates whether the policy is enabled and actively evaluated.
  [LastModifiedBy <IMicrosoftGraphDirectoryObject>]: directoryObject
  [LastModifiedDateTime <DateTime?>]: The date and time when the policy was last modified.
  [NotificationSchedule <IMicrosoftGraphIdentityGovernanceLifecyclePolicyNotificationSettings>]: lifecyclePolicyNotificationSettings
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AdditionalFallbackRecipients <String[]>]: The email addresses used when no targeted notification recipient has a valid email address.
These addresses aren't copied on every notification or used alongside a valid targeted recipient.
    [OffsetsAfterNonComplianceInDays <Int32[]>]: The offsets, in days after an identity becomes non-compliant, at which notifications are sent.
  [PolicySource <String>]: lifecyclePolicySource
  [Report <IMicrosoftGraphIdentityGovernanceLifecyclePolicyReport>]: lifecyclePolicyReport
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [PolicyVersion <Int32?>]: The version of the lifecycle policy represented by the report.
    [ScopeProcessing <IMicrosoftGraphIdentityGovernanceLifecyclePolicyScopeProcessing>]: lifecyclePolicyScopeProcessing
      [(Any) <Object>]: This indicates any property can be added to this object.
      [CurrentStartedDateTime <DateTime?>]: The date and time when the current scope-processing operation started.
      [CurrentStatus <String>]: lifecyclePolicyScopeProcessingStatus
      [LastSuccessfulProcessingDateTime <DateTime?>]: The date and time when scope processing last completed successfully.
      [LatestAttempt <IMicrosoftGraphIdentityGovernanceLifecyclePolicyScopeProcessingAttempt>]: lifecyclePolicyScopeProcessingAttempt
        [(Any) <Object>]: This indicates any property can be added to this object.
        [CompletedDateTime <DateTime?>]: The date and time when the attempt completed.
        [Error <IMicrosoftGraphPublicError>]: publicError
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Code <String>]: Represents the error code.
          [Details <IMicrosoftGraphPublicErrorDetail[]>]: Details of the error.
            [Code <String>]: The error code.
            [Message <String>]: The error message.
            [Target <String>]: The target of the error.
          [InnerError <IMicrosoftGraphPublicInnerError>]: publicInnerError
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Code <String>]: The error code.
            [Details <IMicrosoftGraphPublicErrorDetail[]>]: A collection of error details.
            [Message <String>]: The error message.
            [Target <String>]: The target of the error.
          [Message <String>]: A non-localized message for the developer.
          [Target <String>]: The target of the error.
        [StartedDateTime <DateTime?>]: The date and time when the attempt started.
        [Status <String>]: lifecyclePolicyScopeProcessingAttemptStatus
    [Subjects <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectReport[]>]: The processing results for subjects included in the report.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [Compliance <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectCompliance>]: lifecyclePolicySubjectCompliance
        [(Any) <Object>]: This indicates any property can be added to this object.
        [EvaluatedDateTime <DateTime?>]: The date and time when the subject's compliance was evaluated.
        [Status <String>]: lifecyclePolicyComplianceStatus
      [EffectivePolicy <IMicrosoftGraphIdentityGovernanceLifecyclePolicyReference>]: lifecyclePolicyReference
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier of the referenced lifecycle policy.
        [Version <Int32?>]: The version of the referenced lifecycle policy.
      [Enforcement <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectEnforcement>]: lifecyclePolicySubjectEnforcement
        [(Any) <Object>]: This indicates any property can be added to this object.
        [IsLocked <Boolean?>]: Indicates whether enforcement is locked.
        [IsTerminal <Boolean?>]: Indicates whether enforcement reached a terminal state.
        [LastAction <String>]: lifecyclePolicyEnforcementActionState
        [LastActionDateTime <DateTime?>]: The date and time when the last enforcement action completed.
        [NextAction <String>]: lifecyclePolicyNextEnforcementAction
        [NextActionDateTime <DateTime?>]: The date and time when the next enforcement action is scheduled.
        [Status <String>]: lifecyclePolicyEnforcementStatus
      [Relationship <String>]: lifecyclePolicyRelationship
      [Subject <IMicrosoftGraphIdentityGovernanceLifecyclePolicySubjectReference>]: lifecyclePolicySubjectReference
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Id <String>]: The unique identifier of the subject.
    [SubjectsInScopeCount <Int32?>]: The number of subjects currently in scope for the policy.
  [Rules <IMicrosoftGraphIdentityGovernanceLifecyclePolicyRule[]>]: The collection of inline compliance rules evaluated for the policy.
Rules are combined with AND logic.
A maximum of 10 rules are allowed per policy.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [IsEnabled <Boolean?>]: Indicates whether the rule is enabled and evaluated as part of its policy.
  [Scope <IMicrosoftGraphSubjectSet>]: subjectSet
    [(Any) <Object>]: This indicates any property can be added to this object.
  [VersionNumber <Int32?>]: The version number of the policy, which increments each time the policy is updated.
  [Versions <IMicrosoftGraphIdentityGovernanceLifecyclePolicy[]>]: The collection of previous versions of the policy.


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.governance/new-mgbetaidentitygovernancelifecycleworkflowlifecyclepolicy)
- [](https://learn.microsoft.com/graph/api/identitygovernance-lifecycleworkflowscontainer-post-lifecyclepolicies?view=graph-rest-beta)






















