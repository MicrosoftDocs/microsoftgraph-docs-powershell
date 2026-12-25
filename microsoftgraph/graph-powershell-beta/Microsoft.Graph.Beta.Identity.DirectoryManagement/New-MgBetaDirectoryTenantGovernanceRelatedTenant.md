---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Identity.DirectoryManagement-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.directorymanagement/new-mgbetadirectorytenantgovernancerelatedtenant
Locale: en-US
Module Name: Microsoft.Graph.Beta.Identity.DirectoryManagement
ms.date: 12/25/2026
PlatyPS schema version: 2024-05-01
title: New-MgBetaDirectoryTenantGovernanceRelatedTenant
---

# New-MgBetaDirectoryTenantGovernanceRelatedTenant

## SYNOPSIS

Create new navigation property to relatedTenants for directory

> [!NOTE]
> To view the v1.0 release of this cmdlet, view [New-MgDirectoryTenantGovernanceRelatedTenant](/powershell/module/Microsoft.Graph.Identity.DirectoryManagement/New-MgDirectoryTenantGovernanceRelatedTenant?view=graph-powershell-1.0)

## SYNTAX

### CreateExpanded (Default)

```
New-MgBetaDirectoryTenantGovernanceRelatedTenant [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>]
 [-AppB2BSignInActivityMetrics <IMicrosoftGraphB2BSignInActivityMetrics>]
 [-B2BRegistrationMetrics <IMicrosoftGraphB2BRegistrationMetrics>]
 [-B2BSignInActivityMetrics <IMicrosoftGraphB2BSignInActivityMetrics>]
 [-BillingMetrics <IMicrosoftGraphBillingMetrics>] [-CreatedDateTime <datetime>] [-Id <string>]
 [-MultiTenantApplicationMetrics <IMicrosoftGraphMultiTenantApplicationMetrics>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Create

```
New-MgBetaDirectoryTenantGovernanceRelatedTenant -BodyParameter <IMicrosoftGraphRelatedTenant>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Create new navigation property to relatedTenants for directory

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

### -AppB2BSignInActivityMetrics

b2BSignInActivityMetrics
To construct, see NOTES section for APPB2BSIGNINACTIVITYMETRICS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphB2BSignInActivityMetrics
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

### -B2BRegistrationMetrics

b2bRegistrationMetrics
To construct, see NOTES section for B2BREGISTRATIONMETRICS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphB2BRegistrationMetrics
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

### -B2BSignInActivityMetrics

b2BSignInActivityMetrics
To construct, see NOTES section for B2BSIGNINACTIVITYMETRICS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphB2BSignInActivityMetrics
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

### -BillingMetrics

billingMetrics
To construct, see NOTES section for BILLINGMETRICS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphBillingMetrics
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

relatedTenant
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphRelatedTenant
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

### -CreatedDateTime

The date and time when the related tenant was discovered.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.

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

### -MultiTenantApplicationMetrics

multiTenantApplicationMetrics
To construct, see NOTES section for MULTITENANTAPPLICATIONMETRICS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphMultiTenantApplicationMetrics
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

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphRelatedTenant

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphRelatedTenant

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

