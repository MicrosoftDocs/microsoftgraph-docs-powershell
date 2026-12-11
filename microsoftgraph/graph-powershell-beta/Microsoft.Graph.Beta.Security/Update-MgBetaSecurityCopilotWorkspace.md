---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Security-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.security/update-mgbetasecuritycopilotworkspace
Locale: en-US
Module Name: Microsoft.Graph.Beta.Security
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Update-MgBetaSecurityCopilotWorkspace
---

# Update-MgBetaSecurityCopilotWorkspace

## SYNOPSIS

Update the navigation property workspaces in security

## SYNTAX

### UpdateExpanded (Default)

```
Update-MgBetaSecurityCopilotWorkspace -WorkspaceId <string> [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-DisplayName <string>] [-Id <string>]
 [-Plugins <IMicrosoftGraphSecurityCopilotPlugin[]>]
 [-Sessions <IMicrosoftGraphSecurityCopilotSession[]>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Update

```
Update-MgBetaSecurityCopilotWorkspace -WorkspaceId <string>
 -BodyParameter <IMicrosoftGraphSecurityCopilotWorkspace> [-ResponseHeadersVariable <string>]
 [-Break] [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### UpdateViaIdentityExpanded

```
Update-MgBetaSecurityCopilotWorkspace -InputObject <ISecurityIdentity>
 [-ResponseHeadersVariable <string>] [-AdditionalProperties <hashtable>] [-DisplayName <string>]
 [-Id <string>] [-Plugins <IMicrosoftGraphSecurityCopilotPlugin[]>]
 [-Sessions <IMicrosoftGraphSecurityCopilotSession[]>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### UpdateViaIdentity

```
Update-MgBetaSecurityCopilotWorkspace -InputObject <ISecurityIdentity>
 -BodyParameter <IMicrosoftGraphSecurityCopilotWorkspace> [-ResponseHeadersVariable <string>]
 [-Break] [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Update the navigation property workspaces in security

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

### -BodyParameter

workspace
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphSecurityCopilotWorkspace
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

### -DisplayName

Name of the Security Copilot workspace.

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
Type: Microsoft.Graph.Beta.PowerShell.Models.ISecurityIdentity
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

### -Plugins

Represents plugins in Security Copilot.
To construct, see NOTES section for PLUGINS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphSecurityCopilotPlugin[]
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

### -Sessions

Represents sessions in Security Copilot.
To construct, see NOTES section for SESSIONS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphSecurityCopilotSession[]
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

### -WorkspaceId

The unique identifier of workspace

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

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable,
-InformationAction, -InformationVariable, -OutBuffer, -OutVariable, -PipelineVariable,
-ProgressAction, -Verbose, -WarningAction, and -WarningVariable. For more information, see
[about_CommonParameters](https://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphSecurityCopilotWorkspace

{{ Fill in the Description }}

### Microsoft.Graph.Beta.PowerShell.Models.ISecurityIdentity

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphSecurityCopilotWorkspace

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

BODYPARAMETER `<IMicrosoftGraphSecurityCopilotWorkspace>`: workspace
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [DisplayName <String>]: Name of the Security Copilot workspace.
  [Plugins <IMicrosoftGraphSecurityCopilotPlugin[]>]: Represents plugins in Security Copilot.
    [Authorization <IMicrosoftGraphSecurityCopilotPluginAuth>]: pluginAuth
      [(Any) <Object>]: This indicates any property can be added to this object.
      [AuthType <String>]: pluginAuthTypes
    [CatalogScope <String>]: pluginCatalogScope
    [Category <String>]: pluginCategory
    [Description <String>]: Brief description of the plugin.
    [DisplayName <String>]: Display name of the plugin.
  Supports $filter (eq).
    [IsEnabled <Boolean?>]: Displays whether the plugin is enabled for use within the catalogScope.
  Supports $filter (eq).
    [Name <String>]: Represents the name of the plugin.
Primary key.
  Supports $filter (eq, contains).
    [PreviewState <String>]: pluginPreviewStates
    [Settings <IMicrosoftGraphSecurityCopilotPluginSetting[]>]: Settings for the plugin.
      [AcceptableValues <String[]>]: Acceptable values for plugin type
      [DefaultValue <String>]: Default value available for the plugin if not configured
      [Description <String>]: Description of the value requested
      [DisplayType <String>]: pluginSettingDisplayType
      [HintText <String>]: Hint for the plugin
      [IsRequired <Boolean?>]: Setting whether the value is required
      [Label <String>]: Label for the setting
      [Name <String>]: Name of the setting
      [SettingValue <String>]: pluginSettingType
      [Value <String>]: Value
    [SupportedAuthTypes <String>]: pluginAuthTypes
  [Sessions <IMicrosoftGraphSecurityCopilotSession[]>]: Represents sessions in Security Copilot.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: Created time of the session (UTC).
    [DisplayName <String>]: Display name for the session.
    [LastModifiedDateTime <DateTime?>]: Last modified time of the session (UTC).
Updated when displayName changes.
    [Prompts <IMicrosoftGraphSecurityCopilotPrompt[]>]: The collection of prompts in the session.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [Content <String>]: Input content to the prompt.
      [CreatedDateTime <DateTime?>]: Created time.
      [Evaluations <IMicrosoftGraphSecurityCopilotEvaluation[]>]: Collection of evaluations
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [CompletedDateTime <DateTime?>]: Evaluation completion time.
        [CreatedDateTime <DateTime?>]: Evaluation created time.
        [ExecutionCount <Int64?>]: Evaluation execution count.
        [IsCancelled <Boolean?>]: Evaluation cancellation status.
        [LastModifiedDateTime <DateTime?>]: Evaluation modified time.
        [Result <IMicrosoftGraphSecurityCopilotEvaluationResult>]: evaluationResult
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Content <String>]: The final content.
          [PreviewState <String>]: skillPreviewState
          [Type <String>]: evaluationResultType
        [RunStartDateTime <DateTime?>]: Evaluation Run start time.
        [State <String>]: evaluationState
      [LastModifiedDateTime <DateTime?>]: Last modified time.
      [SkillInputDescriptors <IMicrosoftGraphSecurityCopilotSkillInputDescriptor[]>]: Skill Input descriptor.
        [Description <String>]: Unsupported.
        [Name <String>]: Unsupported.
        [Type <IMicrosoftGraphSecurityCopilotSkillTypeDescriptor>]: skillTypeDescriptor
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Name <String>]: Unsupported.
        [DefaultValue <String>]: Unsupported.
        [IsRequired <Boolean?>]: Unsupported.
        [PlaceholderValue <String>]: Unsupported.
      [SkillName <String>]: Skill name.
      [Type <String>]: promptType

INPUTOBJECT `<ISecurityIdentity>`: Identity Parameter
  [ActivityId <String>]: The unique identifier of activity
  [AggregatedEnvironmentKind <String>]: The unique identifier of aggregatedEnvironment
  [AlertId <String>]: The unique identifier of alert
  [AnalyzedEmailId <String>]: The unique identifier of analyzedEmail
  [ArticleId <String>]: The unique identifier of article
  [ArticleIndicatorId <String>]: The unique identifier of articleIndicator
  [AttachmentId <String>]: The unique identifier of attachment
  [AttackSimulationOperationId <String>]: The unique identifier of attackSimulationOperation
  [AuditLogQueryId <String>]: The unique identifier of auditLogQuery
  [AuditLogRecordId <String>]: The unique identifier of auditLogRecord
  [AuthoredNoteId <String>]: The unique identifier of authoredNote
  [AuthorityTemplateId <String>]: The unique identifier of authorityTemplate
  [CaseId <String>]: The unique identifier of case
  [CaseOperationId <String>]: The unique identifier of caseOperation
  [CaseTypeConfigurationId <String>]: The unique identifier of caseTypeConfiguration
  [CategoryTemplateId <String>]: The unique identifier of categoryTemplate
  [CitationTemplateId <String>]: The unique identifier of citationTemplate
  [CloudAppDiscoveryReportId <String>]: The unique identifier of cloudAppDiscoveryReport
  [CloudAppSecurityProfileId <String>]: The unique identifier of cloudAppSecurityProfile
  [ContentFormats <String[]>]: Usage: contentFormats={contentFormats}
  [CustomFieldDefinitionId <String>]: The unique identifier of customFieldDefinition
  [CustomerInsightTenantId <String>]: The unique identifier of customerInsight
  [DataSourceId <String>]: The unique identifier of dataSource
  [DepartmentTemplateId <String>]: The unique identifier of departmentTemplate
  [DetectionRuleId <String>]: The unique identifier of detectionRule
  [DispositionReviewStageNumber <String>]: The unique identifier of dispositionReviewStage
  [DomainSecurityProfileId <String>]: The unique identifier of domainSecurityProfile
  [EdiscoveryCaseId <String>]: The unique identifier of ediscoveryCase
  [EdiscoveryCaseMemberId <String>]: The unique identifier of ediscoveryCaseMember
  [EdiscoveryCustodianId <String>]: The unique identifier of ediscoveryCustodian
  [EdiscoveryFileId <String>]: The unique identifier of ediscoveryFile
  [EdiscoveryHoldPolicyId <String>]: The unique identifier of ediscoveryHoldPolicy
  [EdiscoveryNoncustodialDataSourceId <String>]: The unique identifier of ediscoveryNoncustodialDataSource
  [EdiscoveryReviewSetId <String>]: The unique identifier of ediscoveryReviewSet
  [EdiscoveryReviewSetQueryId <String>]: The unique identifier of ediscoveryReviewSetQuery
  [EdiscoveryReviewTagId <String>]: The unique identifier of ediscoveryReviewTag
  [EdiscoveryReviewTagId1 <String>]: The unique identifier of ediscoveryReviewTag
  [EdiscoverySearchId <String>]: The unique identifier of ediscoverySearch
  [EmailThreatSubmissionId <String>]: The unique identifier of emailThreatSubmission
  [EmailThreatSubmissionPolicyId <String>]: The unique identifier of emailThreatSubmissionPolicy
  [EndUserNotificationDetailId <String>]: The unique identifier of endUserNotificationDetail
  [EndUserNotificationId <String>]: The unique identifier of endUserNotification
  [EnvironmentId <String>]: The unique identifier of environment
  [EvaluationId <String>]: The unique identifier of evaluation
  [FilePlanReferenceTemplateId <String>]: The unique identifier of filePlanReferenceTemplate
  [FileSecurityProfileId <String>]: The unique identifier of fileSecurityProfile
  [FileThreatSubmissionId <String>]: The unique identifier of fileThreatSubmission
  [HealthIssueId <String>]: The unique identifier of healthIssue
  [HostComponentId <String>]: The unique identifier of hostComponent
  [HostCookieId <String>]: The unique identifier of hostCookie
  [HostId <String>]: The unique identifier of host
  [HostPairId <String>]: The unique identifier of hostPair
  [HostPortId <String>]: The unique identifier of hostPort
  [HostSecurityProfileId <String>]: The unique identifier of hostSecurityProfile
  [HostSslCertificateId <String>]: The unique identifier of hostSslCertificate
  [HostTrackerId <String>]: The unique identifier of hostTracker
  [IPSecurityProfileId <String>]: The unique identifier of ipSecurityProfile
  [IdentityAccountsId <String>]: The unique identifier of identityAccounts
  [IncidentId <String>]: The unique identifier of incident
  [IncidentTaskId <String>]: The unique identifier of incidentTask
  [IntelligenceProfileId <String>]: The unique identifier of intelligenceProfile
  [IntelligenceProfileIndicatorId <String>]: The unique identifier of intelligenceProfileIndicator
  [LabelIds <String[]>]: Usage: labelIds={labelIds}
  [LandingPageDetailId <String>]: The unique identifier of landingPageDetail
  [LandingPageId <String>]: The unique identifier of landingPage
  [Locale <String>]: Usage: locale='{locale}'
  [LoginPageId <String>]: The unique identifier of loginPage
  [PartnerSecurityAlertId <String>]: The unique identifier of partnerSecurityAlert
  [PassiveDnsRecordId <String>]: The unique identifier of passiveDnsRecord
  [PayloadId <String>]: The unique identifier of payload
  [PluginName <String>]: The unique identifier of plugin
  [PolicyFileId <String>]: The unique identifier of policyFile
  [PromptId <String>]: The unique identifier of prompt
  [ProviderTenantSettingId <String>]: The unique identifier of providerTenantSetting
  [Query <String>]: Usage: query='{query}'
  [RelationId <String>]: The unique identifier of relation
  [RetentionEventId <String>]: The unique identifier of retentionEvent
  [RetentionEventTypeId <String>]: The unique identifier of retentionEventType
  [RetentionLabelId <String>]: The unique identifier of retentionLabel
  [SecureScoreControlProfileId <String>]: The unique identifier of secureScoreControlProfile
  [SecureScoreId <String>]: The unique identifier of secureScore
  [SecurityActionId <String>]: The unique identifier of securityAction
  [SecurityRequirementId <String>]: The unique identifier of securityRequirement
  [SecurityScoreHistoryId <String>]: The unique identifier of securityScoreHistory
  [SensitivityLabelId <String>]: The unique identifier of sensitivityLabel
  [SensitivityLabelId1 <String>]: The unique identifier of sensitivityLabel
  [SensorCandidateId <String>]: The unique identifier of sensorCandidate
  [SensorId <String>]: The unique identifier of sensor
  [SensorMigrationId <String>]: The unique identifier of sensorMigration
  [SessionId <String>]: The unique identifier of session
  [SimulationAutomationId <String>]: The unique identifier of simulationAutomation
  [SimulationAutomationRunId <String>]: The unique identifier of simulationAutomationRun
  [SimulationId <String>]: The unique identifier of simulation
  [SiteSourceId <String>]: The unique identifier of siteSource
  [SslCertificateId <String>]: The unique identifier of sslCertificate
  [StatusDefinitionId <String>]: The unique identifier of statusDefinition
  [SubcategoryTemplateId <String>]: The unique identifier of subcategoryTemplate
  [SubdomainId <String>]: The unique identifier of subdomain
  [SubjectRightsRequestId <String>]: The unique identifier of subjectRightsRequest
  [TaskId <String>]: The unique identifier of task
  [TiIndicatorId <String>]: The unique identifier of tiIndicator
  [TrainingCampaignId <String>]: The unique identifier of trainingCampaign
  [TrainingId <String>]: The unique identifier of training
  [TrainingLanguageDetailId <String>]: The unique identifier of trainingLanguageDetail
  [UnifiedGroupSourceId <String>]: The unique identifier of unifiedGroupSource
  [UrlThreatSubmissionId <String>]: The unique identifier of urlThreatSubmission
  [UserId <String>]: The unique identifier of user
  [UserPrincipalName <String>]: Alternate key of user
  [UserSecurityProfileId <String>]: The unique identifier of userSecurityProfile
  [UserSourceId <String>]: The unique identifier of userSource
  [VulnerabilityComponentId <String>]: The unique identifier of vulnerabilityComponent
  [VulnerabilityId <String>]: The unique identifier of vulnerability
  [WhoisHistoryRecordId <String>]: The unique identifier of whoisHistoryRecord
  [WhoisRecordId <String>]: The unique identifier of whoisRecord
  [WorkbookId <String>]: The unique identifier of workbook
  [WorkspaceId <String>]: The unique identifier of workspace
  [ZoneId <String>]: The unique identifier of zone

PLUGINS <IMicrosoftGraphSecurityCopilotPlugin[]>: Represents plugins in Security Copilot.
  [Authorization <IMicrosoftGraphSecurityCopilotPluginAuth>]: pluginAuth
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AuthType <String>]: pluginAuthTypes
  [CatalogScope <String>]: pluginCatalogScope
  [Category <String>]: pluginCategory
  [Description <String>]: Brief description of the plugin.
  [DisplayName <String>]: Display name of the plugin.
  Supports $filter (eq).
  [IsEnabled <Boolean?>]: Displays whether the plugin is enabled for use within the catalogScope.
  Supports $filter (eq).
  [Name <String>]: Represents the name of the plugin.
