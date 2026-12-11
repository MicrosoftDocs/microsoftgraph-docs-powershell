---
document type: cmdlet
external help file: Microsoft.Graph.Beta.Teams-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.beta.teams/update-mgbetateamworkdeviceconfiguration
Locale: en-US
Module Name: Microsoft.Graph.Beta.Teams
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Update-MgBetaTeamworkDeviceConfiguration
---

# Update-MgBetaTeamworkDeviceConfiguration

## SYNOPSIS

Update the navigation property configuration in teamwork

## SYNTAX

### UpdateExpanded (Default)

```
Update-MgBetaTeamworkDeviceConfiguration -TeamworkDeviceId <string>
 [-ResponseHeadersVariable <string>] [-AdditionalProperties <hashtable>]
 [-CameraConfiguration <IMicrosoftGraphTeamworkCameraConfiguration>]
 [-CreatedBy <IMicrosoftGraphIdentitySet>] [-CreatedDateTime <datetime>]
 [-DisplayConfiguration <IMicrosoftGraphTeamworkDisplayConfiguration>]
 [-HardwareConfiguration <IMicrosoftGraphTeamworkHardwareConfiguration>] [-Id <string>]
 [-LastModifiedBy <IMicrosoftGraphIdentitySet>] [-LastModifiedDateTime <datetime>]
 [-MicrophoneConfiguration <IMicrosoftGraphTeamworkMicrophoneConfiguration>]
 [-SoftwareVersions <IMicrosoftGraphTeamworkDeviceSoftwareVersions>]
 [-SpeakerConfiguration <IMicrosoftGraphTeamworkSpeakerConfiguration>]
 [-SystemConfiguration <IMicrosoftGraphTeamworkSystemConfiguration>]
 [-TeamsClientConfiguration <IMicrosoftGraphTeamworkTeamsClientConfiguration>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Update

```
Update-MgBetaTeamworkDeviceConfiguration -TeamworkDeviceId <string>
 -BodyParameter <IMicrosoftGraphTeamworkDeviceConfiguration> [-ResponseHeadersVariable <string>]
 [-Break] [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### UpdateViaIdentityExpanded

```
Update-MgBetaTeamworkDeviceConfiguration -InputObject <ITeamsIdentity>
 [-ResponseHeadersVariable <string>] [-AdditionalProperties <hashtable>]
 [-CameraConfiguration <IMicrosoftGraphTeamworkCameraConfiguration>]
 [-CreatedBy <IMicrosoftGraphIdentitySet>] [-CreatedDateTime <datetime>]
 [-DisplayConfiguration <IMicrosoftGraphTeamworkDisplayConfiguration>]
 [-HardwareConfiguration <IMicrosoftGraphTeamworkHardwareConfiguration>] [-Id <string>]
 [-LastModifiedBy <IMicrosoftGraphIdentitySet>] [-LastModifiedDateTime <datetime>]
 [-MicrophoneConfiguration <IMicrosoftGraphTeamworkMicrophoneConfiguration>]
 [-SoftwareVersions <IMicrosoftGraphTeamworkDeviceSoftwareVersions>]
 [-SpeakerConfiguration <IMicrosoftGraphTeamworkSpeakerConfiguration>]
 [-SystemConfiguration <IMicrosoftGraphTeamworkSystemConfiguration>]
 [-TeamsClientConfiguration <IMicrosoftGraphTeamworkTeamsClientConfiguration>] [-Break]
 [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### UpdateViaIdentity

```
Update-MgBetaTeamworkDeviceConfiguration -InputObject <ITeamsIdentity>
 -BodyParameter <IMicrosoftGraphTeamworkDeviceConfiguration> [-ResponseHeadersVariable <string>]
 [-Break] [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Update the navigation property configuration in teamwork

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

teamworkDeviceConfiguration
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkDeviceConfiguration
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

### -CameraConfiguration

teamworkCameraConfiguration
To construct, see NOTES section for CAMERACONFIGURATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkCameraConfiguration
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

### -CreatedBy

identitySet
To construct, see NOTES section for CREATEDBY properties and create a hash table.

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

### -CreatedDateTime

The UTC date and time when the device configuration document was created.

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

### -DisplayConfiguration

teamworkDisplayConfiguration
To construct, see NOTES section for DISPLAYCONFIGURATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkDisplayConfiguration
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

### -HardwareConfiguration

teamworkHardwareConfiguration
To construct, see NOTES section for HARDWARECONFIGURATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkHardwareConfiguration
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
Type: Microsoft.Graph.Beta.PowerShell.Models.ITeamsIdentity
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

The UTC date and time when the device configuration was last modified.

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

### -MicrophoneConfiguration

teamworkMicrophoneConfiguration
To construct, see NOTES section for MICROPHONECONFIGURATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkMicrophoneConfiguration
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

### -SoftwareVersions

teamworkDeviceSoftwareVersions
To construct, see NOTES section for SOFTWAREVERSIONS properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkDeviceSoftwareVersions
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

### -SpeakerConfiguration

teamworkSpeakerConfiguration
To construct, see NOTES section for SPEAKERCONFIGURATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkSpeakerConfiguration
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

### -SystemConfiguration

teamworkSystemConfiguration
To construct, see NOTES section for SYSTEMCONFIGURATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkSystemConfiguration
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

### -TeamsClientConfiguration

teamworkTeamsClientConfiguration
To construct, see NOTES section for TEAMSCLIENTCONFIGURATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkTeamsClientConfiguration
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

### -TeamworkDeviceId

The unique identifier of teamworkDevice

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

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkDeviceConfiguration

{{ Fill in the Description }}

### Microsoft.Graph.Beta.PowerShell.Models.ITeamsIdentity

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.Beta.PowerShell.Models.IMicrosoftGraphTeamworkDeviceConfiguration

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

BODYPARAMETER `<IMicrosoftGraphTeamworkDeviceConfiguration>`: teamworkDeviceConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CameraConfiguration <IMicrosoftGraphTeamworkCameraConfiguration>]: teamworkCameraConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Cameras <IMicrosoftGraphTeamworkPeripheral[]>]: 
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [DisplayName <String>]: Display name for the peripheral.
      [ProductId <String>]: The product ID of the device.