APPB2BSIGNINACTIVITYMETRICS `<IMicrosoftGraphB2BSignInActivityMetrics>`: b2BSignInActivityMetrics
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Initial <IMicrosoftGraphB2BSignInActivityMetricsInitial>]: b2BSignInActivityMetricsInitial
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by inbound users in the last month.
    [InboundMonthlyTotalUsers <Decimal?>]: The total number of unique inbound users with sign-in activity in the last month.
    [OutboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by outbound users in the last month.
    [OutboundMonthlyTotalUsers <Decimal?>]: The total number of unique outbound users with sign-in activity in the last month.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: Timestamp that represents when the time B2B sign-in activity content was initially aggregated for the related tenant.
  [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating sign-in user and application counts.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=b2BSignInActivityMetrics($expand=investigationHints).
    [ActionUrl <IMicrosoftGraphInvestigationActionUrl>]: investigationActionUrl
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: A machine-readable directive that describes how a client should run the step, in the form metricPath§operation§input§output (for example, b2BRegistrationMetrics.recent.inboundTotalUsers§single§§$verifiedDomains).
Clients use this value to chain steps together and to interpret the output of the associated url.
      [Url <String>]: A Microsoft Graph or Azure Resource Manager (ARM) URL template that the client invokes to retrieve the drill-in data for the step.
The template can include placeholders such as {@id}, {startDate}, {endDate}, or {sourceDomain} that the client resolves from the related tenant, the caller context, or the output of earlier steps.
This value can be empty for steps that only transform data returned by a previous step.
    [StepNumber <String>]: The one-based order, as a string, in which the step should be evaluated by a client.
Steps are intended to be run in ascending stepNumber order because later steps can depend on the output of earlier steps.
This value is the key of the resource.
    [Text <String>]: Human-readable guidance that explains what the step does and why it's useful for investigating the related metric.
  [Recent <IMicrosoftGraphB2BSignInActivityMetricsRecent>]: b2BSignInActivityMetricsRecent
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by inbound users in the last month.
    [InboundMonthlyTotalUsers <Decimal?>]: The total number of unique inbound users with sign-in activity in the last month.
    [OutboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by outbound users in the last month.
    [OutboundMonthlyTotalUsers <Decimal?>]: The total number of unique outbound users with sign-in activity in the last month.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [UpdateDateTime <DateTime?>]: Timestamp that represents the most recent time B2B registration data was aggregated and have sufficiently changed for the related tenant.

B2BREGISTRATIONMETRICS `<IMicrosoftGraphB2BRegistrationMetrics>`: b2bRegistrationMetrics
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Initial <IMicrosoftGraphB2BRegistrationMetricsInitial>]: b2BRegistrationMetricsInitial
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundTotalUsers <Decimal?>]: The total number of inbound B2B guest users registered.
    [OutboundTotalUsers <Decimal?>]: The total number of outbound B2B users from this tenant registered in other tenants.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: Timestamp that represents the date time that B2B registration data was initially aggregated.
  [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating B2B registration metrics.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=b2BRegistrationMetrics($expand=investigationHints).
    [ActionUrl <IMicrosoftGraphInvestigationActionUrl>]: investigationActionUrl
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: A machine-readable directive that describes how a client should run the step, in the form metricPath§operation§input§output (for example, b2BRegistrationMetrics.recent.inboundTotalUsers§single§§$verifiedDomains).
Clients use this value to chain steps together and to interpret the output of the associated url.
      [Url <String>]: A Microsoft Graph or Azure Resource Manager (ARM) URL template that the client invokes to retrieve the drill-in data for the step.
The template can include placeholders such as {@id}, {startDate}, {endDate}, or {sourceDomain} that the client resolves from the related tenant, the caller context, or the output of earlier steps.
This value can be empty for steps that only transform data returned by a previous step.
    [StepNumber <String>]: The one-based order, as a string, in which the step should be evaluated by a client.
Steps are intended to be run in ascending stepNumber order because later steps can depend on the output of earlier steps.
This value is the key of the resource.
    [Text <String>]: Human-readable guidance that explains what the step does and why it's useful for investigating the related metric.
  [Recent <IMicrosoftGraphB2BRegistrationMetricsRecent>]: b2BRegistrationMetricsRecent
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundTotalUsers <Decimal?>]: The total number of inbound B2B guest users registered.
    [OutboundTotalUsers <Decimal?>]: The total number of outbound B2B users from this tenant registered in other tenants.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [UpdateDateTime <DateTime?>]: Timestamp that represents the most recent time B2B registration data was aggregated and have sufficiently changed for the related tenant.

B2BSIGNINACTIVITYMETRICS `<IMicrosoftGraphB2BSignInActivityMetrics>`: b2BSignInActivityMetrics
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Initial <IMicrosoftGraphB2BSignInActivityMetricsInitial>]: b2BSignInActivityMetricsInitial
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by inbound users in the last month.
    [InboundMonthlyTotalUsers <Decimal?>]: The total number of unique inbound users with sign-in activity in the last month.
    [OutboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by outbound users in the last month.
    [OutboundMonthlyTotalUsers <Decimal?>]: The total number of unique outbound users with sign-in activity in the last month.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: Timestamp that represents when the time B2B sign-in activity content was initially aggregated for the related tenant.
  [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating sign-in user and application counts.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=b2BSignInActivityMetrics($expand=investigationHints).
    [ActionUrl <IMicrosoftGraphInvestigationActionUrl>]: investigationActionUrl
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: A machine-readable directive that describes how a client should run the step, in the form metricPath§operation§input§output (for example, b2BRegistrationMetrics.recent.inboundTotalUsers§single§§$verifiedDomains).
Clients use this value to chain steps together and to interpret the output of the associated url.
      [Url <String>]: A Microsoft Graph or Azure Resource Manager (ARM) URL template that the client invokes to retrieve the drill-in data for the step.
The template can include placeholders such as {@id}, {startDate}, {endDate}, or {sourceDomain} that the client resolves from the related tenant, the caller context, or the output of earlier steps.
This value can be empty for steps that only transform data returned by a previous step.
    [StepNumber <String>]: The one-based order, as a string, in which the step should be evaluated by a client.
Steps are intended to be run in ascending stepNumber order because later steps can depend on the output of earlier steps.
This value is the key of the resource.
    [Text <String>]: Human-readable guidance that explains what the step does and why it's useful for investigating the related metric.
  [Recent <IMicrosoftGraphB2BSignInActivityMetricsRecent>]: b2BSignInActivityMetricsRecent
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by inbound users in the last month.
    [InboundMonthlyTotalUsers <Decimal?>]: The total number of unique inbound users with sign-in activity in the last month.
    [OutboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by outbound users in the last month.
    [OutboundMonthlyTotalUsers <Decimal?>]: The total number of unique outbound users with sign-in activity in the last month.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [UpdateDateTime <DateTime?>]: Timestamp that represents the most recent time B2B registration data was aggregated and have sufficiently changed for the related tenant.

BILLINGMETRICS `<IMicrosoftGraphBillingMetrics>`: billingMetrics
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Initial <IMicrosoftGraphBillingMetricsInitial>]: billingMetricsInitial
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ForeignAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of foreign associated tenants with active billing management.
    [ForeignAssociatedTenantCount <Decimal?>]: The total number of foreign associated tenants.
    [ForeignAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of foreign associated tenants with active provisioning.
    [LocalAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of local associated tenants with active billing management.
    [LocalAssociatedTenantCount <Decimal?>]: The total number of local associated tenants.
    [LocalAssociatedTenantIds <String[]>]: The list of local associated tenant IDs.
    [LocalAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of local associated tenants with active provisioning.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: Timestamp that represents when billing metrics are initially aggregated for the related tenant.
  [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating billing relationship counts.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=billingMetrics($expand=investigationHints).
    [ActionUrl <IMicrosoftGraphInvestigationActionUrl>]: investigationActionUrl
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: A machine-readable directive that describes how a client should run the step, in the form metricPath§operation§input§output (for example, b2BRegistrationMetrics.recent.inboundTotalUsers§single§§$verifiedDomains).
Clients use this value to chain steps together and to interpret the output of the associated url.
      [Url <String>]: A Microsoft Graph or Azure Resource Manager (ARM) URL template that the client invokes to retrieve the drill-in data for the step.
The template can include placeholders such as {@id}, {startDate}, {endDate}, or {sourceDomain} that the client resolves from the related tenant, the caller context, or the output of earlier steps.
This value can be empty for steps that only transform data returned by a previous step.
    [StepNumber <String>]: The one-based order, as a string, in which the step should be evaluated by a client.
Steps are intended to be run in ascending stepNumber order because later steps can depend on the output of earlier steps.
This value is the key of the resource.
    [Text <String>]: Human-readable guidance that explains what the step does and why it's useful for investigating the related metric.
  [Recent <IMicrosoftGraphBillingMetricsRecent>]: billingMetricsRecent
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ForeignAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of foreign associated tenants with active billing management.
    [ForeignAssociatedTenantCount <Decimal?>]: The total number of foreign associated tenants.
    [ForeignAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of foreign associated tenants with active provisioning.
    [LocalAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of local associated tenants with active billing management.
    [LocalAssociatedTenantCount <Decimal?>]: The total number of local associated tenants.
    [LocalAssociatedTenantIds <String[]>]: The list of local associated tenant IDs.
    [LocalAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of local associated tenants with active provisioning.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [UpdateDateTime <DateTime?>]: Timestamp that represents when billing metrics are aggregated and have sufficiently changed for the related tenant.

BODYPARAMETER `<IMicrosoftGraphRelatedTenant>`: relatedTenant
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [AppB2BSignInActivityMetrics <IMicrosoftGraphB2BSignInActivityMetrics>]: b2BSignInActivityMetrics
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Initial <IMicrosoftGraphB2BSignInActivityMetricsInitial>]: b2BSignInActivityMetricsInitial
      [(Any) <Object>]: This indicates any property can be added to this object.
      [InboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by inbound users in the last month.
      [InboundMonthlyTotalUsers <Decimal?>]: The total number of unique inbound users with sign-in activity in the last month.
      [OutboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by outbound users in the last month.
      [OutboundMonthlyTotalUsers <Decimal?>]: The total number of unique outbound users with sign-in activity in the last month.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CreatedDateTime <DateTime?>]: Timestamp that represents when the time B2B sign-in activity content was initially aggregated for the related tenant.
    [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating sign-in user and application counts.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=b2BSignInActivityMetrics($expand=investigationHints).
      [ActionUrl <IMicrosoftGraphInvestigationActionUrl>]: investigationActionUrl
        [(Any) <Object>]: This indicates any property can be added to this object.
        [DisplayName <String>]: A machine-readable directive that describes how a client should run the step, in the form metricPath§operation§input§output (for example, b2BRegistrationMetrics.recent.inboundTotalUsers§single§§$verifiedDomains).
Clients use this value to chain steps together and to interpret the output of the associated url.
        [Url <String>]: A Microsoft Graph or Azure Resource Manager (ARM) URL template that the client invokes to retrieve the drill-in data for the step.
The template can include placeholders such as {@id}, {startDate}, {endDate}, or {sourceDomain} that the client resolves from the related tenant, the caller context, or the output of earlier steps.
This value can be empty for steps that only transform data returned by a previous step.
      [StepNumber <String>]: The one-based order, as a string, in which the step should be evaluated by a client.
Steps are intended to be run in ascending stepNumber order because later steps can depend on the output of earlier steps.
This value is the key of the resource.
      [Text <String>]: Human-readable guidance that explains what the step does and why it's useful for investigating the related metric.
    [Recent <IMicrosoftGraphB2BSignInActivityMetricsRecent>]: b2BSignInActivityMetricsRecent
      [(Any) <Object>]: This indicates any property can be added to this object.
      [InboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by inbound users in the last month.
      [InboundMonthlyTotalUsers <Decimal?>]: The total number of unique inbound users with sign-in activity in the last month.
      [OutboundMonthlyTotalApplications <Decimal?>]: The total number of applications accessed by outbound users in the last month.
      [OutboundMonthlyTotalUsers <Decimal?>]: The total number of unique outbound users with sign-in activity in the last month.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [UpdateDateTime <DateTime?>]: Timestamp that represents the most recent time B2B registration data was aggregated and have sufficiently changed for the related tenant.
  [B2BRegistrationMetrics <IMicrosoftGraphB2BRegistrationMetrics>]: b2bRegistrationMetrics
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Initial <IMicrosoftGraphB2BRegistrationMetricsInitial>]: b2BRegistrationMetricsInitial
      [(Any) <Object>]: This indicates any property can be added to this object.
      [InboundTotalUsers <Decimal?>]: The total number of inbound B2B guest users registered.
      [OutboundTotalUsers <Decimal?>]: The total number of outbound B2B users from this tenant registered in other tenants.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CreatedDateTime <DateTime?>]: Timestamp that represents the date time that B2B registration data was initially aggregated.
    [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating B2B registration metrics.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=b2BRegistrationMetrics($expand=investigationHints).
    [Recent <IMicrosoftGraphB2BRegistrationMetricsRecent>]: b2BRegistrationMetricsRecent
      [(Any) <Object>]: This indicates any property can be added to this object.
      [InboundTotalUsers <Decimal?>]: The total number of inbound B2B guest users registered.
      [OutboundTotalUsers <Decimal?>]: The total number of outbound B2B users from this tenant registered in other tenants.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [UpdateDateTime <DateTime?>]: Timestamp that represents the most recent time B2B registration data was aggregated and have sufficiently changed for the related tenant.
  [B2BSignInActivityMetrics <IMicrosoftGraphB2BSignInActivityMetrics>]: b2BSignInActivityMetrics
  [BillingMetrics <IMicrosoftGraphBillingMetrics>]: billingMetrics
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Initial <IMicrosoftGraphBillingMetricsInitial>]: billingMetricsInitial
      [(Any) <Object>]: This indicates any property can be added to this object.
      [ForeignAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of foreign associated tenants with active billing management.
      [ForeignAssociatedTenantCount <Decimal?>]: The total number of foreign associated tenants.
      [ForeignAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of foreign associated tenants with active provisioning.
      [LocalAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of local associated tenants with active billing management.
      [LocalAssociatedTenantCount <Decimal?>]: The total number of local associated tenants.
      [LocalAssociatedTenantIds <String[]>]: The list of local associated tenant IDs.
      [LocalAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of local associated tenants with active provisioning.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CreatedDateTime <DateTime?>]: Timestamp that represents when billing metrics are initially aggregated for the related tenant.
    [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating billing relationship counts.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=billingMetrics($expand=investigationHints).
    [Recent <IMicrosoftGraphBillingMetricsRecent>]: billingMetricsRecent
      [(Any) <Object>]: This indicates any property can be added to this object.
      [ForeignAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of foreign associated tenants with active billing management.
      [ForeignAssociatedTenantCount <Decimal?>]: The total number of foreign associated tenants.
      [ForeignAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of foreign associated tenants with active provisioning.
      [LocalAssociatedTenantBillingManagementActiveCount <Decimal?>]: The number of local associated tenants with active billing management.
      [LocalAssociatedTenantCount <Decimal?>]: The total number of local associated tenants.
      [LocalAssociatedTenantIds <String[]>]: The list of local associated tenant IDs.
      [LocalAssociatedTenantProvisioningActiveCount <Decimal?>]: The number of local associated tenants with active provisioning.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [UpdateDateTime <DateTime?>]: Timestamp that represents when billing metrics are aggregated and have sufficiently changed for the related tenant.
  [CreatedDateTime <DateTime?>]: The date and time when the related tenant was discovered.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
  [MultiTenantApplicationMetrics <IMicrosoftGraphMultiTenantApplicationMetrics>]: multiTenantApplicationMetrics
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Initial <IMicrosoftGraphMultiTenantApplicationMetricsInitial>]: multiTenantApplicationMetricsInitial
      [(Any) <Object>]: This indicates any property can be added to this object.
      [InboundMonthlyTotalApplications <Decimal?>]: The total number of inbound multi-tenant applications in the last month.
      [OutboundMonthlyTotalApplications <Decimal?>]: The total number of outbound multi-tenant applications in the last month.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CreatedDateTime <DateTime?>]: Timestamp that represents when multitenant application metrics are initially aggregated for the related tenant.
    [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating multitenant application counts.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=multiTenantApplicationMetrics($expand=investigationHints).
    [Recent <IMicrosoftGraphMultiTenantApplicationMetricsRecent>]: multiTenantApplicationMetricsRecent
      [(Any) <Object>]: This indicates any property can be added to this object.
      [InboundMonthlyTotalApplications <Decimal?>]: The total number of inbound multi-tenant applications in the last month.
      [OutboundMonthlyTotalApplications <Decimal?>]: The total number of outbound multi-tenant applications in the last month.
      [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [UpdateDateTime <DateTime?>]: Timestamp that represents when multitenant application metrics are aggregated and have sufficiently changed for the related tenant.

MULTITENANTAPPLICATIONMETRICS `<IMicrosoftGraphMultiTenantApplicationMetrics>`: multiTenantApplicationMetrics
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Initial <IMicrosoftGraphMultiTenantApplicationMetricsInitial>]: multiTenantApplicationMetricsInitial
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundMonthlyTotalApplications <Decimal?>]: The total number of inbound multi-tenant applications in the last month.
    [OutboundMonthlyTotalApplications <Decimal?>]: The total number of outbound multi-tenant applications in the last month.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: Timestamp that represents when multitenant application metrics are initially aggregated for the related tenant.
  [InvestigationHints <IMicrosoftGraphInvestigationActionStep[]>]: Ordered drill-in guidance for investigating multitenant application counts.
This collection is returned only when explicitly requested by using a nested $expand query parameter, for example $expand=multiTenantApplicationMetrics($expand=investigationHints).
    [ActionUrl <IMicrosoftGraphInvestigationActionUrl>]: investigationActionUrl
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: A machine-readable directive that describes how a client should run the step, in the form metricPath§operation§input§output (for example, b2BRegistrationMetrics.recent.inboundTotalUsers§single§§$verifiedDomains).
Clients use this value to chain steps together and to interpret the output of the associated url.
      [Url <String>]: A Microsoft Graph or Azure Resource Manager (ARM) URL template that the client invokes to retrieve the drill-in data for the step.
The template can include placeholders such as {@id}, {startDate}, {endDate}, or {sourceDomain} that the client resolves from the related tenant, the caller context, or the output of earlier steps.
This value can be empty for steps that only transform data returned by a previous step.
    [StepNumber <String>]: The one-based order, as a string, in which the step should be evaluated by a client.
Steps are intended to be run in ascending stepNumber order because later steps can depend on the output of earlier steps.
This value is the key of the resource.
    [Text <String>]: Human-readable guidance that explains what the step does and why it's useful for investigating the related metric.
  [Recent <IMicrosoftGraphMultiTenantApplicationMetricsRecent>]: multiTenantApplicationMetricsRecent
    [(Any) <Object>]: This indicates any property can be added to this object.
    [InboundMonthlyTotalApplications <Decimal?>]: The total number of inbound multi-tenant applications in the last month.
    [OutboundMonthlyTotalApplications <Decimal?>]: The total number of outbound multi-tenant applications in the last month.
    [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [UpdateDateTime <DateTime?>]: Timestamp that represents when multitenant application metrics are aggregated and have sufficiently changed for the related tenant.


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.directorymanagement/new-mgbetadirectorytenantgovernancerelatedtenant)






















