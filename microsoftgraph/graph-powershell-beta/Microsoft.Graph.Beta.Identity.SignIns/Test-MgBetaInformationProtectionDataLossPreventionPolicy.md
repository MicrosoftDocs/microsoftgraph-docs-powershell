---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Identity.SignIns-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.signins/test-mgbetainformationprotectiondatalosspreventionpolicy
Locale: en-US
Module Name: Microsoft.Graph.Beta.Identity.SignIns
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Test-MgBetaInformationProtectionDataLossPreventionPolicy
---

# Test-MgBetaInformationProtectionDataLossPreventionPolicy

## SYNOPSIS

Invoke action evaluate

## SYNTAX

### EvaluateExpanded (Default)

```
Test-MgBetaInformationProtectionDataLossPreventionPolicy [-ResponseHeadersVariable <string>]
 [-AdditionalProperties <hashtable>] [-ClassifyText <IMicrosoftGraphTextClassificationRequest>]
 [-EvaluationInput <IMicrosoftGraphDlpEvaluationInput>]
 [-NotificationInfo <IMicrosoftGraphDlpNotification>] [-Target <string>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Evaluate

```
Test-MgBetaInformationProtectionDataLossPreventionPolicy
 -BodyParameter <IPaths1JhdydfInformationprotectionDatalosspreventionpoliciesMicrosoftGraphEvaluatePostRequestbodyContentApplicationJsonSchema>
 [-ResponseHeadersVariable <string>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Invoke action evaluate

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
- Name: EvaluateExpanded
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

.
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IPaths1JhdydfInformationprotectionDatalosspreventionpoliciesMicrosoftGraphEvaluatePostRequestbodyContentApplicationJsonSchema
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: Evaluate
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

### -ClassifyText

textClassificationRequest
To construct, see NOTES section for CLASSIFYTEXT properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTextClassificationRequest
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: EvaluateExpanded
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

### -EvaluationInput

dlpEvaluationInput
To construct, see NOTES section for EVALUATIONINPUT properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDlpEvaluationInput
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: EvaluateExpanded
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

### -NotificationInfo

dlpNotification
To construct, see NOTES section for NOTIFICATIONINFO properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDlpNotification
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: EvaluateExpanded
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

### -Target

.

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
Aliases: []
ParameterSets:
- Name: EvaluateExpanded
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

### Microsoft.Graph.Beta.PowerShell.Models.IPaths1JhdydfInformationprotectionDatalosspreventionpoliciesMicrosoftGraphEvaluatePostRequestbodyContentApplicationJsonSchema

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphDlpEvaluatePoliciesJobResponse

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

BODYPARAMETER `<IPaths1JhdydfInformationprotectionDatalosspreventionpoliciesMicrosoftGraphEvaluatePostRequestbodyContentApplicationJsonSchema>`: .
  [(Any) <Object>]: This indicates any property can be added to this object.
  [ClassifyText <IMicrosoftGraphTextClassificationRequest>]: textClassificationRequest
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ContentMetaData <IMicrosoftGraphClassificationRequestContentMetaData>]: classificationRequestContentMetaData
      [(Any) <Object>]: This indicates any property can be added to this object.
      [SourceId <String>]: An identifier for the source of the content being classified.
    [Embeddings <IMicrosoftGraphEmbeddingInput[]>]: Optional caller-supplied precomputed embeddings for the text, so the service can skip recomputing them.
Embeddings for models outside the allow-list are rejected with a 400.
      [ChunkOffsets <IMicrosoftGraphChunkOffsets>]: chunkOffsets
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Lengths <String>]: An optional base64 string that encodes a packed sequence of little-endian signed 32-bit integers.
Decoded values represent chunk lengths and must be nonnegative.
The decoded byte count must be divisible by 4.
When supplied, the decoded element count must match starts, and elements pair by index.
        [Starts <String>]: A base64 string that encodes a packed sequence of little-endian signed 64-bit integers.
Decoded values represent chunk start positions and must be nonnegative and in ascending order.
The decoded byte count must be divisible by 8.
      [Data <String>]: The embedding vectors the model produced for the text, encoded as a base64 string of little-endian 32-bit floats.
Every vector the model emitted (for example, one per text chunk) is concatenated in order; each contributes exactly the modelType's embedding dimension worth of float components, so the decoded length must be a whole multiple of that dimension.
      [ModelType <String>]: The embedding model identifier drawn from the service allow-list (for example: text-embedding-3-small-512).