Primary key.
  Supports $filter (eq, contains).
  [PreviewState <String>]: pluginPreviewStates
  [Settings <IMicrosoftGraphSecurityCopilotPluginSetting[]>]: Settings for the plugin.
    [AcceptableValues <String[]>]: Acceptable values for plugin type
    [DefaultValue <String>]: Default value available for the plugin if not configured
    [Description <String>]: Description of the value requested
    [DisplayType <String>]: pluginSettingDisplayType
    [HintText <String>]: Hint for the plugin
    [IsRequired <Boolean?>]: Setting whether the value is required
    [Label <String>]: Label for the setting
    [Name <String>]: Name of the setting
    [SettingValue <String>]: pluginSettingType
    [Value <String>]: Value
  [SupportedAuthTypes <String>]: pluginAuthTypes

SESSIONS <IMicrosoftGraphSecurityCopilotSession[]>: Represents sessions in Security Copilot.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CreatedDateTime <DateTime?>]: Created time of the session (UTC).
  [DisplayName <String>]: Display name for the session.
  [LastModifiedDateTime <DateTime?>]: Last modified time of the session (UTC).
Updated when displayName changes.
  [Prompts <IMicrosoftGraphSecurityCopilotPrompt[]>]: The collection of prompts in the session.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Content <String>]: Input content to the prompt.
    [CreatedDateTime <DateTime?>]: Created time.
    [Evaluations <IMicrosoftGraphSecurityCopilotEvaluation[]>]: Collection of evaluations
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CompletedDateTime <DateTime?>]: Evaluation completion time.
      [CreatedDateTime <DateTime?>]: Evaluation created time.
      [ExecutionCount <Int64?>]: Evaluation execution count.
      [IsCancelled <Boolean?>]: Evaluation cancellation status.
      [LastModifiedDateTime <DateTime?>]: Evaluation modified time.
      [Result <IMicrosoftGraphSecurityCopilotEvaluationResult>]: evaluationResult
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Content <String>]: The final content.
        [PreviewState <String>]: skillPreviewState
        [Type <String>]: evaluationResultType
      [RunStartDateTime <DateTime?>]: Evaluation Run start time.
      [State <String>]: evaluationState
    [LastModifiedDateTime <DateTime?>]: Last modified time.
    [SkillInputDescriptors <IMicrosoftGraphSecurityCopilotSkillInputDescriptor[]>]: Skill Input descriptor.
      [Description <String>]: Unsupported.
      [Name <String>]: Unsupported.
      [Type <IMicrosoftGraphSecurityCopilotSkillTypeDescriptor>]: skillTypeDescriptor
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Name <String>]: Unsupported.
      [DefaultValue <String>]: Unsupported.
      [IsRequired <Boolean?>]: Unsupported.
      [PlaceholderValue <String>]: Unsupported.
    [SkillName <String>]: Skill name.
    [Type <String>]: promptType


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.security/update-mgbetasecuritycopilotworkspace)






