Each product from a vendor has its own ID.
      [VendorId <String>]: The unique identifier for the vendor of the device.
Each vendor has a unique ID.
    [ContentCameraConfiguration <IMicrosoftGraphTeamworkContentCameraConfiguration>]: teamworkContentCameraConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [IsContentCameraInverted <Boolean?>]: True if the content camera is inverted.
      [IsContentCameraOptional <Boolean?>]: True if the content camera is optional.
      [IsContentEnhancementEnabled <Boolean?>]: True if the content enhancement is enabled.
    [DefaultContentCamera <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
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
  [CreatedDateTime <DateTime?>]: The UTC date and time when the device configuration document was created.
  [DisplayConfiguration <IMicrosoftGraphTeamworkDisplayConfiguration>]: teamworkDisplayConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [ConfiguredDisplays <IMicrosoftGraphTeamworkConfiguredPeripheral[]>]: The list of configured displays.
Applicable only for Microsoft Teams Rooms devices.
      [IsOptional <Boolean?>]: True if the current peripheral is optional.
If set to false, this property is also used as part of the calculation of the health state for the device.
      [Peripheral <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [DisplayCount <Int32?>]: Total number of connected displays, including the inbuilt display.
Applicable only for Teams Rooms devices.
    [InBuiltDisplayScreenConfiguration <IMicrosoftGraphTeamworkDisplayScreenConfiguration>]: teamworkDisplayScreenConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [BacklightBrightness <Int32?>]: The brightness level on the device (0-100).
Not applicable for Microsoft Teams Rooms devices.
      [BacklightTimeout <TimeSpan?>]: Timeout for backlight (30-3600 secs).
Not applicable for Teams Rooms devices.
      [IsHighContrastEnabled <Boolean?>]: True if high contrast mode is enabled.
Not applicable for Teams Rooms devices.
      [IsScreensaverEnabled <Boolean?>]: True if screensaver is enabled.
Not applicable for Teams Rooms devices.
      [ScreensaverTimeout <TimeSpan?>]: Screensaver timeout from 30 to 3600 secs.
Not applicable for Teams Rooms devices.
    [IsContentDuplicationAllowed <Boolean?>]: True if content duplication is allowed.
Applicable only for Teams Rooms devices.
    [IsDualDisplayModeEnabled <Boolean?>]: True if dual display mode is enabled.
If isDualDisplayModeEnabled is true, then the content will be displayed on both front of room screens instead of just the one screen, when it is shared via the HDMI ingest module on the Microsoft Teams Rooms device.
Applicable only for Teams Rooms devices.
  [HardwareConfiguration <IMicrosoftGraphTeamworkHardwareConfiguration>]: teamworkHardwareConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Compute <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [HdmiIngest <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [ProcessorModel <String>]: The CPU model on the device.
  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
  [LastModifiedDateTime <DateTime?>]: The UTC date and time when the device configuration was last modified.
  [MicrophoneConfiguration <IMicrosoftGraphTeamworkMicrophoneConfiguration>]: teamworkMicrophoneConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DefaultMicrophone <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [IsMicrophoneOptional <Boolean?>]: True if the configured microphone is optional.
False if the microphone is not optional and the health state of the device should be computed.
    [Microphones <IMicrosoftGraphTeamworkPeripheral[]>]: 
  [SoftwareVersions <IMicrosoftGraphTeamworkDeviceSoftwareVersions>]: teamworkDeviceSoftwareVersions
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AdminAgentSoftwareVersion <String>]: The software version for the admin agent running on the device.
    [FirmwareSoftwareVersion <String>]: The software version for the firmware running on the device.
    [OperatingSystemSoftwareVersion <String>]: The software version for the operating system on the device.
    [PartnerAgentSoftwareVersion <String>]: The software version for the partner agent running on the device.
    [TeamsClientSoftwareVersion <String>]: The software version for the Teams client running on the device.
  [SpeakerConfiguration <IMicrosoftGraphTeamworkSpeakerConfiguration>]: teamworkSpeakerConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DefaultCommunicationSpeaker <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [DefaultSpeaker <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [IsCommunicationSpeakerOptional <Boolean?>]: True if the communication speaker is optional.
Used to compute the health state if the communication speaker is not optional.
    [IsSpeakerOptional <Boolean?>]: True if the configured speaker is optional.
Used to compute the health state if the speaker is not optional.
    [Speakers <IMicrosoftGraphTeamworkPeripheral[]>]: 
  [SystemConfiguration <IMicrosoftGraphTeamworkSystemConfiguration>]: teamworkSystemConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DateTimeConfiguration <IMicrosoftGraphTeamworkDateTimeConfiguration>]: teamworkDateTimeConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DateFormat <String>]: The date format for the device.
      [OfficeHoursEndTime <String>]: The time of the day when the device is turned off.
      [OfficeHoursStartTime <String>]: The time of the day when the device is turned on.
      [TimeFormat <String>]: The time format for the device.
      [TimeZone <String>]: The time zone to which the office hours apply.
    [DefaultPassword <String>]: The default password for the device.
Write-Only.
    [DeviceLockTimeout <TimeSpan?>]: The device lock timeout in seconds.
    [IsDeviceLockEnabled <Boolean?>]: True if the device lock is enabled.
    [IsLoggingEnabled <Boolean?>]: True if logging is enabled.
    [IsPowerSavingEnabled <Boolean?>]: True if power saving is enabled.
    [IsScreenCaptureEnabled <Boolean?>]: True if screen capture is enabled.
    [IsSilentModeEnabled <Boolean?>]: True if silent mode is enabled.
    [Language <String>]: The language option for the device.
    [LockPin <String>]: The pin that unlocks the device.
Write-Only.
    [LoggingLevel <String>]: The logging level for the device.
    [NetworkConfiguration <IMicrosoftGraphTeamworkNetworkConfiguration>]: teamworkNetworkConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DefaultGateway <String>]: The default gateway is the path used to pass information when the destination is unknown to the device.
      [DomainName <String>]: The network domain of the device, for example, contoso.com.
      [HostName <String>]: The device name on a network.
      [IPAddress <String>]: The IP address is a numerical label that uniquely identifies every device connected to the internet.
      [IsDhcpEnabled <Boolean?>]: True if DHCP is enabled.
      [IsPcPortEnabled <Boolean?>]: True if the PC port is enabled.
      [PrimaryDns <String>]: A primary DNS is the first point of contact for a device that translates the hostname into an IP address.
      [SecondaryDns <String>]: A secondary DNS is used when the primary DNS is not available.
      [SubnetMask <String>]: A subnet mask is a number that distinguishes the network address and the host address within an IP address.
  [TeamsClientConfiguration <IMicrosoftGraphTeamworkTeamsClientConfiguration>]: teamworkTeamsClientConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AccountConfiguration <IMicrosoftGraphTeamworkAccountConfiguration>]: teamworkAccountConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [OnPremisesCalendarSyncConfiguration <IMicrosoftGraphTeamworkOnPremisesCalendarSyncConfiguration>]: teamworkOnPremisesCalendarSyncConfiguration
        [(Any) <Object>]: This indicates any property can be added to this object.
        [Domain <String>]: The fully qualified domain name (FQDN) of the Skype for Business Server.