Unique (case-insensitive) within the embeddings collection; entries whose modelType is outside the allow-list are rejected with a 400.
    [FileExtension <String>]: The file extension of the content being classified.
    [MatchTolerancesToInclude <String>]: mlClassificationMatchTolerance
    [ScopesToRun <String>]: sensitiveTypeScope
    [SensitiveTypeIds <String[]>]: The identifiers of the sensitive information types to evaluate against the text.
    [Text <String>]: The text to classify.
  [EvaluationInput <IMicrosoftGraphDlpEvaluationInput>]: dlpEvaluationInput
    [(Any) <Object>]: This indicates any property can be added to this object.
    [CurrentLabel <IMicrosoftGraphCurrentLabel>]: currentLabel
      [(Any) <Object>]: This indicates any property can be added to this object.
      [ApplicationMode <String>]: applicationMode
      [Id <String>]: 
    [DiscoveredSensitiveTypes <IMicrosoftGraphDiscoveredSensitiveType[]>]: 
      [ClassificationAttributes <IMicrosoftGraphClassificationAttribute[]>]: 
        [Confidence <Int32?>]: 
        [Count <Int32?>]: 
      [Confidence <Int32?>]: 
      [Count <Int32?>]: 
      [Id <String>]: 
  [NotificationInfo <IMicrosoftGraphDlpNotification>]: dlpNotification
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Author <String>]: 
  [Target <String>]: 

CLASSIFYTEXT `<IMicrosoftGraphTextClassificationRequest>`: textClassificationRequest
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [ContentMetaData <IMicrosoftGraphClassificationRequestContentMetaData>]: classificationRequestContentMetaData
    [(Any) <Object>]: This indicates any property can be added to this object.
    [SourceId <String>]: An identifier for the source of the content being classified.
  [Embeddings <IMicrosoftGraphEmbeddingInput[]>]: Optional caller-supplied precomputed embeddings for the text, so the service can skip recomputing them.
Embeddings for models outside the allow-list are rejected with a 400.
    [ChunkOffsets <IMicrosoftGraphChunkOffsets>]: chunkOffsets
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Lengths <String>]: An optional base64 string that encodes a packed sequence of little-endian signed 32-bit integers.
Decoded values represent chunk lengths and must be nonnegative.
The decoded byte count must be divisible by 4.
When supplied, the decoded element count must match starts, and elements pair by index.
      [Starts <String>]: A base64 string that encodes a packed sequence of little-endian signed 64-bit integers.
Decoded values represent chunk start positions and must be nonnegative and in ascending order.
The decoded byte count must be divisible by 8.
    [Data <String>]: The embedding vectors the model produced for the text, encoded as a base64 string of little-endian 32-bit floats.
Every vector the model emitted (for example, one per text chunk) is concatenated in order; each contributes exactly the modelType's embedding dimension worth of float components, so the decoded length must be a whole multiple of that dimension.
    [ModelType <String>]: The embedding model identifier drawn from the service allow-list (for example: text-embedding-3-small-512).
Unique (case-insensitive) within the embeddings collection; entries whose modelType is outside the allow-list are rejected with a 400.
  [FileExtension <String>]: The file extension of the content being classified.
  [MatchTolerancesToInclude <String>]: mlClassificationMatchTolerance
  [ScopesToRun <String>]: sensitiveTypeScope
  [SensitiveTypeIds <String[]>]: The identifiers of the sensitive information types to evaluate against the text.
  [Text <String>]: The text to classify.

EVALUATIONINPUT `<IMicrosoftGraphDlpEvaluationInput>`: dlpEvaluationInput
  [(Any) <Object>]: This indicates any property can be added to this object.
  [CurrentLabel <IMicrosoftGraphCurrentLabel>]: currentLabel
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ApplicationMode <String>]: applicationMode
    [Id <String>]: 
  [DiscoveredSensitiveTypes <IMicrosoftGraphDiscoveredSensitiveType[]>]: 
    [ClassificationAttributes <IMicrosoftGraphClassificationAttribute[]>]: 
      [Confidence <Int32?>]: 
      [Count <Int32?>]: 
    [Confidence <Int32?>]: 
    [Count <Int32?>]: 
    [Id <String>]: 

NOTIFICATIONINFO `<IMicrosoftGraphDlpNotification>`: dlpNotification
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Author <String>]:


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.identity.signins/test-mgbetainformationprotectiondatalosspreventionpolicy)






















