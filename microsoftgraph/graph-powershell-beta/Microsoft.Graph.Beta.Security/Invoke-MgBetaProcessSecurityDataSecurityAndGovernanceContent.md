---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Security-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.security/invoke-mgbetaprocesssecuritydatasecurityandgovernancecontent
Locale: en-US
Module Name: Microsoft.Graph.Beta.Security
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Invoke-MgBetaProcessSecurityDataSecurityAndGovernanceContent
---

# Invoke-MgBetaProcessSecurityDataSecurityAndGovernanceContent

## SYNOPSIS

Evaluate content against Microsoft Purview Data Loss Prevention (DLP) policies and return the policy actions that apply to the supplied content.
Use this API when an application needs to evaluate content before or during data movement.
In Agent-to-Tool (A2T) scenarios, the agent runtime calls this API before invoking an external tool to determine whether the content should be allowed, blocked, or audited according to Microsoft Purview policies.
For A2T scenarios: The response contains any applicable policy actions together with the protection scope state, allowing callers to determine whether cached protection scopes should be refreshed.

## SYNTAX

### ProcessExpanded (Default)

```
Invoke-MgBetaProcessSecurityDataSecurityAndGovernanceContent [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-ContentToProcess <IMicrosoftGraphProcessContentRequest>]
 [-Break] [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Process

```
Invoke-MgBetaProcessSecurityDataSecurityAndGovernanceContent
 -Body <IPaths1IozinuSecurityDatasecurityandgovernanceMicrosoftGraphProcesscontentPostRequestbodyContentApplicationJsonSchema>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Evaluate content against Microsoft Purview Data Loss Prevention (DLP) policies and return the policy actions that apply to the supplied content.
Use this API when an application needs to evaluate content before or during data movement.
In Agent-to-Tool (A2T) scenarios, the agent runtime calls this API before invoking an external tool to determine whether the content should be allowed, blocked, or audited according to Microsoft Purview policies.
For A2T scenarios: The response contains any applicable policy actions together with the protection scope state, allowing callers to determine whether cached protection scopes should be refreshed.

**Permissions**

| Permission type | Permissions (from least to most privileged) |
| --------------- | ------------------------------------------  |
| Delegated (work or school account) | Content.Process.All,  |
| Delegated (personal Microsoft account) | Not supported |
| Application | Content.Process.All,  |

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
- Name: ProcessExpanded
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Body

.
To construct, see NOTES section for BODY properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IPaths1IozinuSecurityDatasecurityandgovernanceMicrosoftGraphProcesscontentPostRequestbodyContentApplicationJsonSchema
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: Process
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

### -ContentToProcess

processContentRequest
To construct, see NOTES section for CONTENTTOPROCESS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphProcessContentRequest
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: ProcessExpanded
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

### Microsoft.Graph.Beta.PowerShell.Models.IPaths1IozinuSecurityDatasecurityandgovernanceMicrosoftGraphProcesscontentPostRequestbodyContentApplicationJsonSchema

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphProcessContentResponse

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

BODY `<IPaths1IozinuSecurityDatasecurityandgovernanceMicrosoftGraphProcesscontentPostRequestbodyContentApplicationJsonSchema>`: .
  [(Any) <Object>]: This indicates any property can be added to this object.
  [ContentToProcess <IMicrosoftGraphProcessContentRequest>]: processContentRequest
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ActivityMetadata <IMicrosoftGraphActivityMetadata>]: activityMetadata
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Activity <String>]: userActivityType
      [Participants <IMicrosoftGraphInteractionParticipant[]>]: 
        [Value <String>]: 
    [ContentEntries <IMicrosoftGraphProcessContentMetadataBase[]>]: A collection of content entries to be processed.
Each entry contains the content itself and its metadata.
Use conversation metadata for content like prompts and responses and file metadata for files.
For the ContentActivity API only, use content activity metadata for DLP enforcement results or evaluation incomplete activity metadata when policy evaluation couldn't be completed.
The ContentActivity-specific types aren't supported by the processContent or processContentAsync APIs.
Required.
      [Content <IMicrosoftGraphContentBase>]: contentBase
        [(Any) <Object>]: This indicates any property can be added to this object.
      [ContentCategory <String>]: contentCategory
      [CorrelationId <String>]: An identifier used to group multiple related content entries (for example, different parts of the same file upload, messages in a conversation).
      [CreatedDateTime <DateTime?>]: Required.
Timestamp indicating when the original content was created (for example, file creation time, message sent time).
      [Identifier <String>]: Required.
A unique identifier for this specific content entry within the context of the calling application or enforcement plane (for example, message ID, file path/URL).
      [IsTruncated <Boolean?>]: Required.
Indicates if the provided content has been truncated from its original form (for example, due to size limits).
      [Length <Int64?>]: The length of the original content in bytes.
      [ModifiedDateTime <DateTime?>]: Required.
Timestamp indicating when the original content was last modified.
For ephemeral content like messages, this might be the same as createdDateTime.
      [Name <String>]: Required.