Use the Exchange domain if the Skype for Business SIP domain is different from the Exchange domain of the user.
        [DomainUserName <String>]: The domain and username of the console device, for example, Seattle/RanierConf.
        [SmtpAddress <String>]: The Simple Mail Transfer Protocol (SMTP) address of the user account.
This is only required if a different user principal name (UPN) is used to sign in to Exchange other than Microsoft Teams and Skype for Business.
This is a common scenario in a hybrid environment where an on-premises Exchange server is used.
      [SupportedClient <String>]: teamworkSupportedClient
    [FeaturesConfiguration <IMicrosoftGraphTeamworkFeaturesConfiguration>]: teamworkFeaturesConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [EmailToSendLogsAndFeedback <String>]: Email address to send logs and feedback.
      [IsAutoScreenShareEnabled <Boolean?>]: True if auto screen shared is enabled.
      [IsBluetoothBeaconingEnabled <Boolean?>]: True if Bluetooth beaconing is enabled.
      [IsHideMeetingNamesEnabled <Boolean?>]: True if hiding meeting names is enabled.
      [IsSendLogsAndFeedbackEnabled <Boolean?>]: True if sending logs and feedback is enabled.

CAMERACONFIGURATION `<IMicrosoftGraphTeamworkCameraConfiguration>`: teamworkCameraConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Cameras <IMicrosoftGraphTeamworkPeripheral[]>]: 
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Display name for the peripheral.
    [ProductId <String>]: The product ID of the device.
Each product from a vendor has its own ID.
    [VendorId <String>]: The unique identifier for the vendor of the device.
Each vendor has a unique ID.
  [ContentCameraConfiguration <IMicrosoftGraphTeamworkContentCameraConfiguration>]: teamworkContentCameraConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [IsContentCameraInverted <Boolean?>]: True if the content camera is inverted.
    [IsContentCameraOptional <Boolean?>]: True if the content camera is optional.
    [IsContentEnhancementEnabled <Boolean?>]: True if the content enhancement is enabled.
  [DefaultContentCamera <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral

CREATEDBY `<IMicrosoftGraphIdentitySet>`: identitySet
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

DISPLAYCONFIGURATION `<IMicrosoftGraphTeamworkDisplayConfiguration>`: teamworkDisplayConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [ConfiguredDisplays <IMicrosoftGraphTeamworkConfiguredPeripheral[]>]: The list of configured displays.
Applicable only for Microsoft Teams Rooms devices.
    [IsOptional <Boolean?>]: True if the current peripheral is optional.
If set to false, this property is also used as part of the calculation of the health state for the device.
    [Peripheral <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [DisplayName <String>]: Display name for the peripheral.
      [ProductId <String>]: The product ID of the device.
Each product from a vendor has its own ID.
      [VendorId <String>]: The unique identifier for the vendor of the device.
Each vendor has a unique ID.
  [DisplayCount <Int32?>]: Total number of connected displays, including the inbuilt display.
Applicable only for Teams Rooms devices.
  [InBuiltDisplayScreenConfiguration <IMicrosoftGraphTeamworkDisplayScreenConfiguration>]: teamworkDisplayScreenConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [BacklightBrightness <Int32?>]: The brightness level on the device (0-100).
Not applicable for Microsoft Teams Rooms devices.
    [BacklightTimeout <TimeSpan?>]: Timeout for backlight (30-3600 secs).
Not applicable for Teams Rooms devices.
    [IsHighContrastEnabled <Boolean?>]: True if high contrast mode is enabled.
Not applicable for Teams Rooms devices.
    [IsScreensaverEnabled <Boolean?>]: True if screensaver is enabled.
Not applicable for Teams Rooms devices.
    [ScreensaverTimeout <TimeSpan?>]: Screensaver timeout from 30 to 3600 secs.
Not applicable for Teams Rooms devices.
  [IsContentDuplicationAllowed <Boolean?>]: True if content duplication is allowed.
Applicable only for Teams Rooms devices.
  [IsDualDisplayModeEnabled <Boolean?>]: True if dual display mode is enabled.
If isDualDisplayModeEnabled is true, then the content will be displayed on both front of room screens instead of just the one screen, when it is shared via the HDMI ingest module on the Microsoft Teams Rooms device.
Applicable only for Teams Rooms devices.

HARDWARECONFIGURATION `<IMicrosoftGraphTeamworkHardwareConfiguration>`: teamworkHardwareConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Compute <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Display name for the peripheral.
    [ProductId <String>]: The product ID of the device.
Each product from a vendor has its own ID.
    [VendorId <String>]: The unique identifier for the vendor of the device.
Each vendor has a unique ID.
  [HdmiIngest <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
  [ProcessorModel <String>]: The CPU model on the device.

INPUTOBJECT `<ITeamsIdentity>`: Identity Parameter
  [AssociatedTeamInfoId <String>]: The unique identifier of associatedTeamInfo
  [ChannelId <String>]: The unique identifier of channel
  [ChatId <String>]: The unique identifier of chat
  [ChatMessageHostedContentId <String>]: The unique identifier of chatMessageHostedContent
  [ChatMessageId <String>]: The unique identifier of chatMessage
  [ChatMessageId1 <String>]: The unique identifier of chatMessage
  [ConversationMemberId <String>]: The unique identifier of conversationMember
  [DayNoteId <String>]: The unique identifier of dayNote
  [DeletedChatId <String>]: The unique identifier of deletedChat
  [DeletedTeamId <String>]: The unique identifier of deletedTeam
  [DisplayName <String>]: Alternate key of teamworkCustomEmoji
  [GroupId <String>]: The unique identifier of group
  [OfferShiftRequestId <String>]: The unique identifier of offerShiftRequest
  [OpenShiftChangeRequestId <String>]: The unique identifier of openShiftChangeRequest
  [OpenShiftId <String>]: The unique identifier of openShift
  [PinnedChatMessageInfoId <String>]: The unique identifier of pinnedChatMessageInfo
  [PlanId <String>]: The unique identifier of plan
  [PlannerBucketId <String>]: The unique identifier of plannerBucket
  [PlannerGoalId <String>]: The unique identifier of plannerGoal
  [PlannerHistoryItemId <String>]: The unique identifier of plannerHistoryItem
  [PlannerPlanId <String>]: The unique identifier of plannerPlan
  [PlannerTaskChatMessageId <String>]: The unique identifier of plannerTaskChatMessage
  [PlannerTaskId <String>]: The unique identifier of plannerTask
  [ResourceSpecificPermissionGrantId <String>]: The unique identifier of resourceSpecificPermissionGrant
  [SchedulingGroupId <String>]: The unique identifier of schedulingGroup
  [SharedWithChannelTeamInfoId <String>]: The unique identifier of sharedWithChannelTeamInfo
  [ShiftId <String>]: The unique identifier of shift
  [ShiftsRoleDefinitionId <String>]: The unique identifier of shiftsRoleDefinition
  [SwapShiftsChangeRequestId <String>]: The unique identifier of swapShiftsChangeRequest
  [TargetedChatMessageId <String>]: The unique identifier of targetedChatMessage
  [TeamId <String>]: The unique identifier of team
  [TeamTemplateDefinitionId <String>]: The unique identifier of teamTemplateDefinition
  [TeamTemplateId <String>]: The unique identifier of teamTemplate
  [TeamsAppDashboardCardDefinitionId <String>]: The unique identifier of teamsAppDashboardCardDefinition
  [TeamsAppDefinitionId <String>]: The unique identifier of teamsAppDefinition
  [TeamsAppId <String>]: The unique identifier of teamsApp
  [TeamsAppInstallationId <String>]: The unique identifier of teamsAppInstallation
  [TeamsAsyncOperationId <String>]: The unique identifier of teamsAsyncOperation
  [TeamsTabId <String>]: The unique identifier of teamsTab
  [TeamworkCustomEmojiId <String>]: The unique identifier of teamworkCustomEmoji
  [TeamworkDeviceId <String>]: The unique identifier of teamworkDevice
  [TeamworkDeviceOperationId <String>]: The unique identifier of teamworkDeviceOperation
  [TeamworkSectionId <String>]: The unique identifier of teamworkSection
  [TeamworkSectionItemId <String>]: The unique identifier of teamworkSectionItem
  [TeamworkTagId <String>]: The unique identifier of teamworkTag
  [TeamworkTagMemberId <String>]: The unique identifier of teamworkTagMember
  [TimeCardId <String>]: The unique identifier of timeCard
  [TimeOffId <String>]: The unique identifier of timeOff
  [TimeOffReasonId <String>]: The unique identifier of timeOffReason
  [TimeOffRequestId <String>]: The unique identifier of timeOffRequest
  [UserId <String>]: The unique identifier of user
  [UserPrincipalName <String>]: Alternate key of user
  [UserScopeTeamsAppInstallationId <String>]: The unique identifier of userScopeTeamsAppInstallation
  [WorkforceIntegrationId <String>]: The unique identifier of workforceIntegration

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

MICROPHONECONFIGURATION `<IMicrosoftGraphTeamworkMicrophoneConfiguration>`: teamworkMicrophoneConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [DefaultMicrophone <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Display name for the peripheral.
    [ProductId <String>]: The product ID of the device.
Each product from a vendor has its own ID.
    [VendorId <String>]: The unique identifier for the vendor of the device.
Each vendor has a unique ID.
  [IsMicrophoneOptional <Boolean?>]: True if the configured microphone is optional.
False if the microphone is not optional and the health state of the device should be computed.
  [Microphones <IMicrosoftGraphTeamworkPeripheral[]>]: 

SOFTWAREVERSIONS `<IMicrosoftGraphTeamworkDeviceSoftwareVersions>`: teamworkDeviceSoftwareVersions
  [(Any) <Object>]: This indicates any property can be added to this object.
  [AdminAgentSoftwareVersion <String>]: The software version for the admin agent running on the device.
  [FirmwareSoftwareVersion <String>]: The software version for the firmware running on the device.
  [OperatingSystemSoftwareVersion <String>]: The software version for the operating system on the device.
  [PartnerAgentSoftwareVersion <String>]: The software version for the partner agent running on the device.
  [TeamsClientSoftwareVersion <String>]: The software version for the Teams client running on the device.

SPEAKERCONFIGURATION `<IMicrosoftGraphTeamworkSpeakerConfiguration>`: teamworkSpeakerConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [DefaultCommunicationSpeaker <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: Display name for the peripheral.
    [ProductId <String>]: The product ID of the device.
Each product from a vendor has its own ID.
    [VendorId <String>]: The unique identifier for the vendor of the device.
Each vendor has a unique ID.
  [DefaultSpeaker <IMicrosoftGraphTeamworkPeripheral>]: teamworkPeripheral
  [IsCommunicationSpeakerOptional <Boolean?>]: True if the communication speaker is optional.
Used to compute the health state if the communication speaker is not optional.
  [IsSpeakerOptional <Boolean?>]: True if the configured speaker is optional.
Used to compute the health state if the speaker is not optional.
  [Speakers <IMicrosoftGraphTeamworkPeripheral[]>]: 

SYSTEMCONFIGURATION `<IMicrosoftGraphTeamworkSystemConfiguration>`: teamworkSystemConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [DateTimeConfiguration <IMicrosoftGraphTeamworkDateTimeConfiguration>]: teamworkDateTimeConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DateFormat <String>]: The date format for the device.
    [OfficeHoursEndTime <String>]: The time of the day when the device is turned off.
    [OfficeHoursStartTime <String>]: The time of the day when the device is turned on.
    [TimeFormat <String>]: The time format for the device.
    [TimeZone <String>]: The time zone to which the office hours apply.
  [DefaultPassword <String>]: The default password for the device.
Write-Only.
  [DeviceLockTimeout <TimeSpan?>]: The device lock timeout in seconds.
  [IsDeviceLockEnabled <Boolean?>]: True if the device lock is enabled.
  [IsLoggingEnabled <Boolean?>]: True if logging is enabled.
  [IsPowerSavingEnabled <Boolean?>]: True if power saving is enabled.
  [IsScreenCaptureEnabled <Boolean?>]: True if screen capture is enabled.
  [IsSilentModeEnabled <Boolean?>]: True if silent mode is enabled.
  [Language <String>]: The language option for the device.
  [LockPin <String>]: The pin that unlocks the device.
Write-Only.
  [LoggingLevel <String>]: The logging level for the device.
  [NetworkConfiguration <IMicrosoftGraphTeamworkNetworkConfiguration>]: teamworkNetworkConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [DefaultGateway <String>]: The default gateway is the path used to pass information when the destination is unknown to the device.
    [DomainName <String>]: The network domain of the device, for example, contoso.com.
    [HostName <String>]: The device name on a network.
    [IPAddress <String>]: The IP address is a numerical label that uniquely identifies every device connected to the internet.
    [IsDhcpEnabled <Boolean?>]: True if DHCP is enabled.
    [IsPcPortEnabled <Boolean?>]: True if the PC port is enabled.
    [PrimaryDns <String>]: A primary DNS is the first point of contact for a device that translates the hostname into an IP address.
    [SecondaryDns <String>]: A secondary DNS is used when the primary DNS is not available.
    [SubnetMask <String>]: A subnet mask is a number that distinguishes the network address and the host address within an IP address.

TEAMSCLIENTCONFIGURATION `<IMicrosoftGraphTeamworkTeamsClientConfiguration>`: teamworkTeamsClientConfiguration
  [(Any) <Object>]: This indicates any property can be added to this object.
  [AccountConfiguration <IMicrosoftGraphTeamworkAccountConfiguration>]: teamworkAccountConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [OnPremisesCalendarSyncConfiguration <IMicrosoftGraphTeamworkOnPremisesCalendarSyncConfiguration>]: teamworkOnPremisesCalendarSyncConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Domain <String>]: The fully qualified domain name (FQDN) of the Skype for Business Server.
Use the Exchange domain if the Skype for Business SIP domain is different from the Exchange domain of the user.
      [DomainUserName <String>]: The domain and username of the console device, for example, Seattle/RanierConf.
      [SmtpAddress <String>]: The Simple Mail Transfer Protocol (SMTP) address of the user account.
This is only required if a different user principal name (UPN) is used to sign in to Exchange other than Microsoft Teams and Skype for Business.
This is a common scenario in a hybrid environment where an on-premises Exchange server is used.
    [SupportedClient <String>]: teamworkSupportedClient
  [FeaturesConfiguration <IMicrosoftGraphTeamworkFeaturesConfiguration>]: teamworkFeaturesConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [EmailToSendLogsAndFeedback <String>]: Email address to send logs and feedback.
    [IsAutoScreenShareEnabled <Boolean?>]: True if auto screen shared is enabled.
    [IsBluetoothBeaconingEnabled <Boolean?>]: True if Bluetooth beaconing is enabled.
    [IsHideMeetingNamesEnabled <Boolean?>]: True if hiding meeting names is enabled.
    [IsSendLogsAndFeedbackEnabled <Boolean?>]: True if sending logs and feedback is enabled.


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.beta.teams/update-mgbetateamworkdeviceconfiguration)






