A descriptive name for the content (for example, file name, web page title, 'Chat Message').
      [SequenceNumber <Int64?>]: A sequence number indicating the order in which content was generated or should be processed, required when correlationId is used.
    [ContextMetadata <IMicrosoftGraphContextMetadata>]: contextMetadata
      [(Any) <Object>]: This indicates any property can be added to this object.
      [MetadataProperties <IMicrosoftGraphCustomMetadataDictionary>]: customMetadataDictionary
        [(Any) <Object>]: This indicates any property can be added to this object.
    [DeviceMetadata <IMicrosoftGraphDeviceMetadata>]: deviceMetadata
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DeviceType <String>]: Optional.
The general type of the device (for example, 'Managed', 'Unmanaged').
      [IPAddress <String>]: The Internet Protocol (IP) address of the device.
      [OperatingSystemSpecifications <IMicrosoftGraphOperatingSystemSpecifications>]: operatingSystemSpecifications
        [(Any) <Object>]: This indicates any property can be added to this object.
        [OperatingSystemPlatform <String>]: The platform of the operating system (for example, 'Windows').
        [OperatingSystemVersion <String>]: The version string of the operating system.
    [EvaluationScope <IMicrosoftGraphEvaluationScope>]: evaluationScope
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Type <String>]: evaluationScopeType
    [IntegratedAppMetadata <IMicrosoftGraphIntegratedApplicationMetadata>]: integratedApplicationMetadata
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Name <String>]: The name of the integrated application.
      [Version <String>]: The version number of the integrated application.
    [ProtectedAppMetadata <IMicrosoftGraphProtectedApplicationMetadata>]: protectedApplicationMetadata
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Name <String>]: The name of the integrated application.
      [Version <String>]: The version number of the integrated application.
      [ApplicationLocation <IMicrosoftGraphPolicyLocation>]: policyLocation
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Value <String>]: The actual value representing the location (for example, 'contoso.com', 'https://partner.contoso.com/upload', '83ef198a-0396-4893-9d4f-d36efbffcaaa').

CONTENTTOPROCESS `<IMicrosoftGraphProcessContentRequest>`: processContentRequest
  [(Any) <Object>]: This indicates any property can be added to this object.
  [ActivityMetadata <IMicrosoftGraphActivityMetadata>]: activityMetadata
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Activity <String>]: userActivityType
    [Participants <IMicrosoftGraphInteractionParticipant[]>]: 
      [Value <String>]: 
  [ContentEntries <IMicrosoftGraphProcessContentMetadataBase[]>]: A collection of content entries to be processed.
Each entry contains the content itself and its metadata.
Use conversation metadata for content like prompts and responses and file metadata for files.
For the ContentActivity API only, use content activity metadata for DLP enforcement results or evaluation incomplete activity metadata when policy evaluation couldn't be completed.
The ContentActivity-specific types aren't supported by the processContent or processContentAsync APIs.
Required.
    [Content <IMicrosoftGraphContentBase>]: contentBase
      [(Any) <Object>]: This indicates any property can be added to this object.
    [ContentCategory <String>]: contentCategory
    [CorrelationId <String>]: An identifier used to group multiple related content entries (for example, different parts of the same file upload, messages in a conversation).
    [CreatedDateTime <DateTime?>]: Required.
Timestamp indicating when the original content was created (for example, file creation time, message sent time).
    [Identifier <String>]: Required.
A unique identifier for this specific content entry within the context of the calling application or enforcement plane (for example, message ID, file path/URL).
    [IsTruncated <Boolean?>]: Required.
Indicates if the provided content has been truncated from its original form (for example, due to size limits).
    [Length <Int64?>]: The length of the original content in bytes.
    [ModifiedDateTime <DateTime?>]: Required.
Timestamp indicating when the original content was last modified.
For ephemeral content like messages, this might be the same as createdDateTime.
    [Name <String>]: Required.
A descriptive name for the content (for example, file name, web page title, 'Chat Message').
    [SequenceNumber <Int64?>]: A sequence number indicating the order in which content was generated or should be processed, required when correlationId is used.
  [ContextMetadata <IMicrosoftGraphContextMetadata>]: contextMetadata
    [(Any) <Object>]: This indicates any property can be added to this object.
    [MetadataProperties <IMicrosoftGraphCustomMetadataDictionary>]: customMetadataDictionary
      [(Any) <Object>]: This indicates any property can be added to this object.
  [DeviceMetadata <IMicrosoftGraphDeviceMetadata>]: deviceMetadata
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DeviceType <String>]: Optional.
The general type of the device (for example, 'Managed', 'Unmanaged').
    [IPAddress <String>]: The Internet Protocol (IP) address of the device.
    [OperatingSystemSpecifications <IMicrosoftGraphOperatingSystemSpecifications>]: operatingSystemSpecifications
      [(Any) <Object>]: This indicates any property can be added to this object.
      [OperatingSystemPlatform <String>]: The platform of the operating system (for example, 'Windows').
      [OperatingSystemVersion <String>]: The version string of the operating system.
  [EvaluationScope <IMicrosoftGraphEvaluationScope>]: evaluationScope
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Type <String>]: evaluationScopeType
  [IntegratedAppMetadata <IMicrosoftGraphIntegratedApplicationMetadata>]: integratedApplicationMetadata
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Name <String>]: The name of the integrated application.
    [Version <String>]: The version number of the integrated application.
  [ProtectedAppMetadata <IMicrosoftGraphProtectedApplicationMetadata>]: protectedApplicationMetadata
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Name <String>]: The name of the integrated application.
    [Version <String>]: The version number of the integrated application.
    [ApplicationLocation <IMicrosoftGraphPolicyLocation>]: policyLocation
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Value <String>]: The actual value representing the location (for example, 'contoso.com', 'https://partner.contoso.com/upload', '83ef198a-0396-4893-9d4f-d36efbffcaaa').


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.security/invoke-mgbetaprocesssecuritydatasecurityandgovernancecontent)
- [](https://learn.microsoft.com/graph/api/tenantdatasecurityandgovernance-processcontent?view=graph-rest-beta)






















