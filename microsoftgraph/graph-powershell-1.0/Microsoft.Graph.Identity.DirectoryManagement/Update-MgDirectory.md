---
document type: cmdlet
external help file: Microsoft.Graph.Identity.DirectoryManagement-Help.xml
HelpUri: https://learn.microsoft.com/powershell/module/microsoft.graph.identity.directorymanagement/update-mgdirectory
Locale: en-US
Module Name: Microsoft.Graph.Identity.DirectoryManagement
ms.date: 12/11/2026
PlatyPS schema version: 2024-05-01
title: Update-MgDirectory
---

# Update-MgDirectory

## SYNOPSIS

Update directory

> [!NOTE]
> To view the beta release of this cmdlet, view [Update-MgBetaDirectory](/powershell/module/Microsoft.Graph.Beta.Identity.DirectoryManagement/Update-MgBetaDirectory?view=graph-powershell-beta)

## SYNTAX

### UpdateExpanded (Default)

```
Update-MgDirectory [-ResponseHeadersVariable <string>] [-AdditionalProperties <hashtable>]
 [-AdministrativeUnits <IMicrosoftGraphAdministrativeUnit[]>]
 [-AttributeSets <IMicrosoftGraphAttributeSet[]>]
 [-CustomSecurityAttributeDefinitions <IMicrosoftGraphCustomSecurityAttributeDefinition[]>]
 [-DeletedItems <IMicrosoftGraphDirectoryObject[]>]
 [-DeviceLocalCredentials <IMicrosoftGraphDeviceLocalCredentialInfo[]>]
 [-FederationConfigurations <IMicrosoftGraphIdentityProviderBase[]>] [-Id <string>]
 [-OnPremisesSynchronization <IMicrosoftGraphOnPremisesDirectorySynchronization[]>]
 [-PublicKeyInfrastructure <IMicrosoftGraphPublicKeyInfrastructureRoot>]
 [-Recovery <IMicrosoftGraphEntraRecoveryServicesRecovery>]
 [-RemoteTenantGroups <IMicrosoftGraphRemoteTenantGroup[]>]
 [-Subscriptions <IMicrosoftGraphCompanySubscription[]>]
 [-TenantGovernance <IMicrosoftGraphTenantGovernance>] [-Break] [-Headers <IDictionary>]
 [-HttpPipelineAppend <SendAsyncStep[]>] [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>]
 [-ProxyCredential <pscredential>] [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Update

```
Update-MgDirectory -BodyParameter <IMicrosoftGraphDirectory> [-ResponseHeadersVariable <string>]
 [-Break] [-Headers <IDictionary>] [-HttpPipelineAppend <SendAsyncStep[]>]
 [-HttpPipelinePrepend <SendAsyncStep[]>] [-Proxy <uri>] [-ProxyCredential <pscredential>]
 [-ProxyUseDefaultCredentials] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

Update directory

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

### -AdministrativeUnits

Conceptual container for user and group directory objects.
To construct, see NOTES section for ADMINISTRATIVEUNITS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphAdministrativeUnit[]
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

### -AttributeSets

Group of related custom security attribute definitions.
To construct, see NOTES section for ATTRIBUTESETS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphAttributeSet[]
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

directory
To construct, see NOTES section for BODYPARAMETER properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphDirectory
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

### -CustomSecurityAttributeDefinitions

Schema of a custom security attributes (key-value pairs).
To construct, see NOTES section for CUSTOMSECURITYATTRIBUTEDEFINITIONS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphCustomSecurityAttributeDefinition[]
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

### -DeletedItems

Recently deleted items.
Read-only.
Nullable.
To construct, see NOTES section for DELETEDITEMS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphDirectoryObject[]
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

### -DeviceLocalCredentials

The credentials of the device's local administrator account backed up to Microsoft Entra ID.
To construct, see NOTES section for DEVICELOCALCREDENTIALS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphDeviceLocalCredentialInfo[]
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

### -FederationConfigurations

Configure domain federation with organizations whose identity provider (IdP) supports either the SAML or WS-Fed protocol.
To construct, see NOTES section for FEDERATIONCONFIGURATIONS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphIdentityProviderBase[]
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
Type: Microsoft.Graph.PowerShell.Runtime.SendAsyncStep[]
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
Type: Microsoft.Graph.PowerShell.Runtime.SendAsyncStep[]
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

### -OnPremisesSynchronization

A container for on-premises directory synchronization functionalities that are available for the organization.
To construct, see NOTES section for ONPREMISESSYNCHRONIZATION properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphOnPremisesDirectorySynchronization[]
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

### -PublicKeyInfrastructure

publicKeyInfrastructureRoot
To construct, see NOTES section for PUBLICKEYINFRASTRUCTURE properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphPublicKeyInfrastructureRoot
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

### -Recovery

recovery
To construct, see NOTES section for RECOVERY properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphEntraRecoveryServicesRecovery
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

### -RemoteTenantGroups

Collection of groups in remote Microsoft Entra tenants that are available in the directory.
To construct, see NOTES section for REMOTETENANTGROUPS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphRemoteTenantGroup[]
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

### -Subscriptions

List of commercial subscriptions that an organization acquired.
To construct, see NOTES section for SUBSCRIPTIONS properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphCompanySubscription[]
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

### -TenantGovernance

tenantGovernance
To construct, see NOTES section for TENANTGOVERNANCE properties and create a hash table.

```yaml
Type: Microsoft.Graph.PowerShell.Models.IMicrosoftGraphTenantGovernance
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

### Microsoft.Graph.PowerShell.Models.IMicrosoftGraphDirectory

{{ Fill in the Description }}

### System.Collections.IDictionary

{{ Fill in the Description }}

## OUTPUTS

### Microsoft.Graph.PowerShell.Models.IMicrosoftGraphDirectory

{{ Fill in the Description }}

## NOTES

COMPLEX PARAMETER PROPERTIES

To create the parameters described below, construct a hash table containing the appropriate properties.
For information on hash tables, run Get-Help about_Hash_Tables.

ADMINISTRATIVEUNITS <IMicrosoftGraphAdministrativeUnit[]>: Conceptual container for user and group directory objects.
  [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Description <String>]: An optional description for the administrative unit.
Supports $filter (eq, ne, in, startsWith), $search.
  [DisplayName <String>]: Display name for the administrative unit.
Maximum length is 256 characters.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values), $search, and $orderby.
  [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for this administrative unit.
Nullable.
    [Id <String>]: The unique identifier for an entity.
Read-only.
  [IsMemberManagementRestricted <Boolean?>]: true if members of this administrative unit should be treated as sensitive, which requires specific permissions to manage.
If not set, the default value is null and the default behavior is false.
Use this property to define administrative units with roles that don't inherit from tenant-level administrators, and where the management of individual member objects is limited to administrators scoped to a restricted management administrative unit.
This property is immutable and can't be changed later.
 For more information on how to work with restricted management administrative units, see Restricted management administrative units in Microsoft Entra ID.
  [Members <IMicrosoftGraphDirectoryObject[]>]: Users and groups that are members of this administrative unit.
Supports $expand.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
  [MembershipRule <String>]: The dynamic membership rule for the administrative unit.
For more information about the rules you can use for dynamic administrative units and dynamic groups, see Manage rules for dynamic membership groups in Microsoft Entra ID.
  [MembershipRuleProcessingState <String>]: Controls whether the dynamic membership rule is actively processed.
Set to On to activate the dynamic membership rule, or Paused to stop updating membership dynamically.
  [MembershipType <String>]: Indicates the membership type for the administrative unit.
The possible values are: dynamic, assigned.
If not set, the default value is null and the default behavior is assigned.
  [ScopedRoleMembers <IMicrosoftGraphScopedRoleMembership[]>]: Scoped-role members of this administrative unit.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [AdministrativeUnitId <String>]: Unique identifier for the administrative unit that the directory role is scoped to
    [RoleId <String>]: Unique identifier for the directory role that the member is in.
    [RoleMemberInfo <IMicrosoftGraphIdentity>]: identity
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
  [Visibility <String>]: Controls whether the administrative unit and its members are hidden or public.
Can be set to HiddenMembership.
If not set, the default value is null and the default behavior is public.
When set to HiddenMembership, only members of the administrative unit can list other members of the administrative unit.

ATTRIBUTESETS <IMicrosoftGraphAttributeSet[]>: Group of related custom security attribute definitions.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Description <String>]: Description of the attribute set.
Can be up to 128 characters long and include Unicode characters.
Can be changed later.
  [MaxAttributesPerSet <Int32?>]: Maximum number of custom security attributes that can be defined in this attribute set.
Default value is null.
If not specified, the administrator can add up to the maximum of 500 active attributes per tenant.
Can be changed later.

BODYPARAMETER `<IMicrosoftGraphDirectory>`: directory
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [AdministrativeUnits <IMicrosoftGraphAdministrativeUnit[]>]: Conceptual container for user and group directory objects.
    [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Description <String>]: An optional description for the administrative unit.
Supports $filter (eq, ne, in, startsWith), $search.
    [DisplayName <String>]: Display name for the administrative unit.
Maximum length is 256 characters.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values), $search, and $orderby.
    [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for this administrative unit.
Nullable.
      [Id <String>]: The unique identifier for an entity.
Read-only.
    [IsMemberManagementRestricted <Boolean?>]: true if members of this administrative unit should be treated as sensitive, which requires specific permissions to manage.
If not set, the default value is null and the default behavior is false.
Use this property to define administrative units with roles that don't inherit from tenant-level administrators, and where the management of individual member objects is limited to administrators scoped to a restricted management administrative unit.
This property is immutable and can't be changed later.
 For more information on how to work with restricted management administrative units, see Restricted management administrative units in Microsoft Entra ID.
    [Members <IMicrosoftGraphDirectoryObject[]>]: Users and groups that are members of this administrative unit.
Supports $expand.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
    [MembershipRule <String>]: The dynamic membership rule for the administrative unit.
For more information about the rules you can use for dynamic administrative units and dynamic groups, see Manage rules for dynamic membership groups in Microsoft Entra ID.
    [MembershipRuleProcessingState <String>]: Controls whether the dynamic membership rule is actively processed.
Set to On to activate the dynamic membership rule, or Paused to stop updating membership dynamically.
    [MembershipType <String>]: Indicates the membership type for the administrative unit.
The possible values are: dynamic, assigned.
If not set, the default value is null and the default behavior is assigned.
    [ScopedRoleMembers <IMicrosoftGraphScopedRoleMembership[]>]: Scoped-role members of this administrative unit.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [AdministrativeUnitId <String>]: Unique identifier for the administrative unit that the directory role is scoped to
      [RoleId <String>]: Unique identifier for the directory role that the member is in.
      [RoleMemberInfo <IMicrosoftGraphIdentity>]: identity
        [(Any) <Object>]: This indicates any property can be added to this object.
        [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
        [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
    [Visibility <String>]: Controls whether the administrative unit and its members are hidden or public.
Can be set to HiddenMembership.
If not set, the default value is null and the default behavior is public.
When set to HiddenMembership, only members of the administrative unit can list other members of the administrative unit.
  [AttributeSets <IMicrosoftGraphAttributeSet[]>]: Group of related custom security attribute definitions.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Description <String>]: Description of the attribute set.
Can be up to 128 characters long and include Unicode characters.
Can be changed later.
    [MaxAttributesPerSet <Int32?>]: Maximum number of custom security attributes that can be defined in this attribute set.
Default value is null.
If not specified, the administrator can add up to the maximum of 500 active attributes per tenant.
Can be changed later.
  [CustomSecurityAttributeDefinitions <IMicrosoftGraphCustomSecurityAttributeDefinition[]>]: Schema of a custom security attributes (key-value pairs).
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [AllowedValues <IMicrosoftGraphAllowedValue[]>]: Values that are predefined for this custom security attribute.
This navigation property is not returned by default and must be specified in an $expand query.
For example, /directory/customSecurityAttributeDefinitions?$expand=allowedValues.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [IsActive <Boolean?>]: Indicates whether the predefined value is active or deactivated.
If set to false, this predefined value can't be assigned to any other supported directory objects.
    [AttributeSet <String>]: Name of the attribute set.
Case insensitive.
    [Description <String>]: Description of the custom security attribute.
Can be up to 128 characters long and include Unicode characters.
Can be changed later.
    [IsCollection <Boolean?>]: Indicates whether multiple values can be assigned to the custom security attribute.
Cannot be changed later.
If type is set to Boolean, isCollection cannot be set to true.
    [IsSearchable <Boolean?>]: Indicates whether custom security attribute values are indexed for searching on objects that are assigned attribute values.
Cannot be changed later.
    [Name <String>]: Name of the custom security attribute.
Must be unique within an attribute set.
Can be up to 32 characters long and include Unicode characters.
Cannot contain spaces or special characters.
Cannot be changed later.
Case insensitive.
    [Status <String>]: Specifies whether the custom security attribute is active or deactivated.
Acceptable values are: Available and Deprecated.
Can be changed later.
    [Type <String>]: Data type for the custom security attribute values.
Supported types are: Boolean, Integer, and String.
Cannot be changed later.
    [UsePreDefinedValuesOnly <Boolean?>]: Indicates whether only predefined values can be assigned to the custom security attribute.
If set to false, free-form values are allowed.
Can later be changed from true to false, but cannot be changed from false to true.
If type is set to Boolean, usePreDefinedValuesOnly cannot be set to true.
  [DeletedItems <IMicrosoftGraphDirectoryObject[]>]: Recently deleted items.
Read-only.
Nullable.
  [DeviceLocalCredentials <IMicrosoftGraphDeviceLocalCredentialInfo[]>]: The credentials of the device's local administrator account backed up to Microsoft Entra ID.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Credentials <IMicrosoftGraphDeviceLocalCredential[]>]: The credentials of the device's local administrator account backed up to Azure Active Directory.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [AccountName <String>]: The name of the local admin account for which LAPS is enabled.
      [AccountSid <String>]: The SID of the local admin account for which LAPS is enabled.
      [BackupDateTime <DateTime?>]: When the local administrator account credential for the device object was backed up to Azure Active Directory.
      [PasswordBase64 <String>]: The password for the local administrator account that is backed up to Azure Active Directory and returned as a Base64 encoded value.
    [DeviceName <String>]: Display name of the device that the local credentials are associated with.
    [LastBackupDateTime <DateTime?>]: When the local administrator account credential was backed up to Azure Active Directory.
    [RefreshDateTime <DateTime?>]: When the local administrator account credential will be refreshed and backed up to Azure Active Directory.
  [FederationConfigurations <IMicrosoftGraphIdentityProviderBase[]>]: Configure domain federation with organizations whose identity provider (IdP) supports either the SAML or WS-Fed protocol.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [DisplayName <String>]: The display name of the identity provider.
  [OnPremisesSynchronization <IMicrosoftGraphOnPremisesDirectorySynchronization[]>]: A container for on-premises directory synchronization functionalities that are available for the organization.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [Configuration <IMicrosoftGraphOnPremisesDirectorySynchronizationConfiguration>]: onPremisesDirectorySynchronizationConfiguration
      [(Any) <Object>]: This indicates any property can be added to this object.
      [AccidentalDeletionPrevention <IMicrosoftGraphOnPremisesAccidentalDeletionPrevention>]: onPremisesAccidentalDeletionPrevention
        [(Any) <Object>]: This indicates any property can be added to this object.
        [AlertThreshold <Int32?>]: Threshold value which triggers accidental deletion prevention.
The threshold is either an absolute number of objects or a percentage number of objects.
        [SynchronizationPreventionType <String>]: onPremisesDirectorySynchronizationDeletionPreventionType
    [Features <IMicrosoftGraphOnPremisesDirectorySynchronizationFeature>]: onPremisesDirectorySynchronizationFeature
      [(Any) <Object>]: This indicates any property can be added to this object.
      [AllowOnPremUpdateOfOnPremisesObjectIdentifierEnabled <Boolean?>]: When true, allows on-premises directory sync clients to update the onPremisesObjectIdentifier property.
      [BlockCloudObjectTakeoverThroughHardMatchEnabled <Boolean?>]: Used to block cloud object takeover via source anchor hard match if enabled.
      [BlockSoftMatchEnabled <Boolean?>]: Use to block soft match for all objects if enabled for the  tenant.
Customers are encouraged to enable this feature and keep it enabled until soft matching is required again for their tenancy.
This flag should be enabled again after any soft matching has been completed and is no longer needed.
      [BypassDirSyncOverridesEnabled <Boolean?>]: When true, persists the values of Mobile and OtherMobile in on-premises AD during sync cycles instead of values of MobilePhone or AlternateMobilePhones in Microsoft Entra ID.
      [CloudPasswordPolicyForPasswordSyncedUsersEnabled <Boolean?>]: Used to indicate that cloud password policy applies to users whose passwords are synchronized from on-premises.
      [ConcurrentCredentialUpdateEnabled <Boolean?>]: Used to enable concurrent user credentials update in OrgId.
      [ConcurrentOrgIdProvisioningEnabled <Boolean?>]: Used to enable concurrent user creation in OrgId.
      [DeviceWritebackEnabled <Boolean?>]: Used to indicate that device write-back is enabled.
      [DirectoryExtensionsEnabled <Boolean?>]: Used to indicate that directory extensions are being synced from on-premises AD to Microsoft Entra ID.
      [FopeConflictResolutionEnabled <Boolean?>]: Used to indicate that for a Microsoft Forefront Online Protection for Exchange (FOPE) migrated tenant, the conflicting proxy address should be migrated over.
      [GroupWriteBackEnabled <Boolean?>]: Used to enable object-level group writeback feature for additional group types.
      [PasswordSyncEnabled <Boolean?>]: Used to indicate on-premise password synchronization is enabled.
      [PasswordWritebackEnabled <Boolean?>]: Used to indicate that writeback of password resets from Microsoft Entra ID to on-premises AD is enabled.
This property isn't in use and updating it isn't supported.
      [QuarantineUponProxyAddressesConflictEnabled <Boolean?>]: Used to indicate that we should quarantine objects with conflicting proxy address.
      [QuarantineUponUpnConflictEnabled <Boolean?>]: Used to indicate that we should quarantine objects conflicting with duplicate userPrincipalName.
      [SoftMatchOnUpnEnabled <Boolean?>]: Used to indicate that we should soft match objects based on userPrincipalName.
      [SynchronizeUpnForManagedUsersEnabled <Boolean?>]: Used to indicate that we should synchronize userPrincipalName objects for managed users with licenses.
      [UnifiedGroupWritebackEnabled <Boolean?>]: Used to indicate that Microsoft 365 Group write-back is enabled.
      [UserForcePasswordChangeOnLogonEnabled <Boolean?>]: Used to indicate that feature to force password change for a user on logon is enabled while synchronizing on-premise credentials.
      [UserWritebackEnabled <Boolean?>]: Used to indicate that user writeback is enabled.
  [PublicKeyInfrastructure <IMicrosoftGraphPublicKeyInfrastructureRoot>]: publicKeyInfrastructureRoot
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CertificateBasedAuthConfigurations <IMicrosoftGraphCertificateBasedAuthPki[]>]: The collection of public key infrastructure instances for the certificate-based authentication feature for users.
      [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CertificateAuthorities <IMicrosoftGraphCertificateAuthorityDetail[]>]: The collection of certificate authorities contained in this public key infrastructure resource.
        [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [Certificate <Byte[]>]: The public key of the certificate authority.
        [CertificateAuthorityType <String>]: certificateAuthorityType
        [CertificateRevocationListUrl <String>]: The URL to check if the certificate is revoked.
        [CreatedDateTime <DateTime?>]: The date and time when the certificate authority was created.
        [DeltaCertificateRevocationListUrl <String>]: 
        [DisplayName <String>]: The display name of the certificate authority.
        [ExpirationDateTime <DateTime?>]: The date and time when the certificate authority expires.
Supports $filter (eq) and $orderby.
        [IsIssuerHintEnabled <Boolean?>]: Indicates whether the certificate picker presents the certificate authority to the user to use for authentication.
Default value is false.
Optional.
        [Issuer <String>]: The issuer of the certificate authority.
        [IssuerSubjectKeyIdentifier <String>]: The subject key identifier of certificate authority.
        [Thumbprint <String>]: The thumbprint of certificate authority certificate.
Supports $filter (eq, startswith).
      [DisplayName <String>]: The name of the object.
Maximum length is 256 characters.
      [LastModifiedDateTime <DateTime?>]: The date and time when the object was created or last modified.
      [Status <String>]: The status of any asynchronous jobs runs on the object which can be upload or delete.
      [StatusDetails <String>]: The status details of the upload/deleted operation of PKI (Public Key Infrastructure).
  [Recovery <IMicrosoftGraphEntraRecoveryServicesRecovery>]: recovery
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
  [RemoteTenantGroups <IMicrosoftGraphRemoteTenantGroup[]>]: Collection of groups in remote Microsoft Entra tenants that are available in the directory.
    [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [RemoteGroupDisplayName <String>]: Display name of the group in the remote tenant.
    [RemoteGroupId <String>]: Unique identifier of the group in the remote tenant.
    [RemoteTenantDisplayName <String>]: Display name of the remote tenant.
    [RemoteTenantId <String>]: Unique identifier of the remote tenant.
    [RemoteTenantPrimaryDomain <String>]: Primary domain name of the remote tenant.
  [Subscriptions <IMicrosoftGraphCompanySubscription[]>]: List of commercial subscriptions that an organization acquired.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CommerceSubscriptionId <String>]: The ID of this subscription in the commerce system.
Alternate key.
    [CreatedDateTime <DateTime?>]: The date and time when this subscription was created.
The DateTimeOffset type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
    [IsTrial <Boolean?>]: Whether the subscription is a free trial or purchased.
    [NextLifecycleDateTime <DateTime?>]: The date and time when the subscription will move to the next state (as defined by the status property) if not renewed by the tenant.
The DateTimeOffset type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
    [OwnerId <String>]: The object ID of the account admin.
    [OwnerTenantId <String>]: The unique identifier for the Microsoft partner tenant that created the subscription on a customer tenant.
    [OwnerType <String>]: Indicates the entity that ownerId belongs to, for example, 'User'.
    [ServiceStatus <IMicrosoftGraphServicePlanInfo[]>]: The provisioning status of each service included in this subscription.
      [AppliesTo <String>]: The object the service plan can be assigned to.
The possible values are:User - service plan can be assigned to individual users.Company - service plan can be assigned to the entire tenant.
      [ProvisioningStatus <String>]: The provisioning status of the service plan.
The possible values are:Success - Service is fully provisioned.Disabled - Service is disabled.Error - The service plan isn't provisioned and is in an error state.PendingInput - The service isn't provisioned and is awaiting service confirmation.PendingActivation - The service is provisioned but requires explicit activation by an administrator (for example, Intune_O365 service plan)PendingProvisioning - Microsoft has added a new service to the product SKU and it isn't activated in the tenant.
      [ServicePlanId <String>]: The unique identifier of the service plan.
      [ServicePlanName <String>]: The name of the service plan.
    [SkuId <String>]: The object ID of the SKU associated with this subscription.
    [SkuPartNumber <String>]: The SKU associated with this subscription.
    [Status <String>]: The status of this subscription.
The possible values are: Enabled, Deleted, Suspended, Warning, LockedOut.
    [TotalLicenses <Int32?>]: The number of licenses included in this subscription.
  [TenantGovernance <IMicrosoftGraphTenantGovernance>]: tenantGovernance
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [GovernanceInvitations <IMicrosoftGraphGovernanceInvitation[]>]: Collection of governance invitations associated with the tenant.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CreatedDateTime <DateTime?>]: The date and time when the invitation was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
      [ExpirationDateTime <DateTime?>]: The date and time when the invitation expires.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
      [GovernedTenantId <String>]: The Microsoft Entra tenant ID of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
      [GovernedTenantName <String>]: The display name of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
      [GoverningTenantId <String>]: The Microsoft Entra tenant ID of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
      [GoverningTenantName <String>]: The display name of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
    [GovernancePolicyTemplates <IMicrosoftGraphTenantGovernancePolicyTemplate[]>]: Collection of governance policy templates associated with the tenant.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CreatedDateTime <DateTime?>]: The date and time when the template was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
      [DelegatedAdministrationRoleAssignments <IMicrosoftGraphDelegatedAdministrationRoleAssignment[]>]: A collection of delegated administration role assignments to be applied in the governed tenant when the governance relationship is established.
        [Group <IMicrosoftGraphGroup>]: group
          [(Any) <Object>]: This indicates any property can be added to this object.
          [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [AcceptedSenders <IMicrosoftGraphDirectoryObject[]>]: The list of users or groups allowed to create posts or calendar events in this group.
If this list is nonempty, then only users or groups listed here are allowed to post.
          [AccessType <String>]: groupAccessType
          [AllowExternalSenders <Boolean?>]: Indicates if people external to the organization can send messages to the group.
The default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [AppRoleAssignments <IMicrosoftGraphAppRoleAssignment[]>]: Represents the app roles granted to a group for an application.
Supports $expand.
            [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [AppRoleId <String>]: The identifier (id) for the app role that's assigned to the principal.
This app role must be exposed in the appRoles property on the resource application's service principal (resourceId).
If the resource application hasn't declared any app roles, a default app role ID of 00000000-0000-0000-0000-000000000000 can be specified to signal that the principal is assigned to the resource app without any specific app roles.
Required on create.
            [CreatedDateTime <DateTime?>]: The time when the app role assignment was created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
            [PrincipalDisplayName <String>]: The display name of the user, group, or service principal that was granted the app role assignment.
Maximum length is 256 characters.
Read-only.
Supports $filter (eq and startswith).
            [PrincipalId <String>]: The unique identifier (id) for the user, security group, or service principal being granted the app role.
Security groups with dynamic memberships are supported.
Required on create.
            [PrincipalType <String>]: The type of the assigned principal.
This can either be User, Group, or ServicePrincipal.
Read-only.
            [ResourceDisplayName <String>]: The display name of the resource app's service principal to which the assignment is made.
Maximum length is 256 characters.
            [ResourceId <String>]: The unique identifier (id) for the resource service principal for which the assignment is made.
Required on create.
Supports $filter (eq only).
          [AssignedLabels <IMicrosoftGraphAssignedLabel[]>]: The list of sensitivity label pairs (label ID, label name) associated with a Microsoft 365 group or a cloud security group.
Requires a Microsoft Entra ID P1 license.
Requires $select to retrieve.
This property can be specified during group creation or update.
However, for cloud security groups, it's immutable once set.
This property can be updated only in delegated scenarios where the caller requires both the Microsoft Graph permission and a supported administrator role.
To learn more about managing this property for Microsoft 365 vs.
cloud security groups, see Key differences from Microsoft 365 group labeling.
            [DisplayName <String>]: The display name of the label.
Read-only.
            [LabelId <String>]: The unique identifier of the label.
          [AssignedLicenses <IMicrosoftGraphAssignedLicense[]>]: The licenses that are assigned to the group.
Requires $select to retrieve.
Supports $filter (eq).
Read-only.
            [DisabledPlans <String[]>]: A collection of the unique identifiers for plans that have been disabled.
IDs are available in servicePlans > servicePlanId in the tenant's subscribedSkus or serviceStatus > servicePlanId in the tenant's companySubscription.
            [SkuId <String>]: The unique identifier for the SKU.
Corresponds to the skuId from subscribedSkus or companySubscription.
          [AutoSubscribeNewMembers <Boolean?>]: Indicates if new members added to the group are autosubscribed to receive email notifications.
You can set this property in a PATCH request for the group; don't set it in the initial POST request that creates the group.
Default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [Calendar <IMicrosoftGraphCalendar>]: calendar
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [AllowedOnlineMeetingProviders <String[]>]: Represent the online meeting service providers that can be used to create online meetings in this calendar.
The possible values are: unknown, skypeForBusiness, skypeForConsumer, teamsForBusiness.
            [CalendarPermissions <IMicrosoftGraphCalendarPermission[]>]: The permissions of the users with whom the calendar is shared.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AllowedRoles <String[]>]: List of allowed sharing or delegating permission levels for the calendar.
The possible values are: none, freeBusyRead, limitedRead, read, write, delegateWithoutPrivateEventAccess, delegateWithPrivateEventAccess, custom.
              [EmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Address <String>]: The email address of the person or entity.
                [Name <String>]: The display name of the person or entity.
              [IsInsideOrganization <Boolean?>]: True if the user in context (recipient or delegate) is inside the same organization as the calendar owner.
              [IsRemovable <Boolean?>]: True if the user can be removed from the list of recipients or delegates for the specified calendar, false otherwise.
The 'My organization' user determines the permissions other people within your organization have to the given calendar.
You can't remove 'My organization' as a share recipient to a calendar.
              [Role <String>]: calendarRoleType
            [CalendarView <IMicrosoftGraphEvent[]>]: The calendar view for the calendar.
Navigation property.
Read-only.
              [Categories <String[]>]: The categories associated with the item
              [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
              [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AllowNewTimeProposals <Boolean?>]: true if the meeting organizer allows invitees to propose a new time when responding; otherwise, false.
Optional.
The default is true.
              [Attachments <IMicrosoftGraphAttachment[]>]: The collection of FileAttachment, ItemAttachment, and referenceAttachment attachments for the event.
Navigation property.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ContentType <String>]: The MIME type.
                [IsInline <Boolean?>]: true if the attachment is an inline attachment; otherwise, false.
                [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [Name <String>]: The attachment's file name.
                [Size <Int32?>]: The length of the attachment in bytes.
              [Attendees <IMicrosoftGraphAttendee[]>]: The collection of attendees for the event.
                [Type <String>]: attendeeType
                [EmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                [ProposedNewTime <IMicrosoftGraphTimeSlot>]: timeSlot
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DateTime <String>]: A single point of time in a combined date and time representation ({date}T{time}; for example, 2017-08-29T04:00:00.0000000).
                    [TimeZone <String>]: Represents a time zone, for example, 'Pacific Standard Time'.
See below for more possible values.
                  [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                [Status <IMicrosoftGraphResponseStatus>]: responseStatus
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Response <String>]: responseType
                  [Time <DateTime?>]: The date and time when the response was returned.
It uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [Body <IMicrosoftGraphItemBody>]: itemBody
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Content <String>]: The content of the item.
                [ContentType <String>]: bodyType
              [BodyPreview <String>]: The preview of the message associated with the event.
It's in text format.
              [Calendar <IMicrosoftGraphCalendar>]: calendar
              [CancelledOccurrences <String[]>]: Contains occurrenceId property values of canceled instances in a recurring series, if the event is the series master.
Instances in a recurring series that are canceled are called canceled occurences.Requires $select to retrieve.
Only returned in a Get operation that specifies the ID (seriesMasterId property value) of a series master event.
              [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
              [ExceptionOccurrences <IMicrosoftGraphEvent[]>]: Contains the id property values of the event instances that are exceptions in a recurring series.Exceptions can differ from other occurrences in a recurring series, such as the subject, start or end times, or attendees.
Exceptions don't include canceled occurrences.Requires $select and $expand to retrieve.
Only returned in a GET operation that specifies the ID (seriesMasterId property value) of a series master event.
              [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the event.
Nullable.
              [HasAttachments <Boolean?>]: Set to true if the event has attachments.
              [HideAttendees <Boolean?>]: When set to true, each attendee only sees themselves in the meeting request and meeting Tracking list.
The default is false.
              [ICalUId <String>]: A unique identifier for an event across calendars.
This ID is different for each occurrence in a recurring series.
Read-only.
              [Importance <String>]: importance
              [Instances <IMicrosoftGraphEvent[]>]: The occurrences of a recurring series, if the event is a series master.
This property includes occurrences that are part of the recurrence pattern, and exceptions modified, but doesn't include occurrences canceled from the series.
Navigation property.
Read-only.
Nullable.
              [IsAllDay <Boolean?>]: Set to true if the event lasts all day.
If true, regardless of whether it's a single-day or multi-day event, start, and endtime must be set to midnight and be in the same time zone.
              [IsCancelled <Boolean?>]: Set to true if the event has been canceled.
              [IsDraft <Boolean?>]: Set to true if the user has updated the meeting in Outlook but hasn't sent the updates to attendees.
Set to false if all changes are sent, or if the event is an appointment without any attendees.
              [IsOnlineMeeting <Boolean?>]: True if this event has online meeting information (that is, onlineMeeting points to an onlineMeetingInfo resource), false otherwise.
Default is false (onlineMeeting is null).
Optional.
 After you set isOnlineMeeting to true, Microsoft Graph initializes onlineMeeting.
Subsequently, Outlook ignores any further changes to isOnlineMeeting, and the meeting remains available online.
              [IsOrganizer <Boolean?>]: Set to true if the calendar owner (specified by the owner property of the calendar) is the organizer of the event (specified by the organizer property of the event).
It also applies if a delegate organized the event on behalf of the owner.
              [IsReminderOn <Boolean?>]: Set to true if an alert is set to remind the user of the event.
              [Location <IMicrosoftGraphLocation>]: location
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Address <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [City <String>]: The city.
                  [CountryOrRegion <String>]: The country or region.
It's a free-format string value, for example, 'United States'.
                  [PostalCode <String>]: The postal code.
                  [State <String>]: The state.
                  [Street <String>]: The street.
                [Coordinates <IMicrosoftGraphOutlookGeoCoordinates>]: outlookGeoCoordinates
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Accuracy <Double?>]: The accuracy of the latitude and longitude.
As an example, the accuracy can be measured in meters, such as the latitude and longitude are accurate to within 50 meters.
                  [Altitude <Double?>]: The altitude of the location.
                  [AltitudeAccuracy <Double?>]: The accuracy of the altitude.
                  [Latitude <Double?>]: The latitude of the location.
                  [Longitude <Double?>]: The longitude of the location.
                [DisplayName <String>]: The name associated with the location.
                [LocationEmailAddress <String>]: Optional email address of the location.
                [LocationType <String>]: locationType
                [LocationUri <String>]: Optional URI representing the location.
                [UniqueId <String>]: For internal use only.
                [UniqueIdType <String>]: locationUniqueIdType
              [Locations <IMicrosoftGraphLocation[]>]: The locations where the event is held or attended from.
The location and locations properties always correspond with each other.
If you update the location property, any prior locations in the locations collection are removed and replaced by the new location value.
              [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the event.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Value <String[]>]: A collection of property values.
              [OnlineMeeting <IMicrosoftGraphOnlineMeetingInfo>]: onlineMeetingInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ConferenceId <String>]: The ID of the conference.
                [JoinUrl <String>]: The external link that launches the online meeting.
This is a URL that clients launch into a browser and will redirect the user to join the meeting.
                [Phones <IMicrosoftGraphPhone[]>]: All of the phone numbers associated with this conference.
                  [Language <String>]: 
                  [Number <String>]: The phone number.
                  [Region <String>]: 
                  [Type <String>]: phoneType
                [QuickDial <String>]: The preformatted quick dial for this call.
                [TollFreeNumbers <String[]>]: The toll free numbers that can be used to join the conference.
                [TollNumber <String>]: The toll number that can be used to join the conference.
              [OnlineMeetingProvider <String>]: onlineMeetingProviderType
              [OnlineMeetingUrl <String>]: A URL for an online meeting.
The property is set only when an organizer specifies in Outlook that an event is an online meeting such as Skype.
Read-only.To access the URL to join an online meeting, use joinUrl which is exposed via the onlineMeeting property of the event.
The onlineMeetingUrl property will be deprecated in the future.
              [Organizer <IMicrosoftGraphRecipient>]: recipient
                [(Any) <Object>]: This indicates any property can be added to this object.
                [EmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
              [OriginalEndTimeZone <String>]: The end time zone that was set when the event was created.
A value of tzone://Microsoft/Custom indicates that a legacy custom time zone was set in desktop Outlook.
              [OriginalStart <DateTime?>]: Represents the start time of an event when it's initially created as an occurrence or exception in a recurring series.
This property is not returned for events that are single instances.
Its date and time information is expressed in ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [OriginalStartTimeZone <String>]: The start time zone that was set when the event was created.
A value of tzone://Microsoft/Custom indicates that a legacy custom time zone was set in desktop Outlook.
              [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
                [(Any) <Object>]: This indicates any property can be added to this object.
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
                [Range <IMicrosoftGraphRecurrenceRange>]: recurrenceRange
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [EndDate <DateTime?>]: The date to stop applying the recurrence pattern.
Depending on the recurrence pattern of the event, the last occurrence of the meeting may not be this date.
Required if type is endDate.
                  [NumberOfOccurrences <Int32?>]: The number of times to repeat the event.
Required and must be positive if type is numbered.
                  [RecurrenceTimeZone <String>]: Time zone for the startDate and endDate properties.
Optional.
If not specified, the time zone of the event is used.
                  [StartDate <DateTime?>]: The date to start applying the recurrence pattern.
The first occurrence of the meeting may be this date or later, depending on the recurrence pattern of the event.
Must be the same value as the start property of the recurring event.
Required.
                  [Type <String>]: recurrenceRangeType
              [ReminderMinutesBeforeStart <Int32?>]: The number of minutes before the event start time that the reminder alert occurs.
              [ResponseRequested <Boolean?>]: Default is true, which represents the organizer would like an invitee to send a response to the event.
              [ResponseStatus <IMicrosoftGraphResponseStatus>]: responseStatus
              [Sensitivity <String>]: sensitivity
              [SeriesMasterId <String>]: The ID for the recurring series master item, if this event is part of a recurring series.
              [ShowAs <String>]: freeBusyStatus
              [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the event.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Value <String>]: A property value.
              [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
              [Subject <String>]: The text of the event's subject line.
              [TransactionId <String>]: A custom identifier specified by a client app for the server to avoid redundant POST operations in case of client retries to create the same event.
It's useful when low network connectivity causes the client to time out before receiving a response from the server for the client's prior create-event request.
After you set transactionId when creating an event, you can't change transactionId in a subsequent update.
This property is only returned in a response payload if an app has set it.
Optional.
              [Type <String>]: eventType
              [WebLink <String>]: The URL to open the event in Outlook on the web.Outlook on the web opens the event in the browser if you are signed in to your mailbox.
Otherwise, Outlook on the web prompts you to sign in.This URL can't be accessed from within an iFrame.
            [CanEdit <Boolean?>]: true if the user can write to the calendar, false otherwise.
This property is true for the user who created the calendar.
This property is also true for a user who shared a calendar and granted write access.
            [CanShare <Boolean?>]: true if the user has permission to share the calendar, false otherwise.
Only the user who created the calendar can share it.
            [CanViewPrivateItems <Boolean?>]: If true, the user can read calendar items that have been marked private, false otherwise.
            [ChangeKey <String>]: Identifies the version of the calendar object.
Every time the calendar is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
            [Color <String>]: calendarColor
            [DefaultOnlineMeetingProvider <String>]: onlineMeetingProviderType
            [Events <IMicrosoftGraphEvent[]>]: The events in the calendar.
Navigation property.
Read-only.
            [HexColor <String>]: The calendar color, expressed in a hex color code of three hexadecimal values, each ranging from 00 to FF and representing the red, green, or blue components of the color in the RGB color space.
If the user has never explicitly set a color for the calendar, this property is empty.
Read-only.
            [IsDefaultCalendar <Boolean?>]: true if this is the default calendar where new events are created by default, false otherwise.
            [IsRemovable <Boolean?>]: Indicates whether this user calendar can be deleted from the user mailbox.
            [IsTallyingResponses <Boolean?>]: Indicates whether this user calendar supports tracking of meeting responses.
Only meeting invites sent from users' primary calendars support tracking of meeting responses.
            [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the calendar.
Read-only.
Nullable.
            [Name <String>]: The calendar name.
            [Owner <IMicrosoftGraphEmailAddress>]: emailAddress
            [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the calendar.
Read-only.
Nullable.
          [CalendarView <IMicrosoftGraphEvent[]>]: The calendar view for the calendar.
Read-only.
          [Classification <String>]: Describes a classification for the group (such as low, medium, or high business impact).
Valid values for this property are defined by creating a ClassificationList setting value, based on the template definition.Returned by default.
Supports $filter (eq, ne, not, ge, le, startsWith).
          [Conversations <IMicrosoftGraphConversation[]>]: The group's conversations.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [HasAttachments <Boolean?>]: Indicates whether any of the posts within this Conversation has at least one attachment.
Supports $filter (eq, ne) and $search.
            [LastDeliveredDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
            [Preview <String>]: A short summary from the body of the latest post in this conversation.
Supports $filter (eq, ne, le, ge).
            [Threads <IMicrosoftGraphConversationThread[]>]: A collection of all the conversation threads in the conversation.
A navigation property.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [CcRecipients <IMicrosoftGraphRecipient[]>]: The Cc: recipients for the thread.
Requires $select to retrieve.
              [HasAttachments <Boolean?>]: Indicates whether any of the posts within this thread has at least one attachment.
Returned by default.
              [IsLocked <Boolean?>]: Indicates if the thread is locked.
Returned by default.
              [LastDeliveredDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.Returned by default.
              [Posts <IMicrosoftGraphPost[]>]: 
                [Categories <String[]>]: The categories associated with the item
                [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
                [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Attachments <IMicrosoftGraphAttachment[]>]: Read-only.
Nullable.
Supports $expand.
                [Body <IMicrosoftGraphItemBody>]: itemBody
                [ConversationId <String>]: Unique ID of the conversation.
Read-only.
                [ConversationThreadId <String>]: Unique ID of the conversation thread.
Read-only.
                [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the post.
Read-only.
Nullable.
Supports $expand.
                [From <IMicrosoftGraphRecipient>]: recipient
                [HasAttachments <Boolean?>]: Indicates whether the post has at least one attachment.
This is a default property.
                [InReplyTo <IMicrosoftGraphPost>]: post
                [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the post.
Read-only.
Nullable.
                [NewParticipants <IMicrosoftGraphRecipient[]>]: Conversation participants that were added to the thread as part of this post.
                [ReceivedDateTime <DateTime?>]: Specifies when the post was received.
The DateTimeOffset type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [Sender <IMicrosoftGraphRecipient>]: recipient
                [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the post.
Read-only.
Nullable.
              [Preview <String>]: A short summary from the body of the latest post in this conversation.
Returned by default.
              [ToRecipients <IMicrosoftGraphRecipient[]>]: The To: recipients for the thread.
Requires $select to retrieve.
              [Topic <String>]: The topic of the conversation.
This property can be set when the conversation is created, but it cannot be updated.
Returned by default.
              [UniqueSenders <String[]>]: All the users that sent a message to this thread.
Returned by default.
            [Topic <String>]: The topic of the conversation.
This property can be set when the conversation is created, but it cannot be updated.
            [UniqueSenders <String[]>]: All the users that sent a message to this Conversation.
          [CreatedDateTime <DateTime?>]: Timestamp of when the group was created.
The value can't be modified and is automatically populated when the group is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Read-only.
          [CreatedOnBehalfOf <IMicrosoftGraphDirectoryObject>]: directoryObject
          [Description <String>]: An optional description for the group.
Returned by default.
Supports $filter (eq, ne, not, ge, le, startsWith) and $search.
          [DisplayName <String>]: The display name for the group.
This property is required when a group is created and can't be cleared during updates.
Maximum length is 256 characters.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values), $search, and $orderby.
          [Drive <IMicrosoftGraphDrive>]: drive
            [(Any) <Object>]: This indicates any property can be added to this object.
            [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Application <IMicrosoftGraphIdentity>]: identity
              [Device <IMicrosoftGraphIdentity>]: identity
              [User <IMicrosoftGraphIdentity>]: identity
            [CreatedByUser <IMicrosoftGraphUser>]: user
              [(Any) <Object>]: This indicates any property can be added to this object.
              [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AboutMe <String>]: A freeform text entry field for the user to describe themselves.
Requires $select to retrieve.
              [AccountEnabled <Boolean?>]: true if the account is enabled; otherwise, false.
This property is required when a user is created.
Requires $select to retrieve.
Supports $filter (eq, ne, not, and in).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
              [Activities <IMicrosoftGraphUserActivity[]>]: The user's activities across devices.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ActivationUrl <String>]: Required.
URL used to launch the activity in the best native experience represented by the appId.
Might launch a web-based app if no native app exists.
                [ActivitySourceHost <String>]: Required.
URL for the domain representing the cross-platform identity mapping for the app.
Mapping is stored either as a JSON file hosted on the domain or configurable via Windows Dev Center.
The JSON file is named cross-platform-app-identifiers and is hosted at root of your HTTPS domain, either at the top level domain or include a sub domain.
For example: https://contoso.com or https://myapp.contoso.com but NOT https://myapp.contoso.com/somepath.
You must have a unique file and domain (or sub domain) per cross-platform app identity.
For example, a separate file and domain is needed for Word vs.
PowerPoint.
                [AppActivityId <String>]: Required.
The unique activity ID in the context of the app - supplied by caller and immutable thereafter.
                [AppDisplayName <String>]: Optional.
Short text description of the app used to generate the activity for use in cases when the app is not installed on the user’s local device.
                [ContentInfo <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                  [(Any) <Object>]: This indicates any property can be added to this object.
                [ContentUrl <String>]: Optional.
Used in the event the content can be rendered outside of a native or web-based app experience (for example, a pointer to an item in an RSS feed).
                [CreatedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was created on the server.
                [ExpirationDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object expired on the server.
                [FallbackUrl <String>]: Optional.
URL used to launch the activity in a web-based app, if available.
                [HistoryItems <IMicrosoftGraphActivityHistoryItem[]>]: Optional.
NavigationProperty/Containment; navigation property to the activity's historyItems.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ActiveDurationSeconds <Int32?>]: Optional.
The duration of active user engagement.
if not supplied, this is calculated from the startedDateTime and lastActiveDateTime.
                  [Activity <IMicrosoftGraphUserActivity>]: userActivity
                  [CreatedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was created on the server.
                  [ExpirationDateTime <DateTime?>]: Optional.
UTC DateTime when the activityHistoryItem will undergo hard-delete.
Can be set by the client.
                  [LastActiveDateTime <DateTime?>]: Optional.
UTC DateTime when the activityHistoryItem (activity session) was last understood as active or finished - if null, activityHistoryItem status should be Ongoing.
                  [LastModifiedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was modified on the server.
                  [StartedDateTime <DateTime?>]: Required.
UTC DateTime when the activityHistoryItem (activity session) was started.
Required for timeline history.
                  [Status <String>]: status
                  [UserTimezone <String>]: Optional.
The timezone in which the user's device used to generate the activity was located at activity creation time.
Values supplied as Olson IDs in order to support cross-platform representation.
                [LastModifiedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was modified on the server.
                [Status <String>]: status
                [UserTimezone <String>]: Optional.
The timezone in which the user's device used to generate the activity was located at activity creation time; values supplied as Olson IDs in order to support cross-platform representation.
                [VisualElements <IMicrosoftGraphVisualInfo>]: visualInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Attribution <IMicrosoftGraphImageInfo>]: imageInfo
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AddImageQuery <Boolean?>]: Optional; parameter used to indicate the server is able to render image dynamically in response to parameterization.
For example – a high contrast image
                    [AlternateText <String>]: Optional; alt-text accessible content for the image
                    [AlternativeText <String>]: 
                    [IconUrl <String>]: Optional; URI that points to an icon which represents the application used to generate the activity
                  [BackgroundColor <String>]: Optional.
Background color used to render the activity in the UI - brand color for the application source of the activity.
Must be a valid hex color
                  [Content <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                  [Description <String>]: Optional.
Longer text description of the user's unique activity (example: document name, first sentence, and/or metadata)
                  [DisplayText <String>]: Required.
Short text description of the user's unique activity (for example, document name in cases where an activity refers to document creation)
              [AdhocCalls <IMicrosoftGraphAdhocCall[]>]: Ad hoc calls associated with the user.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Recordings <IMicrosoftGraphCallRecording[]>]: The recordings of a call.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CallId <String>]: The unique identifier for the call that is related to this recording.
Read-only.
                  [Content <Byte[]>]: The content of the recording.
Read-only.
                  [ContentCorrelationId <String>]: The unique identifier that links the transcript with its corresponding recording.
Read-only.
                  [CreatedDateTime <DateTime?>]: Date and time at which the recording was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [EndDateTime <DateTime?>]: Date and time at which the recording ends.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [MeetingId <String>]: The unique identifier of the onlineMeeting related to this recording.
Read-only.
                  [MeetingOrganizer <IMicrosoftGraphIdentitySet>]: identitySet
                  [RecordingContentUrl <String>]: The URL that can be used to access the content of the recording.
Read-only.
                [Transcripts <IMicrosoftGraphCallTranscript[]>]: The transcripts of a call.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CallId <String>]: The unique identifier for the call that is related to this transcript.
Read-only.
                  [Content <Byte[]>]: The content of the transcript.
Read-only.
                  [ContentCorrelationId <String>]: The unique identifier that links the transcript with its corresponding recording.
Read-only.
                  [CreatedDateTime <DateTime?>]: Date and time at which the transcript was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [EndDateTime <DateTime?>]: Date and time at which the transcription ends.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [MeetingId <String>]: The unique identifier of the online meeting related to this transcript.
Read-only.
                  [MeetingOrganizer <IMicrosoftGraphIdentitySet>]: identitySet
                  [MetadataContent <Byte[]>]: The time-aligned metadata of the utterances in the transcript.
Read-only.
                  [TranscriptContentUrl <String>]: The URL that can be used to access the content of the transcript.
Read-only.
              [AgeGroup <String>]: Sets the age group of the user.
Allowed values: null, Minor, NotAdult, and Adult.
For more information, see legal age group property definitions.
Requires $select to retrieve.
Supports $filter (eq, ne, not, and in).
              [AgreementAcceptances <IMicrosoftGraphAgreementAcceptance[]>]: The user's terms of use acceptance statuses.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AgreementFileId <String>]: The identifier of the agreement file accepted by the user.
                [AgreementId <String>]: The identifier of the agreement.
                [DeviceDisplayName <String>]: The display name of the device used for accepting the agreement.
                [DeviceId <String>]: The unique identifier of the device used for accepting the agreement.
Supports $filter (eq) and eq for null values.
                [DeviceOSType <String>]: The operating system used to accept the agreement.
                [DeviceOSVersion <String>]: The operating system version of the device used to accept the agreement.
                [ExpirationDateTime <DateTime?>]: The expiration date time of the acceptance.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Supports $filter (eq, ge, le) and eq for null values.
                [RecordedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [State <String>]: agreementAcceptanceState
                [UserDisplayName <String>]: Display name of the user when the acceptance was recorded.
                [UserEmail <String>]: Email of the user when the acceptance was recorded.
                [UserId <String>]: The identifier of the user who accepted the agreement.
Supports $filter (eq).
                [UserPrincipalName <String>]: UPN of the user when the acceptance was recorded.
              [AppRoleAssignments <IMicrosoftGraphAppRoleAssignment[]>]: Represents the app roles a user is granted for an application.
Supports $expand.
              [AssignedLicenses <IMicrosoftGraphAssignedLicense[]>]: The licenses that are assigned to the user, including inherited (group-based) licenses.
This property doesn't differentiate between directly assigned and inherited licenses.
Use the licenseAssignmentStates property to identify the directly assigned and inherited licenses.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, not, /$count eq 0, /$count ne 0).
              [AssignedPlans <IMicrosoftGraphAssignedPlan[]>]: The plans that are assigned to the user.
Read-only.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq and not).
                [AssignedDateTime <DateTime?>]: The date and time at which the plan was assigned.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [CapabilityStatus <String>]: Condition of the capability assignment.
The possible values are Enabled, Warning, Suspended, Deleted, LockedOut.
See a detailed description of each value.
                [Service <String>]: The name of the service; for example, exchange.
                [ServicePlanId <String>]: A GUID that identifies the service plan.
For a complete list of GUIDs and their equivalent friendly service names, see Product names and service plan identifiers for licensing.
              [Authentication <IMicrosoftGraphAuthentication>]: authentication
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [EmailMethods <IMicrosoftGraphEmailAuthenticationMethod[]>]: The email address registered to a user for authentication.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [EmailAddress <String>]: The email address registered to this user.
                [ExternalAuthenticationMethods <IMicrosoftGraphExternalAuthenticationMethod[]>]: Represents the external MFA registered to a user for authentication using an external identity provider.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ConfigurationId <String>]: A unique identifier used to manage the external auth method within Microsoft Entra ID.
                  [DisplayName <String>]: Custom name given to the registered external MFA.
                [Fido2Methods <IMicrosoftGraphFido2AuthenticationMethod[]>]: Represents the FIDO2 security keys registered to a user for authentication.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AaGuid <String>]: Authenticator Attestation GUID, an identifier that indicates the type (such as make and model) of the authenticator.
                  [AttestationCertificates <String[]>]: The attestation certificate or certificates attached to this passkey.
                  [AttestationLevel <String>]: attestationLevel
                  [DisplayName <String>]: The display name of the key as given by the user.
                  [Model <String>]: The manufacturer-assigned model of the FIDO2 passkey.
                  [PasskeyType <String>]: passkeyType
                  [PublicKeyCredential <IMicrosoftGraphWebauthnPublicKeyCredential>]: webauthnPublicKeyCredential
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ClientExtensionResults <IMicrosoftGraphWebauthnAuthenticationExtensionsClientOutputs>]: webauthnAuthenticationExtensionsClientOutputs
                      [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The credential ID created by the WebAuthn Authenticator.
This value is Base64URL-encoded without padding.
                    [Response <IMicrosoftGraphWebauthnAuthenticatorAttestationResponse>]: webauthnAuthenticatorAttestationResponse
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [AttestationObject <String>]: A CBOR-encoded attestation object containing the authenticator data and attestation statement.
This value is Base64URL-encoded without padding.
                      [ClientDataJson <String>]: Contains the JSON-compatible serialization of client data passed to the authenticator by the client.
This value is Base64URL-encoded without padding.
                [Methods <IMicrosoftGraphAuthenticationMethod[]>]: Represents all authentication methods registered to a user.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [MicrosoftAuthenticatorMethods <IMicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod[]>]: The details of the Microsoft Authenticator app registered to a user for authentication.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Device <IMicrosoftGraphDevice>]: device
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AccountEnabled <Boolean?>]: true if the account is enabled; otherwise, false.
Required.
Default is true.
 Supports $filter (eq, ne, not, in).
Only callers with at least the Cloud Device Administrator role can set this property.
                    [AlternativeSecurityIds <IMicrosoftGraphAlternativeSecurityId[]>]: For internal use only.
Not nullable.
Supports $filter (eq, not, ge, le).
                      [IdentityProvider <String>]: For internal use only.
                      [Key <Byte[]>]: For internal use only.
                      [Type <Int32?>]: For internal use only.
                    [ApproximateLastSignInDateTime <DateTime?>]: The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
Supports $filter (eq, ne, not, ge, le, and eq on null values) and $orderby.
                    [ComplianceExpirationDateTime <DateTime?>]: The timestamp when the device is no longer deemed compliant.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [DeviceCategory <String>]: User-defined property set by Intune to automatically add devices to groups and simplify managing devices.
                    [DeviceId <String>]: Unique identifier set by Azure Device Registration Service at the time of registration.
This alternate key can be used to reference the device object.
Supports $filter (eq, ne, not, startsWith).
                    [DeviceMetadata <String>]: For internal use only.
Set to null.
                    [DeviceOwnership <String>]: Ownership of the device.
Intune sets this property.
The possible values are: unknown, company, personal.
                    [DeviceVersion <Int32?>]: For internal use only.
                    [DisplayName <String>]: The display name for the device.
Maximum length is 256 characters.
Required.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values), $search, and $orderby.
                    [EnrollmentProfileName <String>]: Enrollment profile applied to the device.
For example, Apple Device Enrollment Profile, Device enrollment - Corporate device identifiers, or Windows Autopilot profile name.
This property is set by Intune.
                    [EnrollmentType <String>]: Enrollment type of the device.
Intune sets this property.
The possible values are: unknown, userEnrollment, deviceEnrollmentManager, appleBulkWithUser, appleBulkWithoutUser, windowsAzureADJoin, windowsBulkUserless, windowsAutoEnrollment, windowsBulkAzureDomainJoin, windowsCoManagement, windowsAzureADJoinUsingDeviceAuth,appleUserEnrollment, appleUserEnrollmentWithServiceAccount.
NOTE: This property might return other values apart from those listed.
                    [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the device.
Read-only.
Nullable.
                    [IsCompliant <Boolean?>]: true if the device complies with Mobile Device Management (MDM) policies; otherwise, false.
Read-only.
This can only be updated by Intune for any device OS type or by an approved MDM app for Windows OS devices.
Supports $filter (eq, ne, not).
                    [IsManaged <Boolean?>]: true if the device is managed by a Mobile Device Management (MDM) app; otherwise, false.
This can only be updated by Intune for any device OS type or by an approved MDM app for Windows OS devices.
Supports $filter (eq, ne, not).
                    [IsManagementRestricted <Boolean?>]: Indicates whether the device is a member of a restricted management administrative unit.
If not set, the default value is null and the default behavior is false.
Read-only.
 To manage a device that's a member of a restricted management administrative unit, the administrator or calling app must be assigned a Microsoft Entra role at the scope of the restricted management administrative unit.
Requires $select to retrieve.
                    [IsRooted <Boolean?>]: true if the device is rooted or jail-broken.
This property can only be updated by Intune.
                    [ManagementType <String>]: The management channel of the device.
This property is set by Intune.
The possible values are: eas, mdm, easMdm, intuneClient, easIntuneClient, configurationManagerClient, configurationManagerClientMdm, configurationManagerClientMdmEas, unknown, jamf, googleCloudDevicePolicyController.
                    [Manufacturer <String>]: Manufacturer of the device.
Read-only.
                    [MdmAppId <String>]: Application identifier used to register device into MDM.
Read-only.
Supports $filter (eq, ne, not, startsWith).
                    [MemberOf <IMicrosoftGraphDirectoryObject[]>]: Groups and administrative units that this device is a member of.
Read-only.
Nullable.
Supports $expand.
                    [Model <String>]: Model of the device.
Read-only.
                    [OnPremisesLastSyncDateTime <DateTime?>]: The last time at which the object was synced with the on-premises directory.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z Read-only.
Supports $filter (eq, ne, not, ge, le, in).
                    [OnPremisesSecurityIdentifier <String>]: The on-premises security identifier (SID) for the user who was synchronized from on-premises to the cloud.
Read-only.
Requires $select to retrieve.
Supports $filter (eq).
                    [OnPremisesSyncEnabled <Boolean?>]: true if this object is synced from an on-premises directory; false if this object was originally synced from an on-premises directory but is no longer synced; null if this object has never been synced from an on-premises directory (default).
Read-only.
Supports $filter (eq, ne, not, in, and eq on null values).
                    [OperatingSystem <String>]: The type of operating system on the device.
Required.
Supports $filter (eq, ne, not, ge, le, startsWith, and eq on null values).
                    [OperatingSystemVersion <String>]: The version of the operating system on the device.
Required.
Supports $filter (eq, ne, not, ge, le, startsWith, and eq on null values).
                    [PhysicalIds <String[]>]: For internal use only.
Not nullable.
Supports $filter (eq, not, ge, le, startsWith,/$count eq 0, /$count ne 0).
                    [ProfileType <String>]: The profile type of the device.
Possible values: RegisteredDevice (default), SecureVM, Printer, Shared, IoT.
                    [RegisteredOwners <IMicrosoftGraphDirectoryObject[]>]: The user that cloud joined the device or registered their personal device.
The registered owner is set at the time of registration.
Read-only.
Nullable.
Supports $expand.
                    [RegisteredUsers <IMicrosoftGraphDirectoryObject[]>]: Collection of registered users of the device.
For cloud joined devices and registered personal devices, registered users are set to the same value as registered owners at the time of registration.
Read-only.
Nullable.
Supports $expand.
                    [RegistrationDateTime <DateTime?>]: Date and time of when the device was registered.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [SystemLabels <String[]>]: List of labels applied to the device by the system.
Supports $filter (/$count eq 0, /$count ne 0).
                    [TransitiveMemberOf <IMicrosoftGraphDirectoryObject[]>]: Groups and administrative units that the device is a member of.
This operation is transitive.
Supports $expand.
                    [TrustType <String>]: Type of trust for the joined device.
Read-only.
Possible values:  Workplace (indicates bring your own personal devices), AzureAd (Cloud-only joined devices), ServerAd (on-premises domain joined devices joined to Microsoft Entra ID).
For more information, see Introduction to device management in Microsoft Entra ID.
Supports $filter (eq, ne, not, in).
                  [DeviceTag <String>]: Tags containing app metadata.
                  [DisplayName <String>]: The name of the device on which this app is registered.
                  [PhoneAppVersion <String>]: Numerical version of this instance of the Authenticator app.
                [Operations <IMicrosoftGraphLongRunningOperation[]>]: Represents the status of a long-running operation, such as a password reset operation.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CreatedDateTime <DateTime?>]: The start time of the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                  [LastActionDateTime <DateTime?>]: The time of the last action in the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                  [ResourceLocation <String>]: URI of the resource that the operation is performed on.
                  [Status <String>]: longRunningOperationStatus
                  [StatusDetail <String>]: Details about the status of the operation.
                [PasswordMethods <IMicrosoftGraphPasswordAuthenticationMethod[]>]: Represents the password registered to a user for authentication.
For security, the password itself is never returned in the object, but action can be taken to reset a password.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Password <String>]: For security, the password is always returned as null from a LIST or GET operation.
                [PhoneMethods <IMicrosoftGraphPhoneAuthenticationMethod[]>]: The phone numbers registered to a user for authentication.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [PhoneNumber <String>]: The phone number to text or call for authentication.
Phone numbers use the format +{country code} {number}x{extension}, with extension optional.
For example, +1 5555551234 or +1 5555551234x123 are valid.
Numbers are rejected when creating or updating if they don't match the required format.
                  [PhoneType <String>]: authenticationPhoneType
                  [SmsSignInState <String>]: authenticationMethodSignInState
                [PlatformCredentialMethods <IMicrosoftGraphPlatformCredentialAuthenticationMethod[]>]: Represents a platform credential instance registered to a user on Mac OS.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Device <IMicrosoftGraphDevice>]: device
                  [DisplayName <String>]: The name of the device on which Platform Credential is registered.
                  [KeyStrength <String>]: authenticationMethodKeyStrength
                  [Platform <String>]: authenticationMethodPlatform
                [ResourceAccountKeyAuthenticationMethods <IMicrosoftGraphResourceAccountKeyAuthenticationMethod[]>]: Represents the resource account key credentials registered to a user for authentication on shared devices.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Device <IMicrosoftGraphDevice>]: device
                  [DisplayName <String>]: The display name of the resource account key credential as shown in the Teams Room interface.
                [SoftwareOathMethods <IMicrosoftGraphSoftwareOathAuthenticationMethod[]>]: The software OATH time-based one-time password (TOTP) applications registered to a user for authentication.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [SecretKey <String>]: The secret key of the method.
Always returns null.
                [TemporaryAccessPassMethods <IMicrosoftGraphTemporaryAccessPassAuthenticationMethod[]>]: Represents a Temporary Access Pass registered to a user for authentication through time-limited passcodes.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [IsUsable <Boolean?>]: The state of the authentication method that indicates whether it's currently usable by the user.
                  [IsUsableOnce <Boolean?>]: Determines whether the pass is limited to a one-time use.
If true, the pass can be used once; if false, the pass can be used multiple times within the Temporary Access Pass lifetime.
                  [LifetimeInMinutes <Int32?>]: The lifetime of the Temporary Access Pass in minutes starting at startDateTime.
Must be between 10 and 43200 inclusive (equivalent to 30 days).
                  [MethodUsabilityReason <String>]: Details about the usability state (isUsable).
Reasons can include: EnabledByPolicy, DisabledByPolicy, Expired, NotYetValid, OneTimeUsed.
                  [StartDateTime <DateTime?>]: The date and time when the Temporary Access Pass becomes available to use and when isUsable is true is enforced.
                  [TemporaryAccessPass <String>]: The Temporary Access Pass used to authenticate.
Returned only on creation of a new temporaryAccessPassAuthenticationMethod object; Hidden in subsequent read operations and returned as null with GET.
                [WindowsHelloForBusinessMethods <IMicrosoftGraphWindowsHelloForBusinessAuthenticationMethod[]>]: Represents the Windows Hello for Business authentication method registered to a user for authentication.
                  [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Device <IMicrosoftGraphDevice>]: device
                  [DisplayName <String>]: The name of the device on which Windows Hello for Business is registered
                  [KeyStrength <String>]: authenticationMethodKeyStrength
              [AuthorizationInfo <IMicrosoftGraphAuthorizationInfo>]: authorizationInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [CertificateUserIds <String[]>]: 
              [Birthday <DateTime?>]: The birthday of the user.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014, is 2014-01-01T00:00:00Z.
Requires $select to retrieve.
              [BusinessPhones <String[]>]: The telephone numbers for the user.
NOTE: Although it's a string collection, only one number can be set for this property.
Read-only for users synced from the on-premises directory.
Returned by default.
Supports $filter (eq, not, ge, le, startsWith).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
              [Calendar <IMicrosoftGraphCalendar>]: calendar
              [CalendarGroups <IMicrosoftGraphCalendarGroup[]>]: The user's calendar groups.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Calendars <IMicrosoftGraphCalendar[]>]: The calendars in the calendar group.
Navigation property.
Read-only.
Nullable.
                [ChangeKey <String>]: Identifies the version of the calendar group.
Every time the calendar group is changed, ChangeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
                [ClassId <String>]: The class identifier.
Read-only.
                [Name <String>]: The group name.
              [CalendarView <IMicrosoftGraphEvent[]>]: The calendar view for the calendar.
Read-only.
Nullable.
              [Calendars <IMicrosoftGraphCalendar[]>]: The user's calendars.
Read-only.
Nullable.
              [Chats <IMicrosoftGraphChat[]>]: 
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ChatType <String>]: chatType
                [CreatedDateTime <DateTime?>]: Date and time at which the chat was created.
Read-only.
                [InstalledApps <IMicrosoftGraphTeamsAppInstallation[]>]: A collection of all the apps in the chat.
Nullable.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ConsentedPermissionSet <IMicrosoftGraphTeamsAppPermissionSet>]: teamsAppPermissionSet
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ResourceSpecificPermissions <IMicrosoftGraphTeamsAppResourceSpecificPermission[]>]: A collection of resource-specific permissions.
                      [PermissionType <String>]: teamsAppResourceSpecificPermissionType
                      [PermissionValue <String>]: The name of the resource-specific permission.
                  [TeamsApp <IMicrosoftGraphTeamsApp>]: teamsApp
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AppDefinitions <IMicrosoftGraphTeamsAppDefinition[]>]: The details for each version of the app.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Authorization <IMicrosoftGraphTeamsAppAuthorization>]: teamsAppAuthorization
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [ClientAppId <String>]: The registration ID of the Microsoft Entra app ID associated with the teamsApp.
                        [RequiredPermissionSet <IMicrosoftGraphTeamsAppPermissionSet>]: teamsAppPermissionSet
                      [Bot <IMicrosoftGraphTeamworkBot>]: teamworkBot
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [Description <String>]: Verbose description of the application.
                      [DisplayName <String>]: The name of the app provided by the app developer.
                      [LastModifiedDateTime <DateTime?>]: 
                      [PublishingState <String>]: teamsAppPublishingState
                      [ShortDescription <String>]: Short description of the application.
                      [TeamsAppId <String>]: The ID from the Teams app manifest.
                      [Version <String>]: The version number of the application.
                    [DisplayName <String>]: The name of the catalog app provided by the app developer in the Microsoft Teams zip app package.
                    [DistributionMethod <String>]: teamsAppDistributionMethod
                    [ExternalId <String>]: The ID of the catalog provided by the app developer in the Microsoft Teams zip app package.
                  [TeamsAppDefinition <IMicrosoftGraphTeamsAppDefinition>]: teamsAppDefinition
                [IsHiddenForAllMembers <Boolean?>]: Indicates whether the chat is hidden for all its members.
Read-only.
                [LastMessagePreview <IMicrosoftGraphChatMessageInfo>]: chatMessageInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Body <IMicrosoftGraphItemBody>]: itemBody
                  [CreatedDateTime <DateTime?>]: Date time object representing the time at which message was created.
                  [EventDetail <IMicrosoftGraphEventMessageDetail>]: eventMessageDetail
                    [(Any) <Object>]: This indicates any property can be added to this object.
                  [From <IMicrosoftGraphChatMessageFromIdentitySet>]: chatMessageFromIdentitySet
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Application <IMicrosoftGraphIdentity>]: identity
                    [Device <IMicrosoftGraphIdentity>]: identity
                    [User <IMicrosoftGraphIdentity>]: identity
                  [IsDeleted <Boolean?>]: If set to true, the original message has been deleted.
                  [MessageType <String>]: chatMessageType
                [LastUpdatedDateTime <DateTime?>]: Date and time at which the chat was renamed or the list of members was last changed.
Read-only.
                [Members <IMicrosoftGraphConversationMember[]>]: A collection of all the members in the chat.
Nullable.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DisplayName <String>]: The display name of the user.
                  [Roles <String[]>]: The roles for that user.
This property contains more qualifiers only when relevant - for example, if the member has owner privileges, the roles property contains owner as one of the values.
Similarly, if the member is an in-tenant guest, the roles property contains guest as one of the values.
A basic member shouldn't have any values specified in the roles property.
An Out-of-tenant external member is assigned the owner role.
                  [VisibleHistoryStartDateTime <DateTime?>]: The timestamp denoting how far back a conversation's history is shared with the conversation member.
This property is settable only for members of a chat.
                [Messages <IMicrosoftGraphChatMessage[]>]: A collection of all the messages in the chat.
Nullable.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Attachments <IMicrosoftGraphChatMessageAttachment[]>]: References to attached objects like files, tabs, meetings etc.
                    [Content <String>]: The content of the attachment.
If the attachment is a rich card, set the property to the rich card object.
This property and contentUrl are mutually exclusive.
                    [ContentType <String>]: The media type of the content attachment.
The possible values are: reference: The attachment is a link to another file.
Populate the contentURL with the link to the object.forwardedMessageReference: The attachment is a reference to a forwarded message.
Populate the content with the original message context.Any contentType that is supported by the Bot Framework's Attachment object.application/vnd.microsoft.card.codesnippet: A code snippet.
application/vnd.microsoft.card.announcement: An announcement header.
                    [ContentUrl <String>]: The URL for the content of the attachment.
                    [Id <String>]: Read-only.
The unique ID of the attachment.
                    [Name <String>]: The name of the attachment.
                    [TeamsAppId <String>]: The ID of the Teams app that is associated with the attachment.
The property is used to attribute a Teams message card to the specified app.
                    [ThumbnailUrl <String>]: The URL to a thumbnail image that the channel can use if it supports using an alternative, smaller form of content or contentUrl.
For example, if you set contentType to application/word and set contentUrl to the location of the Word document, you might include a thumbnail image that represents the document.
The channel could display the thumbnail image instead of the document.
When the user selects the image, the channel would open the document.
                  [Body <IMicrosoftGraphItemBody>]: itemBody
                  [ChannelIdentity <IMicrosoftGraphChannelIdentity>]: channelIdentity
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ChannelId <String>]: The identity of the channel in which the message was posted.
                    [TeamId <String>]: The identity of the team in which the message was posted.
                  [ChatId <String>]: If the message was sent in a chat, represents the identity of the chat.
                  [CreatedDateTime <DateTime?>]: Timestamp of when the chat message was created.
                  [DeletedDateTime <DateTime?>]: Read-only.
Timestamp at which the chat message was deleted, or null if not deleted.
                  [Etag <String>]: Read-only.
Version number of the chat message.
                  [EventDetail <IMicrosoftGraphEventMessageDetail>]: eventMessageDetail
                  [From <IMicrosoftGraphChatMessageFromIdentitySet>]: chatMessageFromIdentitySet
                  [HostedContents <IMicrosoftGraphChatMessageHostedContent[]>]: Content in a message hosted by Microsoft Teams - for example, images or code snippets.
                    [ContentBytes <Byte[]>]: Write only.
Bytes for the hosted content (such as images).
                    [ContentType <String>]: Write only.
Content type.
such as image/png, image/jpg.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Importance <String>]: chatMessageImportance
                  [LastEditedDateTime <DateTime?>]: Read-only.
Timestamp when edits to the chat message were made.
Triggers an 'Edited' flag in the Teams UI.
If no edits are made the value is null.
                  [LastModifiedDateTime <DateTime?>]: Read-only.
Timestamp when the chat message is created (initial setting) or modified, including when a reaction is added or removed.
                  [Locale <String>]: Locale of the chat message set by the client.
Always set to en-us.
                  [Mentions <IMicrosoftGraphChatMessageMention[]>]: List of entities mentioned in the chat message.
Supported entities are: user, bot, team, channel, chat, and tag.
                    [Id <Int32?>]: Index of an entity being mentioned in the specified chatMessage.
Matches the {index} value in the corresponding `<at id='{index}'>` tag in the message body.
                    [MentionText <String>]: String used to represent the mention.
For example, a user's display name, a team name.
                    [Mentioned <IMicrosoftGraphChatMessageMentionedIdentitySet>]: chatMessageMentionedIdentitySet
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Application <IMicrosoftGraphIdentity>]: identity
                      [Device <IMicrosoftGraphIdentity>]: identity
                      [User <IMicrosoftGraphIdentity>]: identity
                      [Conversation <IMicrosoftGraphTeamworkConversationIdentity>]: teamworkConversationIdentity
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                        [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                        [ConversationIdentityType <String>]: teamworkConversationIdentityType
                  [MessageHistory <IMicrosoftGraphChatMessageHistoryItem[]>]: List of activity history of a message item, including modification time and actions, such as reactionAdded, reactionRemoved, or reaction changes, on the message.
                    [Actions <String>]: chatMessageActions
                    [ModifiedDateTime <DateTime?>]: The date and time when the message was modified.
                    [Reaction <IMicrosoftGraphChatMessageReaction>]: chatMessageReaction
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [CreatedDateTime <DateTime?>]: The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                      [DisplayName <String>]: The name of the reaction.
                      [ReactionContentUrl <String>]: The hosted content URL for the custom reaction type.
                      [ReactionType <String>]: The reaction type.
Supported values include Unicode characters, custom, and some backward-compatible reaction types, such as like, angry, sad, laugh, heart, and surprised.
                      [User <IMicrosoftGraphChatMessageReactionIdentitySet>]: chatMessageReactionIdentitySet
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Application <IMicrosoftGraphIdentity>]: identity
                        [Device <IMicrosoftGraphIdentity>]: identity
                        [User <IMicrosoftGraphIdentity>]: identity
                  [MessageType <String>]: chatMessageType
                  [PolicyViolation <IMicrosoftGraphChatMessagePolicyViolation>]: chatMessagePolicyViolation
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DlpAction <String>]: chatMessagePolicyViolationDlpActionTypes
                    [JustificationText <String>]: Justification text provided by the sender of the message when overriding a policy violation.
                    [PolicyTip <IMicrosoftGraphChatMessagePolicyViolationPolicyTip>]: chatMessagePolicyViolationPolicyTip
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [ComplianceUrl <String>]: The URL a user can visit to read about the data loss prevention policies for the organization.
(ie, policies about what users shouldn't say in chats)
                      [GeneralText <String>]: Explanatory text shown to the sender of the message.
                      [MatchedConditionDescriptions <String[]>]: The list of improper data in the message that was detected by the data loss prevention app.
Each DLP app defines its own conditions, examples include 'Credit Card Number' and 'Social Security Number'.
                    [UserAction <String>]: chatMessagePolicyViolationUserActionTypes
                    [VerdictDetails <String>]: chatMessagePolicyViolationVerdictDetailsTypes
                  [Reactions <IMicrosoftGraphChatMessageReaction[]>]: Reactions for this chat message (for example, Like).
                  [Replies <IMicrosoftGraphChatMessage[]>]: Replies for a specified message.
Supports $expand for channel messages.
                  [ReplyToId <String>]: Read-only.
ID of the parent chat message or root chat message of the thread.
(Only applies to chat messages in channels, not chats.)
                  [Subject <String>]: The subject of the chat message, in plaintext.
                  [Summary <String>]: Summary text of the chat message that could be used for push notifications and summary views or fall back views.
Only applies to channel chat messages, not chat messages in a chat.
                  [WebUrl <String>]: Read-only.
Link to the message in Microsoft Teams.
                [MigrationMode <String>]: migrationMode
                [OnlineMeetingInfo <IMicrosoftGraphTeamworkOnlineMeetingInfo>]: teamworkOnlineMeetingInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [CalendarEventId <String>]: The identifier of the calendar event associated with the meeting.
                  [JoinWebUrl <String>]: The URL that users click to join or uniquely identify the meeting.
                  [Organizer <IMicrosoftGraphTeamworkUserIdentity>]: teamworkUserIdentity
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                    [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                    [UserIdentityType <String>]: teamworkUserIdentityType
                [OriginalCreatedDateTime <DateTime?>]: Timestamp of the original creation time for the chat.
The value is null if the chat never entered migration mode.
                [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: A collection of permissions granted to apps for the chat.
                  [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ClientAppId <String>]: ID of the service principal of the Microsoft Entra app that has been granted access.
Read-only.
                  [ClientId <String>]: ID of the Microsoft Entra app that has been granted access.
Read-only.
                  [Permission <String>]: The name of the resource-specific permission.
Read-only.
                  [PermissionType <String>]: The type of permission.
The possible values are: Application, Delegated.
Read-only.
                  [ResourceAppId <String>]: ID of the Microsoft Entra app that is hosting the resource.
Read-only.
                [PinnedMessages <IMicrosoftGraphPinnedChatMessageInfo[]>]: A collection of all the pinned messages in the chat.
Nullable.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Message <IMicrosoftGraphChatMessage>]: chatMessage
                [Tabs <IMicrosoftGraphTeamsTab[]>]: A collection of all the tabs in the chat.
Nullable.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Configuration <IMicrosoftGraphTeamsTabConfiguration>]: teamsTabConfiguration
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ContentUrl <String>]: Url used for rendering tab contents in Teams.
Required.
                    [EntityId <String>]: Identifier for the entity hosted by the tab provider.
                    [RemoveUrl <String>]: Url called by Teams client when a Tab is removed using the Teams Client.
                    [WebsiteUrl <String>]: Url for showing tab contents outside of Teams.
                  [DisplayName <String>]: Name of the tab.
                  [TeamsApp <IMicrosoftGraphTeamsApp>]: teamsApp
                  [WebUrl <String>]: Deep link URL of the tab instance.
Read-only.
                [TargetedMessages <IMicrosoftGraphTargetedChatMessage[]>]: A collection of targeted messages in the chat that are visible only to specific users.
Nullable.
You can't expand this relationship using $expand.
Targeted messages can also be retrieved via the userTeamwork: getAllTargetedMessages API.
                  [Attachments <IMicrosoftGraphChatMessageAttachment[]>]: References to attached objects like files, tabs, meetings etc.
                  [Body <IMicrosoftGraphItemBody>]: itemBody
                  [ChannelIdentity <IMicrosoftGraphChannelIdentity>]: channelIdentity
                  [ChatId <String>]: If the message was sent in a chat, represents the identity of the chat.
                  [CreatedDateTime <DateTime?>]: Timestamp of when the chat message was created.
                  [DeletedDateTime <DateTime?>]: Read-only.
Timestamp at which the chat message was deleted, or null if not deleted.
                  [Etag <String>]: Read-only.
Version number of the chat message.
                  [EventDetail <IMicrosoftGraphEventMessageDetail>]: eventMessageDetail
                  [From <IMicrosoftGraphChatMessageFromIdentitySet>]: chatMessageFromIdentitySet
                  [HostedContents <IMicrosoftGraphChatMessageHostedContent[]>]: Content in a message hosted by Microsoft Teams - for example, images or code snippets.
                  [Importance <String>]: chatMessageImportance
                  [LastEditedDateTime <DateTime?>]: Read-only.
Timestamp when edits to the chat message were made.
Triggers an 'Edited' flag in the Teams UI.
If no edits are made the value is null.
                  [LastModifiedDateTime <DateTime?>]: Read-only.
Timestamp when the chat message is created (initial setting) or modified, including when a reaction is added or removed.
                  [Locale <String>]: Locale of the chat message set by the client.
Always set to en-us.
                  [Mentions <IMicrosoftGraphChatMessageMention[]>]: List of entities mentioned in the chat message.
Supported entities are: user, bot, team, channel, chat, and tag.
                  [MessageHistory <IMicrosoftGraphChatMessageHistoryItem[]>]: List of activity history of a message item, including modification time and actions, such as reactionAdded, reactionRemoved, or reaction changes, on the message.
                  [MessageType <String>]: chatMessageType
                  [PolicyViolation <IMicrosoftGraphChatMessagePolicyViolation>]: chatMessagePolicyViolation
                  [Reactions <IMicrosoftGraphChatMessageReaction[]>]: Reactions for this chat message (for example, Like).
                  [Replies <IMicrosoftGraphChatMessage[]>]: Replies for a specified message.
Supports $expand for channel messages.
                  [ReplyToId <String>]: Read-only.
ID of the parent chat message or root chat message of the thread.
(Only applies to chat messages in channels, not chats.)
                  [Subject <String>]: The subject of the chat message, in plaintext.
                  [Summary <String>]: Summary text of the chat message that could be used for push notifications and summary views or fall back views.
Only applies to channel chat messages, not chat messages in a chat.
                  [WebUrl <String>]: Read-only.
Link to the message in Microsoft Teams.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Recipient <IMicrosoftGraphIdentity>]: identity
                [TenantId <String>]: The identifier of the tenant in which the chat was created.
Read-only.
                [Topic <String>]: (Optional) Subject or topic for the chat.
Only available for group chats.
                [Viewpoint <IMicrosoftGraphChatViewpoint>]: chatViewpoint
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [IsHidden <Boolean?>]: Indicates whether the chat is hidden for the current user.
                  [LastMessageReadDateTime <DateTime?>]: Represents the dateTime up until which the current user has read chatMessages in a specific chat.
                [WebUrl <String>]: The URL for the chat in Microsoft Teams.
The URL should be treated as an opaque blob, and not parsed.
Read-only.
              [City <String>]: The city where the user is located.
Maximum length is 128 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [CloudClipboard <IMicrosoftGraphCloudClipboardRoot>]: cloudClipboardRoot
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Items <IMicrosoftGraphCloudClipboardItem[]>]: Represents a collection of Cloud Clipboard items.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CreatedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was created on the server.
                  [ExpirationDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object expires and after that the object is no longer available.
The default and also maximum TTL is 12 hours after the creation, but it might change for performance optimization.
                  [LastModifiedDateTime <DateTime?>]: Set by the server if not provided in the client's request.
DateTime in UTC when the object was modified by the client.
                  [Payloads <IMicrosoftGraphCloudClipboardItemPayload[]>]: A cloudClipboardItem can have multiple cloudClipboardItemPayload objects in the payloads.
A window can place more than one clipboard object on the clipboard.
Each one represents the same information in a different clipboard format.
                    [Content <String>]: The formatName version of the value of a cloud clipboard encoded in base64.
                    [FormatName <String>]: For a list of possible values see formatName values.
              [CloudPCs <IMicrosoftGraphCloudPc[]>]: The user's Cloud PCs.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AadDeviceId <String>]: The Microsoft Entra device ID for the Cloud PC, also known as the Azure Active Directory (Azure AD) device ID, that consists of 32 characters in a GUID format.
Generated on a VM joined to Microsoft Entra ID.
Read-only.
                [DisplayName <String>]: The display name for the Cloud PC.
Maximum length is 64 characters.
Read-only.
You can use the cloudPC: rename API to modify the Cloud PC name.
                [GracePeriodEndDateTime <DateTime?>]: The date and time when the grace period ends and reprovisioning or deprovisioning happen.
Required only if the status is inGracePeriod.
The timestamp is shown in ISO 8601 format and Coordinated Universal Time (UTC).
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [ImageDisplayName <String>]: The name of the operating system image used for the Cloud PC.
Maximum length is 50 characters.
Only letters (A-Z, a-z), numbers (0-9), and special characters (-,,.) are allowed for this property.
The property value can't begin or end with an underscore.
Read-only.
                [LastModifiedDateTime <DateTime?>]: The last modified date and time of the Cloud PC.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [ManagedDeviceId <String>]: The Intune enrolled device ID for the Cloud PC that consists of 32 characters in a GUID format.
The managedDeviceId property of Windows 365 Business Cloud PCs is always null as Windows 365 Business Cloud PCs aren't Intune-enrolled automatically by Windows 365.
Read-only.
                [ManagedDeviceName <String>]: The Intune enrolled device name for the Cloud PC.
The managedDeviceName property of Windows 365 Business Cloud PCs is always null as Windows 365 Business Cloud PCs aren't Intune-enrolled automatically by Windows 365.
Read-only.
                [OnPremisesConnectionName <String>]: The on-premises connection that applied during the provisioning of Cloud PCs.
Read-only.
                [ProvisioningPolicyId <String>]: The provisioning policy ID for the Cloud PC that consists of 32 characters in a GUID format.
A policy defines the type of Cloud PC the user wants to create.
Read-only.
                [ProvisioningPolicyName <String>]: The provisioning policy that applied during the provisioning of Cloud PCs.
Maximum length is 120 characters.
Read-only.
                [ProvisioningType <String>]: cloudPcProvisioningType
                [ServicePlanId <String>]: The service plan ID for the Cloud PC that consists of 32 characters in a GUID format.
For more information about service plans, see Product names and service plan identifiers for licensing.
Read-only.
                [ServicePlanName <String>]: The service plan name for the customer-facing Cloud PC entity.
Read-only.
                [UserPrincipalName <String>]: The user principal name (UPN) of the user assigned to the Cloud PC.
Maximum length is 113 characters.
For more information on username policies, see Password policies and account restrictions in Microsoft Entra ID.
Read-only.
              [CompanyName <String>]: The name of the company that the user is associated with.
This property can be useful for describing the company that a guest comes from.
The maximum length is 64 characters.Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [ConsentProvidedForMinor <String>]: Sets whether consent was obtained for minors.
Allowed values: null, Granted, Denied, and NotRequired.
For more information, see legal age group property definitions.
Requires $select to retrieve.
Supports $filter (eq, ne, not, and in).
              [ContactFolders <IMicrosoftGraphContactFolder[]>]: The user's contacts folders.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ChildFolders <IMicrosoftGraphContactFolder[]>]: The collection of child folders in the folder.
Navigation property.
Read-only.
Nullable.
                [Contacts <IMicrosoftGraphContact[]>]: The contacts in the folder.
Navigation property.
Read-only.
Nullable.
                  [Categories <String[]>]: The categories associated with the item
                  [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
                  [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                  [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AssistantName <String>]: The name of the contact's assistant.
                  [Birthday <DateTime?>]: The contact's birthday.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                  [BusinessAddress <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                  [BusinessHomePage <String>]: The business home page of the contact.
                  [BusinessPhones <String[]>]: The contact's business phone numbers.
                  [Children <String[]>]: The names of the contact's children.
                  [CompanyName <String>]: The name of the contact's company.
                  [Department <String>]: The contact's department.
                  [DisplayName <String>]: The contact's display name.
You can specify the display name in a create or update operation.
Note that later updates to other properties may cause an automatically generated value to overwrite the displayName value you have specified.
To preserve a pre-existing value, always include it as displayName in an update operation.
                  [EmailAddresses <IMicrosoftGraphEmailAddress[]>]: The contact's email addresses.
                  [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the contact.
Read-only.
Nullable.
                  [FileAs <String>]: The name the contact is filed under.
                  [Generation <String>]: The contact's suffix.
                  [GivenName <String>]: The contact's given name.
                  [HomeAddress <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                  [HomePhones <String[]>]: The contact's home phone numbers.
                  [ImAddresses <String[]>]: The contact's instant messaging (IM) addresses.
                  [Initials <String>]: The contact's initials.
                  [JobTitle <String>]: The contact’s job title.
                  [Manager <String>]: The name of the contact's manager.
                  [MiddleName <String>]: The contact's middle name.
                  [MobilePhone <String>]: The contact's mobile phone number.
                  [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the contact.
Read-only.
Nullable.
                  [NickName <String>]: The contact's nickname.
                  [OfficeLocation <String>]: The location of the contact's office.
                  [OtherAddress <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                  [ParentFolderId <String>]: The ID of the contact's parent folder.
                  [PersonalNotes <String>]: The user's notes about the contact.
                  [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Height <Int32?>]: The height of the photo.
Read-only.
                    [Width <Int32?>]: The width of the photo.
Read-only.
                  [PrimaryEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                  [Profession <String>]: The contact's profession.
                  [SecondaryEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                  [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the contact.
Read-only.
Nullable.
                  [SpouseName <String>]: The name of the contact's spouse/partner.
                  [Surname <String>]: The contact's surname.
                  [TertiaryEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                  [Title <String>]: The contact's title.
                  [YomiCompanyName <String>]: The phonetic Japanese company name of the contact.
                  [YomiGivenName <String>]: The phonetic Japanese given name (first name) of the contact.
                  [YomiSurname <String>]: The phonetic Japanese surname (last name)  of the contact.
                [DisplayName <String>]: The folder's display name.
                [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the contactFolder.
Read-only.
Nullable.
                [ParentFolderId <String>]: The ID of the folder's parent folder.
                [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the contactFolder.
Read-only.
Nullable.
              [Contacts <IMicrosoftGraphContact[]>]: The user's contacts.
Read-only.
Nullable.
              [Country <String>]: The country or region where the user is located; for example, US or UK.
Maximum length is 128 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [CreatedDateTime <DateTime?>]: The date and time the user was created, in ISO 8601 format and UTC.
The value can't be modified and is automatically populated when the entity is created.
Nullable.
For on-premises users, the value represents when they were first created in Microsoft Entra ID.
Property is null for some users created before June 2018 and on-premises users that were synced to Microsoft Entra ID before June 2018.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in).
              [CreatedObjects <IMicrosoftGraphDirectoryObject[]>]: Directory objects that the user created.
Read-only.
Nullable.
              [CreationType <String>]: Indicates whether the user account was created through one of the following methods:  As a regular school or work account (null).
As an external account (Invitation).
As a local account for an Azure Active Directory B2C tenant (LocalAccount).
Through self-service sign-up by an internal user using email verification (EmailVerified).
Through self-service sign-up by a guest signing up through a link that is part of a user flow (SelfServiceSignUp).
Read-only.Requires $select to retrieve.
Supports $filter (eq, ne, not, in).
              [CustomSecurityAttributes <IMicrosoftGraphCustomSecurityAttributeValue>]: customSecurityAttributeValue
                [(Any) <Object>]: This indicates any property can be added to this object.
              [DataSecurityAndGovernance <IMicrosoftGraphUserDataSecurityAndGovernance>]: userDataSecurityAndGovernance
                [(Any) <Object>]: This indicates any property can be added to this object.
                [SensitivityLabels <IMicrosoftGraphSensitivityLabel[]>]: 
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ActionSource <String>]: labelActionSource
                  [AutoTooltip <String>]: 
                  [Description <String>]: 
                  [DisplayName <String>]: 
                  [HasProtection <Boolean?>]: 
                  [IsDefault <Boolean?>]: 
                  [IsEndpointProtectionEnabled <Boolean?>]: 
                  [IsScopedToUser <Boolean?>]: 
                  [Locale <String>]: 
                  [Name <String>]: 
                  [Priority <Int32?>]: 
                  [Rights <IMicrosoftGraphUsageRightsIncluded>]: usageRightsIncluded
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [OwnerEmail <String>]: The email of owner label rights.
                    [UserEmail <String>]: The email of user with label user rights.
                    [Value <String>]: usageRights
                  [Sublabels <IMicrosoftGraphSensitivityLabel[]>]: 
                  [ToolTip <String>]: 
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Activities <IMicrosoftGraphActivitiesContainer>]: activitiesContainer
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ContentActivities <IMicrosoftGraphContentActivity[]>]: Collection of activity logs related to content processing.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [ContentMetadata <IMicrosoftGraphProcessContentRequest>]: processContentRequest
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [ActivityMetadata <IMicrosoftGraphActivityMetadata>]: activityMetadata
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Activity <String>]: userActivityType
                      [ContentEntries <IMicrosoftGraphProcessContentMetadataBase[]>]: A collection of content entries to be processed.
Each entry contains the content itself and its metadata.
Use conversation metadata for content like prompts and responses and file metadata for files.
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
                      [DeviceMetadata <IMicrosoftGraphDeviceMetadata>]: deviceMetadata
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [DeviceType <String>]: Optional.
The general type of the device (for example, 'Managed', 'Unmanaged').
                        [IPAddress <String>]: The Internet Protocol (IP) address of the device.
                        [OperatingSystemSpecifications <IMicrosoftGraphOperatingSystemSpecifications>]: operatingSystemSpecifications
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [OperatingSystemPlatform <String>]: The platform of the operating system (for example, 'Windows').
                          [OperatingSystemVersion <String>]: The version string of the operating system.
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
                          [Value <String>]: The actual value representing the location.
Location value is specific for concretetype of the  policyLocation - policyLocationDomain, policyLocationUrl, or policyLocationApplication (for example, 'contoso.com', 'https://partner.contoso.com/upload', '83ef198a-0396-4893-9d4f-d36efbffcaaa').
                    [ScopeIdentifier <String>]: The scope identified from computed protection scopes.
                    [UserId <String>]: ID of the user.
                [ProtectionScopes <IMicrosoftGraphUserProtectionScopeContainer>]: userProtectionScopeContainer
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
              [Department <String>]: The name of the department in which the user works.
Maximum length is 64 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, and eq on null values).
              [DeviceEnrollmentLimit <Int32?>]: The limit on the maximum number of devices that the user is permitted to enroll.
Allowed values are 5 or 1000.
              [DeviceManagementTroubleshootingEvents <IMicrosoftGraphDeviceManagementTroubleshootingEvent[]>]: The list of troubleshooting events for this user.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CorrelationId <String>]: Id used for tracing the failure in the service.
                [EventDateTime <DateTime?>]: Time when the event occurred .
              [DirectReports <IMicrosoftGraphDirectoryObject[]>]: The users and contacts that report to the user.
(The users and contacts that have their manager property set to this user.) Read-only.
Nullable.
Supports $expand.
              [DisplayName <String>]: The name displayed in the address book for the user.
This value is usually the combination of the user's first name, middle initial, and family name.
This property is required when a user is created and it can't be cleared during updates.
Maximum length is 256 characters.
Returned by default.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values), $orderby, and $search.
              [Drive <IMicrosoftGraphDrive>]: drive
              [Drives <IMicrosoftGraphDrive[]>]: A collection of drives available for this user.
Read-only.
              [EmployeeExperience <IMicrosoftGraphEmployeeExperienceUser>]: employeeExperienceUser
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AssignedRoles <IMicrosoftGraphEngagementRole[]>]: Represents the collection of Viva Engage roles assigned to a user.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DisplayName <String>]: The name of the role.
                  [Members <IMicrosoftGraphEngagementRoleMember[]>]: Users that have this role assigned.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [User <IMicrosoftGraphUser>]: user
                [LearningCourseActivities <IMicrosoftGraphLearningCourseActivity[]>]: 
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CompletedDateTime <DateTime?>]: Date and time when the assignment was completed.
Optional.
                  [CompletionPercentage <Int32?>]: The percentage completion value of the course activity.
Optional.
                  [ExternalcourseActivityId <String>]: 
                  [LearnerUserId <String>]: The user ID of the learner to whom the activity is assigned.
Required.
                  [LearningContentId <String>]: The ID of the learning content created in Viva Learning.
Required.
                  [LearningProviderId <String>]: The registration ID of the provider.
Required.
                  [Status <String>]: courseStatus
              [EmployeeHireDate <DateTime?>]: The date and time when the user was hired or will start work in a future hire.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in).
              [EmployeeId <String>]: The employee identifier assigned to the user by the organization.
The maximum length is 16 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
              [EmployeeLeaveDateTime <DateTime?>]: The date and time when the user left or will leave the organization.
To read this property, the calling app must be assigned the User-LifeCycleInfo.Read.All permission.
To write this property, the calling app must be assigned the User.Read.All and User-LifeCycleInfo.ReadWrite.All permissions.
To read this property in delegated scenarios, the admin needs at least one of the following Microsoft Entra roles: Lifecycle Workflows Administrator (least privilege), Global Reader.
To write this property in delegated scenarios, the admin needs the Global Administrator role.
Supports $filter (eq, ne, not , ge, le, in).
For more information, see Configure the employeeLeaveDateTime property for a user.
              [EmployeeOrgData <IMicrosoftGraphEmployeeOrgData>]: employeeOrgData
                [(Any) <Object>]: This indicates any property can be added to this object.
                [CostCenter <String>]: The cost center associated with the user.
Requires $select to retrieve.
Supports $filter.
                [Division <String>]: The name of the division in which the user works.
Requires $select to retrieve.
Supports $filter.
              [EmployeeType <String>]: Captures enterprise worker type.
For example, Employee, Contractor, Consultant, or Vendor.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, startsWith).
              [Events <IMicrosoftGraphEvent[]>]: The user's events.
Default is to show Events under the Default Calendar.
Read-only.
Nullable.
              [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the user.
Read-only.
Supports $expand.
Nullable.
              [ExternalUserState <String>]: For a guest invited to the tenant using the invitation API, this property represents the invited user's invitation status.
For invited users, the state can be PendingAcceptance or Accepted, or null for all other users.
Requires $select to retrieve.
Supports $filter (eq, ne, not , in).
              [ExternalUserStateChangeDateTime <DateTime?>]: Shows the timestamp for the latest change to the externalUserState property.
Requires $select to retrieve.
Supports $filter (eq, ne, not , in).
              [FaxNumber <String>]: The fax number of the user.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
              [FollowedSites <IMicrosoftGraphSite[]>]: 
                [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [CreatedByUser <IMicrosoftGraphUser>]: user
                [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                [Description <String>]: Provides a user-visible description of the item.
Optional.
                [ETag <String>]: ETag for the item.
Read-only.
                [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [LastModifiedByUser <IMicrosoftGraphUser>]: user
                [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                [Name <String>]: The name of the item.
Read-write.
                [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DriveId <String>]: Unique identifier of the drive instance that contains the driveItem.
Only returned if the item is located in a drive.
Read-only.
                  [DriveType <String>]: Identifies the type of drive.
Only returned if the item is located in a drive.
See drive resource for values.
                  [Id <String>]: Unique identifier of the driveItem in the drive or a listItem in a list.
Read-only.
                  [Name <String>]: The name of the item being referenced.
Read-only.
                  [Path <String>]: Percent-encoded path that can be used to navigate to the item.
Read-only.
                  [ShareId <String>]: A unique identifier for a shared resource that can be accessed via the Shares API.
                  [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ListId <String>]: The unique identifier (guid) for the item's list in SharePoint.
                    [ListItemId <String>]: An integer identifier for the item within the containing list.
                    [ListItemUniqueId <String>]: The unique identifier (guid) for the item within OneDrive for Business or a SharePoint site.
                    [SiteId <String>]: The unique identifier (guid) for the item's site collection (SPSite).
                    [SiteUrl <String>]: The SharePoint URL for the site that contains the item.
                    [TenantId <String>]: The unique identifier (guid) for the tenancy.
                    [WebId <String>]: The unique identifier (guid) for the item's site (SPWeb).
                  [SiteId <String>]: For OneDrive for Business and SharePoint, this property represents the ID of the site that contains the parent document library of the driveItem resource or the parent list of the listItem resource.
The value is the same as the id property of that site resource.
It is an opaque string that consists of three identifiers of the site.
For OneDrive, this property is not populated.
                [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Analytics <IMicrosoftGraphItemAnalytics>]: itemAnalytics
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AllTime <IMicrosoftGraphItemActivityStat>]: itemActivityStat
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Access <IMicrosoftGraphItemActionStat>]: itemActionStat
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [ActionCount <Int32?>]: The number of times the action took place.
Read-only.
                      [ActorCount <Int32?>]: The number of distinct actors that performed the action.
Read-only.
                    [Activities <IMicrosoftGraphItemActivity[]>]: Exposes the itemActivities represented in this itemActivityStat resource.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Access <IMicrosoftGraphAccessAction>]: accessAction
                        [(Any) <Object>]: This indicates any property can be added to this object.
                      [ActivityDateTime <DateTime?>]: Details about when the activity took place.
Read-only.
                      [Actor <IMicrosoftGraphIdentitySet>]: identitySet
                      [DriveItem <IMicrosoftGraphDriveItem>]: driveItem
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [CreatedByUser <IMicrosoftGraphUser>]: user
                        [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                        [Description <String>]: Provides a user-visible description of the item.
Optional.
                        [ETag <String>]: ETag for the item.
Read-only.
                        [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [LastModifiedByUser <IMicrosoftGraphUser>]: user
                        [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                        [Name <String>]: The name of the item.
Read-write.
                        [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                        [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Analytics <IMicrosoftGraphItemAnalytics>]: itemAnalytics
                        [Audio <IMicrosoftGraphAudio>]: audio
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Album <String>]: The title of the album for this audio file.
                          [AlbumArtist <String>]: The artist named on the album for the audio file.
                          [Artist <String>]: The performing artist for the audio file.
                          [Bitrate <Int64?>]: Bitrate expressed in kbps.
                          [Composers <String>]: The name of the composer of the audio file.
                          [Copyright <String>]: Copyright information for the audio file.
                          [Disc <Int32?>]: The number of the disc this audio file came from.
                          [DiscCount <Int32?>]: The total number of discs in this album.
                          [Duration <Int64?>]: Duration of the audio file, expressed in milliseconds
                          [Genre <String>]: The genre of this audio file.
                          [HasDrm <Boolean?>]: Indicates if the file is protected with digital rights management.
                          [IsVariableBitrate <Boolean?>]: Indicates if the file is encoded with a variable bitrate.
                          [Title <String>]: The title of the audio file.
                          [Track <Int32?>]: The number of the track on the original disc for this audio file.
                          [TrackCount <Int32?>]: The total number of tracks on the original disc for this audio file.
                          [Year <Int32?>]: The year the audio file was recorded.
                        [Bundle <IMicrosoftGraphBundle>]: bundle
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Album <IMicrosoftGraphAlbum>]: album
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [CoverImageItemId <String>]: Unique identifier of the driveItem that is the cover of the album.
                          [ChildCount <Int32?>]: Number of children contained immediately within this container.
                        [CTag <String>]: An eTag for the content of the item.
This eTag isn't changed if only the metadata is changed.
Note This property isn't returned if the item is a folder.
Read-only.
                        [Children <IMicrosoftGraphDriveItem[]>]: Collection containing Item objects for the immediate children of Item.
Only items representing folders have children.
Read-only.
Nullable.
                        [Content <Byte[]>]: The content stream, if the item represents a file.
                        [Deleted <IMicrosoftGraphDeleted>]: deleted
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [State <String>]: Represents the state of the deleted item.
                        [File <IMicrosoftGraphFile>]: file
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Hashes <IMicrosoftGraphHashes>]: hashes
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Crc32Hash <String>]: The CRC32 value of the file (if available).
Read-only.
                            [QuickXorHash <String>]: A proprietary hash of the file that can be used to determine if the contents of the file change (if available).
Read-only.
                            [Sha1Hash <String>]: SHA1 hash for the contents of the file (if available).
Read-only.
                            [Sha256Hash <String>]: This property isn't supported.
Don't use.
                          [MimeType <String>]: The MIME type for the file.
This is determined by logic on the server and might not be the value provided when the file was uploaded.
Read-only.
                          [ProcessingMetadata <Boolean?>]: 
                        [FileSystemInfo <IMicrosoftGraphFileSystemInfo>]: fileSystemInfo
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [CreatedDateTime <DateTime?>]: The UTC date and time the file was created on a client.
                          [LastAccessedDateTime <DateTime?>]: The UTC date and time the file was last accessed.
Available for the recent file list only.
                          [LastModifiedDateTime <DateTime?>]: The UTC date and time the file was last modified on a client.
                        [Folder <IMicrosoftGraphFolder>]: folder
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [ChildCount <Int32?>]: Number of children contained immediately within this container.
                          [View <IMicrosoftGraphFolderView>]: folderView
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [SortBy <String>]: The method by which the folder should be sorted.
                            [SortOrder <String>]: If true, indicates that items should be sorted in descending order.
Otherwise, items should be sorted ascending.
                            [ViewType <String>]: The type of view that should be used to represent the folder.
                        [Image <IMicrosoftGraphImage>]: image
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Height <Int32?>]: Optional.
Height of the image, in pixels.
Read-only.
                          [Width <Int32?>]: Optional.
Width of the image, in pixels.
Read-only.
                        [ListItem <IMicrosoftGraphListItem>]: listItem
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [CreatedByUser <IMicrosoftGraphUser>]: user
                          [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                          [Description <String>]: Provides a user-visible description of the item.
Optional.
                          [ETag <String>]: ETag for the item.
Read-only.
                          [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [LastModifiedByUser <IMicrosoftGraphUser>]: user
                          [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                          [Name <String>]: The name of the item.
Read-write.
                          [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                          [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Analytics <IMicrosoftGraphItemAnalytics>]: itemAnalytics
                          [ContentType <IMicrosoftGraphContentTypeInfo>]: contentTypeInfo
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Id <String>]: The ID of the content type.
                            [Name <String>]: The name of the content type.
                          [Deleted <IMicrosoftGraphDeleted>]: deleted
                          [DocumentSetVersions <IMicrosoftGraphDocumentSetVersion[]>]: Version information for a document set version created by a user.
                            [Fields <IMicrosoftGraphFieldValueSet>]: fieldValueSet
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [Id <String>]: The unique identifier for an entity.
Read-only.
                            [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                            [LastModifiedDateTime <DateTime?>]: Date and time the version was last modified.
Read-only.
                            [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [CheckedOutBy <IMicrosoftGraphIdentitySet>]: identitySet
                              [Level <String>]: The state of publication for this document.
Either published or checkout.
Read-only.
                              [VersionId <String>]: The unique identifier for the version that is visible to the current caller.
Read-only.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [Comment <String>]: Comment about the captured version.
                            [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                            [CreatedDateTime <DateTime?>]: Date and time when this version was created.
                            [Items <IMicrosoftGraphDocumentSetVersionItem[]>]: Items within the document set that are captured as part of this version.
                              [ItemId <String>]: The unique identifier for the item.
                              [Title <String>]: The title of the item.
                              [VersionId <String>]: The version ID of the item.
                            [ShouldCaptureMinorVersion <Boolean?>]: If true, minor versions of items are also captured; otherwise, only major versions are captured.
The default value is false.
                          [DriveItem <IMicrosoftGraphDriveItem>]: driveItem
                          [Fields <IMicrosoftGraphFieldValueSet>]: fieldValueSet
                          [Permissions <IMicrosoftGraphPermission[]>]: The set of permissions for the item.
Read-only.
Nullable.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [ExpirationDateTime <DateTime?>]: A format of yyyy-MM-ddTHH:mm:ssZ of DateTimeOffset indicates the expiration time of the permission.
DateTime.MinValue indicates there's no expiration set for this permission.
Optional.
                            [GrantedTo <IMicrosoftGraphIdentitySet>]: identitySet
                            [GrantedToIdentities <IMicrosoftGraphIdentitySet[]>]: For type permissions, the details of the users to whom permission was granted.
Read-only.
                            [GrantedToIdentitiesV2 <IMicrosoftGraphSharePointIdentitySet[]>]: For link type permissions, the details of the users to whom permission was granted.
Read-only.
                              [Application <IMicrosoftGraphIdentity>]: identity
                              [Device <IMicrosoftGraphIdentity>]: identity
                              [User <IMicrosoftGraphIdentity>]: identity
                              [Group <IMicrosoftGraphIdentity>]: identity
                              [SharePointGroup <IMicrosoftGraphSharePointGroupIdentity>]: sharePointGroupIdentity
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                                [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                                [PrincipalId <String>]: The principal ID of the SharePoint group in the tenant.
Read-only.
                                [Title <String>]: The title of the SharePoint group.
Read-only.
                              [SiteGroup <IMicrosoftGraphSharePointIdentity>]: sharePointIdentity
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                                [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                                [LoginName <String>]: The sign in name of the SharePoint identity.
                              [SiteUser <IMicrosoftGraphSharePointIdentity>]: sharePointIdentity
                            [GrantedToV2 <IMicrosoftGraphSharePointIdentitySet>]: sharePointIdentitySet
                            [HasPassword <Boolean?>]: Indicates whether the password is set for this permission.
This property only appears in the response.
Optional.
Read-only.
For OneDrive Personal only..
                            [InheritedFrom <IMicrosoftGraphItemReference>]: itemReference
                            [Invitation <IMicrosoftGraphSharingInvitation>]: sharingInvitation
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [Email <String>]: The email address provided for the recipient of the sharing invitation.
Read-only.
                              [InvitedBy <IMicrosoftGraphIdentitySet>]: identitySet
                              [RedeemedBy <String>]: 
                              [SignInRequired <Boolean?>]: If true the recipient of the invitation needs to sign in in order to access the shared item.
Read-only.
                            [Link <IMicrosoftGraphSharingLink>]: sharingLink
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [Application <IMicrosoftGraphIdentity>]: identity
                              [PreventsDownload <Boolean?>]: If true then the user can only use this link to view the item on the web, and cannot use it to download the contents of the item.
Only for OneDrive for Business and SharePoint.
                              [Scope <String>]: The scope of the link represented by this permission.
Value anonymous indicates the link is usable by anyone, organization indicates the link is only usable for users signed into the same tenant.
                              [Type <String>]: The type of the link created.
                              [WebHtml <String>]: For embed links, this property contains the HTML code for an <iframe> element that will embed the item in a webpage.
                              [WebUrl <String>]: A URL that opens the item in the browser on the OneDrive website.
                            [Roles <String[]>]: The type of permission, for example, read.
See below for the full list of roles.
Read-only.
                            [ShareId <String>]: A unique token that can be used to access this shared item via the shares API.
Read-only.
                          [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                          [Versions <IMicrosoftGraphListItemVersion[]>]: The list of previous versions of the list item.
                            [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                            [LastModifiedDateTime <DateTime?>]: Date and time the version was last modified.
Read-only.
                            [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [Fields <IMicrosoftGraphFieldValueSet>]: fieldValueSet
                        [Location <IMicrosoftGraphGeoCoordinates>]: geoCoordinates
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Altitude <Double?>]: Optional.
The altitude (height), in feet,  above sea level for the item.
Read-only.
                          [Latitude <Double?>]: Optional.
The latitude, in decimal, for the item.
Read-only.
                          [Longitude <Double?>]: Optional.
The longitude, in decimal, for the item.
Read-only.
                        [Malware <IMicrosoftGraphMalware>]: malware
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Description <String>]: Contains the virus details for the malware facet.
                        [Package <IMicrosoftGraphPackage>]: package
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Type <String>]: A string indicating the type of package.
While oneNote is the only currently defined value, you should expect other package types to be returned and handle them accordingly.
                        [PendingOperations <IMicrosoftGraphPendingOperations>]: pendingOperations
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [PendingContentUpdate <IMicrosoftGraphPendingContentUpdate>]: pendingContentUpdate
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [QueuedDateTime <DateTime?>]: Date and time the pending binary operation was queued in UTC time.
Read-only.
                        [Permissions <IMicrosoftGraphPermission[]>]: The set of permissions for the item.
Read-only.
Nullable.
                        [Photo <IMicrosoftGraphPhoto>]: photo
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [CameraMake <String>]: Camera manufacturer.
Read-only.
                          [CameraModel <String>]: Camera model.
Read-only.
                          [ExposureDenominator <Double?>]: The denominator for the exposure time fraction from the camera.
Read-only.
                          [ExposureNumerator <Double?>]: The numerator for the exposure time fraction from the camera.
Read-only.
                          [FNumber <Double?>]: The F-stop value from the camera.
Read-only.
                          [FocalLength <Double?>]: The focal length from the camera.
Read-only.
                          [Iso <Int32?>]: The ISO value from the camera.
Read-only.
                          [Orientation <Int32?>]: The orientation value from the camera.
Writable on OneDrive Personal.
                          [TakenDateTime <DateTime?>]: Represents the date and time the photo was taken.
Read-only.
                        [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                        [RemoteItem <IMicrosoftGraphRemoteItem>]: remoteItem
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                          [File <IMicrosoftGraphFile>]: file
                          [FileSystemInfo <IMicrosoftGraphFileSystemInfo>]: fileSystemInfo
                          [Folder <IMicrosoftGraphFolder>]: folder
                          [Id <String>]: Unique identifier for the remote item in its drive.
Read-only.
                          [Image <IMicrosoftGraphImage>]: image
                          [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                          [Name <String>]: Optional.
Filename of the remote item.
Read-only.
                          [Package <IMicrosoftGraphPackage>]: package
                          [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                          [Shared <IMicrosoftGraphShared>]: shared
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Owner <IMicrosoftGraphIdentitySet>]: identitySet
                            [Scope <String>]: Indicates the scope of how the item is shared.
The possible values are: anonymous, organization, or users.
Read-only.
                            [SharedBy <IMicrosoftGraphIdentitySet>]: identitySet
                            [SharedDateTime <DateTime?>]: The UTC date and time when the item was shared.
Read-only.
                          [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                          [Size <Int64?>]: Size of the remote item.
Read-only.
                          [SpecialFolder <IMicrosoftGraphSpecialFolder>]: specialFolder
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Name <String>]: The unique identifier for this item in the /drive/special collection
                          [Video <IMicrosoftGraphVideo>]: video
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [AudioBitsPerSample <Int32?>]: Number of audio bits per sample.
                            [AudioChannels <Int32?>]: Number of audio channels.
                            [AudioFormat <String>]: Name of the audio format (AAC, MP3, etc.).
                            [AudioSamplesPerSecond <Int32?>]: Number of audio samples per second.
                            [Bitrate <Int32?>]: Bit rate of the video in bits per second.
                            [Duration <Int64?>]: Duration of the file in milliseconds.
                            [FourCc <String>]: 'Four character code' name of the video format.
                            [FrameRate <Double?>]: Frame rate of the video.
                            [Height <Int32?>]: Height of the video, in pixels.
                            [Width <Int32?>]: Width of the video, in pixels.
                          [WebDavUrl <String>]: DAV compatible URL for the item.
                          [WebUrl <String>]: URL that displays the resource in the browser.
Read-only.
                        [RetentionLabel <IMicrosoftGraphItemRetentionLabel>]: itemRetentionLabel
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [IsLabelAppliedExplicitly <Boolean?>]: Specifies whether the label is applied explicitly on the item.
True indicates that the label is applied explicitly; otherwise, the label is inherited from its parent.
Read-only.
                          [LabelAppliedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [LabelAppliedDateTime <DateTime?>]: The date and time when the label was applied on the item.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                          [Name <String>]: The retention label on the document.
Read-write.
                          [RetentionSettings <IMicrosoftGraphRetentionLabelSettings>]: retentionLabelSettings
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [BehaviorDuringRetentionPeriod <String>]: behaviorDuringRetentionPeriod
                            [IsContentUpdateAllowed <Boolean?>]: Specifies whether updates to document content are allowed.
Read-only.
                            [IsDeleteAllowed <Boolean?>]: Specifies whether the document deletion is allowed.
Read-only.
                            [IsLabelUpdateAllowed <Boolean?>]: Specifies whether you're allowed to change the retention label on the document.
Read-only.
                            [IsMetadataUpdateAllowed <Boolean?>]: Specifies whether updates to the item metadata (for example, the Title field) are blocked.
Read-only.
                            [IsRecordLocked <Boolean?>]: Specifies whether the item is locked.
Read-write.
                        [Root <IMicrosoftGraphRoot>]: root
                          [(Any) <Object>]: This indicates any property can be added to this object.
                        [SearchResult <IMicrosoftGraphSearchResult>]: searchResult
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [OnClickTelemetryUrl <String>]: A callback URL that can be used to record telemetry information.
The application should issue a GET on this URL if the user interacts with this item to improve the quality of results.
                        [Shared <IMicrosoftGraphShared>]: shared
                        [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                        [Size <Int64?>]: Size of the item in bytes.
Read-only.
                        [SpecialFolder <IMicrosoftGraphSpecialFolder>]: specialFolder
                        [Subscriptions <IMicrosoftGraphSubscription[]>]: The set of subscriptions on the item.
Only supported on the root of a drive.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [ApplicationId <String>]: Optional.
Identifier of the application used to create the subscription.
Read-only.
                          [ChangeType <String>]: Required.
Indicates the type of change in the subscribed resource that raises a change notification.
The supported values are: created, updated, deleted.
Multiple values can be combined using a comma-separated list.
Note:  Drive root item and list change notifications support only the updated changeType.
User and group change notifications support updated and deleted changeType.
Use updated to receive notifications when user or group is created, updated, or soft deleted.
Use deleted to receive notifications when user or group is permanently deleted.
                          [ClientState <String>]: Optional.
Specifies the value of the clientState property sent by the service in each change notification.
The maximum length is 128 characters.
The client can check that the change notification came from the service by comparing the value of the clientState property sent with the subscription with the value of the clientState property received with each change notification.
                          [CreatorId <String>]: Optional.
Identifier of the user or service principal that created the subscription.
If the app used delegated permissions to create the subscription, this field contains the ID of the signed-in user the app called on behalf of.
If the app used application permissions, this field contains the ID of the service principal corresponding to the app.
Read-only.
                          [EncryptionCertificate <String>]: Optional.
A base64-encoded representation of a certificate with a public key used to encrypt resource data in change notifications.
Optional but required when includeResourceData is true.
                          [EncryptionCertificateId <String>]: Optional.
A custom app-provided identifier to help identify the certificate needed to decrypt resource data.
                          [ExpirationDateTime <DateTime?>]: Required.
Specifies the date and time when the webhook subscription expires.
The time is in UTC, and can be an amount of time from subscription creation that varies for the resource subscribed to.
Any value under 45 minutes after the time of the request is automatically set to 45 minutes after the request time.
For the maximum supported subscription length of time, see Subscription lifetime.
                          [IncludeResourceData <Boolean?>]: Optional.
When set to true, change notifications include resource data (such as content of a chat message).
                          [LatestSupportedTlsVersion <String>]: Optional.
Specifies the latest version of Transport Layer Security (TLS) that the notification endpoint, specified by notificationUrl, supports.
The possible values are: v10, v11, v12, v13.
For subscribers whose notification endpoint supports a version lower than the currently recommended version (TLS 1.2), specifying this property by a set timeline allows them to temporarily use their deprecated version of TLS before completing their upgrade to TLS 1.2.
For these subscribers, not setting this property per the timeline would result in subscription operations failing.
For subscribers whose notification endpoint already supports TLS 1.2, setting this property is optional.
In such cases, Microsoft Graph defaults the property to v1_2.
                          [LifecycleNotificationUrl <String>]: Required for Teams resources if  the expirationDateTime value is more than 1 hour from now; optional otherwise.
The URL of the endpoint that receives lifecycle notifications, including subscriptionRemoved, reauthorizationRequired, and missed notifications.
This URL must make use of the HTTPS protocol.
For more information, see Reduce missing subscriptions and change notifications.
                          [NotificationQueryOptions <String>]: Optional.
OData query options for specifying value for the targeting resource.
Clients receive notifications when resource reaches the state matching the query options provided here.
With this new property in the subscription creation payload along with all existing properties, Webhooks deliver notifications whenever a resource reaches the desired state mentioned in the notificationQueryOptions property.
For example, when the print job is completed or when a print job resource isFetchable property value becomes true etc.
 Supported only for Universal Print Service.
For more information, see Subscribe to change notifications from cloud printing APIs using Microsoft Graph.
                          [NotificationUrl <String>]: Required.
The URL of the endpoint that receives the change notifications.
This URL must make use of the HTTPS protocol.
Any query string parameter included in the notificationUrl property is included in the HTTP POST request when Microsoft Graph sends the change notifications.
                          [NotificationUrlAppId <String>]: Optional.
The app ID that the subscription service can use to generate the validation token.
The value allows the client to validate the authenticity of the notification received.
                          [Resource <String>]: Required.
Specifies the resource that is monitored for changes.
Don't include the base URL (https://graph.microsoft.com/v1.0/).
See the possible resource path values for each supported resource.
                          [VapidPublicKey <String>]: Optional.
The application server's VAPID public key, base64url-encoded (P-256 uncompressed point, 65 bytes pre-encoding).
Obtained by calling the getVapidPublicKey function on the subscription collection.
The browser passes this value to PushManager.subscribe({ applicationServerKey: vapidPublicKey }) to bind the push subscription to this server identity.
Required when notificationUrl targets a known Web Push service origin (for example, *.push.apple.com, fcm.googleapis.com, updates.push.services.mozilla.com); rejected with 400 Bad Request if supplied on a standard webhook subscription.
For more information, see RFC 8292.
                          [WebPushEncryptionP256DhPublicKey <String>]: Optional.
The subscriber's ECDH public key, base64url-encoded (P-256 uncompressed point, 65 bytes pre-encoding).
Obtained from the browser via PushSubscription.getKey('p256dh').
Used as the peer public key during ECDH key agreement to derive the per-message content encryption key for RFC 8291 payload encryption.
Required when notificationUrl targets a known Web Push service origin; rejected with 400 Bad Request if supplied on a standard webhook subscription.
For more information, see RFC 8291 Section 3.
                          [WebPushEncryptionSecret <String>]: Optional.
The subscriber's auth secret, base64url-encoded (16 bytes pre-encoding).
Obtained from the browser via PushSubscription.getKey('auth').
Used as the HMAC-SHA-256 salt for the HKDF combine step that derives key material for RFC 8291 payload encryption.
Write-only: this value is never returned in GET responses (returned as null).
Treat as a secret.
Required when notificationUrl targets a known Web Push service origin; rejected with 400 Bad Request if supplied on a standard webhook subscription.
For more information, see RFC 8291 Section 3.
                        [Thumbnails <IMicrosoftGraphThumbnailSet[]>]: Collection of thumbnailSet objects associated with the item.
For more information, see getting thumbnails.
Read-only.
Nullable.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Large <IMicrosoftGraphThumbnail>]: thumbnail
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Content <Byte[]>]: The content stream for the thumbnail.
                            [Height <Int32?>]: The height of the thumbnail, in pixels.
                            [SourceItemId <String>]: The unique identifier of the item that provided the thumbnail.
This is only available when a folder thumbnail is requested.
                            [Url <String>]: The URL used to fetch the thumbnail content.
                            [Width <Int32?>]: The width of the thumbnail, in pixels.
                          [Medium <IMicrosoftGraphThumbnail>]: thumbnail
                          [Small <IMicrosoftGraphThumbnail>]: thumbnail
                          [Source <IMicrosoftGraphThumbnail>]: thumbnail
                        [Versions <IMicrosoftGraphDriveItemVersion[]>]: The list of previous versions of the item.
For more info, see getting previous versions.
Read-only.
Nullable.
                          [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [LastModifiedDateTime <DateTime?>]: Date and time the version was last modified.
Read-only.
                          [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Content <Byte[]>]: The content stream for this version of the item.
                          [Size <Int64?>]: Indicates the size of the content stream for this version of the item.
                        [Video <IMicrosoftGraphVideo>]: video
                        [WebDavUrl <String>]: WebDAV compatible URL for the item.
                        [Workbook <IMicrosoftGraphWorkbook>]: workbook
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Application <IMicrosoftGraphWorkbookApplication>]: workbookApplication
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [CalculationMode <String>]: Returns the calculation mode used in the workbook.
The possible values are: Automatic, AutomaticExceptTables, Manual.
                          [Comments <IMicrosoftGraphWorkbookComment[]>]: Represents a collection of comments in a workbook.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [Content <String>]: The content of the comment.
                            [ContentType <String>]: The content type of the comment.
                            [Replies <IMicrosoftGraphWorkbookCommentReply[]>]: The list of replies to the comment.
Read-only.
Nullable.
                              [Id <String>]: The unique identifier for an entity.
Read-only.
                              [Content <String>]: The content of the reply.
                              [ContentType <String>]: The content type for the reply.
                          [Functions <IMicrosoftGraphWorkbookFunctions>]: workbookFunctions
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Names <IMicrosoftGraphWorkbookNamedItem[]>]: Represents a collection of workbooks scoped named items (named ranges and constants).
Read-only.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [Comment <String>]: The comment associated with this name.
                            [Name <String>]: The name of the object.
Read-only.
                            [Scope <String>]: Indicates whether the name is scoped to the workbook or to a specific worksheet.
Read-only.
                            [Type <String>]: The type of reference is associated with the name.
The possible values are: String, Integer, Double, Boolean, Range.
Read-only.
                            [Value <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                            [Visible <Boolean?>]: Indicates whether the object is visible.
                            [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [Id <String>]: The unique identifier for an entity.
Read-only.
                              [Charts <IMicrosoftGraphWorkbookChart[]>]: The list of charts that are part of the worksheet.
Read-only.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Axes <IMicrosoftGraphWorkbookChartAxes>]: workbookChartAxes
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [CategoryAxis <IMicrosoftGraphWorkbookChartAxis>]: workbookChartAxis
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Format <IMicrosoftGraphWorkbookChartAxisFormat>]: workbookChartAxisFormat
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                        [(Any) <Object>]: This indicates any property can be added to this object.
                                        [Id <String>]: The unique identifier for an entity.
Read-only.
                                        [Bold <Boolean?>]: Indicates whether the fond is bold.
                                        [Color <String>]: The HTML color code representation of the text color.
For example #FF0000 represents Red.
                                        [Italic <Boolean?>]: Indicates whether the fond is italic.
                                        [Name <String>]: The font name.
For example 'Calibri'.
                                        [Size <Double?>]: The size of the font.
For example,  11.
                                        [Underline <String>]: The type of underlining applied to the font.
The possible values are: None, Single.
                                      [Line <IMicrosoftGraphWorkbookChartLineFormat>]: workbookChartLineFormat
                                        [(Any) <Object>]: This indicates any property can be added to this object.
                                        [Id <String>]: The unique identifier for an entity.
Read-only.
                                        [Color <String>]: The HTML color code that represents the color of lines in the chart.
                                    [MajorGridlines <IMicrosoftGraphWorkbookChartGridlines>]: workbookChartGridlines
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Format <IMicrosoftGraphWorkbookChartGridlinesFormat>]: workbookChartGridlinesFormat
                                        [(Any) <Object>]: This indicates any property can be added to this object.
                                        [Id <String>]: The unique identifier for an entity.
Read-only.
                                        [Line <IMicrosoftGraphWorkbookChartLineFormat>]: workbookChartLineFormat
                                      [Visible <Boolean?>]: Indicates whether the axis gridlines are visible.
                                    [MajorUnit <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                    [Maximum <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                    [Minimum <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                    [MinorGridlines <IMicrosoftGraphWorkbookChartGridlines>]: workbookChartGridlines
                                    [MinorUnit <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                    [Title <IMicrosoftGraphWorkbookChartAxisTitle>]: workbookChartAxisTitle
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Format <IMicrosoftGraphWorkbookChartAxisTitleFormat>]: workbookChartAxisTitleFormat
                                        [(Any) <Object>]: This indicates any property can be added to this object.
                                        [Id <String>]: The unique identifier for an entity.
Read-only.
                                        [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                      [Text <String>]: Represents the axis title.
                                      [Visible <Boolean?>]: A Boolean that specifies the visibility of an axis title.
                                  [SeriesAxis <IMicrosoftGraphWorkbookChartAxis>]: workbookChartAxis
                                  [ValueAxis <IMicrosoftGraphWorkbookChartAxis>]: workbookChartAxis
                                [DataLabels <IMicrosoftGraphWorkbookChartDataLabels>]: workbookChartDataLabels
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Format <IMicrosoftGraphWorkbookChartDataLabelFormat>]: workbookChartDataLabelFormat
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                  [Position <String>]: DataLabelPosition value that represents the position of the data label.
The possible values are: None, Center, InsideEnd, InsideBase, OutsideEnd, Left, Right, Top, Bottom, BestFit, Callout.
                                  [Separator <String>]: String that represents the separator used for the data labels on a chart.
                                  [ShowBubbleSize <Boolean?>]: Boolean value that represents whether the data label bubble size is visible.
                                  [ShowCategoryName <Boolean?>]: Boolean value that represents whether the data label category name is visible.
                                  [ShowLegendKey <Boolean?>]: Boolean value that represents whether the data label legend key is visible.
                                  [ShowPercentage <Boolean?>]: Boolean value that represents whether the data label percentage is visible.
                                  [ShowSeriesName <Boolean?>]: Boolean value that represents whether the data label series name is visible.
                                  [ShowValue <Boolean?>]: Boolean value that represents whether the data label value is visible.
                                [Format <IMicrosoftGraphWorkbookChartAreaFormat>]: workbookChartAreaFormat
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                  [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                [Height <Double?>]: Represents the height, in points, of the chart object.
                                [Left <Double?>]: The distance, in points, from the left side of the chart to the worksheet origin.
                                [Legend <IMicrosoftGraphWorkbookChartLegend>]: workbookChartLegend
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Format <IMicrosoftGraphWorkbookChartLegendFormat>]: workbookChartLegendFormat
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                    [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                  [Overlay <Boolean?>]: Indicates whether the chart legend should overlap with the main body of the chart.
                                  [Position <String>]: Represents the position of the legend on the chart.
The possible values are: Top, Bottom, Left, Right, Corner, Custom.
                                  [Visible <Boolean?>]: Indicates whether the chart legend is visible.
                                [Name <String>]: Represents the name of a chart object.
                                [Series <IMicrosoftGraphWorkbookChartSeries[]>]: Represents either a single series or collection of series in the chart.
Read-only.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Format <IMicrosoftGraphWorkbookChartSeriesFormat>]: workbookChartSeriesFormat
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                    [Line <IMicrosoftGraphWorkbookChartLineFormat>]: workbookChartLineFormat
                                  [Name <String>]: The name of a series in a chart.
                                  [Points <IMicrosoftGraphWorkbookChartPoint[]>]: A collection of all points in the series.
Read-only.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Format <IMicrosoftGraphWorkbookChartPointFormat>]: workbookChartPointFormat
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                    [Value <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                [Title <IMicrosoftGraphWorkbookChartTitle>]: workbookChartTitle
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Format <IMicrosoftGraphWorkbookChartTitleFormat>]: workbookChartTitleFormat
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                    [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                  [Overlay <Boolean?>]: Indicates whether the chart title will overlay the chart or not.
                                  [Text <String>]: The title text of the chart.
                                  [Visible <Boolean?>]: Indicates whether the chart title is visible.
                                [Top <Double?>]: Represents the distance, in points, from the top edge of the object to the top of row 1 (on a worksheet) or the top of the chart area (on a chart).
                                [Width <Double?>]: Represents the width, in points, of the chart object.
                                [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                              [Name <String>]: The display name of the worksheet.
                              [Names <IMicrosoftGraphWorkbookNamedItem[]>]: The list of names that are associated with the worksheet.
Read-only.
                              [PivotTables <IMicrosoftGraphWorkbookPivotTable[]>]: The list of piot tables that are part of the worksheet.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Name <String>]: The name of the pivot table.
                                [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                              [Position <Int32?>]: The zero-based position of the worksheet within the workbook.
                              [Protection <IMicrosoftGraphWorkbookWorksheetProtection>]: workbookWorksheetProtection
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Options <IMicrosoftGraphWorkbookWorksheetProtectionOptions>]: workbookWorksheetProtectionOptions
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [AllowAutoFilter <Boolean?>]: Indicates whether the worksheet protection option to allow the use of the autofilter feature is enabled.
                                  [AllowDeleteColumns <Boolean?>]: Indicates whether the worksheet protection option to allow deleting columns is enabled.
                                  [AllowDeleteRows <Boolean?>]: Indicates whether the worksheet protection option to allow deleting rows is enabled.
                                  [AllowFormatCells <Boolean?>]: Indicates whether the worksheet protection option to allow formatting cells is enabled.
                                  [AllowFormatColumns <Boolean?>]: Indicates whether the worksheet protection option to allow formatting columns is enabled.
                                  [AllowFormatRows <Boolean?>]: Indicates whether the worksheet protection option to allow formatting rows is enabled.
                                  [AllowInsertColumns <Boolean?>]: Indicates whether the worksheet protection option to allow inserting columns is enabled.
                                  [AllowInsertHyperlinks <Boolean?>]: Indicates whether the worksheet protection option to allow inserting hyperlinks is enabled.
                                  [AllowInsertRows <Boolean?>]: Indicates whether the worksheet protection option to allow inserting rows is enabled.
                                  [AllowPivotTables <Boolean?>]: Indicates whether the worksheet protection option to allow the use of the pivot table feature is enabled.
                                  [AllowSort <Boolean?>]: Indicates whether the worksheet protection option to allow the use of the sort feature is enabled.
                                [Protected <Boolean?>]: Indicates whether the worksheet is protected.
 Read-only.
                              [Tables <IMicrosoftGraphWorkbookTable[]>]: The list of tables that are part of the worksheet.
Read-only.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Columns <IMicrosoftGraphWorkbookTableColumn[]>]: The list of all the columns in the table.
Read-only.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Filter <IMicrosoftGraphWorkbookFilter>]: workbookFilter
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Criteria <IMicrosoftGraphWorkbookFilterCriteria>]: workbookFilterCriteria
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Color <String>]: The color applied to the cell.
                                      [Criterion1 <String>]: A custom criterion.
                                      [Criterion2 <String>]: A custom criterion.
                                      [DynamicCriteria <String>]: A dynamic formula specified in a custom filter.
                                      [FilterOn <String>]: Indicates whether a filter is applied to a column.
                                      [Icon <IMicrosoftGraphWorkbookIcon>]: workbookIcon
                                        [(Any) <Object>]: This indicates any property can be added to this object.
                                        [Index <Int32?>]: The index of the icon in the given set.
                                        [Set <String>]: The set that the icon is part of.
The possible values are: Invalid, ThreeArrows, ThreeArrowsGray, ThreeFlags, ThreeTrafficLights1, ThreeTrafficLights2, ThreeSigns, ThreeSymbols, ThreeSymbols2, FourArrows, FourArrowsGray, FourRedToBlack, FourRating, FourTrafficLights, FiveArrows, FiveArrowsGray, FiveRating, FiveQuarters, ThreeStars, ThreeTriangles, FiveBoxes.
                                      [Operator <String>]: An operator in a cell; for example, =, >, <, <=, or <>.
                                      [Values <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                  [Index <Int32?>]: The index of the column within the columns collection of the table.
Zero-indexed.
Read-only.
                                  [Name <String>]: The name of the table column.
                                  [Values <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                [HighlightFirstColumn <Boolean?>]: Indicates whether the first column contains special formatting.
                                [HighlightLastColumn <Boolean?>]: Indicates whether the last column contains special formatting.
                                [LegacyId <String>]: A legacy identifier used in older Excel clients.
The value of the identifier remains the same even when the table is renamed.
This property should be interpreted as an opaque string value and shouldn't be parsed to any other type.
Read-only.
                                [Name <String>]: The name of the table.
                                [Rows <IMicrosoftGraphWorkbookTableRow[]>]: The list of all the rows in the table.
Read-only.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Index <Int32?>]: The index of the row within the rows collection of the table.
Zero-based.
Read-only.
                                  [Values <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                [ShowBandedColumns <Boolean?>]: Indicates whether the columns show banded formatting in which odd columns are highlighted differently from even ones to make reading the table easier.
                                [ShowBandedRows <Boolean?>]: Indicates whether the rows show banded formatting in which odd rows are highlighted differently from even ones to make reading the table easier.
                                [ShowFilterButton <Boolean?>]: Indicates whether the filter buttons are visible at the top of each column header.
Setting this is only allowed if the table contains a header row.
                                [ShowHeaders <Boolean?>]: Indicates whether the header row is visible or not.
This value can be set to show or remove the header row.
                                [ShowTotals <Boolean?>]: Indicates whether the total row is visible or not.
This value can be set to show or remove the total row.
                                [Sort <IMicrosoftGraphWorkbookTableSort>]: workbookTableSort
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Fields <IMicrosoftGraphWorkbookSortField[]>]: The list of the current conditions last used to sort the table.
Read-only.
                                    [Ascending <Boolean?>]: Represents whether the sorting is done in an ascending fashion.
                                    [Color <String>]: Represents the color that is the target of the condition if the sorting is on font or cell color.
                                    [DataOption <String>]: Represents additional sorting options for this field.
The possible values are: Normal, TextAsNumber.
                                    [Icon <IMicrosoftGraphWorkbookIcon>]: workbookIcon
                                    [Key <Int32?>]: Represents the column (or row, depending on the sort orientation) that the condition is on.
Represented as an offset from the first column (or row).
                                    [SortOn <String>]: Represents the type of sorting of this condition.
The possible values are: Value, CellColor, FontColor, Icon.
                                  [MatchCase <Boolean?>]: Indicates whether the casing impacted the last sort of the table.
Read-only.
                                  [Method <String>]: The Chinese character ordering method last used to sort the table.
The possible values are: PinYin, StrokeCount.
Read-only.
                                [Style <String>]: A constant value that represents the Table style.
The possible values are: TableStyleLight1 through TableStyleLight21, TableStyleMedium1 through TableStyleMedium28, TableStyleStyleDark1 through TableStyleStyleDark11.
A custom user-defined style present in the workbook can also be specified.
                                [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                              [Visibility <String>]: The visibility of the worksheet.
The possible values are: Visible, Hidden, VeryHidden.
                          [Operations <IMicrosoftGraphWorkbookOperation[]>]: The status of workbook operations.
Getting an operation collection is not supported, but you can get the status of a long-running operation if the Location header is returned in the response.
Read-only.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [Error <IMicrosoftGraphWorkbookOperationError>]: workbookOperationError
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [Code <String>]: The error code.
                              [InnerError <IMicrosoftGraphWorkbookOperationError>]: workbookOperationError
                              [Message <String>]: The error message.
                            [ResourceLocation <String>]: The resource URI for the result.
                            [Status <String>]: workbookOperationStatus
                          [Tables <IMicrosoftGraphWorkbookTable[]>]: Represents a collection of tables associated with the workbook.
Read-only.
                          [Worksheets <IMicrosoftGraphWorkbookWorksheet[]>]: Represents a collection of worksheets associated with the workbook.
Read-only.
                    [Create <IMicrosoftGraphItemActionStat>]: itemActionStat
                    [Delete <IMicrosoftGraphItemActionStat>]: itemActionStat
                    [Edit <IMicrosoftGraphItemActionStat>]: itemActionStat
                    [EndDateTime <DateTime?>]: When the interval ends.
Read-only.
                    [IncompleteData <IMicrosoftGraphIncompleteData>]: incompleteData
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [MissingDataBeforeDateTime <DateTime?>]: The service does not have source data before the specified time.
                      [WasThrottled <Boolean?>]: Some data was not recorded due to excessive activity.
                    [IsTrending <Boolean?>]: Indicates whether the item is 'trending.' Read-only.
                    [Move <IMicrosoftGraphItemActionStat>]: itemActionStat
                    [StartDateTime <DateTime?>]: When the interval starts.
Read-only.
                  [ItemActivityStats <IMicrosoftGraphItemActivityStat[]>]: 
                  [LastSevenDays <IMicrosoftGraphItemActivityStat>]: itemActivityStat
                [Columns <IMicrosoftGraphColumnDefinition[]>]: The collection of column definitions reusable across lists under this site.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Boolean <IMicrosoftGraphBooleanColumn>]: booleanColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                  [Calculated <IMicrosoftGraphCalculatedColumn>]: calculatedColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Format <String>]: For dateTime output types, the format of the value.
The possible values are: dateOnly or dateTime.
                    [Formula <String>]: The formula used to compute the value for this column.
                    [OutputType <String>]: The output type used to format values in this column.
The possible values are: boolean, currency, dateTime, number, or text.
                  [Choice <IMicrosoftGraphChoiceColumn>]: choiceColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AllowTextEntry <Boolean?>]: If true, allows custom values that aren't in the configured choices.
                    [Choices <String[]>]: The list of values available for this column.
                    [DisplayAs <String>]: How the choices are to be presented in the UX.
Must be one of checkBoxes, dropDownMenu, or radioButtons
                  [ColumnGroup <String>]: For site columns, the name of the group this column belongs to.
Helps organize related columns.
                  [ContentApprovalStatus <IMicrosoftGraphContentApprovalStatusColumn>]: contentApprovalStatusColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                  [Currency <IMicrosoftGraphCurrencyColumn>]: currencyColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Locale <String>]: Specifies the locale from which to infer the currency symbol.
                  [DateTime <IMicrosoftGraphDateTimeColumn>]: dateTimeColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DisplayAs <String>]: How the value should be presented in the UX.
Must be one of default, friendly, or standard.
See below for more details.
If unspecified, treated as default.
                    [Format <String>]: Indicates whether the value should be presented as a date only or a date and time.
Must be one of dateOnly or dateTime
                  [DefaultValue <IMicrosoftGraphDefaultColumnValue>]: defaultColumnValue
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Formula <String>]: The formula used to compute the default value for the column.
                    [Value <String>]: The direct value to use as the default value for the column.
                  [Description <String>]: The user-facing description of the column.
                  [DisplayName <String>]: The user-facing name of the column.
                  [EnforceUniqueValues <Boolean?>]: If true, no two list items may have the same value for this column.
                  [Geolocation <IMicrosoftGraphGeolocationColumn>]: geolocationColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                  [Hidden <Boolean?>]: Specifies whether the column is displayed in the user interface.
                  [HyperlinkOrPicture <IMicrosoftGraphHyperlinkOrPictureColumn>]: hyperlinkOrPictureColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [IsPicture <Boolean?>]: Specifies whether the display format used for URL columns is an image or a hyperlink.
                  [Indexed <Boolean?>]: Specifies whether the column values can be used for sorting and searching.
                  [IsDeletable <Boolean?>]: Indicates whether this column can be deleted.
                  [IsReorderable <Boolean?>]: Indicates whether values in the column can be reordered.
Read-only.
                  [IsSealed <Boolean?>]: Specifies whether the column can be changed.
                  [Lookup <IMicrosoftGraphLookupColumn>]: lookupColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AllowMultipleValues <Boolean?>]: Indicates whether multiple values can be selected from the source.
                    [AllowUnlimitedLength <Boolean?>]: Indicates whether values in the column should be able to exceed the standard limit of 255 characters.
                    [ColumnName <String>]: The name of the lookup source column.
                    [ListId <String>]: The unique identifier of the lookup source list.
                    [PrimaryLookupColumnId <String>]: If specified, this column is a secondary lookup, pulling an additional field from the list item looked up by the primary lookup.
Use the list item looked up by the primary as the source for the column named here.
                  [Name <String>]: The API-facing name of the column as it appears in the fields on a listItem.
For the user-facing name, see displayName.
                  [Number <IMicrosoftGraphNumberColumn>]: numberColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DecimalPlaces <String>]: How many decimal places to display.
See below for information about the possible values.
                    [DisplayAs <String>]: How the value should be presented in the UX.
Must be one of number or percentage.
If unspecified, treated as number.
                    [Maximum <Double?>]: The maximum permitted value.
                    [Minimum <Double?>]: The minimum permitted value.
                  [PersonOrGroup <IMicrosoftGraphPersonOrGroupColumn>]: personOrGroupColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AllowMultipleSelection <Boolean?>]: Indicates whether multiple values can be selected from the source.
                    [ChooseFromType <String>]: Whether to allow selection of people only, or people and groups.
Must be one of peopleAndGroups or peopleOnly.
                    [DisplayAs <String>]: How to display the information about the person or group chosen.
See below.
                  [PropagateChanges <Boolean?>]: If 'true', changes to this column will be propagated to lists that implement the column.
                  [ReadOnly <Boolean?>]: Specifies whether the column values can be modified.
                  [Required <Boolean?>]: Specifies whether the column value isn't optional.
                  [SourceColumn <IMicrosoftGraphColumnDefinition>]: columnDefinition
                  [SourceContentType <IMicrosoftGraphContentTypeInfo>]: contentTypeInfo
                  [Term <IMicrosoftGraphTermColumn>]: termColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AllowMultipleValues <Boolean?>]: Specifies whether the column allows more than one value.
                    [ParentTerm <IMicrosoftGraphTermStoreTerm>]: term
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Children <IMicrosoftGraphTermStoreTerm[]>]: Children of current term.
                      [CreatedDateTime <DateTime?>]: Date and time of term creation.
Read-only.
                      [Descriptions <IMicrosoftGraphTermStoreLocalizedDescription[]>]: Description about term that is dependent on the languageTag.
                        [Description <String>]: The description in the localized language.
                        [LanguageTag <String>]: The language tag for the label.
                      [Labels <IMicrosoftGraphTermStoreLocalizedLabel[]>]: Label metadata for a term.
                        [IsDefault <Boolean?>]: Indicates whether the label is the default label.
                        [LanguageTag <String>]: The language tag for the label.
                        [Name <String>]: The name of the label.
                      [LastModifiedDateTime <DateTime?>]: Last date and time of term modification.
Read-only.
                      [Properties <IMicrosoftGraphKeyValue[]>]: Collection of properties on the term.
                        [Key <String>]: Key for the key-value pair.
                        [Value <String>]: Value for the key-value pair.
                      [Relations <IMicrosoftGraphTermStoreRelation[]>]: To indicate which terms are related to the current term as either pinned or reused.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [FromTerm <IMicrosoftGraphTermStoreTerm>]: term
                        [Relationship <String>]: relationType
                        [Set <IMicrosoftGraphTermStoreSet>]: set
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Children <IMicrosoftGraphTermStoreTerm[]>]: Children terms of set in term [store].
                          [CreatedDateTime <DateTime?>]: Date and time of set creation.
Read-only.
                          [Description <String>]: Description that gives details on the term usage.
                          [LocalizedNames <IMicrosoftGraphTermStoreLocalizedName[]>]: Name of the set for each languageTag.
                            [LanguageTag <String>]: The language tag for the label.
                            [Name <String>]: The name in the localized language.
                          [ParentGroup <IMicrosoftGraphTermStoreGroup>]: group
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [CreatedDateTime <DateTime?>]: Date and time of the group creation.
Read-only.
                            [Description <String>]: Description that gives details on the term usage.
                            [DisplayName <String>]: Name of the group.
                            [ParentSiteId <String>]: ID of the parent site of this group.
                            [Scope <String>]: termGroupScope
                            [Sets <IMicrosoftGraphTermStoreSet[]>]: All sets under the group in a term [store].
                          [Properties <IMicrosoftGraphKeyValue[]>]: Custom properties for the set.
                          [Relations <IMicrosoftGraphTermStoreRelation[]>]: Indicates which terms have been pinned or reused directly under the set.
                          [Terms <IMicrosoftGraphTermStoreTerm[]>]: All the terms under the set.
                        [ToTerm <IMicrosoftGraphTermStoreTerm>]: term
                      [Set <IMicrosoftGraphTermStoreSet>]: set
                    [ShowFullyQualifiedName <Boolean?>]: Specifies whether to display the entire term path or only the term label.
                    [TermSet <IMicrosoftGraphTermStoreSet>]: set
                  [Text <IMicrosoftGraphTextColumn>]: textColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AllowMultipleLines <Boolean?>]: Whether to allow multiple lines of text.
                    [AppendChangesToExistingText <Boolean?>]: Whether updates to this column should replace existing text, or append to it.
                    [LinesForEditing <Int32?>]: The size of the text box.
                    [MaxLength <Int32?>]: The maximum number of characters for the value.
                    [TextType <String>]: The type of text being stored.
Must be one of plain or richText
                  [Thumbnail <IMicrosoftGraphThumbnailColumn>]: thumbnailColumn
                    [(Any) <Object>]: This indicates any property can be added to this object.
                  [Type <String>]: columnTypes
                  [Validation <IMicrosoftGraphColumnValidation>]: columnValidation
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DefaultLanguage <String>]: Default BCP 47 language tag for the description.
                    [Descriptions <IMicrosoftGraphDisplayNameLocalization[]>]: Localized messages that explain what is needed for this column's value to be considered valid.
User will be prompted with this message if validation fails.
                      [DisplayName <String>]: If present, the value of this field contains the displayName string that has been set for the language present in the languageTag field.
                      [LanguageTag <String>]: Provides the language culture-code and friendly name of the language that the displayName field has been provided in.
                    [Formula <String>]: The formula to validate column value.
For examples, see Examples of common formulas in lists.
                [ContentTypes <IMicrosoftGraphContentType[]>]: The collection of content types defined for this site.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AssociatedHubsUrls <String[]>]: List of canonical URLs for hub sites with which this content type is associated to.
This will contain all hub sites where this content type is queued to be enforced or is already enforced.
Enforcing a content type means that the content type is applied to the lists in the enforced sites.
                  [Base <IMicrosoftGraphContentType>]: contentType
                  [BaseTypes <IMicrosoftGraphContentType[]>]: The collection of content types that are ancestors of this content type.
                  [ColumnLinks <IMicrosoftGraphColumnLink[]>]: The collection of columns that are required by this content type.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Name <String>]: The name of the column  in this content type.
                  [ColumnPositions <IMicrosoftGraphColumnDefinition[]>]: Column order information in a content type.
                  [Columns <IMicrosoftGraphColumnDefinition[]>]: The collection of column definitions for this content type.
                  [Description <String>]: The descriptive text for the item.
                  [DocumentSet <IMicrosoftGraphDocumentSet>]: documentSet
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AllowedContentTypes <IMicrosoftGraphContentTypeInfo[]>]: Content types allowed in document set.
                    [DefaultContents <IMicrosoftGraphDocumentSetContent[]>]: Default contents of document set.
                      [ContentType <IMicrosoftGraphContentTypeInfo>]: contentTypeInfo
                      [FileName <String>]: Name of the file in resource folder that should be added as a default content or a template in the document set.
                      [FolderName <String>]: Folder name in which the file will be placed when a new document set is created in the library.
                    [PropagateWelcomePageChanges <Boolean?>]: Specifies whether to push welcome page changes to inherited content types.
                    [SharedColumns <IMicrosoftGraphColumnDefinition[]>]: 
                    [ShouldPrefixNameToFile <Boolean?>]: Indicates whether to add the name of the document set to each file name.
                    [WelcomePageColumns <IMicrosoftGraphColumnDefinition[]>]: 
                    [WelcomePageUrl <String>]: Welcome page absolute URL.
                  [DocumentTemplate <IMicrosoftGraphDocumentSetContent>]: documentSetContent
                  [Group <String>]: The name of the group this content type belongs to.
Helps organize related content types.
                  [Hidden <Boolean?>]: Indicates whether the content type is hidden in the list's 'New' menu.
                  [InheritedFrom <IMicrosoftGraphItemReference>]: itemReference
                  [IsBuiltIn <Boolean?>]: Specifies if a content type is a built-in content type.
                  [Name <String>]: The name of the content type.
                  [Order <IMicrosoftGraphContentTypeOrder>]: contentTypeOrder
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Default <Boolean?>]: Indicates whether this is the default content type
                    [Position <Int32?>]: Specifies the position in which the content type appears in the selection UI.
                  [ParentId <String>]: The unique identifier of the content type.
                  [PropagateChanges <Boolean?>]: If true, any changes made to the content type are pushed to inherited content types and lists that implement the content type.
                  [ReadOnly <Boolean?>]: If true, the content type can't be modified unless this value is first set to false.
                  [Sealed <Boolean?>]: If true, the content type can't be modified by users or through push-down operations.
Only site collection administrators can seal or unseal content types.
                [DisplayName <String>]: The full title for the site.
Read-only.
                [Drive <IMicrosoftGraphDrive>]: drive
                [Drives <IMicrosoftGraphDrive[]>]: The collection of drives (document libraries) under this site.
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
                [ExternalColumns <IMicrosoftGraphColumnDefinition[]>]: 
                [IsPersonalSite <Boolean?>]: Identifies whether the site is personal or not.
Read-only.
                [Items <IMicrosoftGraphBaseItem[]>]: Used to address any item contained in this site.
This collection can't be enumerated.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [CreatedByUser <IMicrosoftGraphUser>]: user
                  [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                  [Description <String>]: Provides a user-visible description of the item.
Optional.
                  [ETag <String>]: ETag for the item.
Read-only.
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedByUser <IMicrosoftGraphUser>]: user
                  [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                  [Name <String>]: The name of the item.
Read-write.
                  [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                  [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                [Lists <IMicrosoftGraphList[]>]: The collection of lists under this site.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [CreatedByUser <IMicrosoftGraphUser>]: user
                  [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                  [Description <String>]: Provides a user-visible description of the item.
Optional.
                  [ETag <String>]: ETag for the item.
Read-only.
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedByUser <IMicrosoftGraphUser>]: user
                  [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                  [Name <String>]: The name of the item.
Read-write.
                  [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                  [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Columns <IMicrosoftGraphColumnDefinition[]>]: The collection of field definitions for this list.
                  [ContentTypes <IMicrosoftGraphContentType[]>]: The collection of content types present in this list.
                  [DisplayName <String>]: The displayable title of the list.
                  [Drive <IMicrosoftGraphDrive>]: drive
                  [Items <IMicrosoftGraphListItem[]>]: All items contained in the list.
                  [List <IMicrosoftGraphListInfo>]: listInfo
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ContentTypesEnabled <Boolean?>]: If true, indicates that content types are enabled for this list.
                    [Hidden <Boolean?>]: If true, indicates that the list isn't normally visible in the SharePoint user experience.
                    [Template <String>]: An enumerated value that represents the base list template used in creating the list.
Possible values include documentLibrary, genericList, task, survey, announcements, contacts, and more.
                  [Operations <IMicrosoftGraphRichLongRunningOperation[]>]: The collection of long-running operations on the list.
                    [CreatedDateTime <DateTime?>]: The start time of the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                    [LastActionDateTime <DateTime?>]: The time of the last action in the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                    [ResourceLocation <String>]: URI of the resource that the operation is performed on.
                    [Status <String>]: longRunningOperationStatus
                    [StatusDetail <String>]: Details about the status of the operation.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Error <IMicrosoftGraphPublicError>]: publicError
                    [PercentageComplete <Int32?>]: A value between 0 and 100 that indicates the progress of the operation.
                    [ResourceId <String>]: The unique identifier for the result.
                    [Type <String>]: The type of the operation.
                  [Permissions <IMicrosoftGraphPermission[]>]: The set of permissions for the item.
Read-only.
Nullable.
                  [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                  [Subscriptions <IMicrosoftGraphSubscription[]>]: The set of subscriptions on the list.
                  [System <IMicrosoftGraphSystemFacet>]: systemFacet
                    [(Any) <Object>]: This indicates any property can be added to this object.
                [Onenote <IMicrosoftGraphOnenote>]: onenote
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Notebooks <IMicrosoftGraphNotebook[]>]: The collection of OneNote notebooks that are owned by the user or group.
Read-only.
Nullable.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [DisplayName <String>]: The name of the notebook.
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedDateTime <DateTime?>]: The date and time when the notebook was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [IsDefault <Boolean?>]: Indicates whether this is the user's default notebook.
Read-only.
                    [IsShared <Boolean?>]: Indicates whether the notebook is shared.
If true, the contents of the notebook can be seen by people other than the owner.
Read-only.
                    [Links <IMicrosoftGraphNotebookLinks>]: notebookLinks
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [OneNoteClientUrl <IMicrosoftGraphExternalLink>]: externalLink
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Href <String>]: The URL of the link.
                      [OneNoteWebUrl <IMicrosoftGraphExternalLink>]: externalLink
                    [SectionGroups <IMicrosoftGraphSectionGroup[]>]: The section groups in the notebook.
Read-only.
Nullable.
                      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [DisplayName <String>]: The name of the notebook.
                      [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [LastModifiedDateTime <DateTime?>]: The date and time when the notebook was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                      [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                      [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [ParentNotebook <IMicrosoftGraphNotebook>]: notebook
                      [ParentSectionGroup <IMicrosoftGraphSectionGroup>]: sectionGroup
                      [SectionGroups <IMicrosoftGraphSectionGroup[]>]: The section groups in the section.
Read-only.
Nullable.
                      [SectionGroupsUrl <String>]: The URL for the sectionGroups navigation property, which returns all the section groups in the section group.
Read-only.
                      [Sections <IMicrosoftGraphOnenoteSection[]>]: The sections in the section group.
Read-only.
Nullable.
                        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [DisplayName <String>]: The name of the notebook.
                        [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [LastModifiedDateTime <DateTime?>]: The date and time when the notebook was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                        [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                        [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [IsDefault <Boolean?>]: Indicates whether this is the user's default section.
Read-only.
                        [Links <IMicrosoftGraphSectionLinks>]: sectionLinks
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [OneNoteClientUrl <IMicrosoftGraphExternalLink>]: externalLink
                          [OneNoteWebUrl <IMicrosoftGraphExternalLink>]: externalLink
                        [Pages <IMicrosoftGraphOnenotePage[]>]: The collection of pages in the section.
 Read-only.
Nullable.
                          [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                          [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Content <Byte[]>]: The page's HTML content.
                          [ContentUrl <String>]: The URL for the page's HTML content.
 Read-only.
                          [CreatedByAppId <String>]: The unique identifier of the application that created the page.
Read-only.
                          [LastModifiedDateTime <DateTime?>]: The date and time when the page was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                          [Level <Int32?>]: The indentation level of the page.
Read-only.
                          [Links <IMicrosoftGraphPageLinks>]: pageLinks
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [OneNoteClientUrl <IMicrosoftGraphExternalLink>]: externalLink
                            [OneNoteWebUrl <IMicrosoftGraphExternalLink>]: externalLink
                          [Order <Int32?>]: The order of the page within its parent section.
Read-only.
                          [ParentNotebook <IMicrosoftGraphNotebook>]: notebook
                          [ParentSection <IMicrosoftGraphOnenoteSection>]: onenoteSection
                          [Title <String>]: The title of the page.
                          [UserTags <String[]>]: 
                        [PagesUrl <String>]: The pages endpoint where you can get details for all the pages in the section.
Read-only.
                        [ParentNotebook <IMicrosoftGraphNotebook>]: notebook
                        [ParentSectionGroup <IMicrosoftGraphSectionGroup>]: sectionGroup
                      [SectionsUrl <String>]: The URL for the sections navigation property, which returns all the sections in the section group.
Read-only.
                    [SectionGroupsUrl <String>]: The URL for the sectionGroups navigation property, which returns all the section groups in the notebook.
Read-only.
                    [Sections <IMicrosoftGraphOnenoteSection[]>]: The sections in the notebook.
Read-only.
Nullable.
                    [SectionsUrl <String>]: The URL for the sections navigation property, which returns all the sections in the notebook.
Read-only.
                    [UserRole <String>]: onenoteUserRole
                  [Operations <IMicrosoftGraphOnenoteOperation[]>]: The status of OneNote operations.
Getting an operations collection isn't supported, but you can get the status of long-running operations if the Operation-Location header is returned in the response.
Read-only.
Nullable.
                    [CreatedDateTime <DateTime?>]: The start time of the operation.
                    [LastActionDateTime <DateTime?>]: The time of the last action of the operation.
                    [Status <String>]: operationStatus
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Error <IMicrosoftGraphOnenoteOperationError>]: onenoteOperationError
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Code <String>]: The error code.
                      [Message <String>]: The error message.
                    [PercentComplete <String>]: The operation percent complete if the operation is still in running status.
                    [ResourceId <String>]: The resource id.
                    [ResourceLocation <String>]: The resource URI for the object.
For example, the resource URI for a copied page or section.
                  [Pages <IMicrosoftGraphOnenotePage[]>]: The pages in all OneNote notebooks that are owned by the user or group.
 Read-only.
Nullable.
                  [Resources <IMicrosoftGraphOnenoteResource[]>]: The image and other file resources in OneNote pages.
Getting a resources collection isn't supported, but you can get the binary content of a specific resource.
Read-only.
Nullable.
                    [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Content <Byte[]>]: The content stream
                    [ContentUrl <String>]: The URL for downloading the content
                  [SectionGroups <IMicrosoftGraphSectionGroup[]>]: The section groups in all OneNote notebooks that are owned by the user or group.
 Read-only.
Nullable.
                  [Sections <IMicrosoftGraphOnenoteSection[]>]: The sections in all OneNote notebooks that are owned by the user or group.
 Read-only.
Nullable.
                [Operations <IMicrosoftGraphRichLongRunningOperation[]>]: The collection of long-running operations on the site.
                [Pages <IMicrosoftGraphBaseSitePage[]>]: The collection of pages in the baseSitePages list in this site.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [CreatedByUser <IMicrosoftGraphUser>]: user
                  [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                  [Description <String>]: Provides a user-visible description of the item.
Optional.
                  [ETag <String>]: ETag for the item.
Read-only.
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedByUser <IMicrosoftGraphUser>]: user
                  [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                  [Name <String>]: The name of the item.
Read-write.
                  [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                  [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [PageLayout <String>]: pageLayoutType
                  [PublishingState <IMicrosoftGraphPublicationFacet>]: publicationFacet
                  [Title <String>]: Title of the sitePage.
                [Permissions <IMicrosoftGraphPermission[]>]: The permissions associated with the site.
Nullable.
                [Root <IMicrosoftGraphRoot>]: root
                [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                [SiteCollection <IMicrosoftGraphSiteCollection>]: siteCollection
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ArchivalDetails <IMicrosoftGraphSiteArchivalDetails>]: siteArchivalDetails
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ArchiveStatus <String>]: siteArchiveStatus
                  [DataLocationCode <String>]: The geographic region code for where this site collection resides.
Only present for multi-geo tenants.
Read-only.
                  [Hostname <String>]: The hostname for the site collection.
Read-only.
                  [Root <IMicrosoftGraphRoot>]: root
                [Sites <IMicrosoftGraphSite[]>]: The collection of the sub-sites under this site.
                [TermStore <IMicrosoftGraphTermStore>]: store
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DefaultLanguageTag <String>]: Default language of the term store.
                  [Groups <IMicrosoftGraphTermStoreGroup[]>]: Collection of all groups available in the term store.
                  [LanguageTags <String[]>]: List of languages for the term store.
                  [Sets <IMicrosoftGraphTermStoreSet[]>]: Collection of all sets available in the term store.
This relationship can only be used to load a specific term set.
                [TermStores <IMicrosoftGraphTermStore[]>]: The collection of termStores under this site.
              [GivenName <String>]: The given name (first name) of the user.
Maximum length is 64 characters.
Returned by default.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
              [HireDate <DateTime?>]: The hire date of the user.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014, is 2014-01-01T00:00:00Z.
Requires $select to retrieve.
 Note: This property is specific to SharePoint in Microsoft 365.
We recommend using the native employeeHireDate property to set and update hire date values using Microsoft Graph APIs.
              [Identities <IMicrosoftGraphObjectIdentity[]>]: Represents the identities that can be used to sign in to this user account.
Microsoft (also known as a local account), organizations, or social identity providers such as Facebook, Google, and Microsoft can provide identity and tie it to a user account.
It might contain multiple items with the same signInType value.
Requires $select to retrieve.
 Supports $filter (eq) with limitations.
                [Issuer <String>]: Specifies the issuer of the identity, for example facebook.com.
512 character limit.
For local accounts (where signInType isn't federated), this property is the local default domain name for the tenant, for example contoso.com.
 For guests from other Microsoft Entra organizations, this is the domain of the federated organization, for example contoso.com.
For more information about filtering behavior for this property, see Filtering on the identities property of a user.
                [IssuerAssignedId <String>]: Specifies the unique identifier assigned to the user by the issuer.
64 character limit.
The combination of issuer and issuerAssignedId must be unique within the organization.
Represents the sign-in name for the user, when signInType is set to emailAddress or userName (also known as local accounts).When signInType is set to: emailAddress (or a custom string that starts with emailAddress like emailAddress1), issuerAssignedId must be a valid email addressuserName, issuerAssignedId must begin with an alphabetical character or number, and can only contain alphanumeric characters and the following symbols: - or _  For more information about filtering behavior for this property, see Filtering on the identities property of a user.
                [SignInType <String>]: Specifies the user sign-in types in your directory, such as emailAddress, userName, federated, or userPrincipalName.
federated represents a unique identifier for a user from an issuer that can be in any format chosen by the issuer.
Setting or updating a userPrincipalName identity updates the value of the userPrincipalName property on the user object.
The validations performed on the userPrincipalName property on the user object, for example, verified domains and acceptable characters, are performed when setting or updating a userPrincipalName identity.
Extra validation is enforced on issuerAssignedId when the sign-in type is set to emailAddress or userName.
This property can also be set to any custom string.
 For more information about filtering behavior for this property, see Filtering on the identities property of a user.
              [IdentityParentId <String>]: 
              [ImAddresses <String[]>]: The instant message voice-over IP (VOIP) session initiation protocol (SIP) addresses for the user.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le, startsWith).
              [InferenceClassification <IMicrosoftGraphInferenceClassification>]: inferenceClassification
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Overrides <IMicrosoftGraphInferenceClassificationOverride[]>]: A set of overrides for a user to always classify messages from specific senders in certain ways: focused, or other.
Read-only.
Nullable.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ClassifyAs <String>]: inferenceClassificationType
                  [SenderEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
              [Insights <IMicrosoftGraphItemInsights>]: itemInsights
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Shared <IMicrosoftGraphSharedInsight[]>]: Calculated relationship that identifies documents shared with or by the user.
This includes URLs, file attachments, and reference attachments to OneDrive for work or school and SharePoint files found in Outlook messages and meetings.
This also includes URLs and reference attachments to Teams conversations.
Ordered by recency of share.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [LastShared <IMicrosoftGraphSharingDetail>]: sharingDetail
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [SharedBy <IMicrosoftGraphInsightIdentity>]: insightIdentity
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Address <String>]: The email address of the user who shared the item.
                      [DisplayName <String>]: The display name of the user who shared the item.
                      [Id <String>]: The ID of the user who shared the item.
                    [SharedDateTime <DateTime?>]: The date and time the file was last shared.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [SharingReference <IMicrosoftGraphResourceReference>]: resourceReference
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The item's unique identifier.
                      [Type <String>]: A string value that can be used to classify the item, such as 'microsoft.graph.driveItem'
                      [WebUrl <String>]: A URL leading to the referenced item.
                    [SharingSubject <String>]: The subject with which the document was shared.
                    [SharingType <String>]: Determines the way the document was shared.
Can be by a 1Link1, 1Attachment1, 1Group1, 1Site1.
                  [LastSharedMethod <IMicrosoftGraphEntity>]: entity
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Resource <IMicrosoftGraphEntity>]: entity
                  [ResourceReference <IMicrosoftGraphResourceReference>]: resourceReference
                  [ResourceVisualization <IMicrosoftGraphResourceVisualization>]: resourceVisualization
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ContainerDisplayName <String>]: A string describing where the item is stored.
For example, the name of a SharePoint site or the user name identifying the owner of the OneDrive storing the item.
                    [ContainerType <String>]: Can be used for filtering by the type of container in which the file is stored.
Such as Site or OneDriveBusiness.
                    [ContainerWebUrl <String>]: A path leading to the folder in which the item is stored.
                    [MediaType <String>]: The item's media type.
Can be used for filtering for a specific type of file based on supported IANA Media Mime Types.
Not all Media Mime Types are supported.
                    [PreviewImageUrl <String>]: A URL leading to the preview image for the item.
                    [PreviewText <String>]: A preview text for the item.
                    [Title <String>]: The item's title text.
                    [Type <String>]: The item's media type.
Can be used for filtering for a specific file based on a specific type.
See the section Type property values for supported types.
                  [SharingHistory <IMicrosoftGraphSharingDetail[]>]: 
                [Trending <IMicrosoftGraphTrending[]>]: Calculated relationship that identifies documents trending around a user.
Trending documents are calculated based on activity of the user's closest network of people and include files stored in OneDrive for work or school and SharePoint.
Trending insights help the user to discover potentially useful content that the user has access to, but has never viewed before.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                  [Resource <IMicrosoftGraphEntity>]: entity
                  [ResourceReference <IMicrosoftGraphResourceReference>]: resourceReference
                  [ResourceVisualization <IMicrosoftGraphResourceVisualization>]: resourceVisualization
                  [Weight <Double?>]: Value indicating how much the document is currently trending.
The larger the number, the more the document is currently trending around the user (the more relevant it is).
Returned documents are sorted by this value.
                [Used <IMicrosoftGraphUsedInsight[]>]: Calculated relationship that identifies the latest documents viewed or modified by a user, including OneDrive for work or school and SharePoint documents, ranked by recency of use.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [LastUsed <IMicrosoftGraphUsageDetails>]: usageDetails
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [LastAccessedDateTime <DateTime?>]: The date and time the resource was last accessed by the user.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [LastModifiedDateTime <DateTime?>]: The date and time the resource was last modified by the user.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [Resource <IMicrosoftGraphEntity>]: entity
                  [ResourceReference <IMicrosoftGraphResourceReference>]: resourceReference
                  [ResourceVisualization <IMicrosoftGraphResourceVisualization>]: resourceVisualization
                [Id <String>]: The unique identifier for an entity.
Read-only.
              [Interests <String[]>]: A list for the user to describe their interests.
Requires $select to retrieve.
              [IsManagementRestricted <Boolean?>]: true if the user is a member of a restricted management administrative unit.
If not set, the default value is null and the default behavior is false.
Read-only.
 To manage a user who is a member of a restricted management administrative unit, the administrator or calling app must be assigned a Microsoft Entra role at the scope of the restricted management administrative unit.
Requires $select to retrieve.
              [IsResourceAccount <Boolean?>]: Don't use – reserved for future use.
              [JobTitle <String>]: The user's job title.
Maximum length is 128 characters.
Returned by default.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
              [JoinedTeams <IMicrosoftGraphTeam[]>]: 
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AllChannels <IMicrosoftGraphChannel[]>]: List of channels either hosted in or shared with the team (incoming channels).
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AllMembers <IMicrosoftGraphConversationMember[]>]: A collection of membership records associated with the channel, including both direct and indirect members of shared channels.
                  [CreatedDateTime <DateTime?>]: Read-only.
Timestamp at which the channel was created.
                  [Description <String>]: Optional textual description for the channel.
                  [DisplayName <String>]: Channel name as it will appear to the user in Microsoft Teams.
The maximum length is 50 characters.
                  [Email <String>]: The email address for sending messages to the channel.
Read-only.
                  [EnabledApps <IMicrosoftGraphTeamsApp[]>]: A collection of enabled apps in the channel.
                  [FilesFolder <IMicrosoftGraphDriveItem>]: driveItem
                  [IsArchived <Boolean?>]: Indicates whether the channel is archived.
Read-only.
                  [IsFavoriteByDefault <Boolean?>]: Indicates whether the channel should be marked as recommended for all members of the team to show in their channel list.
Note: All recommended channels automatically show in the channels list for education and frontline worker users.
The property can only be set programmatically via the Create team method.
The default value is false.
                  [LayoutType <String>]: channelLayoutType
                  [Members <IMicrosoftGraphConversationMember[]>]: A collection of membership records associated with the channel.
                  [MembershipType <String>]: channelMembershipType
                  [Messages <IMicrosoftGraphChatMessage[]>]: A collection of all the messages in the channel.
A navigation property.
Nullable.
                  [MigrationMode <String>]: migrationMode
                  [OriginalCreatedDateTime <DateTime?>]: Timestamp of the original creation time for the channel.
The value is null if the channel never entered migration mode.
                  [SharedWithTeams <IMicrosoftGraphSharedWithChannelTeamInfo[]>]: A collection of teams with which a channel is shared.
                    [DisplayName <String>]: The name of the team.
                    [Team <IMicrosoftGraphTeam>]: team
                    [TenantId <String>]: The ID of the Microsoft Entra tenant.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AllowedMembers <IMicrosoftGraphConversationMember[]>]: A collection of team members who have access to the shared channel.
                    [IsHostTeam <Boolean?>]: Indicates whether the team is the host of the channel.
                  [Summary <IMicrosoftGraphChannelSummary>]: channelSummary
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [GuestsCount <Int32?>]: Count of guests in a channel.
                    [HasMembersFromOtherTenants <Boolean?>]: Indicates whether external members are included on the channel.
                    [MembersCount <Int32?>]: Count of members in a channel.
                    [OwnersCount <Int32?>]: Count of owners in a channel.
                  [Tabs <IMicrosoftGraphTeamsTab[]>]: A collection of all the tabs in the channel.
A navigation property.
                  [TenantId <String>]: The ID of the Microsoft Entra tenant.
                  [WebUrl <String>]: A hyperlink that will go to the channel in Microsoft Teams.
This is the URL that you get when you right-click a channel in Microsoft Teams and select Get link to channel.
This URL should be treated as an opaque blob, and not parsed.
Read-only.
                [Channels <IMicrosoftGraphChannel[]>]: The collection of channels and messages associated with the team.
                [Classification <String>]: An optional label.
Typically describes the data or business sensitivity of the team.
Must match one of a preconfigured set in the tenant's directory.
                [CreatedDateTime <DateTime?>]: Timestamp at which the team was created.
                [Description <String>]: An optional description for the team.
Maximum length: 1,024 characters.
                [DisplayName <String>]: The name of the team.
                [FirstChannelName <String>]: The name of the first channel in the team.
This is an optional property, only used during team creation and isn't returned in methods to get and list teams.
                [FunSettings <IMicrosoftGraphTeamFunSettings>]: teamFunSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowCustomMemes <Boolean?>]: If set to true, enables users to include custom memes.
                  [AllowGiphy <Boolean?>]: If set to true, enables Giphy use.
                  [AllowStickersAndMemes <Boolean?>]: If set to true, enables users to include stickers and memes.
                  [GiphyContentRating <String>]: giphyRatingType
                [Group <IMicrosoftGraphGroup>]: group
                [GuestSettings <IMicrosoftGraphTeamGuestSettings>]: teamGuestSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowCreateUpdateChannels <Boolean?>]: If set to true, guests can add and update channels.
                  [AllowDeleteChannels <Boolean?>]: If set to true, guests can delete channels.
                [IncomingChannels <IMicrosoftGraphChannel[]>]: List of channels shared with the team.
                [InstalledApps <IMicrosoftGraphTeamsAppInstallation[]>]: The apps installed in this team.
                [InternalId <String>]: A unique ID for the team that was used in a few places such as the audit log/Office 365 Management Activity API.
                [IsArchived <Boolean?>]: Whether this team is in read-only mode.
                [MemberSettings <IMicrosoftGraphTeamMemberSettings>]: teamMemberSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowAddRemoveApps <Boolean?>]: If set to true, members can add and remove apps.
                  [AllowCreatePrivateChannels <Boolean?>]: If set to true, members can add and update private channels.
                  [AllowCreateUpdateChannels <Boolean?>]: If set to true, members can add and update channels.
                  [AllowCreateUpdateRemoveConnectors <Boolean?>]: If set to true, members can add, update, and remove connectors.
                  [AllowCreateUpdateRemoveTabs <Boolean?>]: If set to true, members can add, update, and remove tabs.
                  [AllowDeleteChannels <Boolean?>]: If set to true, members can delete channels.
                [Members <IMicrosoftGraphConversationMember[]>]: Members and owners of the team.
                [MessagingSettings <IMicrosoftGraphTeamMessagingSettings>]: teamMessagingSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowChannelMentions <Boolean?>]: If set to true, @channel mentions are allowed.
                  [AllowOwnerDeleteMessages <Boolean?>]: If set to true, owners can delete any message.
                  [AllowTeamMentions <Boolean?>]: If set to true, @team mentions are allowed.
                  [AllowUserDeleteMessages <Boolean?>]: If set to true, users can delete their messages.
                  [AllowUserEditMessages <Boolean?>]: If set to true, users can edit their messages.
                [Operations <IMicrosoftGraphTeamsAsyncOperation[]>]: The async operations that ran or are running on this team.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AttemptsCount <Int32?>]: Number of times the operation was attempted before being marked successful or failed.
                  [CreatedDateTime <DateTime?>]: Time when the operation was created.
                  [Error <IMicrosoftGraphOperationError>]: operationError
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Code <String>]: Operation error code.
                    [Message <String>]: Operation error message.
                  [LastActionDateTime <DateTime?>]: Time when the async operation was last updated.
                  [OperationType <String>]: teamsAsyncOperationType
                  [Status <String>]: teamsAsyncOperationStatus
                  [TargetResourceId <String>]: The ID of the object that's created or modified as result of this async operation, typically a team.
                  [TargetResourceLocation <String>]: The location of the object that's created or modified as result of this async operation.
This URL should be treated as an opaque value and not parsed into its component paths.
                [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: A collection of permissions granted to apps to access the team.
                [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
                [PrimaryChannel <IMicrosoftGraphChannel>]: channel
                [Schedule <IMicrosoftGraphSchedule>]: schedule
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DayNotes <IMicrosoftGraphDayNote[]>]: The day notes in the schedule.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [DayNoteDate <DateTime?>]: The date of the day note.
                    [DraftDayNote <IMicrosoftGraphItemBody>]: itemBody
                    [SharedDayNote <IMicrosoftGraphItemBody>]: itemBody
                  [Enabled <Boolean?>]: Indicates whether the schedule is enabled for the team.
Required.
                  [IsActivitiesIncludedWhenCopyingShiftsEnabled <Boolean?>]: Indicates whether copied shifts include activities from the original shift.
                  [OfferShiftRequests <IMicrosoftGraphOfferShiftRequest[]>]: The offer requests for shifts in the schedule.
                    [AssignedTo <String>]: scheduleChangeRequestActor
                    [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                    [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                    [State <String>]: scheduleChangeState
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [RecipientActionMessage <String>]: The message sent by the recipient regarding the request.
                    [RecipientUserId <String>]: The recipient's user ID.
                    [SenderShiftId <String>]: The sender's shift ID.
                  [OfferShiftRequestsEnabled <Boolean?>]: Indicates whether offer shift requests are enabled for the schedule.
                  [OpenShiftChangeRequests <IMicrosoftGraphOpenShiftChangeRequest[]>]: The open shift requests in the schedule.
                    [AssignedTo <String>]: scheduleChangeRequestActor
                    [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                    [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                    [State <String>]: scheduleChangeState
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [OpenShiftId <String>]: ID for the open shift.
                  [OpenShifts <IMicrosoftGraphOpenShift[]>]: The set of open shifts in a scheduling group in the schedule.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [DraftOpenShift <IMicrosoftGraphOpenShiftItem>]: openShiftItem
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Activities <IMicrosoftGraphShiftActivity[]>]: An incremental part of a shift which can cover details of when and where an employee is during their shift.
For example, an assignment or a scheduled break or lunch.
Required.
                        [Code <String>]: Customer defined code for the shiftActivity.
Required.
                        [DisplayName <String>]: The name of the shiftActivity.
Required.
                        [EndDateTime <DateTime?>]: The end date and time for the shiftActivity.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Required.
                        [IsPaid <Boolean?>]: Indicates whether the microsoft.graph.user should be paid for the activity during their shift.
Required.
                        [StartDateTime <DateTime?>]: The start date and time for the shiftActivity.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Required.
                        [Theme <String>]: scheduleEntityTheme
                      [DisplayName <String>]: The shift label of the shiftItem.
                      [Notes <String>]: The shift notes for the shiftItem.
                      [EndDateTime <DateTime?>]: 
                      [StartDateTime <DateTime?>]: 
                      [Theme <String>]: scheduleEntityTheme
                      [OpenSlotCount <Int32?>]: Count of the number of slots for the given open shift.
                    [IsStagedForDeletion <Boolean?>]: The openShift is marked for deletion, a process that is finalized when the schedule is shared.
                    [SchedulingGroupId <String>]: The ID of the schedulingGroup that contains the openShift.
                    [SharedOpenShift <IMicrosoftGraphOpenShiftItem>]: openShiftItem
                  [OpenShiftsEnabled <Boolean?>]: Indicates whether open shifts are enabled for the schedule.
                  [ProvisionStatus <String>]: operationStatus
                  [SchedulingGroups <IMicrosoftGraphSchedulingGroup[]>]: The logical grouping of users in the schedule (usually by role).
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Code <String>]: The code for the schedulingGroup to represent an external identifier.
This field must be unique within the team in Microsoft Teams and uses an alphanumeric format, with a maximum of 100 characters.
                    [DisplayName <String>]: The display name for the schedulingGroup.
Required.
                    [UserIds <String[]>]: The list of user IDs that are a member of the schedulingGroup.
Required.
                  [Shifts <IMicrosoftGraphShift[]>]: The shifts in the schedule.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [DraftShift <IMicrosoftGraphShiftItem>]: shiftItem
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [EndDateTime <DateTime?>]: 
                      [StartDateTime <DateTime?>]: 
                      [Theme <String>]: scheduleEntityTheme
                      [Activities <IMicrosoftGraphShiftActivity[]>]: An incremental part of a shift which can cover details of when and where an employee is during their shift.
For example, an assignment or a scheduled break or lunch.
Required.
                      [DisplayName <String>]: The shift label of the shiftItem.
                      [Notes <String>]: The shift notes for the shiftItem.
                    [IsStagedForDeletion <Boolean?>]: The shift is marked for deletion, a process that is finalized when the schedule is shared.
                    [SchedulingGroupId <String>]: ID of the scheduling group the shift is part of.
Required.
                    [SharedShift <IMicrosoftGraphShiftItem>]: shiftItem
                    [UserId <String>]: ID of the user assigned to the shift.
Required.
                  [StartDayOfWeek <String>]: dayOfWeek
                  [SwapShiftsChangeRequests <IMicrosoftGraphSwapShiftsChangeRequest[]>]: The swap requests for shifts in the schedule.
                    [RecipientActionMessage <String>]: The message sent by the recipient regarding the request.
                    [RecipientUserId <String>]: The recipient's user ID.
                    [SenderShiftId <String>]: The sender's shift ID.
                    [AssignedTo <String>]: scheduleChangeRequestActor
                    [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                    [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                    [State <String>]: scheduleChangeState
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [RecipientShiftId <String>]: The recipient's Shift ID
                  [SwapShiftsRequestsEnabled <Boolean?>]: Indicates whether swap shifts requests are enabled for the schedule.
                  [TimeCards <IMicrosoftGraphTimeCard[]>]: The time cards in the schedule.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Breaks <IMicrosoftGraphTimeCardBreak[]>]: The list of breaks associated with the timeCard.
                      [BreakId <String>]: ID of the timeCardBreak.
                      [End <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [DateTime <DateTime?>]: The time the entry is recorded.
                        [IsAtApprovedLocation <Boolean?>]: Indicates whether this action happens at an approved location.
                        [Notes <IMicrosoftGraphItemBody>]: itemBody
                      [Notes <IMicrosoftGraphItemBody>]: itemBody
                      [Start <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                    [ClockInEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                    [ClockOutEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                    [ConfirmedBy <String>]: confirmedBy
                    [Notes <IMicrosoftGraphItemBody>]: itemBody
                    [OriginalEntry <IMicrosoftGraphTimeCardEntry>]: timeCardEntry
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Breaks <IMicrosoftGraphTimeCardBreak[]>]: The clock-in event of the timeCard.
                      [ClockInEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                      [ClockOutEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                    [State <String>]: timeCardState
                    [UserId <String>]: User ID to which the timeCard belongs.
                  [TimeClockEnabled <Boolean?>]: Indicates whether time clock is enabled for the schedule.
                  [TimeClockSettings <IMicrosoftGraphTimeClockSettings>]: timeClockSettings
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ApprovedLocation <IMicrosoftGraphGeoCoordinates>]: geoCoordinates
                  [TimeOffReasons <IMicrosoftGraphTimeOffReason[]>]: The set of reasons for a time off in the schedule.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Code <String>]: The code of the timeOffReason to represent an external identifier.
This field must be unique within the team in Microsoft Teams and uses an alphanumeric format, with a maximum of 100 characters.
                    [DisplayName <String>]: The name of the timeOffReason.
Required.
                    [IconType <String>]: timeOffReasonIconType
                    [IsActive <Boolean?>]: Indicates whether the timeOffReason can be used when creating new entities or updating existing ones.
Required.
                  [TimeOffRequests <IMicrosoftGraphTimeOffRequest[]>]: The time off requests in the schedule.
                    [AssignedTo <String>]: scheduleChangeRequestActor
                    [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                    [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                    [State <String>]: scheduleChangeState
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [EndDateTime <DateTime?>]: The date and time the time off ends in ISO 8601 format and in UTC time.
                    [StartDateTime <DateTime?>]: The date and time the time off starts in ISO 8601 format and in UTC time.
                    [TimeOffReasonId <String>]: The reason for the time off.
                  [TimeOffRequestsEnabled <Boolean?>]: Indicates whether time off requests are enabled for the schedule.
                  [TimeZone <String>]: The time zone of the schedule team as an IANA time zone database (tz database) name; for example, America/Chicago.
For the full list of valid values, see List of tz database time zones.
Required.
                  [TimesOff <IMicrosoftGraphTimeOff[]>]: The instances of times off in the schedule.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [DraftTimeOff <IMicrosoftGraphTimeOffItem>]: timeOffItem
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [EndDateTime <DateTime?>]: 
                      [StartDateTime <DateTime?>]: 
                      [Theme <String>]: scheduleEntityTheme
                      [TimeOffReasonId <String>]: ID of the timeOffReason for this timeOffItem.
Required.
                    [IsStagedForDeletion <Boolean?>]: The timeOff is marked for deletion, a process that is finalized when the schedule is shared.
                    [SharedTimeOff <IMicrosoftGraphTimeOffItem>]: timeOffItem
                    [UserId <String>]: ID of the user assigned to the timeOff.
Required.
                  [WorkforceIntegrationIds <String[]>]: The IDs for the workforce integrations associated with this schedule.
                [Specialization <String>]: teamSpecialization
                [Summary <IMicrosoftGraphTeamSummary>]: teamSummary
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [GuestsCount <Int32?>]: Count of guests in a team.
                  [MembersCount <Int32?>]: Count of members in a team.
                  [OwnersCount <Int32?>]: Count of owners in a team.
                [Tags <IMicrosoftGraphTeamworkTag[]>]: The tags associated with the team.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Description <String>]: The description of the tag as it appears to the user in Microsoft Teams.
A teamworkTag can't have more than 200 teamworkTagMembers.
                  [DisplayName <String>]: The name of the tag as it appears to the user in Microsoft Teams.
                  [MemberCount <Int32?>]: The number of users assigned to the tag.
                  [Members <IMicrosoftGraphTeamworkTagMember[]>]: Users assigned to the tag.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [DisplayName <String>]: The member's display name.
                    [TenantId <String>]: The ID of the tenant that the tag member is a part of.
                    [UserId <String>]: The user ID of the member.
                  [TagType <String>]: teamworkTagType
                  [TeamId <String>]: ID of the team in which the tag is defined.
                [Template <IMicrosoftGraphTeamsTemplate>]: teamsTemplate
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                [TenantId <String>]: The ID of the Microsoft Entra tenant.
                [Visibility <String>]: teamVisibilityType
                [WebUrl <String>]: A hyperlink that goes to the team in the Microsoft Teams client.
You get this URL when you right-click a team in the Microsoft Teams client and select Get link to team.
This URL should be treated as an opaque blob, and not parsed.
              [LastPasswordChangeDateTime <DateTime?>]: The time when this Microsoft Entra user last changed their password or when their password was created, whichever date the latest action was performed.
The date and time information uses ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Requires $select to retrieve.
              [LegalAgeGroupClassification <String>]: Used by enterprise applications to determine the legal age group of the user.
This property is read-only and calculated based on ageGroup and consentProvidedForMinor properties.
Allowed values: null, Undefined,  MinorWithOutParentalConsent, MinorWithParentalConsent, MinorNoParentalConsentRequired, NotAdult, and Adult.
For more information, see legal age group property definitions.
Requires $select to retrieve.
              [LicenseAssignmentStates <IMicrosoftGraphLicenseAssignmentState[]>]: State of license assignments for this user.
Also indicates licenses that are directly assigned or the user inherited through group memberships.
Read-only.
Requires $select to retrieve.
                [AssignedByGroup <String>]: Indicates whether the license is directly-assigned or inherited from a group.
If directly-assigned, this field is null; if inherited through a group membership, this field contains the ID of the group.
Read-Only.
                [DisabledPlans <String[]>]: The service plans that are disabled in this assignment.
Read-Only.
                [Error <String>]: License assignment failure error.
If the license is assigned successfully, this field will be Null.
Read-Only.
The possible values are CountViolation, MutuallyExclusiveViolation, DependencyViolation, ProhibitedInUsageLocationViolation, UniquenessViolation, and Other.
For more information on how to identify and resolve license assignment errors, see here.
                [LastUpdatedDateTime <DateTime?>]: The timestamp when the state of the license assignment was last updated.
                [SkuId <String>]: The unique identifier for the SKU.
Read-Only.
                [State <String>]: Indicate the current state of this assignment.
Read-Only.
The possible values are Active, ActiveWithError, Disabled, and Error.
              [LicenseDetails <IMicrosoftGraphLicenseDetails[]>]: A collection of this user's license details.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ServicePlans <IMicrosoftGraphServicePlanInfo[]>]: Information about the service plans assigned with the license.
Read-only.
Not nullable.
                [SkuId <String>]: Unique identifier (GUID) for the service SKU.
Equal to the skuId property on the related subscribedSku object.
Read-only.
                [SkuPartNumber <String>]: Unique SKU display name.
Equal to the skuPartNumber on the related subscribedSku object; for example, AAD_Premium.
Read-only.
              [Mail <String>]: The SMTP address for the user, for example, jeff@contoso.com.
Changes to this property update the user's proxyAddresses collection to include the value as an SMTP address.
This property can't contain accent characters.
 NOTE: We don't recommend updating this property for Azure AD B2C user profiles.
Use the otherMails property instead.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, endsWith, and eq on null values).
              [MailFolders <IMicrosoftGraphMailFolder[]>]: The user's mail folders.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ChildFolderCount <Int32?>]: The number of immediate child mailFolders in the current mailFolder.
                [ChildFolders <IMicrosoftGraphMailFolder[]>]: The collection of child folders in the mailFolder.
                [DisplayName <String>]: The mailFolder's display name.
                [IsHidden <Boolean?>]: Indicates whether the mailFolder is hidden.
This property can be set only when creating the folder.
Find more information in Hidden mail folders.
                [MessageRules <IMicrosoftGraphMessageRule[]>]: The collection of rules that apply to the user's Inbox folder.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Actions <IMicrosoftGraphMessageRuleActions>]: messageRuleActions
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AssignCategories <String[]>]: A list of categories to be assigned to a message.
                    [CopyToFolder <String>]: The ID of a folder that a message is to be copied to.
                    [Delete <Boolean?>]: Indicates whether a message should be moved to the Deleted Items folder.
                    [ForwardAsAttachmentTo <IMicrosoftGraphRecipient[]>]: The email addresses of the recipients to which a message should be forwarded as an attachment.
                    [ForwardTo <IMicrosoftGraphRecipient[]>]: The email addresses of the recipients to which a message should be forwarded.
                    [MarkAsRead <Boolean?>]: Indicates whether a message should be marked as read.
                    [MarkImportance <String>]: importance
                    [MoveToFolder <String>]: The ID of the folder that a message will be moved to.
                    [PermanentDelete <Boolean?>]: Indicates whether a message should be permanently deleted and not saved to the Deleted Items folder.
                    [RedirectTo <IMicrosoftGraphRecipient[]>]: The email addresses to which a message should be redirected.
                    [StopProcessingRules <Boolean?>]: Indicates whether subsequent rules should be evaluated.
                  [Conditions <IMicrosoftGraphMessageRulePredicates>]: messageRulePredicates
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [BodyContains <String[]>]: Represents the strings that should appear in the body of an incoming message in order for the condition or exception to apply.
                    [BodyOrSubjectContains <String[]>]: Represents the strings that should appear in the body or subject of an incoming message in order for the condition or exception to apply.
                    [Categories <String[]>]: Represents the categories that an incoming message should be labeled with in order for the condition or exception to apply.
                    [FromAddresses <IMicrosoftGraphRecipient[]>]: Represents the specific sender email addresses of an incoming message in order for the condition or exception to apply.
                    [HasAttachments <Boolean?>]: Indicates whether an incoming message must have attachments in order for the condition or exception to apply.
                    [HeaderContains <String[]>]: Represents the strings that appear in the headers of an incoming message in order for the condition or exception to apply.
                    [Importance <String>]: importance
                    [IsApprovalRequest <Boolean?>]: Indicates whether an incoming message must be an approval request in order for the condition or exception to apply.
                    [IsAutomaticForward <Boolean?>]: Indicates whether an incoming message must be automatically forwarded in order for the condition or exception to apply.
                    [IsAutomaticReply <Boolean?>]: Indicates whether an incoming message must be an auto reply in order for the condition or exception to apply.
                    [IsEncrypted <Boolean?>]: Indicates whether an incoming message must be encrypted in order for the condition or exception to apply.
                    [IsMeetingRequest <Boolean?>]: Indicates whether an incoming message must be a meeting request in order for the condition or exception to apply.
                    [IsMeetingResponse <Boolean?>]: Indicates whether an incoming message must be a meeting response in order for the condition or exception to apply.
                    [IsNonDeliveryReport <Boolean?>]: Indicates whether an incoming message must be a non-delivery report in order for the condition or exception to apply.
                    [IsPermissionControlled <Boolean?>]: Indicates whether an incoming message must be permission controlled (RMS-protected) in order for the condition or exception to apply.
                    [IsReadReceipt <Boolean?>]: Indicates whether an incoming message must be a read receipt in order for the condition or exception to apply.
                    [IsSigned <Boolean?>]: Indicates whether an incoming message must be S/MIME-signed in order for the condition or exception to apply.
                    [IsVoicemail <Boolean?>]: Indicates whether an incoming message must be a voice mail in order for the condition or exception to apply.
                    [MessageActionFlag <String>]: messageActionFlag
                    [NotSentToMe <Boolean?>]: Indicates whether the owner of the mailbox must not be a recipient of an incoming message in order for the condition or exception to apply.
                    [RecipientContains <String[]>]: Represents the strings that appear in either the toRecipients or ccRecipients properties of an incoming message in order for the condition or exception to apply.
                    [SenderContains <String[]>]: Represents the strings that appear in the from property of an incoming message in order for the condition or exception to apply.
                    [Sensitivity <String>]: sensitivity
                    [SentCcMe <Boolean?>]: Indicates whether the owner of the mailbox must be in the ccRecipients property of an incoming message in order for the condition or exception to apply.
                    [SentOnlyToMe <Boolean?>]: Indicates whether the owner of the mailbox must be the only recipient in an incoming message in order for the condition or exception to apply.
                    [SentToAddresses <IMicrosoftGraphRecipient[]>]: Represents the email addresses that an incoming message must have been sent to in order for the condition or exception to apply.
                    [SentToMe <Boolean?>]: Indicates whether the owner of the mailbox must be in the toRecipients property of an incoming message in order for the condition or exception to apply.
                    [SentToOrCcMe <Boolean?>]: Indicates whether the owner of the mailbox must be in either a toRecipients or ccRecipients property of an incoming message in order for the condition or exception to apply.
                    [SubjectContains <String[]>]: Represents the strings that appear in the subject of an incoming message in order for the condition or exception to apply.
                    [WithinSizeRange <IMicrosoftGraphSizeRange>]: sizeRange
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [MaximumSize <Int32?>]: The maximum size (in kilobytes) that an incoming message must have in order for a condition or exception to apply.
                      [MinimumSize <Int32?>]: The minimum size (in kilobytes) that an incoming message must have in order for a condition or exception to apply.
                  [DisplayName <String>]: The display name of the rule.
                  [Exceptions <IMicrosoftGraphMessageRulePredicates>]: messageRulePredicates
                  [HasError <Boolean?>]: Indicates whether the rule is in an error condition.
Read-only.
                  [IsEnabled <Boolean?>]: Indicates whether the rule is enabled to be applied to messages.
                  [IsReadOnly <Boolean?>]: Indicates if the rule is read-only and cannot be modified or deleted by the rules REST API.
                  [Sequence <Int32?>]: Indicates the order in which the rule is executed, among other rules.
                [Messages <IMicrosoftGraphMessage[]>]: The collection of messages in the mailFolder.
                  [Categories <String[]>]: The categories associated with the item
                  [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
                  [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                  [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Attachments <IMicrosoftGraphAttachment[]>]: The fileAttachment and itemAttachment attachments for the message.
                  [BccRecipients <IMicrosoftGraphRecipient[]>]: The Bcc: recipients for the message.
                  [Body <IMicrosoftGraphItemBody>]: itemBody
                  [BodyPreview <String>]: The first 255 characters of the message body.
It is in text format.
                  [CcRecipients <IMicrosoftGraphRecipient[]>]: The Cc: recipients for the message.
                  [ConversationId <String>]: The ID of the conversation the email belongs to.
                  [ConversationIndex <Byte[]>]: Indicates the position of the message within the conversation.
                  [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the message.
Nullable.
                  [Flag <IMicrosoftGraphFollowupFlag>]: followupFlag
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [CompletedDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [DueDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [FlagStatus <String>]: followupFlagStatus
                    [StartDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [From <IMicrosoftGraphRecipient>]: recipient
                  [HasAttachments <Boolean?>]: Indicates whether the message has attachments.
This property doesn't include inline attachments, so if a message contains only inline attachments, this property is false.
To verify the existence of inline attachments, parse the body property to look for a src attribute, such as <IMG src='cid:image001.jpg@01D26CD8.6C05F070'>.
                  [Importance <String>]: importance
                  [InferenceClassification <String>]: inferenceClassificationType
                  [InternetMessageHeaders <IMicrosoftGraphInternetMessageHeader[]>]: A collection of message headers defined by RFC5322.
The set includes message headers indicating the network path taken by a message from the sender to the recipient.
It can also contain custom message headers that hold app data for the message.
 Requires $select to retrieve.
Read-only.
                    [Name <String>]: Represents the key in a key-value pair.
                    [Value <String>]: The value in a key-value pair.
                  [InternetMessageId <String>]: The message ID in the format specified by RFC2822.
                  [IsDeliveryReceiptRequested <Boolean?>]: Indicates whether a read receipt is requested for the message.
                  [IsDraft <Boolean?>]: Indicates whether the message is a draft.
A message is a draft if it hasn't been sent yet.
                  [IsRead <Boolean?>]: Indicates whether the message has been read.
                  [IsReadReceiptRequested <Boolean?>]: Indicates whether a read receipt is requested for the message.
                  [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the message.
Nullable.
                  [ParentFolderId <String>]: The unique identifier for the message's parent mailFolder.
                  [ReceivedDateTime <DateTime?>]: The date and time the message was received.
 The date and time information uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                  [ReplyTo <IMicrosoftGraphRecipient[]>]: The email addresses to use when replying.
                  [Sender <IMicrosoftGraphRecipient>]: recipient
                  [SentDateTime <DateTime?>]: The date and time the message was sent.
 The date and time information uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                  [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the message.
Nullable.
                  [Subject <String>]: The subject of the message.
                  [ToRecipients <IMicrosoftGraphRecipient[]>]: The To: recipients for the message.
                  [UniqueBody <IMicrosoftGraphItemBody>]: itemBody
                  [WebLink <String>]: The URL to open the message in Outlook on the web.You can append an ispopout argument to the end of the URL to change how the message is displayed.
If ispopout is not present or if it is set to 1, then the message is shown in a popout window.
If ispopout is set to 0, the browser shows the message in the Outlook on the web review pane.The message opens in the browser if you are signed in to your mailbox via Outlook on the web.
You are prompted to sign in if you are not already signed in with the browser.This URL cannot be accessed from within an iFrame.NOTE: When using this URL to access a message from a mailbox with delegate permissions, both the signed-in user and the target mailbox must be in the same database region.
For example, an error is returned when a user with a mailbox in the EUR (Europe) region attempts to access messages from a mailbox in the NAM (North America) region.
                [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the mailFolder.
Read-only.
Nullable.
                [ParentFolderId <String>]: The unique identifier for the mailFolder's parent mailFolder.
                [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the mailFolder.
Read-only.
Nullable.
                [TotalItemCount <Int32?>]: The number of items in the mailFolder.
                [UnreadItemCount <Int32?>]: The number of items in the mailFolder marked as unread.
              [MailNickname <String>]: The mail alias for the user.
This property must be specified when a user is created.
Maximum length is 64 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [MailboxSettings <IMicrosoftGraphMailboxSettings>]: mailboxSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ArchiveFolder <String>]: Folder ID of an archive folder for the user.
                [AutomaticRepliesSetting <IMicrosoftGraphAutomaticRepliesSetting>]: automaticRepliesSetting
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ExternalAudience <String>]: externalAudienceScope
                  [ExternalReplyMessage <String>]: The automatic reply to send to the specified external audience, if Status is AlwaysEnabled or Scheduled.
                  [InternalReplyMessage <String>]: The automatic reply to send to the audience internal to the signed-in user's organization, if Status is AlwaysEnabled or Scheduled.
                  [ScheduledEndDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [ScheduledStartDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [Status <String>]: automaticRepliesStatus
                [DateFormat <String>]: The date format for the user's mailbox.
                [DelegateMeetingMessageDeliveryOptions <String>]: delegateMeetingMessageDeliveryOptions
                [Language <IMicrosoftGraphLocaleInfo>]: localeInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DisplayName <String>]: A name representing the user's locale in natural language, for example, 'English (United States)'.
                  [Locale <String>]: A locale representation for the user, which includes the user's preferred language and country/region.
For example, 'en-us'.
The language component follows 2-letter codes as defined in ISO 639-1, and the country component follows 2-letter codes as defined in ISO 3166-1 alpha-2.
                [TimeFormat <String>]: The time format for the user's mailbox.
                [TimeZone <String>]: The default time zone for the user's mailbox.
                [UserPurpose <String>]: userPurpose
                [WorkingHours <IMicrosoftGraphWorkingHours>]: workingHours
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DaysOfWeek <String[]>]: The days of the week on which the user works.
                  [EndTime <String>]: The time of the day that the user stops working.
                  [StartTime <String>]: The time of the day that the user starts working.
                  [TimeZone <IMicrosoftGraphTimeZoneBase>]: timeZoneBase
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Name <String>]: The name of a time zone.
It can be a standard time zone name such as 'Hawaii-Aleutian Standard Time', or 'Customized Time Zone' for a custom time zone.
              [ManagedAppRegistrations <IMicrosoftGraphManagedAppRegistration[]>]: Zero or more managed app registrations that belong to the user.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AppIdentifier <IMicrosoftGraphMobileAppIdentifier>]: The identifier for a mobile app.
                  [(Any) <Object>]: This indicates any property can be added to this object.
                [ApplicationVersion <String>]: App version
                [AppliedPolicies <IMicrosoftGraphManagedAppPolicy[]>]: Zero or more policys already applied on the registered app when it last synchronized with managment service.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CreatedDateTime <DateTime?>]: The date and time the policy was created.
                  [Description <String>]: The policy's description.
                  [DisplayName <String>]: Policy display name.
                  [LastModifiedDateTime <DateTime?>]: Last time the policy was modified.
                  [Version <String>]: Version of the entity.
                [CreatedDateTime <DateTime?>]: Date and time of creation
                [DeviceName <String>]: Host device name
                [DeviceTag <String>]: App management SDK generated tag, which helps relate apps hosted on the same device.
Not guaranteed to relate apps in all conditions.
                [DeviceType <String>]: Host device type
                [FlaggedReasons <ManagedAppFlaggedReason[]>]: Zero or more reasons an app registration is flagged.
E.g.
app running on rooted device
                [IntendedPolicies <IMicrosoftGraphManagedAppPolicy[]>]: Zero or more policies admin intended for the app as of now.
                [LastSyncDateTime <DateTime?>]: Date and time of last the app synced with management service.
                [ManagementSdkVersion <String>]: App management SDK version
                [Operations <IMicrosoftGraphManagedAppOperation[]>]: Zero or more long running operations triggered on the app registration.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DisplayName <String>]: The operation name.
                  [LastModifiedDateTime <DateTime?>]: The last time the app operation was modified.
                  [State <String>]: The current state of the operation
                  [Version <String>]: Version of the entity.
                [PlatformVersion <String>]: Operating System version
                [UserId <String>]: The user Id to who this app registration belongs.
                [Version <String>]: Version of the entity.
              [ManagedDevices <IMicrosoftGraphManagedDevice[]>]: The managed devices associated with the user.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ComplianceState <ComplianceState?>]: Compliance state.
                [ConfigurationManagerClientEnabledFeatures <IMicrosoftGraphConfigurationManagerClientEnabledFeatures>]: configuration Manager client enabled features
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [CompliancePolicy <Boolean?>]: Whether compliance policy is managed by Intune
                  [DeviceConfiguration <Boolean?>]: Whether device configuration is managed by Intune
                  [Inventory <Boolean?>]: Whether inventory is managed by Intune
                  [ModernApps <Boolean?>]: Whether modern application is managed by Intune
                  [ResourceAccess <Boolean?>]: Whether resource access is managed by Intune
                  [WindowsUpdateForBusiness <Boolean?>]: Whether Windows Update for Business is managed by Intune
                [DeviceCategory <IMicrosoftGraphDeviceCategory>]: Device categories provides a way to organize your devices.
Using device categories, company administrators can define their own categories that make sense to their company. These categories can then be applied to a device in the Intune Azure console or selected by a user during device enrollment.
You can filter reports and create dynamic Azure Active Directory device groups based on device categories.
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Description <String>]: Optional description for the device category.
                  [DisplayName <String>]: Display name for the device category.
                [DeviceCompliancePolicyStates <IMicrosoftGraphDeviceCompliancePolicyState[]>]: Device compliance policy states for this device.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DisplayName <String>]: The name of the policy for this policyBase
                  [PlatformType <PolicyPlatformType?>]: Supported platform types for policies.
                  [SettingCount <Int32?>]: Count of how many setting a policy holds
                  [SettingStates <IMicrosoftGraphDeviceCompliancePolicySettingState[]>]: 
                    [CurrentValue <String>]: Current value of setting on device
                    [ErrorCode <Int64?>]: Error code for the setting
                    [ErrorDescription <String>]: Error description
                    [InstanceDisplayName <String>]: Name of setting instance that is being reported.
                    [Setting <String>]: The setting that is being reported
                    [SettingName <String>]: Localized/user friendly setting name that is being reported
                    [Sources <IMicrosoftGraphSettingSource[]>]: Contributing policies
                      [DisplayName <String>]: 
                      [Id <String>]: 
                      [SourceType <String>]: settingSourceType
                    [State <String>]: complianceStatus
                    [UserEmail <String>]: UserEmail
                    [UserId <String>]: UserId
                    [UserName <String>]: UserName
                    [UserPrincipalName <String>]: UserPrincipalName.
                  [State <String>]: complianceStatus
                  [Version <Int32?>]: The version of the policy
                [DeviceConfigurationStates <IMicrosoftGraphDeviceConfigurationState[]>]: Device configuration states for this device.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DisplayName <String>]: The name of the policy for this policyBase
                  [PlatformType <PolicyPlatformType?>]: Supported platform types for policies.
                  [SettingCount <Int32?>]: Count of how many setting a policy holds
                  [SettingStates <IMicrosoftGraphDeviceConfigurationSettingState[]>]: 
                    [CurrentValue <String>]: Current value of setting on device
                    [ErrorCode <Int64?>]: Error code for the setting
                    [ErrorDescription <String>]: Error description
                    [InstanceDisplayName <String>]: Name of setting instance that is being reported.
                    [Setting <String>]: The setting that is being reported
                    [SettingName <String>]: Localized/user friendly setting name that is being reported
                    [Sources <IMicrosoftGraphSettingSource[]>]: Contributing policies
                    [State <String>]: complianceStatus
                    [UserEmail <String>]: UserEmail
                    [UserId <String>]: UserId
                    [UserName <String>]: UserName
                    [UserPrincipalName <String>]: UserPrincipalName.
                  [State <String>]: complianceStatus
                  [Version <Int32?>]: The version of the policy
                [DeviceEnrollmentType <DeviceEnrollmentType?>]: Possible ways of adding a mobile device to management.
                [DeviceHealthAttestationState <IMicrosoftGraphDeviceHealthAttestationState>]: deviceHealthAttestationState
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AttestationIdentityKey <String>]: TWhen an Attestation Identity Key (AIK) is present on a device, it indicates that the device has an endorsement key (EK) certificate.
                  [BitLockerStatus <String>]: On or Off of BitLocker Drive Encryption
                  [BootAppSecurityVersion <String>]: The security version number of the Boot Application
                  [BootDebugging <String>]: When bootDebugging is enabled, the device is used in development and testing
                  [BootManagerSecurityVersion <String>]: The security version number of the Boot Application
                  [BootManagerVersion <String>]: The version of the Boot Manager
                  [BootRevisionListInfo <String>]: The Boot Revision List that was loaded during initial boot on the attested device
                  [CodeIntegrity <String>]: When code integrity is enabled, code execution is restricted to integrity verified code
                  [CodeIntegrityCheckVersion <String>]: The version of the Boot Manager
                  [CodeIntegrityPolicy <String>]: The Code Integrity policy that is controlling the security of the boot environment
                  [ContentNamespaceUrl <String>]: The DHA report version.
(Namespace version)
                  [ContentVersion <String>]: The HealthAttestation state schema version
                  [DataExcutionPolicy <String>]: DEP Policy defines a set of hardware and software technologies that perform additional checks on memory
                  [DeviceHealthAttestationStatus <String>]: The DHA report version.
(Namespace version)
                  [EarlyLaunchAntiMalwareDriverProtection <String>]: ELAM provides protection for the computers in your network when they start up
                  [HealthAttestationSupportedStatus <String>]: This attribute indicates if DHA is supported for the device
                  [HealthStatusMismatchInfo <String>]: This attribute appears if DHA-Service detects an integrity issue
                  [IssuedDateTime <DateTime?>]: The DateTime when device was evaluated or issued to MDM
                  [LastUpdateDateTime <String>]: The Timestamp of the last update.
                  [OperatingSystemKernelDebugging <String>]: When operatingSystemKernelDebugging is enabled, the device is used in development and testing
                  [OperatingSystemRevListInfo <String>]: The Operating System Revision List that was loaded during initial boot on the attested device
                  [Pcr0 <String>]: The measurement that is captured in PCR[0]
                  [PcrHashAlgorithm <String>]: Informational attribute that identifies the HASH algorithm that was used by TPM
                  [ResetCount <Int64?>]: The number of times a PC device has hibernated or resumed
                  [RestartCount <Int64?>]: The number of times a PC device has rebooted
                  [SafeMode <String>]: Safe mode is a troubleshooting option for Windows that starts your computer in a limited state
                  [SecureBoot <String>]: When Secure Boot is enabled, the core components must have the correct cryptographic signatures
                  [SecureBootConfigurationPolicyFingerPrint <String>]: Fingerprint of the Custom Secure Boot Configuration Policy
                  [TestSigning <String>]: When test signing is allowed, the device does not enforce signature validation during boot
                  [TpmVersion <String>]: The security version number of the Boot Application
                  [VirtualSecureMode <String>]: Indicates whether the device has Virtual Secure Mode (VSM) enabled.
Virtual Secure Mode (VSM) is a container that protects high value assets from a compromised kernel.
This property will be deprecated in beta from August 2023.
Support for this property will end in August 2025 for v1.0 API.
A new property virtualizationBasedSecurity is added and used instead.
The value used for virtualSecureMode will be passed by virtualizationBasedSecurity during the deprecation process.
Possible values are 'enabled', 'disabled' and 'notApplicable'.
'enabled' indicates Virtual Secure Mode (VSM) is enabled.
'disabled' indicates Virtual Secure Mode (VSM) is disabled.
'notApplicable' indicates the device is not a Windows 11 device.
Default value is 'notApplicable'.
                  [WindowsPe <String>]: Operating system running with limited services that is used to prepare a computer for Windows
                [DeviceRegistrationState <DeviceRegistrationState?>]: Device registration status.
                [ExchangeAccessState <DeviceManagementExchangeAccessState?>]: Device Exchange Access State.
                [ExchangeAccessStateReason <DeviceManagementExchangeAccessStateReason?>]: Device Exchange Access State Reason.
                [LogCollectionRequests <IMicrosoftGraphDeviceLogCollectionResponse[]>]: List of log collection requests
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [EnrolledByUser <String>]: The User Principal Name (UPN) of the user that enrolled the device.
                  [ExpirationDateTimeUtc <DateTime?>]: The DateTime of the expiration of the logs.
                  [InitiatedByUserPrincipalName <String>]: The UPN for who initiated the request.
                  [ManagedDeviceId <String>]: Indicates Intune device unique identifier.
                  [ReceivedDateTimeUtc <DateTime?>]: The DateTime the request was received.
                  [RequestedDateTimeUtc <DateTime?>]: The DateTime of the request.
                  [SizeInKb <Double?>]: The size of the logs in KB.
Valid values -1.79769313486232E+308 to 1.79769313486232E+308
                  [Status <AppLogUploadState?>]: AppLogUploadStatus
                [ManagedDeviceName <String>]: Automatically generated name to identify a device.
Can be overwritten to a user friendly name.
                [ManagedDeviceOwnerType <ManagedDeviceOwnerType?>]: Owner type of device.
                [ManagementAgent <ManagementAgentType?>]: managementAgentType
                [ManagementState <ManagementState?>]: Management state of device in Microsoft Intune.
                [Notes <String>]: Notes on the device created by IT Admin.
Default is null.
To retrieve actual values GET call needs to be made, with device id and included in select parameter.
Supports: $select.
$Search is not supported.
                [PartnerReportedThreatState <ManagedDevicePartnerReportedHealthState?>]: Available health states for the Device Health API
                [Users <IMicrosoftGraphUser[]>]: The primary users associated with the managed device.
                [WindowsProtectionState <IMicrosoftGraphWindowsProtectionState>]: Device protection status entity.
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AntiMalwareVersion <String>]: Current anti malware version
                  [ControlledConfigurationEnabled <Boolean?>]: When TRUE indicates the Windows Defender controlled configuration feature is enabled, when FALSE indicates the Windows Defender controlled configuration feature is not enabled.
Defaults to setting on client device.
                  [DetectedMalwareState <IMicrosoftGraphWindowsDeviceMalwareState[]>]: Device malware list
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AdditionalInformationUrl <String>]: Information URL to learn more about the malware
                    [Category <WindowsMalwareCategory?>]: Malware category id
                    [DetectionCount <Int32?>]: Number of times the malware is detected
                    [DisplayName <String>]: Malware name
                    [ExecutionState <WindowsMalwareExecutionState?>]: Malware execution status
                    [InitialDetectionDateTime <DateTime?>]: Initial detection datetime of the malware
                    [LastStateChangeDateTime <DateTime?>]: The last time this particular threat was changed
                    [Severity <WindowsMalwareSeverity?>]: Malware severity
                    [State <WindowsMalwareState?>]: Malware current status
                    [ThreatState <WindowsMalwareThreatState?>]: Malware threat status
                  [DeviceState <WindowsDeviceHealthState?>]: Computer endpoint protection state
                  [EngineVersion <String>]: Current endpoint protection engine's version
                  [FullScanOverdue <Boolean?>]: When TRUE indicates full scan is overdue, when FALSE indicates full scan is not overdue.
Defaults to setting on client device.
                  [FullScanRequired <Boolean?>]: When TRUE indicates full scan is required, when FALSE indicates full scan is not required.
Defaults to setting on client device.
                  [IsVirtualMachine <Boolean?>]: When TRUE indicates the device is a virtual machine, when FALSE indicates the device is not a virtual machine.
Defaults to setting on client device.
                  [LastFullScanDateTime <DateTime?>]: Last quick scan datetime
                  [LastFullScanSignatureVersion <String>]: Last full scan signature version
                  [LastQuickScanDateTime <DateTime?>]: Last quick scan datetime
                  [LastQuickScanSignatureVersion <String>]: Last quick scan signature version
                  [LastReportedDateTime <DateTime?>]: Last device health status reported time
                  [MalwareProtectionEnabled <Boolean?>]: When TRUE indicates anti malware is enabled when FALSE indicates anti malware is not enabled.
                  [NetworkInspectionSystemEnabled <Boolean?>]: When TRUE indicates network inspection system enabled, when FALSE indicates network inspection system is not enabled.
Defaults to setting on client device.
                  [ProductStatus <WindowsDefenderProductStatus?>]: Product Status of Windows Defender
                  [QuickScanOverdue <Boolean?>]: When TRUE indicates quick scan is overdue, when FALSE indicates quick scan is not overdue.
Defaults to setting on client device.
                  [RealTimeProtectionEnabled <Boolean?>]: When TRUE indicates real time protection is enabled, when FALSE indicates real time protection is not enabled.
Defaults to setting on client device.
                  [RebootRequired <Boolean?>]: When TRUE indicates reboot is required, when FALSE indicates when TRUE indicates reboot is not required.
Defaults to setting on client device.
                  [SignatureUpdateOverdue <Boolean?>]: When TRUE indicates signature is out of date, when FALSE indicates signature is not out of date.
Defaults to setting on client device.
                  [SignatureVersion <String>]: Current malware definitions version
                  [TamperProtectionEnabled <Boolean?>]: When TRUE indicates the Windows Defender tamper protection feature is enabled, when FALSE indicates the Windows Defender tamper protection feature is not enabled.
Defaults to setting on client device.
              [Manager <IMicrosoftGraphDirectoryObject>]: directoryObject
              [MemberOf <IMicrosoftGraphDirectoryObject[]>]: The groups and directory roles that the user is a member of.
Read-only.
Nullable.
Supports $expand.
              [Messages <IMicrosoftGraphMessage[]>]: The messages in a mailbox or folder.
Read-only.
Nullable.
              [MobilePhone <String>]: The primary cellular telephone number for the user.
Read-only for users synced from the on-premises directory.
Maximum length is 64 characters.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values) and $search.
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
              [MySite <String>]: The URL for the user's site.
Requires $select to retrieve.
              [Notes <IMicrosoftGraphNote[]>]: The notes in the user's Notes folder.
Read-only.
Nullable.
                [Categories <String[]>]: The categories associated with the item
                [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
                [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Attachments <IMicrosoftGraphAttachment[]>]: The file attachments for the note.
Only inline image attachments (image/png, image/jpeg, image/gif, or image/bmp) are supported, with a maximum size of 3 MB per attachment.
Use $expand to retrieve attachments.
                [Body <IMicrosoftGraphItemBody>]: itemBody
                [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the note.
                [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the note.
                [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the note.
                [Subject <String>]: The title of the note.
Supports $filter (eq, ne, startsWith) and $orderby.
              [Oauth2PermissionGrants <IMicrosoftGraphOAuth2PermissionGrant[]>]: 
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ClientId <String>]: The object id (not appId) of the client service principal for the application that's authorized to act on behalf of a signed-in user when accessing an API.
Required.
Supports $filter (eq only).
                [ConsentType <String>]: Indicates if authorization is granted for the client application to impersonate all users or only a specific user.
AllPrincipals indicates authorization to impersonate all users.
Principal indicates authorization to impersonate a specific user.
Consent on behalf of all users can be granted by an administrator.
Nonadmin users might be authorized to consent on behalf of themselves in some cases, for some delegated permissions.
Required.
Supports $filter (eq only).
                [PrincipalId <String>]: The id of the user on behalf of whom the client is authorized to access the resource, when consentType is Principal.
If consentType is AllPrincipals this value is null.
Required when consentType is Principal.
Supports $filter (eq only).
                [ResourceId <String>]: The id of the resource service principal to which access is authorized.
This identifies the API that the client is authorized to attempt to call on behalf of a signed-in user.
Supports $filter (eq only).
                [Scope <String>]: A space-separated list of the claim values for delegated permissions that should be included in access tokens for the resource application (the API).
For example, openid User.Read GroupMember.Read.All.
Each claim value should match the value field of one of the delegated permissions defined by the API, listed in the oauth2PermissionScopes property of the resource service principal.
Must not exceed 3,850 characters in length.
              [OfficeLocation <String>]: The office location in the user's place of business.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [OnPremisesDistinguishedName <String>]: Contains the on-premises Active Directory distinguished name or DN.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
              [OnPremisesDomainName <String>]: Contains the on-premises domainFQDN, also called dnsDomainName synchronized from the on-premises directory.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
              [OnPremisesExtensionAttributes <IMicrosoftGraphOnPremisesExtensionAttributes>]: onPremisesExtensionAttributes
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ExtensionAttribute1 <String>]: First customizable extension attribute.
                [ExtensionAttribute10 <String>]: Tenth customizable extension attribute.
                [ExtensionAttribute11 <String>]: Eleventh customizable extension attribute.
                [ExtensionAttribute12 <String>]: Twelfth customizable extension attribute.
                [ExtensionAttribute13 <String>]: Thirteenth customizable extension attribute.
                [ExtensionAttribute14 <String>]: Fourteenth customizable extension attribute.
                [ExtensionAttribute15 <String>]: Fifteenth customizable extension attribute.
                [ExtensionAttribute2 <String>]: Second customizable extension attribute.
                [ExtensionAttribute3 <String>]: Third customizable extension attribute.
                [ExtensionAttribute4 <String>]: Fourth customizable extension attribute.
                [ExtensionAttribute5 <String>]: Fifth customizable extension attribute.
                [ExtensionAttribute6 <String>]: Sixth customizable extension attribute.
                [ExtensionAttribute7 <String>]: Seventh customizable extension attribute.
                [ExtensionAttribute8 <String>]: Eighth customizable extension attribute.
                [ExtensionAttribute9 <String>]: Ninth customizable extension attribute.
              [OnPremisesImmutableId <String>]: This property is used to associate an on-premises Active Directory user account to their Microsoft Entra user object.
This property must be specified when creating a new user account in the Graph if you're using a federated domain for the user's userPrincipalName (UPN) property.
NOTE: The $ and _ characters can't be used when specifying this property.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
              [OnPremisesLastSyncDateTime <DateTime?>]: Indicates the last time at which the object was synced with the on-premises directory; for example: 2013-02-16T03:04:54Z.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in).
              [OnPremisesProvisioningErrors <IMicrosoftGraphOnPremisesProvisioningError[]>]: Errors when using Microsoft synchronization product during provisioning.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le).
                [Category <String>]: Category of the provisioning error.
Note: Currently, there is only one possible value.
Possible value: PropertyConflict - indicates a property value is not unique.
Other objects contain the same value for the property.
                [OccurredDateTime <DateTime?>]: The date and time at which the error occurred.
                [PropertyCausingError <String>]: Name of the directory property causing the error.
Current possible values: UserPrincipalName or ProxyAddress
                [Value <String>]: Value of the property causing the error.
              [OnPremisesSamAccountName <String>]: Contains the on-premises samAccountName synchronized from the on-premises directory.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith).
              [OnPremisesSecurityIdentifier <String>]: Contains the on-premises security identifier (SID) for the user that was synchronized from on-premises to the cloud.
Read-only.
Requires $select to retrieve.
Supports $filter (eq including on null values).
              [OnPremisesSyncBehavior <IMicrosoftGraphOnPremisesSyncBehavior>]: onPremisesSyncBehavior
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [IsCloudManaged <Boolean?>]: 
              [OnPremisesSyncEnabled <Boolean?>]: true if this user object is currently being synced from an on-premises Active Directory (AD); otherwise the user isn't being synced and can be managed in Microsoft Entra ID.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, in, and eq on null values).
              [OnPremisesUserPrincipalName <String>]: Contains the on-premises userPrincipalName synchronized from the on-premises directory.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith).
              [Onenote <IMicrosoftGraphOnenote>]: onenote
              [OnlineMeetings <IMicrosoftGraphOnlineMeeting[]>]: Information about a meeting, including the URL used to join a meeting, the attendees list, and the description.
                [AllowAttendeeToEnableCamera <Boolean?>]: Indicates whether attendees can turn on their camera.
                [AllowAttendeeToEnableMic <Boolean?>]: Indicates whether attendees can turn on their microphone.
                [AllowBreakoutRooms <Boolean?>]: Indicates whether breakout rooms are enabled for the meeting.
                [AllowCopyingAndSharingMeetingContent <Boolean?>]: Indicates whether the ability to copy and share meeting content is enabled for the meeting.
                [AllowLiveShare <String>]: meetingLiveShareOptions
                [AllowMeetingChat <String>]: meetingChatMode
                [AllowParticipantsToChangeName <Boolean?>]: Specifies if participants are allowed to rename themselves in an instance of the meeting.
                [AllowPowerPointSharing <Boolean?>]: Indicates whether PowerPoint live is enabled for the meeting.
                [AllowRecording <Boolean?>]: Indicates whether recording is enabled for the meeting.
                [AllowTeamworkReactions <Boolean?>]: Indicates if Teams reactions are enabled for the meeting.
                [AllowTranscription <Boolean?>]: Indicates whether transcription is enabled for the meeting.
                [AllowWhiteboard <Boolean?>]: Indicates whether whiteboard is enabled for the meeting.
                [AllowedLobbyAdmitters <String>]: allowedLobbyAdmitterRoles
                [AllowedPresenters <String>]: onlineMeetingPresenters
                [AttendanceReports <IMicrosoftGraphMeetingAttendanceReport[]>]: The attendance reports of an online meeting.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AttendanceRecords <IMicrosoftGraphAttendanceRecord[]>]: List of attendance records of an attendance report.
Read-only.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AttendanceIntervals <IMicrosoftGraphAttendanceInterval[]>]: List of time periods between joining and leaving a meeting.
                      [DurationInSeconds <Int32?>]: Duration of the meeting interval in seconds; that is, the difference between joinDateTime and leaveDateTime.
                      [JoinDateTime <DateTime?>]: The time the attendee joined in UTC.
                      [LeaveDateTime <DateTime?>]: The time the attendee left in UTC.
                    [EmailAddress <String>]: Email address of the user associated with this attendance record.
                    [ExternalRegistrationInformation <IMicrosoftGraphVirtualEventExternalRegistrationInformation>]: virtualEventExternalRegistrationInformation
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Referrer <String>]: A URL or string that represents the location from which the registrant registered.
Optional.
                      [RegistrationId <String>]: The identifier for a virtualEventExternalRegistrationInformation object.
Optional.
If set, the maximum supported length is 256 characters.
                    [Identity <IMicrosoftGraphIdentity>]: identity
                    [RegistrationId <String>]: Unique identifier of a virtualEventRegistration that is available to all participants registered for the virtualEventWebinar.
                    [Role <String>]: Role of the attendee.
The possible values are: None, Attendee, Presenter, and Organizer.
                    [TotalAttendanceInSeconds <Int32?>]: Total duration of the attendances in seconds.
                  [ExternalEventInformation <IMicrosoftGraphVirtualEventExternalInformation[]>]: The external information of a virtual event.
Returned only for event organizers or coorganizers.
Read-only.
                    [ApplicationId <String>]: Identifier of the application that hosts the externalEventId.
Read-only.
                    [ExternalEventId <String>]: The identifier for a virtualEventExternalInformation object that associates the virtual event with an event ID in an external application.
This association bundles all the information (both supported and not supported in virtualEvent) into one virtual event object.
Optional.
If set, the maximum supported length is 256 characters.
                  [MeetingEndDateTime <DateTime?>]: UTC time when the meeting ended.
Read-only.
                  [MeetingStartDateTime <DateTime?>]: UTC time when the meeting started.
Read-only.
                  [TotalParticipantCount <Int32?>]: Total number of participants.
Read-only.
                [AudioConferencing <IMicrosoftGraphAudioConferencing>]: audioConferencing
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ConferenceId <String>]: The conference id of the online meeting.
                  [DialinUrl <String>]: A URL to the externally-accessible web page that contains dial-in information.
                  [TollFreeNumber <String>]: The toll-free number that connects to the Audio Conference Provider.
                  [TollFreeNumbers <String[]>]: List of toll-free numbers that are displayed in the meeting invite.
                  [TollNumber <String>]: The toll number that connects to the Audio Conference Provider.
                  [TollNumbers <String[]>]: List of toll numbers that are displayed in the meeting invite.
                [ChatInfo <IMicrosoftGraphChatInfo>]: chatInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [MessageId <String>]: The unique identifier of a message in a Microsoft Teams channel.
                  [ReplyChainMessageId <String>]: The ID of the reply message.
                  [ThreadId <String>]: The unique identifier for a thread in Microsoft Teams.
                [ChatRestrictions <IMicrosoftGraphChatRestrictions>]: chatRestrictions
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowTextOnly <Boolean?>]: Indicates whether only text is allowed in the meeting chat.
Optional.
                [CloudVideoInteropInfo <IMicrosoftGraphCloudVideoInteropInfo>]: cloudVideoInteropInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [MoreInfoWebUrl <String>]: Provides other video teleconferencing (VTC) dial-in options.
Read-only.
                  [TenantKey <String>]: The tenant key that is used to dial into the interactive voice response (IVR) of the partner CVI service.
                  [VideoTeleconferenceId <String>]: The video teleconferencing ID.
Read-only.
                [ExpiryDateTime <DateTime?>]: Indicates the date and time when the meeting resource expires.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [IsEndToEndEncryptionEnabled <Boolean?>]: Indicates whether end-to-end encryption (E2EE) is enabled for the online meeting.
                [IsEntryExitAnnounced <Boolean?>]: Indicates whether to announce when callers join or leave.
                [JoinInformation <IMicrosoftGraphItemBody>]: itemBody
                [JoinMeetingIdSettings <IMicrosoftGraphJoinMeetingIdSettings>]: joinMeetingIdSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [IsPasscodeRequired <Boolean?>]: Indicates whether a passcode is required to join a meeting when using joinMeetingId.
Optional.
                  [JoinMeetingId <String>]: The meeting ID to be used to join a meeting.
Optional.
Read-only.
                  [Passcode <String>]: The passcode to join a meeting.
 Optional.
Read-only.
                [JoinWebUrl <String>]: The join URL of the online meeting.
Read-only.
                [LobbyBypassSettings <IMicrosoftGraphLobbyBypassSettings>]: lobbyBypassSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [IsDialInBypassEnabled <Boolean?>]: Specifies whether or not to always let dial-in callers bypass the lobby.
Optional.
                  [Scope <String>]: lobbyBypassScope
                [MeetingOptionsWebUrl <String>]: Provides the URL to the Teams meeting options page for the specified meeting.
This link allows only the organizer to configure meeting settings.
                [MeetingSpokenLanguageTag <String>]: Specifies the spoken language used during the meeting for recording and transcription purposes.
                [MeetingType <String>]: onlineMeetingType
                [RecordAutomatically <Boolean?>]: Indicates whether to record the meeting automatically.
                [SensitivityLabelAssignment <IMicrosoftGraphOnlineMeetingSensitivityLabelAssignment>]: onlineMeetingSensitivityLabelAssignment
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [SensitivityLabelId <String>]: The ID of the sensitivity label that is applied to the Teams meeting.
                [ShareMeetingChatHistoryDefault <String>]: meetingChatHistoryDefaultMode
                [Subject <String>]: The subject of the online meeting.
                [VideoTeleconferenceId <String>]: The video teleconferencing ID.
Read-only.
                [WatermarkProtection <IMicrosoftGraphWatermarkProtectionValues>]: watermarkProtectionValues
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [IsEnabledForContentSharing <Boolean?>]: Indicates whether to apply a watermark to any shared content.
                  [IsEnabledForVideo <Boolean?>]: Indicates whether to apply a watermark to everyone's video feed.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AttendeeReport <Byte[]>]: The content stream of the attendee report of a Microsoft Teams live event.
Read-only.
                [BroadcastSettings <IMicrosoftGraphBroadcastMeetingSettings>]: broadcastMeetingSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowedAudience <String>]: broadcastMeetingAudience
                  [Captions <IMicrosoftGraphBroadcastMeetingCaptionSettings>]: broadcastMeetingCaptionSettings
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [IsCaptionEnabled <Boolean?>]: Indicates whether captions are enabled for this Teams live event.
                    [SpokenLanguage <String>]: The spoken language.
                    [TranslationLanguages <String[]>]: The translation languages (choose up to 6).
                  [IsAttendeeReportEnabled <Boolean?>]: Indicates whether attendee report is enabled for this Teams live event.
Default value is false.
                  [IsQuestionAndAnswerEnabled <Boolean?>]: Indicates whether Q&A is enabled for this Teams live event.
Default value is false.
                  [IsRecordingEnabled <Boolean?>]: Indicates whether recording is enabled for this Teams live event.
Default value is false.
                  [IsVideoOnDemandEnabled <Boolean?>]: Indicates whether video on demand is enabled for this Teams live event.
Default value is false.
                [CreationDateTime <DateTime?>]: The meeting creation time in UTC.
Read-only.
                [EndDateTime <DateTime?>]: The meeting end time in UTC.
Required when you create an online meeting.
                [ExternalId <String>]: The external ID that is a custom identifier.
Optional.
                [IsBroadcast <Boolean?>]: Indicates whether this meeting is a Teams live event.
                [MeetingTemplateId <String>]: The ID of the meeting template.
                [Participants <IMicrosoftGraphMeetingParticipants>]: meetingParticipants
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Attendees <IMicrosoftGraphMeetingParticipantInfo[]>]: Information about the meeting attendees.
                    [Identity <IMicrosoftGraphIdentitySet>]: identitySet
                    [Role <String>]: onlineMeetingRole
                    [Upn <String>]: User principal name of the participant.
                  [Organizer <IMicrosoftGraphMeetingParticipantInfo>]: meetingParticipantInfo
                [Recordings <IMicrosoftGraphCallRecording[]>]: The recordings of an online meeting.
Read-only.
                [StartDateTime <DateTime?>]: The meeting start time in UTC.
                [Transcripts <IMicrosoftGraphCallTranscript[]>]: The transcripts of an online meeting.
Read-only.
              [OtherMails <String[]>]: A list of other email addresses for the user; for example: ['bob@contoso.com', 'Robert@fabrikam.com'].
Can store up to 250 values, each with a limit of 250 characters.
NOTE: This property can't contain accent characters.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le, in, startsWith, endsWith, /$count eq 0, /$count ne 0).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
              [Outlook <IMicrosoftGraphOutlookUser>]: outlookUser
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [MasterCategories <IMicrosoftGraphOutlookCategory[]>]: A list of categories defined for the user.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Color <String>]: categoryColor
                  [DisplayName <String>]: A unique name that identifies a category in the user's mailbox.
After a category is created, the name cannot be changed.
Read-only.
              [OwnedDevices <IMicrosoftGraphDirectoryObject[]>]: Devices the user owns.
Read-only.
Nullable.
Supports $expand and $filter (/$count eq 0, /$count ne 0, /$count eq 1, /$count ne 1).
              [OwnedObjects <IMicrosoftGraphDirectoryObject[]>]: Directory objects the user owns.
Read-only.
Nullable.
Supports $expand, $select nested in $expand, and $filter (/$count eq 0, /$count ne 0, /$count eq 1, /$count ne 1).
              [PasswordPolicies <String>]: Specifies password policies for the user.
This value is an enumeration with one possible value being DisableStrongPassword, which allows weaker passwords than the default policy to be specified.
DisablePasswordExpiration can also be specified.
The two might be specified together; for example: DisablePasswordExpiration, DisableStrongPassword.
Requires $select to retrieve.
For more information on the default password policies, see Microsoft Entra password policies.
Supports $filter (ne, not, and eq on null values).
              [PasswordProfile <IMicrosoftGraphPasswordProfile>]: passwordProfile
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ForceChangePasswordNextSignIn <Boolean?>]: true if the user must change their password on the next sign-in; otherwise false.
                [ForceChangePasswordNextSignInWithMfa <Boolean?>]: If true, at next sign-in, the user must perform a multifactor authentication (MFA) before being forced to change their password.
The behavior is identical to forceChangePasswordNextSignIn except that the user is required to first perform a multifactor authentication before password change.
After a password change, this property will be automatically reset to false.
If not set, default is false.
                [Password <String>]: The password for the user.
This property is required when a user is created.
It can be updated, but the user will be required to change the password on the next sign-in.
The password must satisfy minimum requirements as specified by the user's passwordPolicies property.
By default, a strong password is required.
              [PastProjects <String[]>]: A list for the user to enumerate their past projects.
Requires $select to retrieve.
              [People <IMicrosoftGraphPerson[]>]: People that are relevant to the user.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Birthday <String>]: The person's birthday.
                [CompanyName <String>]: The name of the person's company.
                [Department <String>]: The person's department.
                [DisplayName <String>]: The person's display name.
                [GivenName <String>]: The person's given name.
                [ImAddress <String>]: The instant message voice over IP (VOIP) session initiation protocol (SIP) address for the user.
Read-only.
                [IsFavorite <Boolean?>]: True if the user has flagged this person as a favorite.
                [JobTitle <String>]: The person's job title.
                [OfficeLocation <String>]: The location of the person's office.
                [PersonNotes <String>]: Free-form notes that the user has taken about this person.
                [PersonType <IMicrosoftGraphPersonType>]: personType
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Class <String>]: The type of data source, such as Person.
                  [Subclass <String>]: The secondary type of data source, such as OrganizationUser.
                [Phones <IMicrosoftGraphPhone[]>]: The person's phone numbers.
                [PostalAddresses <IMicrosoftGraphLocation[]>]: The person's addresses.
                [Profession <String>]: The person's profession.
                [ScoredEmailAddresses <IMicrosoftGraphScoredEmailAddress[]>]: The person's email addresses.
                  [Address <String>]: The email address.
                  [ItemId <String>]: 
                  [RelevanceScore <Double?>]: The relevance score of the email address.
A relevance score is used as a sort key, in relation to the other returned results.
A higher relevance score value corresponds to a more relevant result.
Relevance is determined by the user’s communication and collaboration patterns and business relationships.
                  [SelectionLikelihood <String>]: selectionLikelihoodInfo
                [Surname <String>]: The person's surname.
                [UserPrincipalName <String>]: The user principal name (UPN) of the person.
The UPN is an Internet-style login name for the person based on the Internet standard RFC 822.
By convention, this should map to the person's email name.
The general format is alias@domain.
                [Websites <IMicrosoftGraphWebsite[]>]: The person's websites.
                  [Address <String>]: The URL of the website.
                  [DisplayName <String>]: The display name of the web site.
                  [Type <String>]: websiteType
                [YomiCompany <String>]: The phonetic Japanese name of the person's company.
              [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: List all resource-specific permission grants of a user.
              [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
              [Photos <IMicrosoftGraphProfilePhoto[]>]: The collection of the user's profile photos in different sizes.
Read-only.
              [Planner <IMicrosoftGraphPlannerUser>]: plannerUser
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Plans <IMicrosoftGraphPlannerPlan[]>]: Read-only.
Nullable.
Returns the plannerTasks assigned to the user.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Buckets <IMicrosoftGraphPlannerBucket[]>]: Read-only.
Nullable.
Collection of buckets in the plan.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Name <String>]: Name of the bucket.
                    [OrderHint <String>]: Hint used to order items of this type in a list view.
For details about the supported format, see Using order hints in Planner.
                    [PlanId <String>]: Plan ID to which the bucket belongs.
                    [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The collection of tasks in the bucket.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [ActiveChecklistItemCount <Int32?>]: Number of checklist items with value set to false, representing incomplete items.
                      [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
                        [(Any) <Object>]: This indicates any property can be added to this object.
                      [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
                          [(Any) <Object>]: This indicates any property can be added to this object.
                        [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
                      [AssigneePriority <String>]: Hint used to order items of this type in a list view.
The format is defined as outlined here.
                      [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
                        [(Any) <Object>]: This indicates any property can be added to this object.
                      [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the plan that the task is in.
It's 28 characters long and case-sensitive.
Format validation is done on the service.
                      [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
                      [ChecklistItemCount <Int32?>]: Number of checklist items that are present on the task.
                      [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [CompletedDateTime <DateTime?>]: Read-only.
Date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                      [ConversationThreadId <String>]: Thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
                      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                      [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
                          [(Any) <Object>]: This indicates any property can be added to this object.
                        [Description <String>]: Description of the task.
                        [PreviewType <String>]: plannerPreviewType
                        [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
                          [(Any) <Object>]: This indicates any property can be added to this object.
                      [DueDateTime <DateTime?>]: Date and time at which the task is due.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                      [HasDescription <Boolean?>]: Read-only.
Value is true if the details object of the task has a nonempty description and false otherwise.
                      [OrderHint <String>]: Hint used to order items of this type in a list view.
The format is defined as outlined here.
                      [PercentComplete <Int32?>]: Percentage of task completion.
When set to 100, the task is considered completed.
                      [PlanId <String>]: Plan ID to which the task belongs.
                      [PreviewType <String>]: plannerPreviewType
                      [Priority <Int32?>]: Priority of the task.
The valid range of values is between 0 and 10, with the increasing value being lower priority (0 has the highest priority and 10 has the lowest priority).
 Currently, Planner interprets values 0 and 1 as 'urgent', 2, 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
 Additionally, Planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
                      [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
                      [ReferenceCount <Int32?>]: Number of external references that exist on the task.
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
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the plan is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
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
                    [SharedWith <IMicrosoftGraphPlannerUserIds>]: plannerUserIds
                      [(Any) <Object>]: This indicates any property can be added to this object.
                  [Owner <String>]: Use the container property instead.
ID of the group that owns the plan.
After it's set, this property can’t be updated.
This property won't return a valid group ID if the container of the plan isn't a group.
                  [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
Collection of tasks in the plan.
                  [Title <String>]: Required.
Title of the plan.
                [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
Returns the plannerPlans shared with the user.
              [PostalCode <String>]: The postal code for the user's postal address.
The postal code is specific to the user's country or region.
In the United States of America, this attribute contains the ZIP code.
Maximum length is 40 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [PreferredDataLocation <String>]: The preferred data location for the user.
For more information, see OneDrive Online Multi-Geo.
              [PreferredLanguage <String>]: The preferred language for the user.
The preferred language format is based on RFC 4646.
The name is a combination of an ISO 639 two-letter lowercase culture code associated with the language, and an ISO 3166 two-letter uppercase subculture code associated with the country or region.
Example: 'en-US', or 'es-ES'.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values)
              [PreferredName <String>]: The preferred name for the user.
Not Supported.
This attribute returns an empty string.Requires $select to retrieve.
              [Presence <IMicrosoftGraphPresence>]: presence
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Activity <String>]: The supplemental information to a user's availability.
Possible values are Available, Away, BeRightBack, Busy, DoNotDisturb, Offline, OutOfOffice, PresenceUnknown.
                [Availability <String>]: The base presence information for a user.
Possible values are Available, Away, BeRightBack, Busy, DoNotDisturb, Focusing, InACall, InAMeeting, Offline, Presenting, PresenceUnknown.
                [OutOfOfficeSettings <IMicrosoftGraphOutOfOfficeSettings>]: outOfOfficeSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [IsOutOfOffice <Boolean?>]: If true, either of the following is met:The current time falls within the out-of-office window configured in Outlook or Teams.An event marked as 'Show as Out of Office' appears on the user's calendar.Otherwise, false.
                  [Message <String>]: The out-of-office message configured by the user in the Outlook client (Automatic replies) or the Teams client (Schedule out of office).
                [StatusMessage <IMicrosoftGraphPresenceStatusMessage>]: presenceStatusMessage
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ExpiryDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [Message <IMicrosoftGraphItemBody>]: itemBody
                  [PublishedDateTime <DateTime?>]: Time in which the status message was published.Read-only.publishedDateTime isn't available when you request the presence of another user.
                [WorkLocation <IMicrosoftGraphUserWorkLocation>]: userWorkLocation
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [PlaceId <String>]: Identifier of the place, if applicable.
                  [Source <String>]: workLocationSource
                  [WorkLocationType <String>]: workLocationType
              [Print <IMicrosoftGraphUserPrint>]: userPrint
                [(Any) <Object>]: This indicates any property can be added to this object.
                [RecentPrinterShares <IMicrosoftGraphPrinterShare[]>]: 
                  [Capabilities <IMicrosoftGraphPrinterCapabilities>]: printerCapabilities
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [BottomMargins <Int32[]>]: A list of supported bottom margins(in microns) for the printer.
                    [Collation <Boolean?>]: True if the printer supports collating when printing muliple copies of a multi-page document; false otherwise.
                    [ColorModes <String[]>]: The color modes supported by the printer.
Valid values are described in the following table.
                    [ContentTypes <String[]>]: A list of supported content (MIME) types that the printer supports.
It is not guaranteed that the Universal Print service supports printing all of these MIME types.
                    [CopiesPerJob <IMicrosoftGraphIntegerRange>]: integerRange
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [End <Int64?>]: The inclusive upper bound of the integer range.
                      [Start <Int64?>]: The inclusive lower bound of the integer range.
                    [Dpis <Int32[]>]: The list of print resolutions in DPI that are supported by the printer.
                    [DuplexModes <String[]>]: The list of duplex modes that are supported by the printer.
Valid values are described in the following table.
                    [FeedOrientations <String[]>]: The list of feed orientations that are supported by the printer.
                    [Finishings <String[]>]: Finishing processes the printer supports for a printed document.
                    [InputBins <String[]>]: Supported input bins for the printer.
                    [IsColorPrintingSupported <Boolean?>]: True if color printing is supported by the printer; false otherwise.
Read-only.
                    [IsPageRangeSupported <Boolean?>]: True if the printer supports printing by page ranges; false otherwise.
                    [LeftMargins <Int32[]>]: A list of supported left margins(in microns) for the printer.
                    [MediaColors <String[]>]: The media (for example, paper) colors supported by the printer.
                    [MediaSizes <String[]>]: The media sizes supported by the printer.
Supports standard size names for ISO and ANSI media sizes.
For the list of supported values, see mediaSizes values.
                    [MediaTypes <String[]>]: The media types supported by the printer.
                    [MultipageLayouts <String[]>]: The presentation directions supported by the printer.
Supported values are described in the following table.
                    [Orientations <String[]>]: The print orientations supported by the printer.
Valid values are described in the following table.
                    [OutputBins <String[]>]: The printer's supported output bins (trays).
                    [PagesPerSheet <Int32[]>]: Supported number of Input Pages to impose upon a single Impression.
                    [Qualities <String[]>]: The print qualities supported by the printer.
                    [RightMargins <Int32[]>]: A list of supported right margins(in microns) for the printer.
                    [Scalings <String[]>]: Supported print scalings.
                    [SupportsFitPdfToPage <Boolean?>]: True if the printer supports scaling PDF pages to match the print media size; false otherwise.
                    [TopMargins <Int32[]>]: A list of supported top margins(in microns) for the printer.
                  [Defaults <IMicrosoftGraphPrinterDefaults>]: printerDefaults
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ColorMode <String>]: printColorMode
                    [ContentType <String>]: The default content (MIME) type to use when processing documents.
                    [CopiesPerJob <Int32?>]: The default number of copies printed per job.
                    [Dpi <Int32?>]: The default resolution in DPI to use when printing the job.
                    [DuplexMode <String>]: printDuplexMode
                    [Finishings <String[]>]: The default set of finishings to apply to print jobs.
Valid values are described in the following table.
                    [FitPdfToPage <Boolean?>]: The default fitPdfToPage setting.
True to fit each page of a PDF document to a physical sheet of media; false to let the printer decide how to lay out impressions.
                    [InputBin <String>]: The default input bin that serves as the paper source.
                    [MediaColor <String>]: The default media (such as paper) color to print the document on.
                    [MediaSize <String>]: The default media size to use.
Supports standard size names for ISO and ANSI media sizes.
Valid values are listed in the printerCapabilities topic.
                    [MediaType <String>]: The default media (such as paper) type to print the document on.
                    [MultipageLayout <String>]: printMultipageLayout
                    [Orientation <String>]: printOrientation
                    [OutputBin <String>]: The default output bin to place completed prints into.
See the printer's capabilities for a list of supported output bins.
                    [PagesPerSheet <Int32?>]: The default number of document pages to print on each sheet.
                    [Quality <String>]: printQuality
                    [Scaling <String>]: printScaling
                  [DisplayName <String>]: The name of the printer/printerShare.
                  [IsAcceptingJobs <Boolean?>]: Specifies whether the printer/printerShare is currently accepting new print jobs.
                  [Jobs <IMicrosoftGraphPrintJob[]>]: The list of jobs that are queued for printing by the printer/printerShare.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AcknowledgedDateTime <DateTime?>]: The dateTimeOffset when the job was acknowledged.
Read-only.
                    [Configuration <IMicrosoftGraphPrintJobConfiguration>]: printJobConfiguration
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Collate <Boolean?>]: Whether the printer should collate pages wehen printing multiple copies of a multi-page document.
                      [ColorMode <String>]: printColorMode
                      [Copies <Int32?>]: The number of copies that should be printed.
Read-only.
                      [Dpi <Int32?>]: The resolution to use when printing the job, expressed in dots per inch (DPI).
Read-only.
                      [DuplexMode <String>]: printDuplexMode
                      [FeedOrientation <String>]: printerFeedOrientation
                      [Finishings <String[]>]: Finishing processes to use when printing.
                      [FitPdfToPage <Boolean?>]: True to fit each page of a PDF document to a physical sheet of media; false to let the printer decide how to lay out impressions.
                      [InputBin <String>]: The input bin (tray) to use when printing.
See the printer's capabilities for a list of supported input bins.
                      [Margin <IMicrosoftGraphPrintMargin>]: printMargin
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Bottom <Int32?>]: The margin in microns from the bottom edge.
                        [Left <Int32?>]: The margin in microns from the left edge.
                        [Right <Int32?>]: The margin in microns from the right edge.
                        [Top <Int32?>]: The margin in microns from the top edge.
                      [MediaSize <String>]: The media size to use when printing.
Supports standard size names for ISO and ANSI media sizes.
Valid values listed in the printerCapabilities topic.
                      [MediaType <String>]: The default media (such as paper) type to print the document on.
                      [MultipageLayout <String>]: printMultipageLayout
                      [Orientation <String>]: printOrientation
                      [OutputBin <String>]: The output bin to place completed prints into.
See the printer's capabilities for a list of supported output bins.
                      [PageRanges <IMicrosoftGraphIntegerRange[]>]: The page ranges to print.
Read-only.
                      [PagesPerSheet <Int32?>]: The number of document pages to print on each sheet.
                      [Quality <String>]: printQuality
                      [Scaling <String>]: printScaling
                    [CreatedBy <IMicrosoftGraphUserIdentity>]: userIdentity
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                      [IPAddress <String>]: Indicates the client IP address associated with the user performing the activity (audit log only).
                      [UserPrincipalName <String>]: The userPrincipalName attribute of the user.
                    [CreatedDateTime <DateTime?>]: The DateTimeOffset when the job was created.
Read-only.
                    [Documents <IMicrosoftGraphPrintDocument[]>]: 
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [ContentType <String>]: The document's content (MIME) type.
Read-only.
                      [DisplayName <String>]: The document's name.
Read-only.
                      [DownloadedDateTime <DateTime?>]: The time the document was downloaded.
Read-only
                      [Size <Int64?>]: The document's size in bytes.
Read-only.
                      [UploadedDateTime <DateTime?>]: The time the document was uploaded.
Read-only
                    [ErrorCode <Int32?>]: The error code of the print job.
Read-only.
                    [IsFetchable <Boolean?>]: If true, document can be fetched by printer.
                    [RedirectedFrom <String>]: Contains the source job URL, if the job has been redirected from another printer.
                    [RedirectedTo <String>]: Contains the destination job URL, if the job has been redirected to another printer.
                    [Status <IMicrosoftGraphPrintJobStatus>]: printJobStatus
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Description <String>]: A human-readable description of the print job's current processing state.
Read-only.
                      [Details <String[]>]: Additional details for print job state.
Valid values are described in the following table.
Read-only.
                      [IsAcquiredByPrinter <Boolean?>]: True if the job was acknowledged by a printer; false otherwise.
Read-only.
                      [State <String>]: printJobProcessingState
                    [Tasks <IMicrosoftGraphPrintTask[]>]: A list of printTasks that were triggered by this print job.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Definition <IMicrosoftGraphPrintTaskDefinition>]: printTaskDefinition
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [CreatedBy <IMicrosoftGraphAppIdentity>]: appIdentity
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [AppId <String>]: Refers to the unique ID representing application in Microsoft Entra ID.
                          [DisplayName <String>]: Refers to the application name displayed in the Microsoft Entra admin center.
                          [ServicePrincipalId <String>]: Refers to the unique ID for the service principal in Microsoft Entra ID.
                          [ServicePrincipalName <String>]: Refers to the Service Principal Name is the Application name in the tenant.
                        [DisplayName <String>]: The name of the printTaskDefinition.
                        [Tasks <IMicrosoftGraphPrintTask[]>]: A list of tasks that have been created based on this definition.
The list includes currently running tasks and recently completed tasks.
Read-only.
                      [ParentUrl <String>]: The URL for the print entity that triggered this task.
For example, https://graph.microsoft.com/v1.0/print/printers/{printerId}/jobs/{jobId}.
Read-only.
                      [Status <IMicrosoftGraphPrintTaskStatus>]: printTaskStatus
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Description <String>]: A human-readable description of the current processing state of the printTask.
                        [State <String>]: printTaskProcessingState
                      [Trigger <IMicrosoftGraphPrintTaskTrigger>]: printTaskTrigger
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Definition <IMicrosoftGraphPrintTaskDefinition>]: printTaskDefinition
                        [Event <String>]: printEvent
                  [Location <IMicrosoftGraphPrinterLocation>]: printerLocation
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AltitudeInMeters <Int32?>]: The altitude, in meters, that the printer is located at.
                    [Building <String>]: The building that the printer is located in.
                    [City <String>]: The city that the printer is located in.
                    [CountryOrRegion <String>]: The country or region that the printer is located in.
                    [Floor <String>]: The floor that the printer is located on.
Only numerical values are supported right now.
                    [FloorDescription <String>]: The description of the floor that the printer is located on.
                    [Latitude <Double?>]: The latitude that the printer is located at.
                    [Longitude <Double?>]: The longitude that the printer is located at.
                    [Organization <String[]>]: The organizational hierarchy that the printer belongs to.
The elements should be in hierarchical order.
                    [PostalCode <String>]: The postal code that the printer is located in.
                    [RoomDescription <String>]: The description of the room that the printer is located in.
                    [RoomName <String>]: The room that the printer is located in.
Only numerical values are supported right now.
                    [Site <String>]: The site that the printer is located in.
                    [StateOrProvince <String>]: The state or province that the printer is located in.
                    [StreetAddress <String>]: The street address where the printer is located.
                    [Subdivision <String[]>]: The subdivision that the printer is located in.
The elements should be in hierarchical order.
                    [Subunit <String[]>]: 
                  [Manufacturer <String>]: The manufacturer of the printer/printerShare.
                  [Model <String>]: The model name of the printer/printerShare.
                  [Status <IMicrosoftGraphPrinterStatus>]: printerStatus
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Description <String>]: A human-readable description of the printer's current processing state.
Read-only.
                    [Details <String[]>]: The list of details describing why the printer is in the current state.
Valid values are described in the following table.
Read-only.
                    [State <String>]: printerProcessingState
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AllowAllUsers <Boolean?>]: If true, all users and groups will be granted access to this printer share.
This supersedes the allow lists defined by the allowedUsers and allowedGroups navigation properties.
                  [AllowedGroups <IMicrosoftGraphGroup[]>]: The groups whose users have access to print using the printer.
                  [AllowedUsers <IMicrosoftGraphUser[]>]: The users who have access to print using the printer.
                  [CreatedDateTime <DateTime?>]: The DateTimeOffset when the printer share was created.
Read-only.
                  [Printer <IMicrosoftGraphPrinter>]: printer
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Capabilities <IMicrosoftGraphPrinterCapabilities>]: printerCapabilities
                    [Defaults <IMicrosoftGraphPrinterDefaults>]: printerDefaults
                    [DisplayName <String>]: The name of the printer/printerShare.
                    [IsAcceptingJobs <Boolean?>]: Specifies whether the printer/printerShare is currently accepting new print jobs.
                    [Jobs <IMicrosoftGraphPrintJob[]>]: The list of jobs that are queued for printing by the printer/printerShare.
                    [Location <IMicrosoftGraphPrinterLocation>]: printerLocation
                    [Manufacturer <String>]: The manufacturer of the printer/printerShare.
                    [Model <String>]: The model name of the printer/printerShare.
                    [Status <IMicrosoftGraphPrinterStatus>]: printerStatus
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Connectors <IMicrosoftGraphPrintConnector[]>]: The connectors that are associated with the printer.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [AppVersion <String>]: The connector's version.
                      [DisplayName <String>]: The name of the connector.
                      [FullyQualifiedDomainName <String>]: The connector machine's hostname.
                      [Location <IMicrosoftGraphPrinterLocation>]: printerLocation
                      [OperatingSystem <String>]: The connector machine's operating system version.
                      [RegisteredDateTime <DateTime?>]: The DateTimeOffset when the connector was registered.
                    [HasPhysicalDevice <Boolean?>]: True if the printer has a physical device for printing.
Read-only.
                    [IsShared <Boolean?>]: True if the printer is shared; false otherwise.
Read-only.
                    [LastSeenDateTime <DateTime?>]: The most recent dateTimeOffset when a printer interacted with Universal Print.
Read-only.
                    [RegisteredDateTime <DateTime?>]: The DateTimeOffset when the printer was registered.
Read-only.
                    [Shares <IMicrosoftGraphPrinterShare[]>]: The list of printerShares that are associated with the printer.
Currently, only one printerShare can be associated with the printer.
Read-only.
Nullable.
                    [TaskTriggers <IMicrosoftGraphPrintTaskTrigger[]>]: A list of task triggers that are associated with the printer.
                  [ViewPoint <IMicrosoftGraphPrinterShareViewpoint>]: printerShareViewpoint
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [LastUsedDateTime <DateTime?>]: Date and time when the printer was last used by the signed-in user.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
              [ProvisionedPlans <IMicrosoftGraphProvisionedPlan[]>]: The plans that are provisioned for the user.
Read-only.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le).
                [CapabilityStatus <String>]: Condition of the capability assignment.
The possible values are Enabled, Warning, Suspended, Deleted, LockedOut.
See a detailed description of each value.
                [ProvisioningStatus <String>]: The possible values are:Success - Service is fully provisioned.Disabled - Service is disabled.Error - The service plan isn't provisioned and is in an error state.PendingInput - The service isn't provisioned and is awaiting service confirmation.PendingActivation - The service is provisioned but requires explicit activation by an administrator (for example, Intune_O365 service plan)PendingProvisioning - Microsoft has added a new service to the product SKU and it isn't activated in the tenant.
                [Service <String>]: The name of the service; for example, 'AccessControlS2S'.
              [ProxyAddresses <String[]>]: For example: ['SMTP: bob@contoso.com', 'smtp: bob@sales.contoso.com'].
Changes to the mail property update this collection to include the value as an SMTP address.
For more information, see mail and proxyAddresses properties.
The proxy address prefixed with SMTP (capitalized) is the primary proxy address, while those addresses prefixed with smtp are the secondary proxy addresses.
For Azure AD B2C accounts, this property has a limit of 10 unique addresses.
Read-only in Microsoft Graph; you can update this property only through the Microsoft 365 admin center.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le, startsWith, endsWith, /$count eq 0, /$count ne 0).
              [RegisteredDevices <IMicrosoftGraphDirectoryObject[]>]: Devices that are registered for the user.
Read-only.
Nullable.
Supports $expand and returns up to 100 objects.
              [Responsibilities <String[]>]: A list for the user to enumerate their responsibilities.
Requires $select to retrieve.
              [Schools <String[]>]: A list for the user to enumerate the schools they attended.
Requires $select to retrieve.
              [ScopedRoleMemberOf <IMicrosoftGraphScopedRoleMembership[]>]: 
              [SecurityIdentifier <String>]: Security identifier (SID) of the user, used in Windows scenarios.
Read-only.
Returned by default.
Supports $select and $filter (eq, not, ge, le, startsWith).
              [ServiceProvisioningErrors <IMicrosoftGraphServiceProvisioningError[]>]: Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.
 Supports $filter (eq, not, for isResolved and serviceInstance).
                [CreatedDateTime <DateTime?>]: The date and time at which the error occurred.
                [IsResolved <Boolean?>]: Indicates whether the error has been attended to.
                [ServiceInstance <String>]: Qualified service instance (for example, 'SharePoint/Dublin') that published the service error information.
              [Settings <IMicrosoftGraphUserSettings>]: userSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ContributionToContentDiscoveryAsOrganizationDisabled <Boolean?>]: Reflects the organization level setting controlling delegate access to the trending API.
When set to true, the organization doesn't have access to Office Delve.
The relevancy of the content displayed in Microsoft 365, for example in Suggested sites in SharePoint Home and the Discover view in OneDrive for work or school is affected for the whole organization.
This setting is read-only and can only be changed by administrators in the SharePoint admin center.
                [ContributionToContentDiscoveryDisabled <Boolean?>]: When set to true, the delegate access to the user's trending API is disabled.
When set to true, documents in the user's Office Delve are disabled.
When set to true, the relevancy of the content displayed in Microsoft 365, for example in Suggested sites in SharePoint Home and the Discover view in OneDrive for work or school is affected.
Users can control this setting in Office Delve.
                [Exchange <IMicrosoftGraphExchangeSettings>]: exchangeSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [PrimaryMailboxId <String>]: The unique identifier for the user's primary mailbox.
                [ItemInsights <IMicrosoftGraphUserInsightsSettings>]: userInsightsSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [IsEnabled <Boolean?>]: True if the user's itemInsights and meeting hours insights are enabled; false if the user's itemInsights and meeting hours insights are disabled.
The default value is true.
Optional.
                [ShiftPreferences <IMicrosoftGraphShiftPreferences>]: shiftPreferences
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Availability <IMicrosoftGraphShiftAvailability[]>]: Availability of the user to be scheduled for work and its recurrence pattern.
                    [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
                    [TimeSlots <IMicrosoftGraphTimeRange[]>]: The time slot(s) preferred by the user.
                      [EndTime <String>]: End time for the time range.
                      [StartTime <String>]: Start time for the time range.
                    [TimeZone <String>]: Specifies the time zone for the indicated time.
                [Storage <IMicrosoftGraphUserStorage>]: userStorage
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Quota <IMicrosoftGraphUnifiedStorageQuota>]: unifiedStorageQuota
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Deleted <Int64?>]: 
                    [ManageWebUrl <String>]: 
                    [Remaining <Int64?>]: 
                    [Services <IMicrosoftGraphServiceStorageQuotaBreakdown[]>]: 
                      [DisplayName <String>]: 
                      [ManageWebUrl <String>]: 
                      [Used <Int64?>]: 
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                    [State <String>]: 
                    [Total <Int64?>]: 
                    [Used <Int64?>]: 
                [Windows <IMicrosoftGraphWindowsSetting[]>]: The Windows settings of the user stored in the cloud.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Instances <IMicrosoftGraphWindowsSettingInstance[]>]: A collection of setting values for a given windowsSetting.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [CreatedDateTime <DateTime?>]: Set by the server.
Represents the dateTime in UTC when the object was created on the server.
                    [ExpirationDateTime <DateTime?>]: Set by the server.
The object expires at the specified dateTime in UTC, making it unavailable after that time.
                    [LastModifiedDateTime <DateTime?>]: Set by the server if not provided in the request from the Windows client device.
Refers to the user's Windows device that modified the object at the specified dateTime in UTC.
                    [Payload <String>]: Base64-encoded JSON setting value.
                  [PayloadType <String>]: The type of setting payloads contained in the instances navigation property.
                  [SettingType <String>]: windowsSettingType
                  [WindowsDeviceId <String>]: A unique identifier for the device the setting might belong to if it is of the settingType backup.
                [WorkHoursAndLocations <IMicrosoftGraphWorkHoursAndLocationsSetting>]: workHoursAndLocationsSetting
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [MaxSharedWorkLocationDetails <String>]: maxWorkLocationDetails
                  [Occurrences <IMicrosoftGraphWorkPlanOccurrence[]>]: Collection of work plan occurrences.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [PlaceId <String>]: Identifier of a place from the Microsoft Graph Places Directory API.
Only applicable when workLocationType is set to office.
                    [RecurrenceId <String>]: The identifier of the parent recurrence pattern that generated this occurrence.
The value is null for time-off occurrences because they don't have a parent recurrence.
                    [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [TimeOffDetails <IMicrosoftGraphTimeOffDetails>]: timeOffDetails
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [IsAllDay <Boolean?>]: Indicates whether the time-off entry spans the entire day.
                      [Subject <String>]: The subject or reason for the time-off entry.
                    [WorkLocationType <String>]: workLocationType
                  [Recurrences <IMicrosoftGraphWorkPlanRecurrence[]>]: Collection of recurring work plans defined by the user.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [PlaceId <String>]: Identifier of a place from the Microsoft Graph Places Directory API.
Only applicable when workLocationType is set to office.
                    [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
                    [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [WorkLocationType <String>]: workLocationType
              [ShowInAddressList <Boolean?>]: Do not use in Microsoft Graph.
Manage this property through the Microsoft 365 admin center instead.
Represents whether the user should be included in the Outlook global address list.
See Known issue.
              [SignInActivity <IMicrosoftGraphSignInActivity>]: signInActivity
                [(Any) <Object>]: This indicates any property can be added to this object.
                [LastNonInteractiveSignInDateTime <DateTime?>]: The last non-interactive sign-in date for a specific user.
You can use this field to calculate the last time a client attempted (either successfully or unsuccessfully) to sign in to the directory on behalf of a user.
Because some users may use clients to access tenant resources rather than signing into your tenant directly, you can use the non-interactive sign-in date to along with lastSignInDateTime to identify inactive users.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Microsoft Entra ID maintains non-interactive sign-ins going back to May 2020.
For more information about using the value of this property, see Manage inactive user accounts in Microsoft Entra ID.
                [LastNonInteractiveSignInRequestId <String>]: Request identifier of the last non-interactive sign-in performed by this user.
                [LastSignInDateTime <DateTime?>]: The last interactive sign-in date and time for a specific user.
This property records the last time a user attempted an interactive sign-in to the directory—whether the attempt was successful or not.
Note: Since unsuccessful attempts are also logged, this value might not accurately reflect actual system usage.
For tracking actual account access, please use the lastSuccessfulSignInDateTime property.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [LastSignInRequestId <String>]: Request identifier of the last interactive sign-in performed by this user.
                [LastSuccessfulSignInDateTime <DateTime?>]: The date and time of the user's most recent successful interactive or non-interactive sign-in.
Use this property if you need to determine when the account was truly accessed.
This field can be used to build reports, such as inactive users.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Microsoft Entra ID maintains interactive sign-ins going back to April 2020.
For more information about using the value of this property, see Manage inactive user accounts in Microsoft Entra ID.
                [LastSuccessfulSignInRequestId <String>]: The request ID of the last successful sign-in.
              [SignInSessionsValidFromDateTime <DateTime?>]: Any refresh tokens or session tokens (session cookies) issued before this time are invalid.
Applications get an error when using an invalid refresh or session token to acquire a delegated access token (to access APIs such as Microsoft Graph).
If this happens, the application needs to acquire a new refresh token by requesting the authorized endpoint.
Read-only.
Use revokeSignInSessions to reset.
Requires $select to retrieve.
              [Skills <String[]>]: A list for the user to enumerate their skills.
Requires $select to retrieve.
              [Solutions <IMicrosoftGraphUserSolutionRoot>]: userSolutionRoot
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [WorkingTimeSchedule <IMicrosoftGraphWorkingTimeSchedule>]: workingTimeSchedule
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
              [SponsorOf <IMicrosoftGraphDirectoryObject[]>]: Directory objects that this user sponsors, such as guest users, agent users, agent blueprints, agent blueprint principals, and agent identities.
If the user is a member of a group that's a sponsor, the objects sponsored by that group are also included.
Read-only.
Nullable.
Supports $filter, $count, $select, $expand, $top, and $skip.
              [Sponsors <IMicrosoftGraphDirectoryObject[]>]: The users and groups responsible for this guest's privileges in the tenant and keeping the guest's information and access updated.
(HTTP Methods: GET, POST, DELETE.).
Supports $expand.
              [State <String>]: The state or province in the user's address.
Maximum length is 128 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [StreetAddress <String>]: The street address of the user's place of business.
Maximum length is 1,024 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [Surname <String>]: The user's surname (family name or last name).
Maximum length is 64 characters.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [Teamwork <IMicrosoftGraphUserTeamwork>]: userTeamwork
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AssociatedTeams <IMicrosoftGraphAssociatedTeamInfo[]>]: The list of associatedTeamInfo objects that a user is associated with.
                  [DisplayName <String>]: The name of the team.
                  [Team <IMicrosoftGraphTeam>]: team
                  [TenantId <String>]: The ID of the Microsoft Entra tenant.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                [InstalledApps <IMicrosoftGraphUserScopeTeamsAppInstallation[]>]: The apps installed in the personal scope of this user.
                  [ConsentedPermissionSet <IMicrosoftGraphTeamsAppPermissionSet>]: teamsAppPermissionSet
                  [TeamsApp <IMicrosoftGraphTeamsApp>]: teamsApp
                  [TeamsAppDefinition <IMicrosoftGraphTeamsAppDefinition>]: teamsAppDefinition
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Chat <IMicrosoftGraphChat>]: chat
                [Locale <String>]: Represents the location that a user selected in Microsoft Teams and doesn't follow the Office's locale setting.
A user's locale is represented by their preferred language and country or region.
For example, en-us.
The language component follows two-letter codes as defined in ISO 639-1, and the country component follows two-letter codes as defined in ISO 3166-1 alpha-2.
                [Region <String>]: Represents the region of the organization or the user.
For users with multigeo licenses, the property contains the user's region (if available).
For users without multigeo licenses, the property contains the organization's region.The region value can be any region supported by the Teams payload.
The possible values are: Americas, Europe and MiddleEast, Asia Pacific, UAE, Australia, Brazil, Canada, Switzerland, Germany, France, India, Japan, South Korea, Norway, Singapore, United Kingdom, South Africa, Sweden, Qatar, Poland, Italy, Israel, Spain, Mexico, USGov Community Cloud, USGov Community Cloud High, USGov Department of Defense, and China.
              [Todo <IMicrosoftGraphTodo>]: todo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Lists <IMicrosoftGraphTodoTaskList[]>]: The task lists in the users mailbox.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DisplayName <String>]: The name of the task list.
                  [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the task list.
Nullable.
                  [IsOwner <Boolean?>]: True if the user is owner of the given task list.
                  [IsShared <Boolean?>]: True if the task list is shared with other users
                  [Tasks <IMicrosoftGraphTodoTask[]>]: The tasks in this task list.
Read-only.
Nullable.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AttachmentSessions <IMicrosoftGraphAttachmentSession[]>]: 
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Content <Byte[]>]: The content streams that are uploaded.
                      [ExpirationDateTime <DateTime?>]: The date and time in UTC when the upload session will expire.
The complete file must be uploaded before this expiration time is reached.
                      [NextExpectedRanges <String[]>]: Indicates a single value {start} that represents the location in the file where the next upload should begin.
                    [Attachments <IMicrosoftGraphAttachmentBase[]>]: A collection of file attachments for the task.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [ContentType <String>]: The MIME type.
                      [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                      [Name <String>]: The display name of the attachment.
This doesn't need to be the actual file name.
                      [Size <Int32?>]: The length of the attachment in bytes.
                    [Body <IMicrosoftGraphItemBody>]: itemBody
                    [BodyLastModifiedDateTime <DateTime?>]: The date and time when the task body was last modified.
By default, it is in UTC.
You can provide a custom time zone in the request header.
The property value uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2020 would look like this: '2020-01-01T00:00:00Z'.
                    [Categories <String[]>]: The categories associated with the task.
Each category corresponds to the displayName property of an outlookCategory that the user has defined.
                    [ChecklistItems <IMicrosoftGraphChecklistItem[]>]: A collection of checklistItems linked to a task.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [CheckedDateTime <DateTime?>]: The date and time when the checklistItem was finished.
                      [CreatedDateTime <DateTime?>]: The date and time when the checklistItem was created.
                      [DisplayName <String>]: Indicates the title of the checklistItem.
                      [IsChecked <Boolean?>]: State that indicates whether the item is checked off or not.
                    [CompletedDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [CreatedDateTime <DateTime?>]: The date and time when the task was created.
By default, it is in UTC.
You can provide a custom time zone in the request header.
The property value uses ISO 8601 format.
For example, midnight UTC on Jan 1, 2020 would look like this: '2020-01-01T00:00:00Z'.
                    [DueDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the task.
Nullable.
                    [HasAttachments <Boolean?>]: Indicates whether the task has attachments.
                    [Importance <String>]: importance
                    [IsReminderOn <Boolean?>]: Set to true if an alert is set to remind the user of the task.
                    [LastModifiedDateTime <DateTime?>]: The date and time when the task was last modified.
By default, it is in UTC.
You can provide a custom time zone in the request header.
The property value uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2020 would look like this: '2020-01-01T00:00:00Z'.
                    [LinkedResources <IMicrosoftGraphLinkedResource[]>]: A collection of resources linked to the task.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [ApplicationName <String>]: The app name of the source that sends the linkedResource.
                      [DisplayName <String>]: The title of the linkedResource.
                      [ExternalId <String>]: ID of the object that is associated with this task on the third-party/partner system.
                      [WebUrl <String>]: Deep link to the linkedResource.
                    [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
                    [ReminderDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [StartDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                    [Status <String>]: taskStatus
                    [Title <String>]: A brief description of the task.
                  [WellknownListName <String>]: wellknownListName
              [TransitiveMemberOf <IMicrosoftGraphDirectoryObject[]>]: The groups, including nested groups, and directory roles that a user is a member of.
Nullable.
              [UsageLocation <String>]: A two-letter country code (ISO standard 3166).
Required for users that are assigned licenses due to legal requirements to check for availability of services in countries/regions.
Examples include: US, JP, and GB.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
              [UserPrincipalName <String>]: The user principal name (UPN) of the user.
The UPN is an Internet-style sign-in name for the user based on the Internet standard RFC 822.
By convention, this value should map to the user's email name.
The general format is alias@domain, where the domain must be present in the tenant's collection of verified domains.
This property is required when a user is created.
The verified domains for the tenant can be accessed from the verifiedDomains property of organization.NOTE: This property can't contain accent characters.
Only the following characters are allowed A - Z, a - z, 0 - 9, ', ., -, _, !, #, ^, ~,
 
For the complete list of allowed characters, see username policies.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, endsWith) and $orderby.
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
              [UserType <String>]: A string value that can be used to classify user types in your directory.
The possible values are Member and Guest.
Requires $select to retrieve.
Supports $filter (eq, ne, not, in, and eq on null values).
NOTE: For more information about the permissions for members and guests, see What are the default user permissions in Microsoft Entra ID?
            [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
            [Description <String>]: Provides a user-visible description of the item.
Optional.
            [ETag <String>]: ETag for the item.
Read-only.
            [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
            [LastModifiedByUser <IMicrosoftGraphUser>]: user
            [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
            [Name <String>]: The name of the item.
Read-write.
            [ParentReference <IMicrosoftGraphItemReference>]: itemReference
            [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [Bundles <IMicrosoftGraphDriveItem[]>]: Collection of bundles (albums and multi-select-shared sets of items).
Only in personal OneDrive.
            [DriveType <String>]: Describes the type of drive represented by this resource.
OneDrive personal drives return personal.
OneDrive for Business returns business.
SharePoint document libraries return documentLibrary.
Read-only.
            [Following <IMicrosoftGraphDriveItem[]>]: The list of items the user is following.
Only in OneDrive for Business.
            [Items <IMicrosoftGraphDriveItem[]>]: All items contained in the drive.
Read-only.
Nullable.
            [List <IMicrosoftGraphList>]: list
            [Owner <IMicrosoftGraphIdentitySet>]: identitySet
            [Quota <IMicrosoftGraphQuota>]: quota
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Deleted <Int64?>]: Total space consumed by files in the recycle bin, in bytes.
Read-only.
              [Remaining <Int64?>]: Total space remaining before reaching the capacity limit, in bytes.
Read-only.
              [State <String>]: Enumeration value that indicates the state of the storage space.
Read-only.
              [StoragePlanInformation <IMicrosoftGraphStoragePlanInformation>]: storagePlanInformation
                [(Any) <Object>]: This indicates any property can be added to this object.
                [UpgradeAvailable <Boolean?>]: Indicates whether there are higher storage quota plans available.
Read-only.
              [Total <Int64?>]: Total allowed storage space, in bytes.
Read-only.
              [Used <Int64?>]: Total space used, in bytes.
Read-only.
            [Root <IMicrosoftGraphDriveItem>]: driveItem
            [SharePointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
            [Special <IMicrosoftGraphDriveItem[]>]: Collection of common folders available in OneDrive.
Read-only.
Nullable.
            [System <IMicrosoftGraphSystemFacet>]: systemFacet
          [Drives <IMicrosoftGraphDrive[]>]: The group's drives.
Read-only.
          [Events <IMicrosoftGraphEvent[]>]: The group's calendar events.
          [ExpirationDateTime <DateTime?>]: Timestamp of when the group is set to expire.
It's null for security groups, but for Microsoft 365 groups, it represents when the group is set to expire as defined in the groupLifecyclePolicy.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in).
Read-only.
          [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the group.
Read-only.
Nullable.
          [GroupLifecyclePolicies <IMicrosoftGraphGroupLifecyclePolicy[]>]: The collection of lifecycle policies for this group.
Read-only.
Nullable.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [AlternateNotificationEmails <String>]: List of email address to send notifications for groups without owners.
Multiple email address can be defined by separating email address with a semicolon.
            [GroupLifetimeInDays <Int32?>]: Number of days before a group expires and needs to be renewed.
Once renewed, the group expiration is extended by the number of days defined.
            [ManagedGroupTypes <String>]: The group type for which the expiration policy applies.
Possible values are All, Selected or None.
          [GroupTypes <String[]>]: Specifies the group type and its membership.
If the collection contains Unified, the group is a Microsoft 365 group; otherwise, it's either a security group or a distribution group.
For details, see groups overview.If the collection includes DynamicMembership, the group has dynamic membership; otherwise, membership is static.
Returned by default.
Supports $filter (eq, not).
          [HasMembersWithLicenseErrors <Boolean?>]: Indicates whether there are members in this group that have license errors from its group-based license assignment.
This property is never returned on a GET operation.
You can use it as a $filter argument to get groups that have members with license errors (that is, filter for this property being true).
See an example.
Supports $filter (eq).
          [HideFromAddressLists <Boolean?>]: True if the group isn't displayed in certain parts of the Outlook UI: the Address Book, address lists for selecting message recipients, and the Browse Groups dialog for searching groups; otherwise, false.
The default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [HideFromOutlookClients <Boolean?>]: True if the group isn't displayed in Outlook clients, such as Outlook for Windows and Outlook on the web; otherwise, false.
The default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [InfoCatalogs <String[]>]: 
          [IsArchived <Boolean?>]: When a group is associated with a team, this property determines whether the team is in read-only mode.To read this property, use the /group/{groupId}/team endpoint or the Get team API.
To update this property, use the archiveTeam and unarchiveTeam APIs.
          [IsAssignableToRole <Boolean?>]: Indicates whether this group can be assigned to a Microsoft Entra role.
Optional.
This property can only be set while creating the group and is immutable.
If set to true, the securityEnabled property must also be set to true, visibility must be Hidden, and the group can't be a dynamic group (that is, groupTypes can't contain DynamicMembership).
Only callers with at least the Privileged Role Administrator role can set this property.
The caller must also be assigned the RoleManagement.ReadWrite.Directory permission to set this property or update the membership of such groups.
For more, see Using a group to manage Microsoft Entra role assignmentsUsing this feature requires a Microsoft Entra ID P1 license.
Returned by default.
Supports $filter (eq, ne, not).
          [IsFavorite <Boolean?>]: Indicates whether the user marked the group as favorite.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [IsManagementRestricted <Boolean?>]: Indicates whether the group is a member of a restricted management administrative unit.
If not set, the default value is null and the default behavior is false.
Read-only.
 To manage a group member of a restricted management administrative unit, the administrator or calling app must be assigned a Microsoft Entra role at the scope of the restricted management administrative unit.
Requires $select to retrieve.
          [IsSubscribedByMail <Boolean?>]: Indicates whether the signed-in user is subscribed to receive email conversations.
The default value is true.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [LicenseProcessingState <IMicrosoftGraphLicenseProcessingState>]: licenseProcessingState
            [(Any) <Object>]: This indicates any property can be added to this object.
            [State <String>]: 
          [Mail <String>]: The SMTP address for the group, for example, 'serviceadmins@contoso.com'.
Returned by default.
Read-only.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
          [MailEnabled <Boolean?>]: Specifies whether the group is mail-enabled.
Required.
Returned by default.
Supports $filter (eq, ne, not).
          [MailNickname <String>]: The mail alias for the group, unique for Microsoft 365 groups in the organization.
Maximum length is 64 characters.
This property can contain only characters in the ASCII character set 0 - 127 except the following characters: @ () / [] ' ; : <> , SPACE.
Required.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
          [MemberOf <IMicrosoftGraphDirectoryObject[]>]: Groups that this group is a member of.
HTTP Methods: GET (supported for all groups).
Read-only.
Nullable.
Supports $expand.
          [Members <IMicrosoftGraphDirectoryObject[]>]: The members of this group, who can be users, devices, other groups, or service principals.
Supports the List members, Add member, and Remove member operations.
Nullable.
Supports $expand including nested $select.
For example, /groups?$filter=startsWith(displayName,'Role')&$select=id,displayName&$expand=members($select=id,userPrincipalName,displayName).
          [MembersWithLicenseErrors <IMicrosoftGraphDirectoryObject[]>]: A list of group members with license errors from this group-based license assignment.
Read-only.
          [MembershipRule <String>]: The rule that determines members for this group if the group is a dynamic group (groupTypes contains DynamicMembership).
For more information about the syntax of the membership rule, see Membership Rules syntax.
Returned by default.
Supports $filter (eq, ne, not, ge, le, startsWith).
          [MembershipRuleProcessingState <String>]: Indicates whether the dynamic membership processing is on or paused.
Possible values are On or Paused.
Returned by default.
Supports $filter (eq, ne, not, in).
          [OnPremisesDomainName <String>]: Contains the on-premises domain FQDN, also called dnsDomainName synchronized from the on-premises directory.
The property is only populated for customers synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.Returned by default.
Read-only.
          [OnPremisesExtensionAttributes <IMicrosoftGraphOnPremisesExtensionAttributes>]: onPremisesExtensionAttributes
          [OnPremisesLastSyncDateTime <DateTime?>]: Indicates the last time at which the group was synced with the on-premises directory.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Read-only.
Supports $filter (eq, ne, not, ge, le, in).
          [OnPremisesNetBiosName <String>]: Contains the on-premises netBios name synchronized from the on-premises directory.
The property is only populated for customers synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.Returned by default.
Read-only.
          [OnPremisesProvisioningErrors <IMicrosoftGraphOnPremisesProvisioningError[]>]: Errors when using Microsoft synchronization product during provisioning.
Returned by default.
Supports $filter (eq, not).
          [OnPremisesSamAccountName <String>]: Contains the on-premises SAM account name synchronized from the on-premises directory.
The property is only populated for customers synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith).
Read-only.
          [OnPremisesSecurityIdentifier <String>]: Contains the on-premises security identifier (SID) for the group synchronized from on-premises to the cloud.
Read-only.
Returned by default.
Supports $filter (eq including on null values).
          [OnPremisesSyncBehavior <IMicrosoftGraphOnPremisesSyncBehavior>]: onPremisesSyncBehavior
          [OnPremisesSyncEnabled <Boolean?>]: true if this group is synced from an on-premises directory; false if this group was originally synced from an on-premises directory but is no longer synced; null if this object has never synced from an on-premises directory (default).
Returned by default.
Read-only.
Supports $filter (eq, ne, not, in, and eq on null values).
          [Onenote <IMicrosoftGraphOnenote>]: onenote
          [OrganizationId <String>]: 
          [Owners <IMicrosoftGraphDirectoryObject[]>]: The owners of the group who can be users or service principals.
Limited to 100 owners.
Nullable.
If this property isn't specified when creating a Microsoft 365 group the calling user (admin or non-admin) is automatically assigned as the group owner.
A non-admin user can't explicitly add themselves to this collection when they're creating the group.
For more information, see the related known issue.
For security groups, the admin user isn't automatically added to this collection.
For more information, see the related known issue.
Supports $filter (/$count eq 0, /$count ne 0, /$count eq 1, /$count ne 1); Supports $expand including nested $select.
For example, /groups?$filter=startsWith(displayName,'Role')&$select=id,displayName&$expand=owners($select=id,userPrincipalName,displayName).
          [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: 
          [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
          [Photos <IMicrosoftGraphProfilePhoto[]>]: The profile photos owned by the group.
Read-only.
Nullable.
          [Planner <IMicrosoftGraphPlannerGroup>]: plannerGroup
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [Plans <IMicrosoftGraphPlannerPlan[]>]: Read-only.
Nullable.
Returns the plannerPlans owned by the group.
          [PreferredDataLocation <String>]: The preferred data location for the Microsoft 365 group.
By default, the group inherits the group creator's preferred data location.
To set this property, the calling app must be granted the Directory.ReadWrite.All permission and the user be assigned at least one of the following Microsoft Entra roles: User Account Administrator Directory Writer  Exchange Administrator  SharePoint Administrator  For more information about this property, see OneDrive Online Multi-Geo.
Nullable.
Returned by default.
          [PreferredLanguage <String>]: The preferred language for a Microsoft 365 group.
Should follow ISO 639-1 Code; for example, en-US.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
          [ProxyAddresses <String[]>]: Email addresses for the group that direct to the same group mailbox.
For example: ['SMTP: bob@contoso.com', 'smtp: bob@sales.contoso.com'].
The any operator is required to filter expressions on multi-valued properties.
Returned by default.
Read-only.
Not nullable.
Supports $filter (eq, not, ge, le, startsWith, endsWith, /$count eq 0, /$count ne 0).
          [RejectedSenders <IMicrosoftGraphDirectoryObject[]>]: The list of users or groups not allowed to create posts or calendar events in this group.
Nullable
          [RenewedDateTime <DateTime?>]: Timestamp of when the group was last renewed.
This value can't be modified directly and is only updated via the renew service action.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in).
Read-only.
          [ResourceBehaviorOptions <String[]>]: Specifies the group behaviors that can be set for a Microsoft 365 group during creation.
This property can be set only as part of creation (POST).
For the list of possible values, see Microsoft 365 group behaviors and provisioning options.
          [ResourceProvisioningOptions <String[]>]: Specifies the group resources that are associated with the Microsoft 365 group.
The possible value is Team.
For more information, see Microsoft 365 group behaviors and provisioning options.
Returned by default.
Supports $filter (eq, not, startsWith).
          [SecurityEnabled <Boolean?>]: Specifies whether the group is a security group.
Required.
Returned by default.
Supports $filter (eq, ne, not, in).
          [SecurityIdentifier <String>]: Security identifier of the group, used in Windows scenarios.
Read-only.
Returned by default.
          [ServiceProvisioningErrors <IMicrosoftGraphServiceProvisioningError[]>]: Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a group object.
 Supports $filter (eq, not, for isResolved and serviceInstance).
          [Settings <IMicrosoftGraphGroupSetting[]>]: Settings that can govern this group's behavior, like whether members can invite guests to the group.
Nullable.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [DisplayName <String>]: Display name of this group of settings, which comes from the associated template.
            [TemplateId <String>]: Unique identifier for the tenant-level groupSettingTemplates object that's been customized for this group-level settings object.
Read-only.
            [Values <IMicrosoftGraphSettingValue[]>]: Collection of name-value pairs corresponding to the name and defaultValue properties in the referenced groupSettingTemplates object.
              [Name <String>]: Name of the setting (as defined by the groupSettingTemplate).
              [Value <String>]: Value of the setting.
          [Sites <IMicrosoftGraphSite[]>]: The list of SharePoint sites in this group.
Access the default site with /sites/root.
          [Team <IMicrosoftGraphTeam>]: team
          [Theme <String>]: Specifies a Microsoft 365 group's color theme.
Possible values are Teal, Purple, Green, Blue, Pink, Orange, or Red.
Returned by default.
          [Threads <IMicrosoftGraphConversationThread[]>]: The group's conversation threads.
Nullable.
          [TransitiveMemberOf <IMicrosoftGraphDirectoryObject[]>]: The groups that a group is a member of, either directly or through nested membership.
Nullable.
          [TransitiveMembers <IMicrosoftGraphDirectoryObject[]>]: The direct and transitive members of a group.
Nullable.
          [UniqueName <String>]: The unique identifier that can be assigned to a group and used as an alternate key.
Immutable.
Read-only.
          [UnseenConversationsCount <Int32?>]: Count of conversations that have had one or more new posts delivered since the signed-in user's last visit to the group.
This property is the same as unseenCount.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [UnseenCount <Int32?>]: Count of conversations that have received new posts since the signed-in user last visited the group.
This property is the same as unseenConversationsCount.Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [UnseenMessagesCount <Int32?>]: Count of new posts that have been delivered to the group's conversations since the signed-in user's last visit to the group.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
          [Visibility <String>]: Specifies the group join policy and group content visibility for groups.
The possible values are: Private, Public, or HiddenMembership.
HiddenMembership can be set only for Microsoft 365 groups when the groups are created.
It can't be updated later.
Other values of visibility can be updated after group creation.
If visibility value isn't specified during group creation on Microsoft Graph, a security group is created as Private by default, and the Microsoft 365 group is Public.
Groups assignable to roles are always Private.
To learn more, see group visibility options.
Returned by default.
Nullable.
          [WelcomeMessageEnabled <Boolean?>]: 
        [GroupDisplayName <String>]: The display name of the security group referenced by the group navigation property.
Server-populated and read-only; returns null if the referenced group has been deleted.
        [RoleTemplates <IMicrosoftGraphRoleTemplate[]>]: A collection of role templates that define the roles to be assigned to the group in the governed tenant.
          [Id <String>]: The template ID of the Microsoft Entra role (e.g., 62e90394-69f5-4237-9190-012177145e10 for Global Administrator).
          [Name <String>]: The display name of the role (e.g., 'Global Administrator', 'Helpdesk Administrator').
      [Description <String>]: A description of the policy template.
Supports $filter (eq, ne) and $orderBy.
      [DisplayName <String>]: The display name of the policy template.
Supports $filter (eq, ne) and $orderBy.
      [GovernedTenantCanTerminate <Boolean?>]: Not implemented.
      [LastModifiedDateTime <DateTime?>]: The date and time when the template was last modified.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
      [MultiTenantApplicationsToProvision <IMicrosoftGraphMultiTenantApplicationsToProvision[]>]: A collection of multi-tenant applications to be provisioned in the governed tenant when the governance relationship is established.
        [AppId <String>]: The appId (client ID) of the multi-tenant application.
        [DisplayName <String>]: The display name of the application.
        [ObjectId <String>]: The object ID of the service principal in the governing tenant.
        [RequiredResourceAccesses <IMicrosoftGraphApplicationsRequiredResourceAccess[]>]: The collection of resource accesses (permissions) required by the application.
          [Permissions <IMicrosoftGraphApplicationResourcePermission[]>]: The collection of resource permissions required by the application.
            [Id <String>]: The unique identifier of the permission.
            [Name <String>]: The name of the permission.
            [Type <ApplicationPermissionType?>]: applicationPermissionType
          [ResourceAppId <String>]: The appId (client ID) of the resource that the application needs to access.
      [Version <String>]: The version of the policy template.
Version count increased by 1 when updated.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [GovernanceRelationships <IMicrosoftGraphGovernanceRelationship[]>]: Collection of governance relationships associated with the tenant.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CreatedType <RelationshipCreationType?>]: relationshipCreationType
      [CreationDateTime <DateTime?>]: The date and time when the relationship was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2026 is 2026-01-01T00:00:00Z.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
      [GovernedTenantId <String>]: The Microsoft Entra tenant ID of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
      [GovernedTenantName <String>]: The display name of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
      [GoverningTenantId <String>]: The Microsoft Entra tenant ID of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
      [GoverningTenantName <String>]: The display name of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
      [PolicySnapshot <IMicrosoftGraphRelationshipPolicy>]: relationshipPolicy
        [(Any) <Object>]: This indicates any property can be added to this object.
        [DelegatedAdministrationRoleAssignments <IMicrosoftGraphDelegatedAdministrationRoleAssignmentSnapshot[]>]: A snapshot of the delegated administration role assignments configured in this policy.
          [GroupDisplayName <String>]: The display name of the security group identified by groupId at the time the snapshot was created.
Read-only.
          [GroupId <String>]: The object ID of the role-assignable security group in the governing tenant that will be assigned the specified roles.
          [RoleTemplates <IMicrosoftGraphRoleTemplate[]>]: The collection of role templates that define the Microsoft Entra roles to be assigned.
        [GovernedTenantCanTerminate <Boolean?>]: Indicates whether the governed tenant can terminate the relationship.
        [MultiTenantApplicationsToProvision <IMicrosoftGraphMultiTenantApplicationsToProvisionSnapshot[]>]: A snapshot of the multi-tenant applications to be provisioned in the governed tenant.
          [AppId <String>]: The appId (client ID) of the multi-tenant application.
          [DisplayName <String>]: The display name of the application.
          [ObjectId <String>]: The object ID of the service principal in the governing tenant.
          [RequiredResourceAccesses <IMicrosoftGraphApplicationsRequiredResourceAccess[]>]: The collection of resource accesses (permissions) required by the application.
        [PolicyId <String>]: The identifier of the source policy template from which this snapshot was created.
      [Status <RelationshipStatus?>]: relationshipStatus
    [GovernanceRequests <IMicrosoftGraphGovernanceRequest[]>]: Collection of governance requests associated with the tenant.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [ExpirationDateTime <DateTime?>]: The date and time when the request expires if not accepted or rejected.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
      [GovernancePolicyTemplate <IMicrosoftGraphTenantGovernancePolicyTemplate>]: tenantGovernancePolicyTemplate
      [GovernedTenantId <String>]: The Microsoft Entra tenant ID of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
      [GovernedTenantName <String>]: The display name of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
      [GoverningTenantId <String>]: The Microsoft Entra tenant ID of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
      [GoverningTenantName <String>]: The display name of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
      [PolicySnapshot <IMicrosoftGraphRelationshipPolicy>]: relationshipPolicy
      [RequestDateTime <DateTime?>]: The date and time when the request was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
      [Status <RequestStatus?>]: requestStatus
    [RelatedTenants <IMicrosoftGraphRelatedTenant[]>]: Collection of related tenants associated with the tenant.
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
        [Recent <IMicrosoftGraphMultiTenantApplicationMetricsRecent>]: multiTenantApplicationMetricsRecent
          [(Any) <Object>]: This indicates any property can be added to this object.
          [InboundMonthlyTotalApplications <Decimal?>]: The total number of inbound multi-tenant applications in the last month.
          [OutboundMonthlyTotalApplications <Decimal?>]: The total number of outbound multi-tenant applications in the last month.
          [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [UpdateDateTime <DateTime?>]: Timestamp that represents when multitenant application metrics are aggregated and have sufficiently changed for the related tenant.
    [Settings <IMicrosoftGraphTenantGovernanceSetting>]: tenantGovernanceSetting
      [(Any) <Object>]: This indicates any property can be added to this object.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [CanReceiveInvitations <Boolean?>]: Indicates whether the tenant can receive governance invitations.
When set to false, the tenant cannot receive new governance invitations.
When set to true, other tenants can send your tenant invitations by providing your tenant id or domain name.
Default value is false.
      [IsRelatedTenantsEnabled <Boolean?>]: Indicates whether the related tenants feature is enabled for tenant discovery.
When set to false, related tenant APIs don't work.
This property can be enabled by calling the enableRelatedTenants action.
Default value is false.

CUSTOMSECURITYATTRIBUTEDEFINITIONS <IMicrosoftGraphCustomSecurityAttributeDefinition[]>: Schema of a custom security attributes (key-value pairs).
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [AllowedValues <IMicrosoftGraphAllowedValue[]>]: Values that are predefined for this custom security attribute.
This navigation property is not returned by default and must be specified in an $expand query.
For example, /directory/customSecurityAttributeDefinitions?$expand=allowedValues.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [IsActive <Boolean?>]: Indicates whether the predefined value is active or deactivated.
If set to false, this predefined value can't be assigned to any other supported directory objects.
  [AttributeSet <String>]: Name of the attribute set.
Case insensitive.
  [Description <String>]: Description of the custom security attribute.
Can be up to 128 characters long and include Unicode characters.
Can be changed later.
  [IsCollection <Boolean?>]: Indicates whether multiple values can be assigned to the custom security attribute.
Cannot be changed later.
If type is set to Boolean, isCollection cannot be set to true.
  [IsSearchable <Boolean?>]: Indicates whether custom security attribute values are indexed for searching on objects that are assigned attribute values.
Cannot be changed later.
  [Name <String>]: Name of the custom security attribute.
Must be unique within an attribute set.
Can be up to 32 characters long and include Unicode characters.
Cannot contain spaces or special characters.
Cannot be changed later.
Case insensitive.
  [Status <String>]: Specifies whether the custom security attribute is active or deactivated.
Acceptable values are: Available and Deprecated.
Can be changed later.
  [Type <String>]: Data type for the custom security attribute values.
Supported types are: Boolean, Integer, and String.
Cannot be changed later.
  [UsePreDefinedValuesOnly <Boolean?>]: Indicates whether only predefined values can be assigned to the custom security attribute.
If set to false, free-form values are allowed.
Can later be changed from true to false, but cannot be changed from false to true.
If type is set to Boolean, usePreDefinedValuesOnly cannot be set to true.

DELETEDITEMS <IMicrosoftGraphDirectoryObject[]>: Recently deleted items.
Read-only.
Nullable.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.

DEVICELOCALCREDENTIALS <IMicrosoftGraphDeviceLocalCredentialInfo[]>: The credentials of the device's local administrator account backed up to Microsoft Entra ID.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Credentials <IMicrosoftGraphDeviceLocalCredential[]>]: The credentials of the device's local administrator account backed up to Azure Active Directory.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [AccountName <String>]: The name of the local admin account for which LAPS is enabled.
    [AccountSid <String>]: The SID of the local admin account for which LAPS is enabled.
    [BackupDateTime <DateTime?>]: When the local administrator account credential for the device object was backed up to Azure Active Directory.
    [PasswordBase64 <String>]: The password for the local administrator account that is backed up to Azure Active Directory and returned as a Base64 encoded value.
  [DeviceName <String>]: Display name of the device that the local credentials are associated with.
  [LastBackupDateTime <DateTime?>]: When the local administrator account credential was backed up to Azure Active Directory.
  [RefreshDateTime <DateTime?>]: When the local administrator account credential will be refreshed and backed up to Azure Active Directory.

FEDERATIONCONFIGURATIONS <IMicrosoftGraphIdentityProviderBase[]>: Configure domain federation with organizations whose identity provider (IdP) supports either the SAML or WS-Fed protocol.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [DisplayName <String>]: The display name of the identity provider.

ONPREMISESSYNCHRONIZATION <IMicrosoftGraphOnPremisesDirectorySynchronization[]>: A container for on-premises directory synchronization functionalities that are available for the organization.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [Configuration <IMicrosoftGraphOnPremisesDirectorySynchronizationConfiguration>]: onPremisesDirectorySynchronizationConfiguration
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AccidentalDeletionPrevention <IMicrosoftGraphOnPremisesAccidentalDeletionPrevention>]: onPremisesAccidentalDeletionPrevention
      [(Any) <Object>]: This indicates any property can be added to this object.
      [AlertThreshold <Int32?>]: Threshold value which triggers accidental deletion prevention.
The threshold is either an absolute number of objects or a percentage number of objects.
      [SynchronizationPreventionType <String>]: onPremisesDirectorySynchronizationDeletionPreventionType
  [Features <IMicrosoftGraphOnPremisesDirectorySynchronizationFeature>]: onPremisesDirectorySynchronizationFeature
    [(Any) <Object>]: This indicates any property can be added to this object.
    [AllowOnPremUpdateOfOnPremisesObjectIdentifierEnabled <Boolean?>]: When true, allows on-premises directory sync clients to update the onPremisesObjectIdentifier property.
    [BlockCloudObjectTakeoverThroughHardMatchEnabled <Boolean?>]: Used to block cloud object takeover via source anchor hard match if enabled.
    [BlockSoftMatchEnabled <Boolean?>]: Use to block soft match for all objects if enabled for the  tenant.
Customers are encouraged to enable this feature and keep it enabled until soft matching is required again for their tenancy.
This flag should be enabled again after any soft matching has been completed and is no longer needed.
    [BypassDirSyncOverridesEnabled <Boolean?>]: When true, persists the values of Mobile and OtherMobile in on-premises AD during sync cycles instead of values of MobilePhone or AlternateMobilePhones in Microsoft Entra ID.
    [CloudPasswordPolicyForPasswordSyncedUsersEnabled <Boolean?>]: Used to indicate that cloud password policy applies to users whose passwords are synchronized from on-premises.
    [ConcurrentCredentialUpdateEnabled <Boolean?>]: Used to enable concurrent user credentials update in OrgId.
    [ConcurrentOrgIdProvisioningEnabled <Boolean?>]: Used to enable concurrent user creation in OrgId.
    [DeviceWritebackEnabled <Boolean?>]: Used to indicate that device write-back is enabled.
    [DirectoryExtensionsEnabled <Boolean?>]: Used to indicate that directory extensions are being synced from on-premises AD to Microsoft Entra ID.
    [FopeConflictResolutionEnabled <Boolean?>]: Used to indicate that for a Microsoft Forefront Online Protection for Exchange (FOPE) migrated tenant, the conflicting proxy address should be migrated over.
    [GroupWriteBackEnabled <Boolean?>]: Used to enable object-level group writeback feature for additional group types.
    [PasswordSyncEnabled <Boolean?>]: Used to indicate on-premise password synchronization is enabled.
    [PasswordWritebackEnabled <Boolean?>]: Used to indicate that writeback of password resets from Microsoft Entra ID to on-premises AD is enabled.
This property isn't in use and updating it isn't supported.
    [QuarantineUponProxyAddressesConflictEnabled <Boolean?>]: Used to indicate that we should quarantine objects with conflicting proxy address.
    [QuarantineUponUpnConflictEnabled <Boolean?>]: Used to indicate that we should quarantine objects conflicting with duplicate userPrincipalName.
    [SoftMatchOnUpnEnabled <Boolean?>]: Used to indicate that we should soft match objects based on userPrincipalName.
    [SynchronizeUpnForManagedUsersEnabled <Boolean?>]: Used to indicate that we should synchronize userPrincipalName objects for managed users with licenses.
    [UnifiedGroupWritebackEnabled <Boolean?>]: Used to indicate that Microsoft 365 Group write-back is enabled.
    [UserForcePasswordChangeOnLogonEnabled <Boolean?>]: Used to indicate that feature to force password change for a user on logon is enabled while synchronizing on-premise credentials.
    [UserWritebackEnabled <Boolean?>]: Used to indicate that user writeback is enabled.

PUBLICKEYINFRASTRUCTURE `<IMicrosoftGraphPublicKeyInfrastructureRoot>`: publicKeyInfrastructureRoot
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CertificateBasedAuthConfigurations <IMicrosoftGraphCertificateBasedAuthPki[]>]: The collection of public key infrastructure instances for the certificate-based authentication feature for users.
    [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CertificateAuthorities <IMicrosoftGraphCertificateAuthorityDetail[]>]: The collection of certificate authorities contained in this public key infrastructure resource.
      [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
      [Id <String>]: The unique identifier for an entity.
Read-only.
      [Certificate <Byte[]>]: The public key of the certificate authority.
      [CertificateAuthorityType <String>]: certificateAuthorityType
      [CertificateRevocationListUrl <String>]: The URL to check if the certificate is revoked.
      [CreatedDateTime <DateTime?>]: The date and time when the certificate authority was created.
      [DeltaCertificateRevocationListUrl <String>]: 
      [DisplayName <String>]: The display name of the certificate authority.
      [ExpirationDateTime <DateTime?>]: The date and time when the certificate authority expires.
Supports $filter (eq) and $orderby.
      [IsIssuerHintEnabled <Boolean?>]: Indicates whether the certificate picker presents the certificate authority to the user to use for authentication.
Default value is false.
Optional.
      [Issuer <String>]: The issuer of the certificate authority.
      [IssuerSubjectKeyIdentifier <String>]: The subject key identifier of certificate authority.
      [Thumbprint <String>]: The thumbprint of certificate authority certificate.
Supports $filter (eq, startswith).
    [DisplayName <String>]: The name of the object.
Maximum length is 256 characters.
    [LastModifiedDateTime <DateTime?>]: The date and time when the object was created or last modified.
    [Status <String>]: The status of any asynchronous jobs runs on the object which can be upload or delete.
    [StatusDetails <String>]: The status details of the upload/deleted operation of PKI (Public Key Infrastructure).

RECOVERY `<IMicrosoftGraphEntraRecoveryServicesRecovery>`: recovery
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

REMOTETENANTGROUPS <IMicrosoftGraphRemoteTenantGroup[]>: Collection of groups in remote Microsoft Entra tenants that are available in the directory.
  [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [RemoteGroupDisplayName <String>]: Display name of the group in the remote tenant.
  [RemoteGroupId <String>]: Unique identifier of the group in the remote tenant.
  [RemoteTenantDisplayName <String>]: Display name of the remote tenant.
  [RemoteTenantId <String>]: Unique identifier of the remote tenant.
  [RemoteTenantPrimaryDomain <String>]: Primary domain name of the remote tenant.

SUBSCRIPTIONS <IMicrosoftGraphCompanySubscription[]>: List of commercial subscriptions that an organization acquired.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [CommerceSubscriptionId <String>]: The ID of this subscription in the commerce system.
Alternate key.
  [CreatedDateTime <DateTime?>]: The date and time when this subscription was created.
The DateTimeOffset type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
  [IsTrial <Boolean?>]: Whether the subscription is a free trial or purchased.
  [NextLifecycleDateTime <DateTime?>]: The date and time when the subscription will move to the next state (as defined by the status property) if not renewed by the tenant.
The DateTimeOffset type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
  [OwnerId <String>]: The object ID of the account admin.
  [OwnerTenantId <String>]: The unique identifier for the Microsoft partner tenant that created the subscription on a customer tenant.
  [OwnerType <String>]: Indicates the entity that ownerId belongs to, for example, 'User'.
  [ServiceStatus <IMicrosoftGraphServicePlanInfo[]>]: The provisioning status of each service included in this subscription.
    [AppliesTo <String>]: The object the service plan can be assigned to.
The possible values are:User - service plan can be assigned to individual users.Company - service plan can be assigned to the entire tenant.
    [ProvisioningStatus <String>]: The provisioning status of the service plan.
The possible values are:Success - Service is fully provisioned.Disabled - Service is disabled.Error - The service plan isn't provisioned and is in an error state.PendingInput - The service isn't provisioned and is awaiting service confirmation.PendingActivation - The service is provisioned but requires explicit activation by an administrator (for example, Intune_O365 service plan)PendingProvisioning - Microsoft has added a new service to the product SKU and it isn't activated in the tenant.
    [ServicePlanId <String>]: The unique identifier of the service plan.
    [ServicePlanName <String>]: The name of the service plan.
  [SkuId <String>]: The object ID of the SKU associated with this subscription.
  [SkuPartNumber <String>]: The SKU associated with this subscription.
  [Status <String>]: The status of this subscription.
The possible values are: Enabled, Deleted, Suspended, Warning, LockedOut.
  [TotalLicenses <Int32?>]: The number of licenses included in this subscription.

TENANTGOVERNANCE `<IMicrosoftGraphTenantGovernance>`: tenantGovernance
  [(Any) <Object>]: This indicates any property can be added to this object.
  [Id <String>]: The unique identifier for an entity.
Read-only.
  [GovernanceInvitations <IMicrosoftGraphGovernanceInvitation[]>]: Collection of governance invitations associated with the tenant.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: The date and time when the invitation was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [ExpirationDateTime <DateTime?>]: The date and time when the invitation expires.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [GovernedTenantId <String>]: The Microsoft Entra tenant ID of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
    [GovernedTenantName <String>]: The display name of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
    [GoverningTenantId <String>]: The Microsoft Entra tenant ID of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
    [GoverningTenantName <String>]: The display name of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
  [GovernancePolicyTemplates <IMicrosoftGraphTenantGovernancePolicyTemplate[]>]: Collection of governance policy templates associated with the tenant.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedDateTime <DateTime?>]: The date and time when the template was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [DelegatedAdministrationRoleAssignments <IMicrosoftGraphDelegatedAdministrationRoleAssignment[]>]: A collection of delegated administration role assignments to be applied in the governed tenant when the governance relationship is established.
      [Group <IMicrosoftGraphGroup>]: group
        [(Any) <Object>]: This indicates any property can be added to this object.
        [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [AcceptedSenders <IMicrosoftGraphDirectoryObject[]>]: The list of users or groups allowed to create posts or calendar events in this group.
If this list is nonempty, then only users or groups listed here are allowed to post.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
        [AccessType <String>]: groupAccessType
        [AllowExternalSenders <Boolean?>]: Indicates if people external to the organization can send messages to the group.
The default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [AppRoleAssignments <IMicrosoftGraphAppRoleAssignment[]>]: Represents the app roles granted to a group for an application.
Supports $expand.
          [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [AppRoleId <String>]: The identifier (id) for the app role that's assigned to the principal.
This app role must be exposed in the appRoles property on the resource application's service principal (resourceId).
If the resource application hasn't declared any app roles, a default app role ID of 00000000-0000-0000-0000-000000000000 can be specified to signal that the principal is assigned to the resource app without any specific app roles.
Required on create.
          [CreatedDateTime <DateTime?>]: The time when the app role assignment was created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
          [PrincipalDisplayName <String>]: The display name of the user, group, or service principal that was granted the app role assignment.
Maximum length is 256 characters.
Read-only.
Supports $filter (eq and startswith).
          [PrincipalId <String>]: The unique identifier (id) for the user, security group, or service principal being granted the app role.
Security groups with dynamic memberships are supported.
Required on create.
          [PrincipalType <String>]: The type of the assigned principal.
This can either be User, Group, or ServicePrincipal.
Read-only.
          [ResourceDisplayName <String>]: The display name of the resource app's service principal to which the assignment is made.
Maximum length is 256 characters.
          [ResourceId <String>]: The unique identifier (id) for the resource service principal for which the assignment is made.
Required on create.
Supports $filter (eq only).
        [AssignedLabels <IMicrosoftGraphAssignedLabel[]>]: The list of sensitivity label pairs (label ID, label name) associated with a Microsoft 365 group or a cloud security group.
Requires a Microsoft Entra ID P1 license.
Requires $select to retrieve.
This property can be specified during group creation or update.
However, for cloud security groups, it's immutable once set.
This property can be updated only in delegated scenarios where the caller requires both the Microsoft Graph permission and a supported administrator role.
To learn more about managing this property for Microsoft 365 vs.
cloud security groups, see Key differences from Microsoft 365 group labeling.
          [DisplayName <String>]: The display name of the label.
Read-only.
          [LabelId <String>]: The unique identifier of the label.
        [AssignedLicenses <IMicrosoftGraphAssignedLicense[]>]: The licenses that are assigned to the group.
Requires $select to retrieve.
Supports $filter (eq).
Read-only.
          [DisabledPlans <String[]>]: A collection of the unique identifiers for plans that have been disabled.
IDs are available in servicePlans > servicePlanId in the tenant's subscribedSkus or serviceStatus > servicePlanId in the tenant's companySubscription.
          [SkuId <String>]: The unique identifier for the SKU.
Corresponds to the skuId from subscribedSkus or companySubscription.
        [AutoSubscribeNewMembers <Boolean?>]: Indicates if new members added to the group are autosubscribed to receive email notifications.
You can set this property in a PATCH request for the group; don't set it in the initial POST request that creates the group.
Default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [Calendar <IMicrosoftGraphCalendar>]: calendar
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [AllowedOnlineMeetingProviders <String[]>]: Represent the online meeting service providers that can be used to create online meetings in this calendar.
The possible values are: unknown, skypeForBusiness, skypeForConsumer, teamsForBusiness.
          [CalendarPermissions <IMicrosoftGraphCalendarPermission[]>]: The permissions of the users with whom the calendar is shared.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [AllowedRoles <String[]>]: List of allowed sharing or delegating permission levels for the calendar.
The possible values are: none, freeBusyRead, limitedRead, read, write, delegateWithoutPrivateEventAccess, delegateWithPrivateEventAccess, custom.
            [EmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Address <String>]: The email address of the person or entity.
              [Name <String>]: The display name of the person or entity.
            [IsInsideOrganization <Boolean?>]: True if the user in context (recipient or delegate) is inside the same organization as the calendar owner.
            [IsRemovable <Boolean?>]: True if the user can be removed from the list of recipients or delegates for the specified calendar, false otherwise.
The 'My organization' user determines the permissions other people within your organization have to the given calendar.
You can't remove 'My organization' as a share recipient to a calendar.
            [Role <String>]: calendarRoleType
          [CalendarView <IMicrosoftGraphEvent[]>]: The calendar view for the calendar.
Navigation property.
Read-only.
            [Categories <String[]>]: The categories associated with the item
            [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
            [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
            [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [AllowNewTimeProposals <Boolean?>]: true if the meeting organizer allows invitees to propose a new time when responding; otherwise, false.
Optional.
The default is true.
            [Attachments <IMicrosoftGraphAttachment[]>]: The collection of FileAttachment, ItemAttachment, and referenceAttachment attachments for the event.
Navigation property.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ContentType <String>]: The MIME type.
              [IsInline <Boolean?>]: true if the attachment is an inline attachment; otherwise, false.
              [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [Name <String>]: The attachment's file name.
              [Size <Int32?>]: The length of the attachment in bytes.
            [Attendees <IMicrosoftGraphAttendee[]>]: The collection of attendees for the event.
              [Type <String>]: attendeeType
              [EmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
              [ProposedNewTime <IMicrosoftGraphTimeSlot>]: timeSlot
                [(Any) <Object>]: This indicates any property can be added to this object.
                [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DateTime <String>]: A single point of time in a combined date and time representation ({date}T{time}; for example, 2017-08-29T04:00:00.0000000).
                  [TimeZone <String>]: Represents a time zone, for example, 'Pacific Standard Time'.
See below for more possible values.
                [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
              [Status <IMicrosoftGraphResponseStatus>]: responseStatus
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Response <String>]: responseType
                [Time <DateTime?>]: The date and time when the response was returned.
It uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
            [Body <IMicrosoftGraphItemBody>]: itemBody
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Content <String>]: The content of the item.
              [ContentType <String>]: bodyType
            [BodyPreview <String>]: The preview of the message associated with the event.
It's in text format.
            [Calendar <IMicrosoftGraphCalendar>]: calendar
            [CancelledOccurrences <String[]>]: Contains occurrenceId property values of canceled instances in a recurring series, if the event is the series master.
Instances in a recurring series that are canceled are called canceled occurences.Requires $select to retrieve.
Only returned in a Get operation that specifies the ID (seriesMasterId property value) of a series master event.
            [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
            [ExceptionOccurrences <IMicrosoftGraphEvent[]>]: Contains the id property values of the event instances that are exceptions in a recurring series.Exceptions can differ from other occurrences in a recurring series, such as the subject, start or end times, or attendees.
Exceptions don't include canceled occurrences.Requires $select and $expand to retrieve.
Only returned in a GET operation that specifies the ID (seriesMasterId property value) of a series master event.
            [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the event.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
            [HasAttachments <Boolean?>]: Set to true if the event has attachments.
            [HideAttendees <Boolean?>]: When set to true, each attendee only sees themselves in the meeting request and meeting Tracking list.
The default is false.
            [ICalUId <String>]: A unique identifier for an event across calendars.
This ID is different for each occurrence in a recurring series.
Read-only.
            [Importance <String>]: importance
            [Instances <IMicrosoftGraphEvent[]>]: The occurrences of a recurring series, if the event is a series master.
This property includes occurrences that are part of the recurrence pattern, and exceptions modified, but doesn't include occurrences canceled from the series.
Navigation property.
Read-only.
Nullable.
            [IsAllDay <Boolean?>]: Set to true if the event lasts all day.
If true, regardless of whether it's a single-day or multi-day event, start, and endtime must be set to midnight and be in the same time zone.
            [IsCancelled <Boolean?>]: Set to true if the event has been canceled.
            [IsDraft <Boolean?>]: Set to true if the user has updated the meeting in Outlook but hasn't sent the updates to attendees.
Set to false if all changes are sent, or if the event is an appointment without any attendees.
            [IsOnlineMeeting <Boolean?>]: True if this event has online meeting information (that is, onlineMeeting points to an onlineMeetingInfo resource), false otherwise.
Default is false (onlineMeeting is null).
Optional.
 After you set isOnlineMeeting to true, Microsoft Graph initializes onlineMeeting.
Subsequently, Outlook ignores any further changes to isOnlineMeeting, and the meeting remains available online.
            [IsOrganizer <Boolean?>]: Set to true if the calendar owner (specified by the owner property of the calendar) is the organizer of the event (specified by the organizer property of the event).
It also applies if a delegate organized the event on behalf of the owner.
            [IsReminderOn <Boolean?>]: Set to true if an alert is set to remind the user of the event.
            [Location <IMicrosoftGraphLocation>]: location
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Address <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                [(Any) <Object>]: This indicates any property can be added to this object.
                [City <String>]: The city.
                [CountryOrRegion <String>]: The country or region.
It's a free-format string value, for example, 'United States'.
                [PostalCode <String>]: The postal code.
                [State <String>]: The state.
                [Street <String>]: The street.
              [Coordinates <IMicrosoftGraphOutlookGeoCoordinates>]: outlookGeoCoordinates
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Accuracy <Double?>]: The accuracy of the latitude and longitude.
As an example, the accuracy can be measured in meters, such as the latitude and longitude are accurate to within 50 meters.
                [Altitude <Double?>]: The altitude of the location.
                [AltitudeAccuracy <Double?>]: The accuracy of the altitude.
                [Latitude <Double?>]: The latitude of the location.
                [Longitude <Double?>]: The longitude of the location.
              [DisplayName <String>]: The name associated with the location.
              [LocationEmailAddress <String>]: Optional email address of the location.
              [LocationType <String>]: locationType
              [LocationUri <String>]: Optional URI representing the location.
              [UniqueId <String>]: For internal use only.
              [UniqueIdType <String>]: locationUniqueIdType
            [Locations <IMicrosoftGraphLocation[]>]: The locations where the event is held or attended from.
The location and locations properties always correspond with each other.
If you update the location property, any prior locations in the locations collection are removed and replaced by the new location value.
            [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the event.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Value <String[]>]: A collection of property values.
            [OnlineMeeting <IMicrosoftGraphOnlineMeetingInfo>]: onlineMeetingInfo
              [(Any) <Object>]: This indicates any property can be added to this object.
              [ConferenceId <String>]: The ID of the conference.
              [JoinUrl <String>]: The external link that launches the online meeting.
This is a URL that clients launch into a browser and will redirect the user to join the meeting.
              [Phones <IMicrosoftGraphPhone[]>]: All of the phone numbers associated with this conference.
                [Language <String>]: 
                [Number <String>]: The phone number.
                [Region <String>]: 
                [Type <String>]: phoneType
              [QuickDial <String>]: The preformatted quick dial for this call.
              [TollFreeNumbers <String[]>]: The toll free numbers that can be used to join the conference.
              [TollNumber <String>]: The toll number that can be used to join the conference.
            [OnlineMeetingProvider <String>]: onlineMeetingProviderType
            [OnlineMeetingUrl <String>]: A URL for an online meeting.
The property is set only when an organizer specifies in Outlook that an event is an online meeting such as Skype.
Read-only.To access the URL to join an online meeting, use joinUrl which is exposed via the onlineMeeting property of the event.
The onlineMeetingUrl property will be deprecated in the future.
            [Organizer <IMicrosoftGraphRecipient>]: recipient
              [(Any) <Object>]: This indicates any property can be added to this object.
              [EmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
            [OriginalEndTimeZone <String>]: The end time zone that was set when the event was created.
A value of tzone://Microsoft/Custom indicates that a legacy custom time zone was set in desktop Outlook.
            [OriginalStart <DateTime?>]: Represents the start time of an event when it's initially created as an occurrence or exception in a recurring series.
This property is not returned for events that are single instances.
Its date and time information is expressed in ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
            [OriginalStartTimeZone <String>]: The start time zone that was set when the event was created.
A value of tzone://Microsoft/Custom indicates that a legacy custom time zone was set in desktop Outlook.
            [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
              [(Any) <Object>]: This indicates any property can be added to this object.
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
              [Range <IMicrosoftGraphRecurrenceRange>]: recurrenceRange
                [(Any) <Object>]: This indicates any property can be added to this object.
                [EndDate <DateTime?>]: The date to stop applying the recurrence pattern.
Depending on the recurrence pattern of the event, the last occurrence of the meeting may not be this date.
Required if type is endDate.
                [NumberOfOccurrences <Int32?>]: The number of times to repeat the event.
Required and must be positive if type is numbered.
                [RecurrenceTimeZone <String>]: Time zone for the startDate and endDate properties.
Optional.
If not specified, the time zone of the event is used.
                [StartDate <DateTime?>]: The date to start applying the recurrence pattern.
The first occurrence of the meeting may be this date or later, depending on the recurrence pattern of the event.
Must be the same value as the start property of the recurring event.
Required.
                [Type <String>]: recurrenceRangeType
            [ReminderMinutesBeforeStart <Int32?>]: The number of minutes before the event start time that the reminder alert occurs.
            [ResponseRequested <Boolean?>]: Default is true, which represents the organizer would like an invitee to send a response to the event.
            [ResponseStatus <IMicrosoftGraphResponseStatus>]: responseStatus
            [Sensitivity <String>]: sensitivity
            [SeriesMasterId <String>]: The ID for the recurring series master item, if this event is part of a recurring series.
            [ShowAs <String>]: freeBusyStatus
            [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the event.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Value <String>]: A property value.
            [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
            [Subject <String>]: The text of the event's subject line.
            [TransactionId <String>]: A custom identifier specified by a client app for the server to avoid redundant POST operations in case of client retries to create the same event.
It's useful when low network connectivity causes the client to time out before receiving a response from the server for the client's prior create-event request.
After you set transactionId when creating an event, you can't change transactionId in a subsequent update.
This property is only returned in a response payload if an app has set it.
Optional.
            [Type <String>]: eventType
            [WebLink <String>]: The URL to open the event in Outlook on the web.Outlook on the web opens the event in the browser if you are signed in to your mailbox.
Otherwise, Outlook on the web prompts you to sign in.This URL can't be accessed from within an iFrame.
          [CanEdit <Boolean?>]: true if the user can write to the calendar, false otherwise.
This property is true for the user who created the calendar.
This property is also true for a user who shared a calendar and granted write access.
          [CanShare <Boolean?>]: true if the user has permission to share the calendar, false otherwise.
Only the user who created the calendar can share it.
          [CanViewPrivateItems <Boolean?>]: If true, the user can read calendar items that have been marked private, false otherwise.
          [ChangeKey <String>]: Identifies the version of the calendar object.
Every time the calendar is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
          [Color <String>]: calendarColor
          [DefaultOnlineMeetingProvider <String>]: onlineMeetingProviderType
          [Events <IMicrosoftGraphEvent[]>]: The events in the calendar.
Navigation property.
Read-only.
          [HexColor <String>]: The calendar color, expressed in a hex color code of three hexadecimal values, each ranging from 00 to FF and representing the red, green, or blue components of the color in the RGB color space.
If the user has never explicitly set a color for the calendar, this property is empty.
Read-only.
          [IsDefaultCalendar <Boolean?>]: true if this is the default calendar where new events are created by default, false otherwise.
          [IsRemovable <Boolean?>]: Indicates whether this user calendar can be deleted from the user mailbox.
          [IsTallyingResponses <Boolean?>]: Indicates whether this user calendar supports tracking of meeting responses.
Only meeting invites sent from users' primary calendars support tracking of meeting responses.
          [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the calendar.
Read-only.
Nullable.
          [Name <String>]: The calendar name.
          [Owner <IMicrosoftGraphEmailAddress>]: emailAddress
          [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the calendar.
Read-only.
Nullable.
        [CalendarView <IMicrosoftGraphEvent[]>]: The calendar view for the calendar.
Read-only.
        [Classification <String>]: Describes a classification for the group (such as low, medium, or high business impact).
Valid values for this property are defined by creating a ClassificationList setting value, based on the template definition.Returned by default.
Supports $filter (eq, ne, not, ge, le, startsWith).
        [Conversations <IMicrosoftGraphConversation[]>]: The group's conversations.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [HasAttachments <Boolean?>]: Indicates whether any of the posts within this Conversation has at least one attachment.
Supports $filter (eq, ne) and $search.
          [LastDeliveredDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
          [Preview <String>]: A short summary from the body of the latest post in this conversation.
Supports $filter (eq, ne, le, ge).
          [Threads <IMicrosoftGraphConversationThread[]>]: A collection of all the conversation threads in the conversation.
A navigation property.
Read-only.
Nullable.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [CcRecipients <IMicrosoftGraphRecipient[]>]: The Cc: recipients for the thread.
Requires $select to retrieve.
            [HasAttachments <Boolean?>]: Indicates whether any of the posts within this thread has at least one attachment.
Returned by default.
            [IsLocked <Boolean?>]: Indicates if the thread is locked.
Returned by default.
            [LastDeliveredDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.Returned by default.
            [Posts <IMicrosoftGraphPost[]>]: 
              [Categories <String[]>]: The categories associated with the item
              [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
              [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Attachments <IMicrosoftGraphAttachment[]>]: Read-only.
Nullable.
Supports $expand.
              [Body <IMicrosoftGraphItemBody>]: itemBody
              [ConversationId <String>]: Unique ID of the conversation.
Read-only.
              [ConversationThreadId <String>]: Unique ID of the conversation thread.
Read-only.
              [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the post.
Read-only.
Nullable.
Supports $expand.
              [From <IMicrosoftGraphRecipient>]: recipient
              [HasAttachments <Boolean?>]: Indicates whether the post has at least one attachment.
This is a default property.
              [InReplyTo <IMicrosoftGraphPost>]: post
              [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the post.
Read-only.
Nullable.
              [NewParticipants <IMicrosoftGraphRecipient[]>]: Conversation participants that were added to the thread as part of this post.
              [ReceivedDateTime <DateTime?>]: Specifies when the post was received.
The DateTimeOffset type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [Sender <IMicrosoftGraphRecipient>]: recipient
              [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the post.
Read-only.
Nullable.
            [Preview <String>]: A short summary from the body of the latest post in this conversation.
Returned by default.
            [ToRecipients <IMicrosoftGraphRecipient[]>]: The To: recipients for the thread.
Requires $select to retrieve.
            [Topic <String>]: The topic of the conversation.
This property can be set when the conversation is created, but it cannot be updated.
Returned by default.
            [UniqueSenders <String[]>]: All the users that sent a message to this thread.
Returned by default.
          [Topic <String>]: The topic of the conversation.
This property can be set when the conversation is created, but it cannot be updated.
          [UniqueSenders <String[]>]: All the users that sent a message to this Conversation.
        [CreatedDateTime <DateTime?>]: Timestamp of when the group was created.
The value can't be modified and is automatically populated when the group is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Read-only.
        [CreatedOnBehalfOf <IMicrosoftGraphDirectoryObject>]: directoryObject
        [Description <String>]: An optional description for the group.
Returned by default.
Supports $filter (eq, ne, not, ge, le, startsWith) and $search.
        [DisplayName <String>]: The display name for the group.
This property is required when a group is created and can't be cleared during updates.
Maximum length is 256 characters.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values), $search, and $orderby.
        [Drive <IMicrosoftGraphDrive>]: drive
          [(Any) <Object>]: This indicates any property can be added to this object.
          [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Application <IMicrosoftGraphIdentity>]: identity
              [(Any) <Object>]: This indicates any property can be added to this object.
              [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
              [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
            [Device <IMicrosoftGraphIdentity>]: identity
            [User <IMicrosoftGraphIdentity>]: identity
          [CreatedByUser <IMicrosoftGraphUser>]: user
            [(Any) <Object>]: This indicates any property can be added to this object.
            [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
            [Id <String>]: The unique identifier for an entity.
Read-only.
            [AboutMe <String>]: A freeform text entry field for the user to describe themselves.
Requires $select to retrieve.
            [AccountEnabled <Boolean?>]: true if the account is enabled; otherwise, false.
This property is required when a user is created.
Requires $select to retrieve.
Supports $filter (eq, ne, not, and in).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
            [Activities <IMicrosoftGraphUserActivity[]>]: The user's activities across devices.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ActivationUrl <String>]: Required.
URL used to launch the activity in the best native experience represented by the appId.
Might launch a web-based app if no native app exists.
              [ActivitySourceHost <String>]: Required.
URL for the domain representing the cross-platform identity mapping for the app.
Mapping is stored either as a JSON file hosted on the domain or configurable via Windows Dev Center.
The JSON file is named cross-platform-app-identifiers and is hosted at root of your HTTPS domain, either at the top level domain or include a sub domain.
For example: https://contoso.com or https://myapp.contoso.com but NOT https://myapp.contoso.com/somepath.
You must have a unique file and domain (or sub domain) per cross-platform app identity.
For example, a separate file and domain is needed for Word vs.
PowerPoint.
              [AppActivityId <String>]: Required.
The unique activity ID in the context of the app - supplied by caller and immutable thereafter.
              [AppDisplayName <String>]: Optional.
Short text description of the app used to generate the activity for use in cases when the app is not installed on the user’s local device.
              [ContentInfo <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                [(Any) <Object>]: This indicates any property can be added to this object.
              [ContentUrl <String>]: Optional.
Used in the event the content can be rendered outside of a native or web-based app experience (for example, a pointer to an item in an RSS feed).
              [CreatedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was created on the server.
              [ExpirationDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object expired on the server.
              [FallbackUrl <String>]: Optional.
URL used to launch the activity in a web-based app, if available.
              [HistoryItems <IMicrosoftGraphActivityHistoryItem[]>]: Optional.
NavigationProperty/Containment; navigation property to the activity's historyItems.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ActiveDurationSeconds <Int32?>]: Optional.
The duration of active user engagement.
if not supplied, this is calculated from the startedDateTime and lastActiveDateTime.
                [Activity <IMicrosoftGraphUserActivity>]: userActivity
                [CreatedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was created on the server.
                [ExpirationDateTime <DateTime?>]: Optional.
UTC DateTime when the activityHistoryItem will undergo hard-delete.
Can be set by the client.
                [LastActiveDateTime <DateTime?>]: Optional.
UTC DateTime when the activityHistoryItem (activity session) was last understood as active or finished - if null, activityHistoryItem status should be Ongoing.
                [LastModifiedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was modified on the server.
                [StartedDateTime <DateTime?>]: Required.
UTC DateTime when the activityHistoryItem (activity session) was started.
Required for timeline history.
                [Status <String>]: status
                [UserTimezone <String>]: Optional.
The timezone in which the user's device used to generate the activity was located at activity creation time.
Values supplied as Olson IDs in order to support cross-platform representation.
              [LastModifiedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was modified on the server.
              [Status <String>]: status
              [UserTimezone <String>]: Optional.
The timezone in which the user's device used to generate the activity was located at activity creation time; values supplied as Olson IDs in order to support cross-platform representation.
              [VisualElements <IMicrosoftGraphVisualInfo>]: visualInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Attribution <IMicrosoftGraphImageInfo>]: imageInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AddImageQuery <Boolean?>]: Optional; parameter used to indicate the server is able to render image dynamically in response to parameterization.
For example – a high contrast image
                  [AlternateText <String>]: Optional; alt-text accessible content for the image
                  [AlternativeText <String>]: 
                  [IconUrl <String>]: Optional; URI that points to an icon which represents the application used to generate the activity
                [BackgroundColor <String>]: Optional.
Background color used to render the activity in the UI - brand color for the application source of the activity.
Must be a valid hex color
                [Content <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                [Description <String>]: Optional.
Longer text description of the user's unique activity (example: document name, first sentence, and/or metadata)
                [DisplayText <String>]: Required.
Short text description of the user's unique activity (for example, document name in cases where an activity refers to document creation)
            [AdhocCalls <IMicrosoftGraphAdhocCall[]>]: Ad hoc calls associated with the user.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Recordings <IMicrosoftGraphCallRecording[]>]: The recordings of a call.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CallId <String>]: The unique identifier for the call that is related to this recording.
Read-only.
                [Content <Byte[]>]: The content of the recording.
Read-only.
                [ContentCorrelationId <String>]: The unique identifier that links the transcript with its corresponding recording.
Read-only.
                [CreatedDateTime <DateTime?>]: Date and time at which the recording was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                [EndDateTime <DateTime?>]: Date and time at which the recording ends.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                [MeetingId <String>]: The unique identifier of the onlineMeeting related to this recording.
Read-only.
                [MeetingOrganizer <IMicrosoftGraphIdentitySet>]: identitySet
                [RecordingContentUrl <String>]: The URL that can be used to access the content of the recording.
Read-only.
              [Transcripts <IMicrosoftGraphCallTranscript[]>]: The transcripts of a call.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CallId <String>]: The unique identifier for the call that is related to this transcript.
Read-only.
                [Content <Byte[]>]: The content of the transcript.
Read-only.
                [ContentCorrelationId <String>]: The unique identifier that links the transcript with its corresponding recording.
Read-only.
                [CreatedDateTime <DateTime?>]: Date and time at which the transcript was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                [EndDateTime <DateTime?>]: Date and time at which the transcription ends.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                [MeetingId <String>]: The unique identifier of the online meeting related to this transcript.
Read-only.
                [MeetingOrganizer <IMicrosoftGraphIdentitySet>]: identitySet
                [MetadataContent <Byte[]>]: The time-aligned metadata of the utterances in the transcript.
Read-only.
                [TranscriptContentUrl <String>]: The URL that can be used to access the content of the transcript.
Read-only.
            [AgeGroup <String>]: Sets the age group of the user.
Allowed values: null, Minor, NotAdult, and Adult.
For more information, see legal age group property definitions.
Requires $select to retrieve.
Supports $filter (eq, ne, not, and in).
            [AgreementAcceptances <IMicrosoftGraphAgreementAcceptance[]>]: The user's terms of use acceptance statuses.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AgreementFileId <String>]: The identifier of the agreement file accepted by the user.
              [AgreementId <String>]: The identifier of the agreement.
              [DeviceDisplayName <String>]: The display name of the device used for accepting the agreement.
              [DeviceId <String>]: The unique identifier of the device used for accepting the agreement.
Supports $filter (eq) and eq for null values.
              [DeviceOSType <String>]: The operating system used to accept the agreement.
              [DeviceOSVersion <String>]: The operating system version of the device used to accept the agreement.
              [ExpirationDateTime <DateTime?>]: The expiration date time of the acceptance.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Supports $filter (eq, ge, le) and eq for null values.
              [RecordedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
              [State <String>]: agreementAcceptanceState
              [UserDisplayName <String>]: Display name of the user when the acceptance was recorded.
              [UserEmail <String>]: Email of the user when the acceptance was recorded.
              [UserId <String>]: The identifier of the user who accepted the agreement.
Supports $filter (eq).
              [UserPrincipalName <String>]: UPN of the user when the acceptance was recorded.
            [AppRoleAssignments <IMicrosoftGraphAppRoleAssignment[]>]: Represents the app roles a user is granted for an application.
Supports $expand.
            [AssignedLicenses <IMicrosoftGraphAssignedLicense[]>]: The licenses that are assigned to the user, including inherited (group-based) licenses.
This property doesn't differentiate between directly assigned and inherited licenses.
Use the licenseAssignmentStates property to identify the directly assigned and inherited licenses.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, not, /$count eq 0, /$count ne 0).
            [AssignedPlans <IMicrosoftGraphAssignedPlan[]>]: The plans that are assigned to the user.
Read-only.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq and not).
              [AssignedDateTime <DateTime?>]: The date and time at which the plan was assigned.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
              [CapabilityStatus <String>]: Condition of the capability assignment.
The possible values are Enabled, Warning, Suspended, Deleted, LockedOut.
See a detailed description of each value.
              [Service <String>]: The name of the service; for example, exchange.
              [ServicePlanId <String>]: A GUID that identifies the service plan.
For a complete list of GUIDs and their equivalent friendly service names, see Product names and service plan identifiers for licensing.
            [Authentication <IMicrosoftGraphAuthentication>]: authentication
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [EmailMethods <IMicrosoftGraphEmailAuthenticationMethod[]>]: The email address registered to a user for authentication.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [EmailAddress <String>]: The email address registered to this user.
              [ExternalAuthenticationMethods <IMicrosoftGraphExternalAuthenticationMethod[]>]: Represents the external MFA registered to a user for authentication using an external identity provider.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ConfigurationId <String>]: A unique identifier used to manage the external auth method within Microsoft Entra ID.
                [DisplayName <String>]: Custom name given to the registered external MFA.
              [Fido2Methods <IMicrosoftGraphFido2AuthenticationMethod[]>]: Represents the FIDO2 security keys registered to a user for authentication.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AaGuid <String>]: Authenticator Attestation GUID, an identifier that indicates the type (such as make and model) of the authenticator.
                [AttestationCertificates <String[]>]: The attestation certificate or certificates attached to this passkey.
                [AttestationLevel <String>]: attestationLevel
                [DisplayName <String>]: The display name of the key as given by the user.
                [Model <String>]: The manufacturer-assigned model of the FIDO2 passkey.
                [PasskeyType <String>]: passkeyType
                [PublicKeyCredential <IMicrosoftGraphWebauthnPublicKeyCredential>]: webauthnPublicKeyCredential
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ClientExtensionResults <IMicrosoftGraphWebauthnAuthenticationExtensionsClientOutputs>]: webauthnAuthenticationExtensionsClientOutputs
                    [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The credential ID created by the WebAuthn Authenticator.
This value is Base64URL-encoded without padding.
                  [Response <IMicrosoftGraphWebauthnAuthenticatorAttestationResponse>]: webauthnAuthenticatorAttestationResponse
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [AttestationObject <String>]: A CBOR-encoded attestation object containing the authenticator data and attestation statement.
This value is Base64URL-encoded without padding.
                    [ClientDataJson <String>]: Contains the JSON-compatible serialization of client data passed to the authenticator by the client.
This value is Base64URL-encoded without padding.
              [Methods <IMicrosoftGraphAuthenticationMethod[]>]: Represents all authentication methods registered to a user.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
              [MicrosoftAuthenticatorMethods <IMicrosoftGraphMicrosoftAuthenticatorAuthenticationMethod[]>]: The details of the Microsoft Authenticator app registered to a user for authentication.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Device <IMicrosoftGraphDevice>]: device
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AccountEnabled <Boolean?>]: true if the account is enabled; otherwise, false.
Required.
Default is true.
 Supports $filter (eq, ne, not, in).
Only callers with at least the Cloud Device Administrator role can set this property.
                  [AlternativeSecurityIds <IMicrosoftGraphAlternativeSecurityId[]>]: For internal use only.
Not nullable.
Supports $filter (eq, not, ge, le).
                    [IdentityProvider <String>]: For internal use only.
                    [Key <Byte[]>]: For internal use only.
                    [Type <Int32?>]: For internal use only.
                  [ApproximateLastSignInDateTime <DateTime?>]: The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
Supports $filter (eq, ne, not, ge, le, and eq on null values) and $orderby.
                  [ComplianceExpirationDateTime <DateTime?>]: The timestamp when the device is no longer deemed compliant.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [DeviceCategory <String>]: User-defined property set by Intune to automatically add devices to groups and simplify managing devices.
                  [DeviceId <String>]: Unique identifier set by Azure Device Registration Service at the time of registration.
This alternate key can be used to reference the device object.
Supports $filter (eq, ne, not, startsWith).
                  [DeviceMetadata <String>]: For internal use only.
Set to null.
                  [DeviceOwnership <String>]: Ownership of the device.
Intune sets this property.
The possible values are: unknown, company, personal.
                  [DeviceVersion <Int32?>]: For internal use only.
                  [DisplayName <String>]: The display name for the device.
Maximum length is 256 characters.
Required.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values), $search, and $orderby.
                  [EnrollmentProfileName <String>]: Enrollment profile applied to the device.
For example, Apple Device Enrollment Profile, Device enrollment - Corporate device identifiers, or Windows Autopilot profile name.
This property is set by Intune.
                  [EnrollmentType <String>]: Enrollment type of the device.
Intune sets this property.
The possible values are: unknown, userEnrollment, deviceEnrollmentManager, appleBulkWithUser, appleBulkWithoutUser, windowsAzureADJoin, windowsBulkUserless, windowsAutoEnrollment, windowsBulkAzureDomainJoin, windowsCoManagement, windowsAzureADJoinUsingDeviceAuth,appleUserEnrollment, appleUserEnrollmentWithServiceAccount.
NOTE: This property might return other values apart from those listed.
                  [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the device.
Read-only.
Nullable.
                  [IsCompliant <Boolean?>]: true if the device complies with Mobile Device Management (MDM) policies; otherwise, false.
Read-only.
This can only be updated by Intune for any device OS type or by an approved MDM app for Windows OS devices.
Supports $filter (eq, ne, not).
                  [IsManaged <Boolean?>]: true if the device is managed by a Mobile Device Management (MDM) app; otherwise, false.
This can only be updated by Intune for any device OS type or by an approved MDM app for Windows OS devices.
Supports $filter (eq, ne, not).
                  [IsManagementRestricted <Boolean?>]: Indicates whether the device is a member of a restricted management administrative unit.
If not set, the default value is null and the default behavior is false.
Read-only.
 To manage a device that's a member of a restricted management administrative unit, the administrator or calling app must be assigned a Microsoft Entra role at the scope of the restricted management administrative unit.
Requires $select to retrieve.
                  [IsRooted <Boolean?>]: true if the device is rooted or jail-broken.
This property can only be updated by Intune.
                  [ManagementType <String>]: The management channel of the device.
This property is set by Intune.
The possible values are: eas, mdm, easMdm, intuneClient, easIntuneClient, configurationManagerClient, configurationManagerClientMdm, configurationManagerClientMdmEas, unknown, jamf, googleCloudDevicePolicyController.
                  [Manufacturer <String>]: Manufacturer of the device.
Read-only.
                  [MdmAppId <String>]: Application identifier used to register device into MDM.
Read-only.
Supports $filter (eq, ne, not, startsWith).
                  [MemberOf <IMicrosoftGraphDirectoryObject[]>]: Groups and administrative units that this device is a member of.
Read-only.
Nullable.
Supports $expand.
                  [Model <String>]: Model of the device.
Read-only.
                  [OnPremisesLastSyncDateTime <DateTime?>]: The last time at which the object was synced with the on-premises directory.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z Read-only.
Supports $filter (eq, ne, not, ge, le, in).
                  [OnPremisesSecurityIdentifier <String>]: The on-premises security identifier (SID) for the user who was synchronized from on-premises to the cloud.
Read-only.
Requires $select to retrieve.
Supports $filter (eq).
                  [OnPremisesSyncEnabled <Boolean?>]: true if this object is synced from an on-premises directory; false if this object was originally synced from an on-premises directory but is no longer synced; null if this object has never been synced from an on-premises directory (default).
Read-only.
Supports $filter (eq, ne, not, in, and eq on null values).
                  [OperatingSystem <String>]: The type of operating system on the device.
Required.
Supports $filter (eq, ne, not, ge, le, startsWith, and eq on null values).
                  [OperatingSystemVersion <String>]: The version of the operating system on the device.
Required.
Supports $filter (eq, ne, not, ge, le, startsWith, and eq on null values).
                  [PhysicalIds <String[]>]: For internal use only.
Not nullable.
Supports $filter (eq, not, ge, le, startsWith,/$count eq 0, /$count ne 0).
                  [ProfileType <String>]: The profile type of the device.
Possible values: RegisteredDevice (default), SecureVM, Printer, Shared, IoT.
                  [RegisteredOwners <IMicrosoftGraphDirectoryObject[]>]: The user that cloud joined the device or registered their personal device.
The registered owner is set at the time of registration.
Read-only.
Nullable.
Supports $expand.
                  [RegisteredUsers <IMicrosoftGraphDirectoryObject[]>]: Collection of registered users of the device.
For cloud joined devices and registered personal devices, registered users are set to the same value as registered owners at the time of registration.
Read-only.
Nullable.
Supports $expand.
                  [RegistrationDateTime <DateTime?>]: Date and time of when the device was registered.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [SystemLabels <String[]>]: List of labels applied to the device by the system.
Supports $filter (/$count eq 0, /$count ne 0).
                  [TransitiveMemberOf <IMicrosoftGraphDirectoryObject[]>]: Groups and administrative units that the device is a member of.
This operation is transitive.
Supports $expand.
                  [TrustType <String>]: Type of trust for the joined device.
Read-only.
Possible values:  Workplace (indicates bring your own personal devices), AzureAd (Cloud-only joined devices), ServerAd (on-premises domain joined devices joined to Microsoft Entra ID).
For more information, see Introduction to device management in Microsoft Entra ID.
Supports $filter (eq, ne, not, in).
                [DeviceTag <String>]: Tags containing app metadata.
                [DisplayName <String>]: The name of the device on which this app is registered.
                [PhoneAppVersion <String>]: Numerical version of this instance of the Authenticator app.
              [Operations <IMicrosoftGraphLongRunningOperation[]>]: Represents the status of a long-running operation, such as a password reset operation.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CreatedDateTime <DateTime?>]: The start time of the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [LastActionDateTime <DateTime?>]: The time of the last action in the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [ResourceLocation <String>]: URI of the resource that the operation is performed on.
                [Status <String>]: longRunningOperationStatus
                [StatusDetail <String>]: Details about the status of the operation.
              [PasswordMethods <IMicrosoftGraphPasswordAuthenticationMethod[]>]: Represents the password registered to a user for authentication.
For security, the password itself is never returned in the object, but action can be taken to reset a password.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Password <String>]: For security, the password is always returned as null from a LIST or GET operation.
              [PhoneMethods <IMicrosoftGraphPhoneAuthenticationMethod[]>]: The phone numbers registered to a user for authentication.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [PhoneNumber <String>]: The phone number to text or call for authentication.
Phone numbers use the format +{country code} {number}x{extension}, with extension optional.
For example, +1 5555551234 or +1 5555551234x123 are valid.
Numbers are rejected when creating or updating if they don't match the required format.
                [PhoneType <String>]: authenticationPhoneType
                [SmsSignInState <String>]: authenticationMethodSignInState
              [PlatformCredentialMethods <IMicrosoftGraphPlatformCredentialAuthenticationMethod[]>]: Represents a platform credential instance registered to a user on Mac OS.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Device <IMicrosoftGraphDevice>]: device
                [DisplayName <String>]: The name of the device on which Platform Credential is registered.
                [KeyStrength <String>]: authenticationMethodKeyStrength
                [Platform <String>]: authenticationMethodPlatform
              [ResourceAccountKeyAuthenticationMethods <IMicrosoftGraphResourceAccountKeyAuthenticationMethod[]>]: Represents the resource account key credentials registered to a user for authentication on shared devices.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Device <IMicrosoftGraphDevice>]: device
                [DisplayName <String>]: The display name of the resource account key credential as shown in the Teams Room interface.
              [SoftwareOathMethods <IMicrosoftGraphSoftwareOathAuthenticationMethod[]>]: The software OATH time-based one-time password (TOTP) applications registered to a user for authentication.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [SecretKey <String>]: The secret key of the method.
Always returns null.
              [TemporaryAccessPassMethods <IMicrosoftGraphTemporaryAccessPassAuthenticationMethod[]>]: Represents a Temporary Access Pass registered to a user for authentication through time-limited passcodes.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [IsUsable <Boolean?>]: The state of the authentication method that indicates whether it's currently usable by the user.
                [IsUsableOnce <Boolean?>]: Determines whether the pass is limited to a one-time use.
If true, the pass can be used once; if false, the pass can be used multiple times within the Temporary Access Pass lifetime.
                [LifetimeInMinutes <Int32?>]: The lifetime of the Temporary Access Pass in minutes starting at startDateTime.
Must be between 10 and 43200 inclusive (equivalent to 30 days).
                [MethodUsabilityReason <String>]: Details about the usability state (isUsable).
Reasons can include: EnabledByPolicy, DisabledByPolicy, Expired, NotYetValid, OneTimeUsed.
                [StartDateTime <DateTime?>]: The date and time when the Temporary Access Pass becomes available to use and when isUsable is true is enforced.
                [TemporaryAccessPass <String>]: The Temporary Access Pass used to authenticate.
Returned only on creation of a new temporaryAccessPassAuthenticationMethod object; Hidden in subsequent read operations and returned as null with GET.
              [WindowsHelloForBusinessMethods <IMicrosoftGraphWindowsHelloForBusinessAuthenticationMethod[]>]: Represents the Windows Hello for Business authentication method registered to a user for authentication.
                [CreatedDateTime <DateTime?>]: Represents the date and time when an entity was created.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Device <IMicrosoftGraphDevice>]: device
                [DisplayName <String>]: The name of the device on which Windows Hello for Business is registered
                [KeyStrength <String>]: authenticationMethodKeyStrength
            [AuthorizationInfo <IMicrosoftGraphAuthorizationInfo>]: authorizationInfo
              [(Any) <Object>]: This indicates any property can be added to this object.
              [CertificateUserIds <String[]>]: 
            [Birthday <DateTime?>]: The birthday of the user.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014, is 2014-01-01T00:00:00Z.
Requires $select to retrieve.
            [BusinessPhones <String[]>]: The telephone numbers for the user.
NOTE: Although it's a string collection, only one number can be set for this property.
Read-only for users synced from the on-premises directory.
Returned by default.
Supports $filter (eq, not, ge, le, startsWith).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
            [Calendar <IMicrosoftGraphCalendar>]: calendar
            [CalendarGroups <IMicrosoftGraphCalendarGroup[]>]: The user's calendar groups.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Calendars <IMicrosoftGraphCalendar[]>]: The calendars in the calendar group.
Navigation property.
Read-only.
Nullable.
              [ChangeKey <String>]: Identifies the version of the calendar group.
Every time the calendar group is changed, ChangeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
              [ClassId <String>]: The class identifier.
Read-only.
              [Name <String>]: The group name.
            [CalendarView <IMicrosoftGraphEvent[]>]: The calendar view for the calendar.
Read-only.
Nullable.
            [Calendars <IMicrosoftGraphCalendar[]>]: The user's calendars.
Read-only.
Nullable.
            [Chats <IMicrosoftGraphChat[]>]: 
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ChatType <String>]: chatType
              [CreatedDateTime <DateTime?>]: Date and time at which the chat was created.
Read-only.
              [InstalledApps <IMicrosoftGraphTeamsAppInstallation[]>]: A collection of all the apps in the chat.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ConsentedPermissionSet <IMicrosoftGraphTeamsAppPermissionSet>]: teamsAppPermissionSet
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ResourceSpecificPermissions <IMicrosoftGraphTeamsAppResourceSpecificPermission[]>]: A collection of resource-specific permissions.
                    [PermissionType <String>]: teamsAppResourceSpecificPermissionType
                    [PermissionValue <String>]: The name of the resource-specific permission.
                [TeamsApp <IMicrosoftGraphTeamsApp>]: teamsApp
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AppDefinitions <IMicrosoftGraphTeamsAppDefinition[]>]: The details for each version of the app.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Authorization <IMicrosoftGraphTeamsAppAuthorization>]: teamsAppAuthorization
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [ClientAppId <String>]: The registration ID of the Microsoft Entra app ID associated with the teamsApp.
                      [RequiredPermissionSet <IMicrosoftGraphTeamsAppPermissionSet>]: teamsAppPermissionSet
                    [Bot <IMicrosoftGraphTeamworkBot>]: teamworkBot
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [Description <String>]: Verbose description of the application.
                    [DisplayName <String>]: The name of the app provided by the app developer.
                    [LastModifiedDateTime <DateTime?>]: 
                    [PublishingState <String>]: teamsAppPublishingState
                    [ShortDescription <String>]: Short description of the application.
                    [TeamsAppId <String>]: The ID from the Teams app manifest.
                    [Version <String>]: The version number of the application.
                  [DisplayName <String>]: The name of the catalog app provided by the app developer in the Microsoft Teams zip app package.
                  [DistributionMethod <String>]: teamsAppDistributionMethod
                  [ExternalId <String>]: The ID of the catalog provided by the app developer in the Microsoft Teams zip app package.
                [TeamsAppDefinition <IMicrosoftGraphTeamsAppDefinition>]: teamsAppDefinition
              [IsHiddenForAllMembers <Boolean?>]: Indicates whether the chat is hidden for all its members.
Read-only.
              [LastMessagePreview <IMicrosoftGraphChatMessageInfo>]: chatMessageInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Body <IMicrosoftGraphItemBody>]: itemBody
                [CreatedDateTime <DateTime?>]: Date time object representing the time at which message was created.
                [EventDetail <IMicrosoftGraphEventMessageDetail>]: eventMessageDetail
                  [(Any) <Object>]: This indicates any property can be added to this object.
                [From <IMicrosoftGraphChatMessageFromIdentitySet>]: chatMessageFromIdentitySet
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Application <IMicrosoftGraphIdentity>]: identity
                  [Device <IMicrosoftGraphIdentity>]: identity
                  [User <IMicrosoftGraphIdentity>]: identity
                [IsDeleted <Boolean?>]: If set to true, the original message has been deleted.
                [MessageType <String>]: chatMessageType
              [LastUpdatedDateTime <DateTime?>]: Date and time at which the chat was renamed or the list of members was last changed.
Read-only.
              [Members <IMicrosoftGraphConversationMember[]>]: A collection of all the members in the chat.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DisplayName <String>]: The display name of the user.
                [Roles <String[]>]: The roles for that user.
This property contains more qualifiers only when relevant - for example, if the member has owner privileges, the roles property contains owner as one of the values.
Similarly, if the member is an in-tenant guest, the roles property contains guest as one of the values.
A basic member shouldn't have any values specified in the roles property.
An Out-of-tenant external member is assigned the owner role.
                [VisibleHistoryStartDateTime <DateTime?>]: The timestamp denoting how far back a conversation's history is shared with the conversation member.
This property is settable only for members of a chat.
              [Messages <IMicrosoftGraphChatMessage[]>]: A collection of all the messages in the chat.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Attachments <IMicrosoftGraphChatMessageAttachment[]>]: References to attached objects like files, tabs, meetings etc.
                  [Content <String>]: The content of the attachment.
If the attachment is a rich card, set the property to the rich card object.
This property and contentUrl are mutually exclusive.
                  [ContentType <String>]: The media type of the content attachment.
The possible values are: reference: The attachment is a link to another file.
Populate the contentURL with the link to the object.forwardedMessageReference: The attachment is a reference to a forwarded message.
Populate the content with the original message context.Any contentType that is supported by the Bot Framework's Attachment object.application/vnd.microsoft.card.codesnippet: A code snippet.
application/vnd.microsoft.card.announcement: An announcement header.
                  [ContentUrl <String>]: The URL for the content of the attachment.
                  [Id <String>]: Read-only.
The unique ID of the attachment.
                  [Name <String>]: The name of the attachment.
                  [TeamsAppId <String>]: The ID of the Teams app that is associated with the attachment.
The property is used to attribute a Teams message card to the specified app.
                  [ThumbnailUrl <String>]: The URL to a thumbnail image that the channel can use if it supports using an alternative, smaller form of content or contentUrl.
For example, if you set contentType to application/word and set contentUrl to the location of the Word document, you might include a thumbnail image that represents the document.
The channel could display the thumbnail image instead of the document.
When the user selects the image, the channel would open the document.
                [Body <IMicrosoftGraphItemBody>]: itemBody
                [ChannelIdentity <IMicrosoftGraphChannelIdentity>]: channelIdentity
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ChannelId <String>]: The identity of the channel in which the message was posted.
                  [TeamId <String>]: The identity of the team in which the message was posted.
                [ChatId <String>]: If the message was sent in a chat, represents the identity of the chat.
                [CreatedDateTime <DateTime?>]: Timestamp of when the chat message was created.
                [DeletedDateTime <DateTime?>]: Read-only.
Timestamp at which the chat message was deleted, or null if not deleted.
                [Etag <String>]: Read-only.
Version number of the chat message.
                [EventDetail <IMicrosoftGraphEventMessageDetail>]: eventMessageDetail
                [From <IMicrosoftGraphChatMessageFromIdentitySet>]: chatMessageFromIdentitySet
                [HostedContents <IMicrosoftGraphChatMessageHostedContent[]>]: Content in a message hosted by Microsoft Teams - for example, images or code snippets.
                  [ContentBytes <Byte[]>]: Write only.
Bytes for the hosted content (such as images).
                  [ContentType <String>]: Write only.
Content type.
such as image/png, image/jpg.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                [Importance <String>]: chatMessageImportance
                [LastEditedDateTime <DateTime?>]: Read-only.
Timestamp when edits to the chat message were made.
Triggers an 'Edited' flag in the Teams UI.
If no edits are made the value is null.
                [LastModifiedDateTime <DateTime?>]: Read-only.
Timestamp when the chat message is created (initial setting) or modified, including when a reaction is added or removed.
                [Locale <String>]: Locale of the chat message set by the client.
Always set to en-us.
                [Mentions <IMicrosoftGraphChatMessageMention[]>]: List of entities mentioned in the chat message.
Supported entities are: user, bot, team, channel, chat, and tag.
                  [Id <Int32?>]: Index of an entity being mentioned in the specified chatMessage.
Matches the {index} value in the corresponding `<at id='{index}'>` tag in the message body.
                  [MentionText <String>]: String used to represent the mention.
For example, a user's display name, a team name.
                  [Mentioned <IMicrosoftGraphChatMessageMentionedIdentitySet>]: chatMessageMentionedIdentitySet
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Application <IMicrosoftGraphIdentity>]: identity
                    [Device <IMicrosoftGraphIdentity>]: identity
                    [User <IMicrosoftGraphIdentity>]: identity
                    [Conversation <IMicrosoftGraphTeamworkConversationIdentity>]: teamworkConversationIdentity
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                      [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                      [ConversationIdentityType <String>]: teamworkConversationIdentityType
                [MessageHistory <IMicrosoftGraphChatMessageHistoryItem[]>]: List of activity history of a message item, including modification time and actions, such as reactionAdded, reactionRemoved, or reaction changes, on the message.
                  [Actions <String>]: chatMessageActions
                  [ModifiedDateTime <DateTime?>]: The date and time when the message was modified.
                  [Reaction <IMicrosoftGraphChatMessageReaction>]: chatMessageReaction
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [CreatedDateTime <DateTime?>]: The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                    [DisplayName <String>]: The name of the reaction.
                    [ReactionContentUrl <String>]: The hosted content URL for the custom reaction type.
                    [ReactionType <String>]: The reaction type.
Supported values include Unicode characters, custom, and some backward-compatible reaction types, such as like, angry, sad, laugh, heart, and surprised.
                    [User <IMicrosoftGraphChatMessageReactionIdentitySet>]: chatMessageReactionIdentitySet
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Application <IMicrosoftGraphIdentity>]: identity
                      [Device <IMicrosoftGraphIdentity>]: identity
                      [User <IMicrosoftGraphIdentity>]: identity
                [MessageType <String>]: chatMessageType
                [PolicyViolation <IMicrosoftGraphChatMessagePolicyViolation>]: chatMessagePolicyViolation
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DlpAction <String>]: chatMessagePolicyViolationDlpActionTypes
                  [JustificationText <String>]: Justification text provided by the sender of the message when overriding a policy violation.
                  [PolicyTip <IMicrosoftGraphChatMessagePolicyViolationPolicyTip>]: chatMessagePolicyViolationPolicyTip
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ComplianceUrl <String>]: The URL a user can visit to read about the data loss prevention policies for the organization.
(ie, policies about what users shouldn't say in chats)
                    [GeneralText <String>]: Explanatory text shown to the sender of the message.
                    [MatchedConditionDescriptions <String[]>]: The list of improper data in the message that was detected by the data loss prevention app.
Each DLP app defines its own conditions, examples include 'Credit Card Number' and 'Social Security Number'.
                  [UserAction <String>]: chatMessagePolicyViolationUserActionTypes
                  [VerdictDetails <String>]: chatMessagePolicyViolationVerdictDetailsTypes
                [Reactions <IMicrosoftGraphChatMessageReaction[]>]: Reactions for this chat message (for example, Like).
                [Replies <IMicrosoftGraphChatMessage[]>]: Replies for a specified message.
Supports $expand for channel messages.
                [ReplyToId <String>]: Read-only.
ID of the parent chat message or root chat message of the thread.
(Only applies to chat messages in channels, not chats.)
                [Subject <String>]: The subject of the chat message, in plaintext.
                [Summary <String>]: Summary text of the chat message that could be used for push notifications and summary views or fall back views.
Only applies to channel chat messages, not chat messages in a chat.
                [WebUrl <String>]: Read-only.
Link to the message in Microsoft Teams.
              [MigrationMode <String>]: migrationMode
              [OnlineMeetingInfo <IMicrosoftGraphTeamworkOnlineMeetingInfo>]: teamworkOnlineMeetingInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [CalendarEventId <String>]: The identifier of the calendar event associated with the meeting.
                [JoinWebUrl <String>]: The URL that users click to join or uniquely identify the meeting.
                [Organizer <IMicrosoftGraphTeamworkUserIdentity>]: teamworkUserIdentity
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                  [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                  [UserIdentityType <String>]: teamworkUserIdentityType
              [OriginalCreatedDateTime <DateTime?>]: Timestamp of the original creation time for the chat.
The value is null if the chat never entered migration mode.
              [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: A collection of permissions granted to apps for the chat.
                [DeletedDateTime <DateTime?>]: Date and time when this object was deleted.
Always null when the object hasn't been deleted.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ClientAppId <String>]: ID of the service principal of the Microsoft Entra app that has been granted access.
Read-only.
                [ClientId <String>]: ID of the Microsoft Entra app that has been granted access.
Read-only.
                [Permission <String>]: The name of the resource-specific permission.
Read-only.
                [PermissionType <String>]: The type of permission.
The possible values are: Application, Delegated.
Read-only.
                [ResourceAppId <String>]: ID of the Microsoft Entra app that is hosting the resource.
Read-only.
              [PinnedMessages <IMicrosoftGraphPinnedChatMessageInfo[]>]: A collection of all the pinned messages in the chat.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Message <IMicrosoftGraphChatMessage>]: chatMessage
              [Tabs <IMicrosoftGraphTeamsTab[]>]: A collection of all the tabs in the chat.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Configuration <IMicrosoftGraphTeamsTabConfiguration>]: teamsTabConfiguration
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ContentUrl <String>]: Url used for rendering tab contents in Teams.
Required.
                  [EntityId <String>]: Identifier for the entity hosted by the tab provider.
                  [RemoveUrl <String>]: Url called by Teams client when a Tab is removed using the Teams Client.
                  [WebsiteUrl <String>]: Url for showing tab contents outside of Teams.
                [DisplayName <String>]: Name of the tab.
                [TeamsApp <IMicrosoftGraphTeamsApp>]: teamsApp
                [WebUrl <String>]: Deep link URL of the tab instance.
Read-only.
              [TargetedMessages <IMicrosoftGraphTargetedChatMessage[]>]: A collection of targeted messages in the chat that are visible only to specific users.
Nullable.
You can't expand this relationship using $expand.
Targeted messages can also be retrieved via the userTeamwork: getAllTargetedMessages API.
                [Attachments <IMicrosoftGraphChatMessageAttachment[]>]: References to attached objects like files, tabs, meetings etc.
                [Body <IMicrosoftGraphItemBody>]: itemBody
                [ChannelIdentity <IMicrosoftGraphChannelIdentity>]: channelIdentity
                [ChatId <String>]: If the message was sent in a chat, represents the identity of the chat.
                [CreatedDateTime <DateTime?>]: Timestamp of when the chat message was created.
                [DeletedDateTime <DateTime?>]: Read-only.
Timestamp at which the chat message was deleted, or null if not deleted.
                [Etag <String>]: Read-only.
Version number of the chat message.
                [EventDetail <IMicrosoftGraphEventMessageDetail>]: eventMessageDetail
                [From <IMicrosoftGraphChatMessageFromIdentitySet>]: chatMessageFromIdentitySet
                [HostedContents <IMicrosoftGraphChatMessageHostedContent[]>]: Content in a message hosted by Microsoft Teams - for example, images or code snippets.
                [Importance <String>]: chatMessageImportance
                [LastEditedDateTime <DateTime?>]: Read-only.
Timestamp when edits to the chat message were made.
Triggers an 'Edited' flag in the Teams UI.
If no edits are made the value is null.
                [LastModifiedDateTime <DateTime?>]: Read-only.
Timestamp when the chat message is created (initial setting) or modified, including when a reaction is added or removed.
                [Locale <String>]: Locale of the chat message set by the client.
Always set to en-us.
                [Mentions <IMicrosoftGraphChatMessageMention[]>]: List of entities mentioned in the chat message.
Supported entities are: user, bot, team, channel, chat, and tag.
                [MessageHistory <IMicrosoftGraphChatMessageHistoryItem[]>]: List of activity history of a message item, including modification time and actions, such as reactionAdded, reactionRemoved, or reaction changes, on the message.
                [MessageType <String>]: chatMessageType
                [PolicyViolation <IMicrosoftGraphChatMessagePolicyViolation>]: chatMessagePolicyViolation
                [Reactions <IMicrosoftGraphChatMessageReaction[]>]: Reactions for this chat message (for example, Like).
                [Replies <IMicrosoftGraphChatMessage[]>]: Replies for a specified message.
Supports $expand for channel messages.
                [ReplyToId <String>]: Read-only.
ID of the parent chat message or root chat message of the thread.
(Only applies to chat messages in channels, not chats.)
                [Subject <String>]: The subject of the chat message, in plaintext.
                [Summary <String>]: Summary text of the chat message that could be used for push notifications and summary views or fall back views.
Only applies to channel chat messages, not chat messages in a chat.
                [WebUrl <String>]: Read-only.
Link to the message in Microsoft Teams.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Recipient <IMicrosoftGraphIdentity>]: identity
              [TenantId <String>]: The identifier of the tenant in which the chat was created.
Read-only.
              [Topic <String>]: (Optional) Subject or topic for the chat.
Only available for group chats.
              [Viewpoint <IMicrosoftGraphChatViewpoint>]: chatViewpoint
                [(Any) <Object>]: This indicates any property can be added to this object.
                [IsHidden <Boolean?>]: Indicates whether the chat is hidden for the current user.
                [LastMessageReadDateTime <DateTime?>]: Represents the dateTime up until which the current user has read chatMessages in a specific chat.
              [WebUrl <String>]: The URL for the chat in Microsoft Teams.
The URL should be treated as an opaque blob, and not parsed.
Read-only.
            [City <String>]: The city where the user is located.
Maximum length is 128 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [CloudClipboard <IMicrosoftGraphCloudClipboardRoot>]: cloudClipboardRoot
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Items <IMicrosoftGraphCloudClipboardItem[]>]: Represents a collection of Cloud Clipboard items.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CreatedDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object was created on the server.
                [ExpirationDateTime <DateTime?>]: Set by the server.
DateTime in UTC when the object expires and after that the object is no longer available.
The default and also maximum TTL is 12 hours after the creation, but it might change for performance optimization.
                [LastModifiedDateTime <DateTime?>]: Set by the server if not provided in the client's request.
DateTime in UTC when the object was modified by the client.
                [Payloads <IMicrosoftGraphCloudClipboardItemPayload[]>]: A cloudClipboardItem can have multiple cloudClipboardItemPayload objects in the payloads.
A window can place more than one clipboard object on the clipboard.
Each one represents the same information in a different clipboard format.
                  [Content <String>]: The formatName version of the value of a cloud clipboard encoded in base64.
                  [FormatName <String>]: For a list of possible values see formatName values.
            [CloudPCs <IMicrosoftGraphCloudPc[]>]: The user's Cloud PCs.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AadDeviceId <String>]: The Microsoft Entra device ID for the Cloud PC, also known as the Azure Active Directory (Azure AD) device ID, that consists of 32 characters in a GUID format.
Generated on a VM joined to Microsoft Entra ID.
Read-only.
              [DisplayName <String>]: The display name for the Cloud PC.
Maximum length is 64 characters.
Read-only.
You can use the cloudPC: rename API to modify the Cloud PC name.
              [GracePeriodEndDateTime <DateTime?>]: The date and time when the grace period ends and reprovisioning or deprovisioning happen.
Required only if the status is inGracePeriod.
The timestamp is shown in ISO 8601 format and Coordinated Universal Time (UTC).
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
              [ImageDisplayName <String>]: The name of the operating system image used for the Cloud PC.
Maximum length is 50 characters.
Only letters (A-Z, a-z), numbers (0-9), and special characters (-,,.) are allowed for this property.
The property value can't begin or end with an underscore.
Read-only.
              [LastModifiedDateTime <DateTime?>]: The last modified date and time of the Cloud PC.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
              [ManagedDeviceId <String>]: The Intune enrolled device ID for the Cloud PC that consists of 32 characters in a GUID format.
The managedDeviceId property of Windows 365 Business Cloud PCs is always null as Windows 365 Business Cloud PCs aren't Intune-enrolled automatically by Windows 365.
Read-only.
              [ManagedDeviceName <String>]: The Intune enrolled device name for the Cloud PC.
The managedDeviceName property of Windows 365 Business Cloud PCs is always null as Windows 365 Business Cloud PCs aren't Intune-enrolled automatically by Windows 365.
Read-only.
              [OnPremisesConnectionName <String>]: The on-premises connection that applied during the provisioning of Cloud PCs.
Read-only.
              [ProvisioningPolicyId <String>]: The provisioning policy ID for the Cloud PC that consists of 32 characters in a GUID format.
A policy defines the type of Cloud PC the user wants to create.
Read-only.
              [ProvisioningPolicyName <String>]: The provisioning policy that applied during the provisioning of Cloud PCs.
Maximum length is 120 characters.
Read-only.
              [ProvisioningType <String>]: cloudPcProvisioningType
              [ServicePlanId <String>]: The service plan ID for the Cloud PC that consists of 32 characters in a GUID format.
For more information about service plans, see Product names and service plan identifiers for licensing.
Read-only.
              [ServicePlanName <String>]: The service plan name for the customer-facing Cloud PC entity.
Read-only.
              [UserPrincipalName <String>]: The user principal name (UPN) of the user assigned to the Cloud PC.
Maximum length is 113 characters.
For more information on username policies, see Password policies and account restrictions in Microsoft Entra ID.
Read-only.
            [CompanyName <String>]: The name of the company that the user is associated with.
This property can be useful for describing the company that a guest comes from.
The maximum length is 64 characters.Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [ConsentProvidedForMinor <String>]: Sets whether consent was obtained for minors.
Allowed values: null, Granted, Denied, and NotRequired.
For more information, see legal age group property definitions.
Requires $select to retrieve.
Supports $filter (eq, ne, not, and in).
            [ContactFolders <IMicrosoftGraphContactFolder[]>]: The user's contacts folders.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ChildFolders <IMicrosoftGraphContactFolder[]>]: The collection of child folders in the folder.
Navigation property.
Read-only.
Nullable.
              [Contacts <IMicrosoftGraphContact[]>]: The contacts in the folder.
Navigation property.
Read-only.
Nullable.
                [Categories <String[]>]: The categories associated with the item
                [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
                [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AssistantName <String>]: The name of the contact's assistant.
                [Birthday <DateTime?>]: The contact's birthday.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [BusinessAddress <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                [BusinessHomePage <String>]: The business home page of the contact.
                [BusinessPhones <String[]>]: The contact's business phone numbers.
                [Children <String[]>]: The names of the contact's children.
                [CompanyName <String>]: The name of the contact's company.
                [Department <String>]: The contact's department.
                [DisplayName <String>]: The contact's display name.
You can specify the display name in a create or update operation.
Note that later updates to other properties may cause an automatically generated value to overwrite the displayName value you have specified.
To preserve a pre-existing value, always include it as displayName in an update operation.
                [EmailAddresses <IMicrosoftGraphEmailAddress[]>]: The contact's email addresses.
                [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the contact.
Read-only.
Nullable.
                [FileAs <String>]: The name the contact is filed under.
                [Generation <String>]: The contact's suffix.
                [GivenName <String>]: The contact's given name.
                [HomeAddress <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                [HomePhones <String[]>]: The contact's home phone numbers.
                [ImAddresses <String[]>]: The contact's instant messaging (IM) addresses.
                [Initials <String>]: The contact's initials.
                [JobTitle <String>]: The contact’s job title.
                [Manager <String>]: The name of the contact's manager.
                [MiddleName <String>]: The contact's middle name.
                [MobilePhone <String>]: The contact's mobile phone number.
                [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the contact.
Read-only.
Nullable.
                [NickName <String>]: The contact's nickname.
                [OfficeLocation <String>]: The location of the contact's office.
                [OtherAddress <IMicrosoftGraphPhysicalAddress>]: physicalAddress
                [ParentFolderId <String>]: The ID of the contact's parent folder.
                [PersonalNotes <String>]: The user's notes about the contact.
                [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Height <Int32?>]: The height of the photo.
Read-only.
                  [Width <Int32?>]: The width of the photo.
Read-only.
                [PrimaryEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                [Profession <String>]: The contact's profession.
                [SecondaryEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the contact.
Read-only.
Nullable.
                [SpouseName <String>]: The name of the contact's spouse/partner.
                [Surname <String>]: The contact's surname.
                [TertiaryEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
                [Title <String>]: The contact's title.
                [YomiCompanyName <String>]: The phonetic Japanese company name of the contact.
                [YomiGivenName <String>]: The phonetic Japanese given name (first name) of the contact.
                [YomiSurname <String>]: The phonetic Japanese surname (last name)  of the contact.
              [DisplayName <String>]: The folder's display name.
              [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the contactFolder.
Read-only.
Nullable.
              [ParentFolderId <String>]: The ID of the folder's parent folder.
              [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the contactFolder.
Read-only.
Nullable.
            [Contacts <IMicrosoftGraphContact[]>]: The user's contacts.
Read-only.
Nullable.
            [Country <String>]: The country or region where the user is located; for example, US or UK.
Maximum length is 128 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [CreatedDateTime <DateTime?>]: The date and time the user was created, in ISO 8601 format and UTC.
The value can't be modified and is automatically populated when the entity is created.
Nullable.
For on-premises users, the value represents when they were first created in Microsoft Entra ID.
Property is null for some users created before June 2018 and on-premises users that were synced to Microsoft Entra ID before June 2018.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in).
            [CreatedObjects <IMicrosoftGraphDirectoryObject[]>]: Directory objects that the user created.
Read-only.
Nullable.
            [CreationType <String>]: Indicates whether the user account was created through one of the following methods:  As a regular school or work account (null).
As an external account (Invitation).
As a local account for an Azure Active Directory B2C tenant (LocalAccount).
Through self-service sign-up by an internal user using email verification (EmailVerified).
Through self-service sign-up by a guest signing up through a link that is part of a user flow (SelfServiceSignUp).
Read-only.Requires $select to retrieve.
Supports $filter (eq, ne, not, in).
            [CustomSecurityAttributes <IMicrosoftGraphCustomSecurityAttributeValue>]: customSecurityAttributeValue
              [(Any) <Object>]: This indicates any property can be added to this object.
            [DataSecurityAndGovernance <IMicrosoftGraphUserDataSecurityAndGovernance>]: userDataSecurityAndGovernance
              [(Any) <Object>]: This indicates any property can be added to this object.
              [SensitivityLabels <IMicrosoftGraphSensitivityLabel[]>]: 
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ActionSource <String>]: labelActionSource
                [AutoTooltip <String>]: 
                [Description <String>]: 
                [DisplayName <String>]: 
                [HasProtection <Boolean?>]: 
                [IsDefault <Boolean?>]: 
                [IsEndpointProtectionEnabled <Boolean?>]: 
                [IsScopedToUser <Boolean?>]: 
                [Locale <String>]: 
                [Name <String>]: 
                [Priority <Int32?>]: 
                [Rights <IMicrosoftGraphUsageRightsIncluded>]: usageRightsIncluded
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [OwnerEmail <String>]: The email of owner label rights.
                  [UserEmail <String>]: The email of user with label user rights.
                  [Value <String>]: usageRights
                [Sublabels <IMicrosoftGraphSensitivityLabel[]>]: 
                [ToolTip <String>]: 
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Activities <IMicrosoftGraphActivitiesContainer>]: activitiesContainer
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ContentActivities <IMicrosoftGraphContentActivity[]>]: Collection of activity logs related to content processing.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [ContentMetadata <IMicrosoftGraphProcessContentRequest>]: processContentRequest
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ActivityMetadata <IMicrosoftGraphActivityMetadata>]: activityMetadata
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Activity <String>]: userActivityType
                    [ContentEntries <IMicrosoftGraphProcessContentMetadataBase[]>]: A collection of content entries to be processed.
Each entry contains the content itself and its metadata.
Use conversation metadata for content like prompts and responses and file metadata for files.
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
                    [DeviceMetadata <IMicrosoftGraphDeviceMetadata>]: deviceMetadata
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [DeviceType <String>]: Optional.
The general type of the device (for example, 'Managed', 'Unmanaged').
                      [IPAddress <String>]: The Internet Protocol (IP) address of the device.
                      [OperatingSystemSpecifications <IMicrosoftGraphOperatingSystemSpecifications>]: operatingSystemSpecifications
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [OperatingSystemPlatform <String>]: The platform of the operating system (for example, 'Windows').
                        [OperatingSystemVersion <String>]: The version string of the operating system.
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
                        [Value <String>]: The actual value representing the location.
Location value is specific for concretetype of the  policyLocation - policyLocationDomain, policyLocationUrl, or policyLocationApplication (for example, 'contoso.com', 'https://partner.contoso.com/upload', '83ef198a-0396-4893-9d4f-d36efbffcaaa').
                  [ScopeIdentifier <String>]: The scope identified from computed protection scopes.
                  [UserId <String>]: ID of the user.
              [ProtectionScopes <IMicrosoftGraphUserProtectionScopeContainer>]: userProtectionScopeContainer
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
            [Department <String>]: The name of the department in which the user works.
Maximum length is 64 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, and eq on null values).
            [DeviceEnrollmentLimit <Int32?>]: The limit on the maximum number of devices that the user is permitted to enroll.
Allowed values are 5 or 1000.
            [DeviceManagementTroubleshootingEvents <IMicrosoftGraphDeviceManagementTroubleshootingEvent[]>]: The list of troubleshooting events for this user.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [CorrelationId <String>]: Id used for tracing the failure in the service.
              [EventDateTime <DateTime?>]: Time when the event occurred .
            [DirectReports <IMicrosoftGraphDirectoryObject[]>]: The users and contacts that report to the user.
(The users and contacts that have their manager property set to this user.) Read-only.
Nullable.
Supports $expand.
            [DisplayName <String>]: The name displayed in the address book for the user.
This value is usually the combination of the user's first name, middle initial, and family name.
This property is required when a user is created and it can't be cleared during updates.
Maximum length is 256 characters.
Returned by default.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values), $orderby, and $search.
            [Drive <IMicrosoftGraphDrive>]: drive
            [Drives <IMicrosoftGraphDrive[]>]: A collection of drives available for this user.
Read-only.
            [EmployeeExperience <IMicrosoftGraphEmployeeExperienceUser>]: employeeExperienceUser
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AssignedRoles <IMicrosoftGraphEngagementRole[]>]: Represents the collection of Viva Engage roles assigned to a user.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DisplayName <String>]: The name of the role.
                [Members <IMicrosoftGraphEngagementRoleMember[]>]: Users that have this role assigned.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [User <IMicrosoftGraphUser>]: user
              [LearningCourseActivities <IMicrosoftGraphLearningCourseActivity[]>]: 
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CompletedDateTime <DateTime?>]: Date and time when the assignment was completed.
Optional.
                [CompletionPercentage <Int32?>]: The percentage completion value of the course activity.
Optional.
                [ExternalcourseActivityId <String>]: 
                [LearnerUserId <String>]: The user ID of the learner to whom the activity is assigned.
Required.
                [LearningContentId <String>]: The ID of the learning content created in Viva Learning.
Required.
                [LearningProviderId <String>]: The registration ID of the provider.
Required.
                [Status <String>]: courseStatus
            [EmployeeHireDate <DateTime?>]: The date and time when the user was hired or will start work in a future hire.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in).
            [EmployeeId <String>]: The employee identifier assigned to the user by the organization.
The maximum length is 16 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
            [EmployeeLeaveDateTime <DateTime?>]: The date and time when the user left or will leave the organization.
To read this property, the calling app must be assigned the User-LifeCycleInfo.Read.All permission.
To write this property, the calling app must be assigned the User.Read.All and User-LifeCycleInfo.ReadWrite.All permissions.
To read this property in delegated scenarios, the admin needs at least one of the following Microsoft Entra roles: Lifecycle Workflows Administrator (least privilege), Global Reader.
To write this property in delegated scenarios, the admin needs the Global Administrator role.
Supports $filter (eq, ne, not , ge, le, in).
For more information, see Configure the employeeLeaveDateTime property for a user.
            [EmployeeOrgData <IMicrosoftGraphEmployeeOrgData>]: employeeOrgData
              [(Any) <Object>]: This indicates any property can be added to this object.
              [CostCenter <String>]: The cost center associated with the user.
Requires $select to retrieve.
Supports $filter.
              [Division <String>]: The name of the division in which the user works.
Requires $select to retrieve.
Supports $filter.
            [EmployeeType <String>]: Captures enterprise worker type.
For example, Employee, Contractor, Consultant, or Vendor.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, startsWith).
            [Events <IMicrosoftGraphEvent[]>]: The user's events.
Default is to show Events under the Default Calendar.
Read-only.
Nullable.
            [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the user.
Read-only.
Supports $expand.
Nullable.
            [ExternalUserState <String>]: For a guest invited to the tenant using the invitation API, this property represents the invited user's invitation status.
For invited users, the state can be PendingAcceptance or Accepted, or null for all other users.
Requires $select to retrieve.
Supports $filter (eq, ne, not , in).
            [ExternalUserStateChangeDateTime <DateTime?>]: Shows the timestamp for the latest change to the externalUserState property.
Requires $select to retrieve.
Supports $filter (eq, ne, not , in).
            [FaxNumber <String>]: The fax number of the user.
Requires $select to retrieve.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
            [FollowedSites <IMicrosoftGraphSite[]>]: 
              [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
              [CreatedByUser <IMicrosoftGraphUser>]: user
              [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
              [Description <String>]: Provides a user-visible description of the item.
Optional.
              [ETag <String>]: ETag for the item.
Read-only.
              [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
              [LastModifiedByUser <IMicrosoftGraphUser>]: user
              [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
              [Name <String>]: The name of the item.
Read-write.
              [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                [(Any) <Object>]: This indicates any property can be added to this object.
                [DriveId <String>]: Unique identifier of the drive instance that contains the driveItem.
Only returned if the item is located in a drive.
Read-only.
                [DriveType <String>]: Identifies the type of drive.
Only returned if the item is located in a drive.
See drive resource for values.
                [Id <String>]: Unique identifier of the driveItem in the drive or a listItem in a list.
Read-only.
                [Name <String>]: The name of the item being referenced.
Read-only.
                [Path <String>]: Percent-encoded path that can be used to navigate to the item.
Read-only.
                [ShareId <String>]: A unique identifier for a shared resource that can be accessed via the Shares API.
                [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ListId <String>]: The unique identifier (guid) for the item's list in SharePoint.
                  [ListItemId <String>]: An integer identifier for the item within the containing list.
                  [ListItemUniqueId <String>]: The unique identifier (guid) for the item within OneDrive for Business or a SharePoint site.
                  [SiteId <String>]: The unique identifier (guid) for the item's site collection (SPSite).
                  [SiteUrl <String>]: The SharePoint URL for the site that contains the item.
                  [TenantId <String>]: The unique identifier (guid) for the tenancy.
                  [WebId <String>]: The unique identifier (guid) for the item's site (SPWeb).
                [SiteId <String>]: For OneDrive for Business and SharePoint, this property represents the ID of the site that contains the parent document library of the driveItem resource or the parent list of the listItem resource.
The value is the same as the id property of that site resource.
It is an opaque string that consists of three identifiers of the site.
For OneDrive, this property is not populated.
              [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Analytics <IMicrosoftGraphItemAnalytics>]: itemAnalytics
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AllTime <IMicrosoftGraphItemActivityStat>]: itemActivityStat
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Access <IMicrosoftGraphItemActionStat>]: itemActionStat
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [ActionCount <Int32?>]: The number of times the action took place.
Read-only.
                    [ActorCount <Int32?>]: The number of distinct actors that performed the action.
Read-only.
                  [Activities <IMicrosoftGraphItemActivity[]>]: Exposes the itemActivities represented in this itemActivityStat resource.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Access <IMicrosoftGraphAccessAction>]: accessAction
                      [(Any) <Object>]: This indicates any property can be added to this object.
                    [ActivityDateTime <DateTime?>]: Details about when the activity took place.
Read-only.
                    [Actor <IMicrosoftGraphIdentitySet>]: identitySet
                    [DriveItem <IMicrosoftGraphDriveItem>]: driveItem
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [CreatedByUser <IMicrosoftGraphUser>]: user
                      [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                      [Description <String>]: Provides a user-visible description of the item.
Optional.
                      [ETag <String>]: ETag for the item.
Read-only.
                      [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [LastModifiedByUser <IMicrosoftGraphUser>]: user
                      [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                      [Name <String>]: The name of the item.
Read-write.
                      [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                      [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Analytics <IMicrosoftGraphItemAnalytics>]: itemAnalytics
                      [Audio <IMicrosoftGraphAudio>]: audio
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Album <String>]: The title of the album for this audio file.
                        [AlbumArtist <String>]: The artist named on the album for the audio file.
                        [Artist <String>]: The performing artist for the audio file.
                        [Bitrate <Int64?>]: Bitrate expressed in kbps.
                        [Composers <String>]: The name of the composer of the audio file.
                        [Copyright <String>]: Copyright information for the audio file.
                        [Disc <Int32?>]: The number of the disc this audio file came from.
                        [DiscCount <Int32?>]: The total number of discs in this album.
                        [Duration <Int64?>]: Duration of the audio file, expressed in milliseconds
                        [Genre <String>]: The genre of this audio file.
                        [HasDrm <Boolean?>]: Indicates if the file is protected with digital rights management.
                        [IsVariableBitrate <Boolean?>]: Indicates if the file is encoded with a variable bitrate.
                        [Title <String>]: The title of the audio file.
                        [Track <Int32?>]: The number of the track on the original disc for this audio file.
                        [TrackCount <Int32?>]: The total number of tracks on the original disc for this audio file.
                        [Year <Int32?>]: The year the audio file was recorded.
                      [Bundle <IMicrosoftGraphBundle>]: bundle
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Album <IMicrosoftGraphAlbum>]: album
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [CoverImageItemId <String>]: Unique identifier of the driveItem that is the cover of the album.
                        [ChildCount <Int32?>]: Number of children contained immediately within this container.
                      [CTag <String>]: An eTag for the content of the item.
This eTag isn't changed if only the metadata is changed.
Note This property isn't returned if the item is a folder.
Read-only.
                      [Children <IMicrosoftGraphDriveItem[]>]: Collection containing Item objects for the immediate children of Item.
Only items representing folders have children.
Read-only.
Nullable.
                      [Content <Byte[]>]: The content stream, if the item represents a file.
                      [Deleted <IMicrosoftGraphDeleted>]: deleted
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [State <String>]: Represents the state of the deleted item.
                      [File <IMicrosoftGraphFile>]: file
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Hashes <IMicrosoftGraphHashes>]: hashes
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Crc32Hash <String>]: The CRC32 value of the file (if available).
Read-only.
                          [QuickXorHash <String>]: A proprietary hash of the file that can be used to determine if the contents of the file change (if available).
Read-only.
                          [Sha1Hash <String>]: SHA1 hash for the contents of the file (if available).
Read-only.
                          [Sha256Hash <String>]: This property isn't supported.
Don't use.
                        [MimeType <String>]: The MIME type for the file.
This is determined by logic on the server and might not be the value provided when the file was uploaded.
Read-only.
                        [ProcessingMetadata <Boolean?>]: 
                      [FileSystemInfo <IMicrosoftGraphFileSystemInfo>]: fileSystemInfo
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [CreatedDateTime <DateTime?>]: The UTC date and time the file was created on a client.
                        [LastAccessedDateTime <DateTime?>]: The UTC date and time the file was last accessed.
Available for the recent file list only.
                        [LastModifiedDateTime <DateTime?>]: The UTC date and time the file was last modified on a client.
                      [Folder <IMicrosoftGraphFolder>]: folder
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [ChildCount <Int32?>]: Number of children contained immediately within this container.
                        [View <IMicrosoftGraphFolderView>]: folderView
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [SortBy <String>]: The method by which the folder should be sorted.
                          [SortOrder <String>]: If true, indicates that items should be sorted in descending order.
Otherwise, items should be sorted ascending.
                          [ViewType <String>]: The type of view that should be used to represent the folder.
                      [Image <IMicrosoftGraphImage>]: image
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Height <Int32?>]: Optional.
Height of the image, in pixels.
Read-only.
                        [Width <Int32?>]: Optional.
Width of the image, in pixels.
Read-only.
                      [ListItem <IMicrosoftGraphListItem>]: listItem
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [CreatedByUser <IMicrosoftGraphUser>]: user
                        [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                        [Description <String>]: Provides a user-visible description of the item.
Optional.
                        [ETag <String>]: ETag for the item.
Read-only.
                        [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [LastModifiedByUser <IMicrosoftGraphUser>]: user
                        [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                        [Name <String>]: The name of the item.
Read-write.
                        [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                        [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Analytics <IMicrosoftGraphItemAnalytics>]: itemAnalytics
                        [ContentType <IMicrosoftGraphContentTypeInfo>]: contentTypeInfo
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Id <String>]: The ID of the content type.
                          [Name <String>]: The name of the content type.
                        [Deleted <IMicrosoftGraphDeleted>]: deleted
                        [DocumentSetVersions <IMicrosoftGraphDocumentSetVersion[]>]: Version information for a document set version created by a user.
                          [Fields <IMicrosoftGraphFieldValueSet>]: fieldValueSet
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                          [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [LastModifiedDateTime <DateTime?>]: Date and time the version was last modified.
Read-only.
                          [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [CheckedOutBy <IMicrosoftGraphIdentitySet>]: identitySet
                            [Level <String>]: The state of publication for this document.
Either published or checkout.
Read-only.
                            [VersionId <String>]: The unique identifier for the version that is visible to the current caller.
Read-only.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Comment <String>]: Comment about the captured version.
                          [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [CreatedDateTime <DateTime?>]: Date and time when this version was created.
                          [Items <IMicrosoftGraphDocumentSetVersionItem[]>]: Items within the document set that are captured as part of this version.
                            [ItemId <String>]: The unique identifier for the item.
                            [Title <String>]: The title of the item.
                            [VersionId <String>]: The version ID of the item.
                          [ShouldCaptureMinorVersion <Boolean?>]: If true, minor versions of items are also captured; otherwise, only major versions are captured.
The default value is false.
                        [DriveItem <IMicrosoftGraphDriveItem>]: driveItem
                        [Fields <IMicrosoftGraphFieldValueSet>]: fieldValueSet
                        [Permissions <IMicrosoftGraphPermission[]>]: The set of permissions for the item.
Read-only.
Nullable.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [ExpirationDateTime <DateTime?>]: A format of yyyy-MM-ddTHH:mm:ssZ of DateTimeOffset indicates the expiration time of the permission.
DateTime.MinValue indicates there's no expiration set for this permission.
Optional.
                          [GrantedTo <IMicrosoftGraphIdentitySet>]: identitySet
                          [GrantedToIdentities <IMicrosoftGraphIdentitySet[]>]: For type permissions, the details of the users to whom permission was granted.
Read-only.
                          [GrantedToIdentitiesV2 <IMicrosoftGraphSharePointIdentitySet[]>]: For link type permissions, the details of the users to whom permission was granted.
Read-only.
                            [Application <IMicrosoftGraphIdentity>]: identity
                            [Device <IMicrosoftGraphIdentity>]: identity
                            [User <IMicrosoftGraphIdentity>]: identity
                            [Group <IMicrosoftGraphIdentity>]: identity
                            [SharePointGroup <IMicrosoftGraphSharePointGroupIdentity>]: sharePointGroupIdentity
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                              [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                              [PrincipalId <String>]: The principal ID of the SharePoint group in the tenant.
Read-only.
                              [Title <String>]: The title of the SharePoint group.
Read-only.
                            [SiteGroup <IMicrosoftGraphSharePointIdentity>]: sharePointIdentity
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                              [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                              [LoginName <String>]: The sign in name of the SharePoint identity.
                            [SiteUser <IMicrosoftGraphSharePointIdentity>]: sharePointIdentity
                          [GrantedToV2 <IMicrosoftGraphSharePointIdentitySet>]: sharePointIdentitySet
                          [HasPassword <Boolean?>]: Indicates whether the password is set for this permission.
This property only appears in the response.
Optional.
Read-only.
For OneDrive Personal only..
                          [InheritedFrom <IMicrosoftGraphItemReference>]: itemReference
                          [Invitation <IMicrosoftGraphSharingInvitation>]: sharingInvitation
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Email <String>]: The email address provided for the recipient of the sharing invitation.
Read-only.
                            [InvitedBy <IMicrosoftGraphIdentitySet>]: identitySet
                            [RedeemedBy <String>]: 
                            [SignInRequired <Boolean?>]: If true the recipient of the invitation needs to sign in in order to access the shared item.
Read-only.
                          [Link <IMicrosoftGraphSharingLink>]: sharingLink
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Application <IMicrosoftGraphIdentity>]: identity
                            [PreventsDownload <Boolean?>]: If true then the user can only use this link to view the item on the web, and cannot use it to download the contents of the item.
Only for OneDrive for Business and SharePoint.
                            [Scope <String>]: The scope of the link represented by this permission.
Value anonymous indicates the link is usable by anyone, organization indicates the link is only usable for users signed into the same tenant.
                            [Type <String>]: The type of the link created.
                            [WebHtml <String>]: For embed links, this property contains the HTML code for an <iframe> element that will embed the item in a webpage.
                            [WebUrl <String>]: A URL that opens the item in the browser on the OneDrive website.
                          [Roles <String[]>]: The type of permission, for example, read.
See below for the full list of roles.
Read-only.
                          [ShareId <String>]: A unique token that can be used to access this shared item via the shares API.
Read-only.
                        [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                        [Versions <IMicrosoftGraphListItemVersion[]>]: The list of previous versions of the list item.
                          [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [LastModifiedDateTime <DateTime?>]: Date and time the version was last modified.
Read-only.
                          [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Fields <IMicrosoftGraphFieldValueSet>]: fieldValueSet
                      [Location <IMicrosoftGraphGeoCoordinates>]: geoCoordinates
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Altitude <Double?>]: Optional.
The altitude (height), in feet,  above sea level for the item.
Read-only.
                        [Latitude <Double?>]: Optional.
The latitude, in decimal, for the item.
Read-only.
                        [Longitude <Double?>]: Optional.
The longitude, in decimal, for the item.
Read-only.
                      [Malware <IMicrosoftGraphMalware>]: malware
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Description <String>]: Contains the virus details for the malware facet.
                      [Package <IMicrosoftGraphPackage>]: package
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Type <String>]: A string indicating the type of package.
While oneNote is the only currently defined value, you should expect other package types to be returned and handle them accordingly.
                      [PendingOperations <IMicrosoftGraphPendingOperations>]: pendingOperations
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [PendingContentUpdate <IMicrosoftGraphPendingContentUpdate>]: pendingContentUpdate
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [QueuedDateTime <DateTime?>]: Date and time the pending binary operation was queued in UTC time.
Read-only.
                      [Permissions <IMicrosoftGraphPermission[]>]: The set of permissions for the item.
Read-only.
Nullable.
                      [Photo <IMicrosoftGraphPhoto>]: photo
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [CameraMake <String>]: Camera manufacturer.
Read-only.
                        [CameraModel <String>]: Camera model.
Read-only.
                        [ExposureDenominator <Double?>]: The denominator for the exposure time fraction from the camera.
Read-only.
                        [ExposureNumerator <Double?>]: The numerator for the exposure time fraction from the camera.
Read-only.
                        [FNumber <Double?>]: The F-stop value from the camera.
Read-only.
                        [FocalLength <Double?>]: The focal length from the camera.
Read-only.
                        [Iso <Int32?>]: The ISO value from the camera.
Read-only.
                        [Orientation <Int32?>]: The orientation value from the camera.
Writable on OneDrive Personal.
                        [TakenDateTime <DateTime?>]: Represents the date and time the photo was taken.
Read-only.
                      [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                      [RemoteItem <IMicrosoftGraphRemoteItem>]: remoteItem
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                        [File <IMicrosoftGraphFile>]: file
                        [FileSystemInfo <IMicrosoftGraphFileSystemInfo>]: fileSystemInfo
                        [Folder <IMicrosoftGraphFolder>]: folder
                        [Id <String>]: Unique identifier for the remote item in its drive.
Read-only.
                        [Image <IMicrosoftGraphImage>]: image
                        [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                        [Name <String>]: Optional.
Filename of the remote item.
Read-only.
                        [Package <IMicrosoftGraphPackage>]: package
                        [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                        [Shared <IMicrosoftGraphShared>]: shared
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Owner <IMicrosoftGraphIdentitySet>]: identitySet
                          [Scope <String>]: Indicates the scope of how the item is shared.
The possible values are: anonymous, organization, or users.
Read-only.
                          [SharedBy <IMicrosoftGraphIdentitySet>]: identitySet
                          [SharedDateTime <DateTime?>]: The UTC date and time when the item was shared.
Read-only.
                        [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                        [Size <Int64?>]: Size of the remote item.
Read-only.
                        [SpecialFolder <IMicrosoftGraphSpecialFolder>]: specialFolder
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Name <String>]: The unique identifier for this item in the /drive/special collection
                        [Video <IMicrosoftGraphVideo>]: video
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [AudioBitsPerSample <Int32?>]: Number of audio bits per sample.
                          [AudioChannels <Int32?>]: Number of audio channels.
                          [AudioFormat <String>]: Name of the audio format (AAC, MP3, etc.).
                          [AudioSamplesPerSecond <Int32?>]: Number of audio samples per second.
                          [Bitrate <Int32?>]: Bit rate of the video in bits per second.
                          [Duration <Int64?>]: Duration of the file in milliseconds.
                          [FourCc <String>]: 'Four character code' name of the video format.
                          [FrameRate <Double?>]: Frame rate of the video.
                          [Height <Int32?>]: Height of the video, in pixels.
                          [Width <Int32?>]: Width of the video, in pixels.
                        [WebDavUrl <String>]: DAV compatible URL for the item.
                        [WebUrl <String>]: URL that displays the resource in the browser.
Read-only.
                      [RetentionLabel <IMicrosoftGraphItemRetentionLabel>]: itemRetentionLabel
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [IsLabelAppliedExplicitly <Boolean?>]: Specifies whether the label is applied explicitly on the item.
True indicates that the label is applied explicitly; otherwise, the label is inherited from its parent.
Read-only.
                        [LabelAppliedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [LabelAppliedDateTime <DateTime?>]: The date and time when the label was applied on the item.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                        [Name <String>]: The retention label on the document.
Read-write.
                        [RetentionSettings <IMicrosoftGraphRetentionLabelSettings>]: retentionLabelSettings
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [BehaviorDuringRetentionPeriod <String>]: behaviorDuringRetentionPeriod
                          [IsContentUpdateAllowed <Boolean?>]: Specifies whether updates to document content are allowed.
Read-only.
                          [IsDeleteAllowed <Boolean?>]: Specifies whether the document deletion is allowed.
Read-only.
                          [IsLabelUpdateAllowed <Boolean?>]: Specifies whether you're allowed to change the retention label on the document.
Read-only.
                          [IsMetadataUpdateAllowed <Boolean?>]: Specifies whether updates to the item metadata (for example, the Title field) are blocked.
Read-only.
                          [IsRecordLocked <Boolean?>]: Specifies whether the item is locked.
Read-write.
                      [Root <IMicrosoftGraphRoot>]: root
                        [(Any) <Object>]: This indicates any property can be added to this object.
                      [SearchResult <IMicrosoftGraphSearchResult>]: searchResult
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [OnClickTelemetryUrl <String>]: A callback URL that can be used to record telemetry information.
The application should issue a GET on this URL if the user interacts with this item to improve the quality of results.
                      [Shared <IMicrosoftGraphShared>]: shared
                      [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                      [Size <Int64?>]: Size of the item in bytes.
Read-only.
                      [SpecialFolder <IMicrosoftGraphSpecialFolder>]: specialFolder
                      [Subscriptions <IMicrosoftGraphSubscription[]>]: The set of subscriptions on the item.
Only supported on the root of a drive.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [ApplicationId <String>]: Optional.
Identifier of the application used to create the subscription.
Read-only.
                        [ChangeType <String>]: Required.
Indicates the type of change in the subscribed resource that raises a change notification.
The supported values are: created, updated, deleted.
Multiple values can be combined using a comma-separated list.
Note:  Drive root item and list change notifications support only the updated changeType.
User and group change notifications support updated and deleted changeType.
Use updated to receive notifications when user or group is created, updated, or soft deleted.
Use deleted to receive notifications when user or group is permanently deleted.
                        [ClientState <String>]: Optional.
Specifies the value of the clientState property sent by the service in each change notification.
The maximum length is 128 characters.
The client can check that the change notification came from the service by comparing the value of the clientState property sent with the subscription with the value of the clientState property received with each change notification.
                        [CreatorId <String>]: Optional.
Identifier of the user or service principal that created the subscription.
If the app used delegated permissions to create the subscription, this field contains the ID of the signed-in user the app called on behalf of.
If the app used application permissions, this field contains the ID of the service principal corresponding to the app.
Read-only.
                        [EncryptionCertificate <String>]: Optional.
A base64-encoded representation of a certificate with a public key used to encrypt resource data in change notifications.
Optional but required when includeResourceData is true.
                        [EncryptionCertificateId <String>]: Optional.
A custom app-provided identifier to help identify the certificate needed to decrypt resource data.
                        [ExpirationDateTime <DateTime?>]: Required.
Specifies the date and time when the webhook subscription expires.
The time is in UTC, and can be an amount of time from subscription creation that varies for the resource subscribed to.
Any value under 45 minutes after the time of the request is automatically set to 45 minutes after the request time.
For the maximum supported subscription length of time, see Subscription lifetime.
                        [IncludeResourceData <Boolean?>]: Optional.
When set to true, change notifications include resource data (such as content of a chat message).
                        [LatestSupportedTlsVersion <String>]: Optional.
Specifies the latest version of Transport Layer Security (TLS) that the notification endpoint, specified by notificationUrl, supports.
The possible values are: v10, v11, v12, v13.
For subscribers whose notification endpoint supports a version lower than the currently recommended version (TLS 1.2), specifying this property by a set timeline allows them to temporarily use their deprecated version of TLS before completing their upgrade to TLS 1.2.
For these subscribers, not setting this property per the timeline would result in subscription operations failing.
For subscribers whose notification endpoint already supports TLS 1.2, setting this property is optional.
In such cases, Microsoft Graph defaults the property to v1_2.
                        [LifecycleNotificationUrl <String>]: Required for Teams resources if  the expirationDateTime value is more than 1 hour from now; optional otherwise.
The URL of the endpoint that receives lifecycle notifications, including subscriptionRemoved, reauthorizationRequired, and missed notifications.
This URL must make use of the HTTPS protocol.
For more information, see Reduce missing subscriptions and change notifications.
                        [NotificationQueryOptions <String>]: Optional.
OData query options for specifying value for the targeting resource.
Clients receive notifications when resource reaches the state matching the query options provided here.
With this new property in the subscription creation payload along with all existing properties, Webhooks deliver notifications whenever a resource reaches the desired state mentioned in the notificationQueryOptions property.
For example, when the print job is completed or when a print job resource isFetchable property value becomes true etc.
 Supported only for Universal Print Service.
For more information, see Subscribe to change notifications from cloud printing APIs using Microsoft Graph.
                        [NotificationUrl <String>]: Required.
The URL of the endpoint that receives the change notifications.
This URL must make use of the HTTPS protocol.
Any query string parameter included in the notificationUrl property is included in the HTTP POST request when Microsoft Graph sends the change notifications.
                        [NotificationUrlAppId <String>]: Optional.
The app ID that the subscription service can use to generate the validation token.
The value allows the client to validate the authenticity of the notification received.
                        [Resource <String>]: Required.
Specifies the resource that is monitored for changes.
Don't include the base URL (https://graph.microsoft.com/v1.0/).
See the possible resource path values for each supported resource.
                        [VapidPublicKey <String>]: Optional.
The application server's VAPID public key, base64url-encoded (P-256 uncompressed point, 65 bytes pre-encoding).
Obtained by calling the getVapidPublicKey function on the subscription collection.
The browser passes this value to PushManager.subscribe({ applicationServerKey: vapidPublicKey }) to bind the push subscription to this server identity.
Required when notificationUrl targets a known Web Push service origin (for example, *.push.apple.com, fcm.googleapis.com, updates.push.services.mozilla.com); rejected with 400 Bad Request if supplied on a standard webhook subscription.
For more information, see RFC 8292.
                        [WebPushEncryptionP256DhPublicKey <String>]: Optional.
The subscriber's ECDH public key, base64url-encoded (P-256 uncompressed point, 65 bytes pre-encoding).
Obtained from the browser via PushSubscription.getKey('p256dh').
Used as the peer public key during ECDH key agreement to derive the per-message content encryption key for RFC 8291 payload encryption.
Required when notificationUrl targets a known Web Push service origin; rejected with 400 Bad Request if supplied on a standard webhook subscription.
For more information, see RFC 8291 Section 3.
                        [WebPushEncryptionSecret <String>]: Optional.
The subscriber's auth secret, base64url-encoded (16 bytes pre-encoding).
Obtained from the browser via PushSubscription.getKey('auth').
Used as the HMAC-SHA-256 salt for the HKDF combine step that derives key material for RFC 8291 payload encryption.
Write-only: this value is never returned in GET responses (returned as null).
Treat as a secret.
Required when notificationUrl targets a known Web Push service origin; rejected with 400 Bad Request if supplied on a standard webhook subscription.
For more information, see RFC 8291 Section 3.
                      [Thumbnails <IMicrosoftGraphThumbnailSet[]>]: Collection of thumbnailSet objects associated with the item.
For more information, see getting thumbnails.
Read-only.
Nullable.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Large <IMicrosoftGraphThumbnail>]: thumbnail
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Content <Byte[]>]: The content stream for the thumbnail.
                          [Height <Int32?>]: The height of the thumbnail, in pixels.
                          [SourceItemId <String>]: The unique identifier of the item that provided the thumbnail.
This is only available when a folder thumbnail is requested.
                          [Url <String>]: The URL used to fetch the thumbnail content.
                          [Width <Int32?>]: The width of the thumbnail, in pixels.
                        [Medium <IMicrosoftGraphThumbnail>]: thumbnail
                        [Small <IMicrosoftGraphThumbnail>]: thumbnail
                        [Source <IMicrosoftGraphThumbnail>]: thumbnail
                      [Versions <IMicrosoftGraphDriveItemVersion[]>]: The list of previous versions of the item.
For more info, see getting previous versions.
Read-only.
Nullable.
                        [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                        [LastModifiedDateTime <DateTime?>]: Date and time the version was last modified.
Read-only.
                        [Publication <IMicrosoftGraphPublicationFacet>]: publicationFacet
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Content <Byte[]>]: The content stream for this version of the item.
                        [Size <Int64?>]: Indicates the size of the content stream for this version of the item.
                      [Video <IMicrosoftGraphVideo>]: video
                      [WebDavUrl <String>]: WebDAV compatible URL for the item.
                      [Workbook <IMicrosoftGraphWorkbook>]: workbook
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Application <IMicrosoftGraphWorkbookApplication>]: workbookApplication
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [CalculationMode <String>]: Returns the calculation mode used in the workbook.
The possible values are: Automatic, AutomaticExceptTables, Manual.
                        [Comments <IMicrosoftGraphWorkbookComment[]>]: Represents a collection of comments in a workbook.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Content <String>]: The content of the comment.
                          [ContentType <String>]: The content type of the comment.
                          [Replies <IMicrosoftGraphWorkbookCommentReply[]>]: The list of replies to the comment.
Read-only.
Nullable.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [Content <String>]: The content of the reply.
                            [ContentType <String>]: The content type for the reply.
                        [Functions <IMicrosoftGraphWorkbookFunctions>]: workbookFunctions
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Names <IMicrosoftGraphWorkbookNamedItem[]>]: Represents a collection of workbooks scoped named items (named ranges and constants).
Read-only.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Comment <String>]: The comment associated with this name.
                          [Name <String>]: The name of the object.
Read-only.
                          [Scope <String>]: Indicates whether the name is scoped to the workbook or to a specific worksheet.
Read-only.
                          [Type <String>]: The type of reference is associated with the name.
The possible values are: String, Integer, Double, Boolean, Range.
Read-only.
                          [Value <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                          [Visible <Boolean?>]: Indicates whether the object is visible.
                          [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Id <String>]: The unique identifier for an entity.
Read-only.
                            [Charts <IMicrosoftGraphWorkbookChart[]>]: The list of charts that are part of the worksheet.
Read-only.
                              [Id <String>]: The unique identifier for an entity.
Read-only.
                              [Axes <IMicrosoftGraphWorkbookChartAxes>]: workbookChartAxes
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [CategoryAxis <IMicrosoftGraphWorkbookChartAxis>]: workbookChartAxis
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Format <IMicrosoftGraphWorkbookChartAxisFormat>]: workbookChartAxisFormat
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Bold <Boolean?>]: Indicates whether the fond is bold.
                                      [Color <String>]: The HTML color code representation of the text color.
For example #FF0000 represents Red.
                                      [Italic <Boolean?>]: Indicates whether the fond is italic.
                                      [Name <String>]: The font name.
For example 'Calibri'.
                                      [Size <Double?>]: The size of the font.
For example,  11.
                                      [Underline <String>]: The type of underlining applied to the font.
The possible values are: None, Single.
                                    [Line <IMicrosoftGraphWorkbookChartLineFormat>]: workbookChartLineFormat
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Color <String>]: The HTML color code that represents the color of lines in the chart.
                                  [MajorGridlines <IMicrosoftGraphWorkbookChartGridlines>]: workbookChartGridlines
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Format <IMicrosoftGraphWorkbookChartGridlinesFormat>]: workbookChartGridlinesFormat
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Line <IMicrosoftGraphWorkbookChartLineFormat>]: workbookChartLineFormat
                                    [Visible <Boolean?>]: Indicates whether the axis gridlines are visible.
                                  [MajorUnit <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                  [Maximum <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                  [Minimum <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                  [MinorGridlines <IMicrosoftGraphWorkbookChartGridlines>]: workbookChartGridlines
                                  [MinorUnit <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                  [Title <IMicrosoftGraphWorkbookChartAxisTitle>]: workbookChartAxisTitle
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Format <IMicrosoftGraphWorkbookChartAxisTitleFormat>]: workbookChartAxisTitleFormat
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Id <String>]: The unique identifier for an entity.
Read-only.
                                      [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                    [Text <String>]: Represents the axis title.
                                    [Visible <Boolean?>]: A Boolean that specifies the visibility of an axis title.
                                [SeriesAxis <IMicrosoftGraphWorkbookChartAxis>]: workbookChartAxis
                                [ValueAxis <IMicrosoftGraphWorkbookChartAxis>]: workbookChartAxis
                              [DataLabels <IMicrosoftGraphWorkbookChartDataLabels>]: workbookChartDataLabels
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Format <IMicrosoftGraphWorkbookChartDataLabelFormat>]: workbookChartDataLabelFormat
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                [Position <String>]: DataLabelPosition value that represents the position of the data label.
The possible values are: None, Center, InsideEnd, InsideBase, OutsideEnd, Left, Right, Top, Bottom, BestFit, Callout.
                                [Separator <String>]: String that represents the separator used for the data labels on a chart.
                                [ShowBubbleSize <Boolean?>]: Boolean value that represents whether the data label bubble size is visible.
                                [ShowCategoryName <Boolean?>]: Boolean value that represents whether the data label category name is visible.
                                [ShowLegendKey <Boolean?>]: Boolean value that represents whether the data label legend key is visible.
                                [ShowPercentage <Boolean?>]: Boolean value that represents whether the data label percentage is visible.
                                [ShowSeriesName <Boolean?>]: Boolean value that represents whether the data label series name is visible.
                                [ShowValue <Boolean?>]: Boolean value that represents whether the data label value is visible.
                              [Format <IMicrosoftGraphWorkbookChartAreaFormat>]: workbookChartAreaFormat
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                              [Height <Double?>]: Represents the height, in points, of the chart object.
                              [Left <Double?>]: The distance, in points, from the left side of the chart to the worksheet origin.
                              [Legend <IMicrosoftGraphWorkbookChartLegend>]: workbookChartLegend
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Format <IMicrosoftGraphWorkbookChartLegendFormat>]: workbookChartLegendFormat
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                  [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                [Overlay <Boolean?>]: Indicates whether the chart legend should overlap with the main body of the chart.
                                [Position <String>]: Represents the position of the legend on the chart.
The possible values are: Top, Bottom, Left, Right, Corner, Custom.
                                [Visible <Boolean?>]: Indicates whether the chart legend is visible.
                              [Name <String>]: Represents the name of a chart object.
                              [Series <IMicrosoftGraphWorkbookChartSeries[]>]: Represents either a single series or collection of series in the chart.
Read-only.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Format <IMicrosoftGraphWorkbookChartSeriesFormat>]: workbookChartSeriesFormat
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                  [Line <IMicrosoftGraphWorkbookChartLineFormat>]: workbookChartLineFormat
                                [Name <String>]: The name of a series in a chart.
                                [Points <IMicrosoftGraphWorkbookChartPoint[]>]: A collection of all points in the series.
Read-only.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Format <IMicrosoftGraphWorkbookChartPointFormat>]: workbookChartPointFormat
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Id <String>]: The unique identifier for an entity.
Read-only.
                                    [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                  [Value <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                              [Title <IMicrosoftGraphWorkbookChartTitle>]: workbookChartTitle
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Format <IMicrosoftGraphWorkbookChartTitleFormat>]: workbookChartTitleFormat
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Fill <IMicrosoftGraphWorkbookChartFill>]: workbookChartFill
                                  [Font <IMicrosoftGraphWorkbookChartFont>]: workbookChartFont
                                [Overlay <Boolean?>]: Indicates whether the chart title will overlay the chart or not.
                                [Text <String>]: The title text of the chart.
                                [Visible <Boolean?>]: Indicates whether the chart title is visible.
                              [Top <Double?>]: Represents the distance, in points, from the top edge of the object to the top of row 1 (on a worksheet) or the top of the chart area (on a chart).
                              [Width <Double?>]: Represents the width, in points, of the chart object.
                              [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                            [Name <String>]: The display name of the worksheet.
                            [Names <IMicrosoftGraphWorkbookNamedItem[]>]: The list of names that are associated with the worksheet.
Read-only.
                            [PivotTables <IMicrosoftGraphWorkbookPivotTable[]>]: The list of piot tables that are part of the worksheet.
                              [Id <String>]: The unique identifier for an entity.
Read-only.
                              [Name <String>]: The name of the pivot table.
                              [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                            [Position <Int32?>]: The zero-based position of the worksheet within the workbook.
                            [Protection <IMicrosoftGraphWorkbookWorksheetProtection>]: workbookWorksheetProtection
                              [(Any) <Object>]: This indicates any property can be added to this object.
                              [Id <String>]: The unique identifier for an entity.
Read-only.
                              [Options <IMicrosoftGraphWorkbookWorksheetProtectionOptions>]: workbookWorksheetProtectionOptions
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [AllowAutoFilter <Boolean?>]: Indicates whether the worksheet protection option to allow the use of the autofilter feature is enabled.
                                [AllowDeleteColumns <Boolean?>]: Indicates whether the worksheet protection option to allow deleting columns is enabled.
                                [AllowDeleteRows <Boolean?>]: Indicates whether the worksheet protection option to allow deleting rows is enabled.
                                [AllowFormatCells <Boolean?>]: Indicates whether the worksheet protection option to allow formatting cells is enabled.
                                [AllowFormatColumns <Boolean?>]: Indicates whether the worksheet protection option to allow formatting columns is enabled.
                                [AllowFormatRows <Boolean?>]: Indicates whether the worksheet protection option to allow formatting rows is enabled.
                                [AllowInsertColumns <Boolean?>]: Indicates whether the worksheet protection option to allow inserting columns is enabled.
                                [AllowInsertHyperlinks <Boolean?>]: Indicates whether the worksheet protection option to allow inserting hyperlinks is enabled.
                                [AllowInsertRows <Boolean?>]: Indicates whether the worksheet protection option to allow inserting rows is enabled.
                                [AllowPivotTables <Boolean?>]: Indicates whether the worksheet protection option to allow the use of the pivot table feature is enabled.
                                [AllowSort <Boolean?>]: Indicates whether the worksheet protection option to allow the use of the sort feature is enabled.
                              [Protected <Boolean?>]: Indicates whether the worksheet is protected.
 Read-only.
                            [Tables <IMicrosoftGraphWorkbookTable[]>]: The list of tables that are part of the worksheet.
Read-only.
                              [Id <String>]: The unique identifier for an entity.
Read-only.
                              [Columns <IMicrosoftGraphWorkbookTableColumn[]>]: The list of all the columns in the table.
Read-only.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Filter <IMicrosoftGraphWorkbookFilter>]: workbookFilter
                                  [(Any) <Object>]: This indicates any property can be added to this object.
                                  [Id <String>]: The unique identifier for an entity.
Read-only.
                                  [Criteria <IMicrosoftGraphWorkbookFilterCriteria>]: workbookFilterCriteria
                                    [(Any) <Object>]: This indicates any property can be added to this object.
                                    [Color <String>]: The color applied to the cell.
                                    [Criterion1 <String>]: A custom criterion.
                                    [Criterion2 <String>]: A custom criterion.
                                    [DynamicCriteria <String>]: A dynamic formula specified in a custom filter.
                                    [FilterOn <String>]: Indicates whether a filter is applied to a column.
                                    [Icon <IMicrosoftGraphWorkbookIcon>]: workbookIcon
                                      [(Any) <Object>]: This indicates any property can be added to this object.
                                      [Index <Int32?>]: The index of the icon in the given set.
                                      [Set <String>]: The set that the icon is part of.
The possible values are: Invalid, ThreeArrows, ThreeArrowsGray, ThreeFlags, ThreeTrafficLights1, ThreeTrafficLights2, ThreeSigns, ThreeSymbols, ThreeSymbols2, FourArrows, FourArrowsGray, FourRedToBlack, FourRating, FourTrafficLights, FiveArrows, FiveArrowsGray, FiveRating, FiveQuarters, ThreeStars, ThreeTriangles, FiveBoxes.
                                    [Operator <String>]: An operator in a cell; for example, =, >, <, <=, or <>.
                                    [Values <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                                [Index <Int32?>]: The index of the column within the columns collection of the table.
Zero-indexed.
Read-only.
                                [Name <String>]: The name of the table column.
                                [Values <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                              [HighlightFirstColumn <Boolean?>]: Indicates whether the first column contains special formatting.
                              [HighlightLastColumn <Boolean?>]: Indicates whether the last column contains special formatting.
                              [LegacyId <String>]: A legacy identifier used in older Excel clients.
The value of the identifier remains the same even when the table is renamed.
This property should be interpreted as an opaque string value and shouldn't be parsed to any other type.
Read-only.
                              [Name <String>]: The name of the table.
                              [Rows <IMicrosoftGraphWorkbookTableRow[]>]: The list of all the rows in the table.
Read-only.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Index <Int32?>]: The index of the row within the rows collection of the table.
Zero-based.
Read-only.
                                [Values <IMicrosoftGraphJson>]: Standard way to represent a Json blob on Graph.
                              [ShowBandedColumns <Boolean?>]: Indicates whether the columns show banded formatting in which odd columns are highlighted differently from even ones to make reading the table easier.
                              [ShowBandedRows <Boolean?>]: Indicates whether the rows show banded formatting in which odd rows are highlighted differently from even ones to make reading the table easier.
                              [ShowFilterButton <Boolean?>]: Indicates whether the filter buttons are visible at the top of each column header.
Setting this is only allowed if the table contains a header row.
                              [ShowHeaders <Boolean?>]: Indicates whether the header row is visible or not.
This value can be set to show or remove the header row.
                              [ShowTotals <Boolean?>]: Indicates whether the total row is visible or not.
This value can be set to show or remove the total row.
                              [Sort <IMicrosoftGraphWorkbookTableSort>]: workbookTableSort
                                [(Any) <Object>]: This indicates any property can be added to this object.
                                [Id <String>]: The unique identifier for an entity.
Read-only.
                                [Fields <IMicrosoftGraphWorkbookSortField[]>]: The list of the current conditions last used to sort the table.
Read-only.
                                  [Ascending <Boolean?>]: Represents whether the sorting is done in an ascending fashion.
                                  [Color <String>]: Represents the color that is the target of the condition if the sorting is on font or cell color.
                                  [DataOption <String>]: Represents additional sorting options for this field.
The possible values are: Normal, TextAsNumber.
                                  [Icon <IMicrosoftGraphWorkbookIcon>]: workbookIcon
                                  [Key <Int32?>]: Represents the column (or row, depending on the sort orientation) that the condition is on.
Represented as an offset from the first column (or row).
                                  [SortOn <String>]: Represents the type of sorting of this condition.
The possible values are: Value, CellColor, FontColor, Icon.
                                [MatchCase <Boolean?>]: Indicates whether the casing impacted the last sort of the table.
Read-only.
                                [Method <String>]: The Chinese character ordering method last used to sort the table.
The possible values are: PinYin, StrokeCount.
Read-only.
                              [Style <String>]: A constant value that represents the Table style.
The possible values are: TableStyleLight1 through TableStyleLight21, TableStyleMedium1 through TableStyleMedium28, TableStyleStyleDark1 through TableStyleStyleDark11.
A custom user-defined style present in the workbook can also be specified.
                              [Worksheet <IMicrosoftGraphWorkbookWorksheet>]: workbookWorksheet
                            [Visibility <String>]: The visibility of the worksheet.
The possible values are: Visible, Hidden, VeryHidden.
                        [Operations <IMicrosoftGraphWorkbookOperation[]>]: The status of workbook operations.
Getting an operation collection is not supported, but you can get the status of a long-running operation if the Location header is returned in the response.
Read-only.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [Error <IMicrosoftGraphWorkbookOperationError>]: workbookOperationError
                            [(Any) <Object>]: This indicates any property can be added to this object.
                            [Code <String>]: The error code.
                            [InnerError <IMicrosoftGraphWorkbookOperationError>]: workbookOperationError
                            [Message <String>]: The error message.
                          [ResourceLocation <String>]: The resource URI for the result.
                          [Status <String>]: workbookOperationStatus
                        [Tables <IMicrosoftGraphWorkbookTable[]>]: Represents a collection of tables associated with the workbook.
Read-only.
                        [Worksheets <IMicrosoftGraphWorkbookWorksheet[]>]: Represents a collection of worksheets associated with the workbook.
Read-only.
                  [Create <IMicrosoftGraphItemActionStat>]: itemActionStat
                  [Delete <IMicrosoftGraphItemActionStat>]: itemActionStat
                  [Edit <IMicrosoftGraphItemActionStat>]: itemActionStat
                  [EndDateTime <DateTime?>]: When the interval ends.
Read-only.
                  [IncompleteData <IMicrosoftGraphIncompleteData>]: incompleteData
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [MissingDataBeforeDateTime <DateTime?>]: The service does not have source data before the specified time.
                    [WasThrottled <Boolean?>]: Some data was not recorded due to excessive activity.
                  [IsTrending <Boolean?>]: Indicates whether the item is 'trending.' Read-only.
                  [Move <IMicrosoftGraphItemActionStat>]: itemActionStat
                  [StartDateTime <DateTime?>]: When the interval starts.
Read-only.
                [ItemActivityStats <IMicrosoftGraphItemActivityStat[]>]: 
                [LastSevenDays <IMicrosoftGraphItemActivityStat>]: itemActivityStat
              [Columns <IMicrosoftGraphColumnDefinition[]>]: The collection of column definitions reusable across lists under this site.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Boolean <IMicrosoftGraphBooleanColumn>]: booleanColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                [Calculated <IMicrosoftGraphCalculatedColumn>]: calculatedColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Format <String>]: For dateTime output types, the format of the value.
The possible values are: dateOnly or dateTime.
                  [Formula <String>]: The formula used to compute the value for this column.
                  [OutputType <String>]: The output type used to format values in this column.
The possible values are: boolean, currency, dateTime, number, or text.
                [Choice <IMicrosoftGraphChoiceColumn>]: choiceColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowTextEntry <Boolean?>]: If true, allows custom values that aren't in the configured choices.
                  [Choices <String[]>]: The list of values available for this column.
                  [DisplayAs <String>]: How the choices are to be presented in the UX.
Must be one of checkBoxes, dropDownMenu, or radioButtons
                [ColumnGroup <String>]: For site columns, the name of the group this column belongs to.
Helps organize related columns.
                [ContentApprovalStatus <IMicrosoftGraphContentApprovalStatusColumn>]: contentApprovalStatusColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                [Currency <IMicrosoftGraphCurrencyColumn>]: currencyColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Locale <String>]: Specifies the locale from which to infer the currency symbol.
                [DateTime <IMicrosoftGraphDateTimeColumn>]: dateTimeColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DisplayAs <String>]: How the value should be presented in the UX.
Must be one of default, friendly, or standard.
See below for more details.
If unspecified, treated as default.
                  [Format <String>]: Indicates whether the value should be presented as a date only or a date and time.
Must be one of dateOnly or dateTime
                [DefaultValue <IMicrosoftGraphDefaultColumnValue>]: defaultColumnValue
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Formula <String>]: The formula used to compute the default value for the column.
                  [Value <String>]: The direct value to use as the default value for the column.
                [Description <String>]: The user-facing description of the column.
                [DisplayName <String>]: The user-facing name of the column.
                [EnforceUniqueValues <Boolean?>]: If true, no two list items may have the same value for this column.
                [Geolocation <IMicrosoftGraphGeolocationColumn>]: geolocationColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                [Hidden <Boolean?>]: Specifies whether the column is displayed in the user interface.
                [HyperlinkOrPicture <IMicrosoftGraphHyperlinkOrPictureColumn>]: hyperlinkOrPictureColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [IsPicture <Boolean?>]: Specifies whether the display format used for URL columns is an image or a hyperlink.
                [Indexed <Boolean?>]: Specifies whether the column values can be used for sorting and searching.
                [IsDeletable <Boolean?>]: Indicates whether this column can be deleted.
                [IsReorderable <Boolean?>]: Indicates whether values in the column can be reordered.
Read-only.
                [IsSealed <Boolean?>]: Specifies whether the column can be changed.
                [Lookup <IMicrosoftGraphLookupColumn>]: lookupColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowMultipleValues <Boolean?>]: Indicates whether multiple values can be selected from the source.
                  [AllowUnlimitedLength <Boolean?>]: Indicates whether values in the column should be able to exceed the standard limit of 255 characters.
                  [ColumnName <String>]: The name of the lookup source column.
                  [ListId <String>]: The unique identifier of the lookup source list.
                  [PrimaryLookupColumnId <String>]: If specified, this column is a secondary lookup, pulling an additional field from the list item looked up by the primary lookup.
Use the list item looked up by the primary as the source for the column named here.
                [Name <String>]: The API-facing name of the column as it appears in the fields on a listItem.
For the user-facing name, see displayName.
                [Number <IMicrosoftGraphNumberColumn>]: numberColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DecimalPlaces <String>]: How many decimal places to display.
See below for information about the possible values.
                  [DisplayAs <String>]: How the value should be presented in the UX.
Must be one of number or percentage.
If unspecified, treated as number.
                  [Maximum <Double?>]: The maximum permitted value.
                  [Minimum <Double?>]: The minimum permitted value.
                [PersonOrGroup <IMicrosoftGraphPersonOrGroupColumn>]: personOrGroupColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowMultipleSelection <Boolean?>]: Indicates whether multiple values can be selected from the source.
                  [ChooseFromType <String>]: Whether to allow selection of people only, or people and groups.
Must be one of peopleAndGroups or peopleOnly.
                  [DisplayAs <String>]: How to display the information about the person or group chosen.
See below.
                [PropagateChanges <Boolean?>]: If 'true', changes to this column will be propagated to lists that implement the column.
                [ReadOnly <Boolean?>]: Specifies whether the column values can be modified.
                [Required <Boolean?>]: Specifies whether the column value isn't optional.
                [SourceColumn <IMicrosoftGraphColumnDefinition>]: columnDefinition
                [SourceContentType <IMicrosoftGraphContentTypeInfo>]: contentTypeInfo
                [Term <IMicrosoftGraphTermColumn>]: termColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowMultipleValues <Boolean?>]: Specifies whether the column allows more than one value.
                  [ParentTerm <IMicrosoftGraphTermStoreTerm>]: term
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Children <IMicrosoftGraphTermStoreTerm[]>]: Children of current term.
                    [CreatedDateTime <DateTime?>]: Date and time of term creation.
Read-only.
                    [Descriptions <IMicrosoftGraphTermStoreLocalizedDescription[]>]: Description about term that is dependent on the languageTag.
                      [Description <String>]: The description in the localized language.
                      [LanguageTag <String>]: The language tag for the label.
                    [Labels <IMicrosoftGraphTermStoreLocalizedLabel[]>]: Label metadata for a term.
                      [IsDefault <Boolean?>]: Indicates whether the label is the default label.
                      [LanguageTag <String>]: The language tag for the label.
                      [Name <String>]: The name of the label.
                    [LastModifiedDateTime <DateTime?>]: Last date and time of term modification.
Read-only.
                    [Properties <IMicrosoftGraphKeyValue[]>]: Collection of properties on the term.
                      [Key <String>]: Key for the key-value pair.
                      [Value <String>]: Value for the key-value pair.
                    [Relations <IMicrosoftGraphTermStoreRelation[]>]: To indicate which terms are related to the current term as either pinned or reused.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [FromTerm <IMicrosoftGraphTermStoreTerm>]: term
                      [Relationship <String>]: relationType
                      [Set <IMicrosoftGraphTermStoreSet>]: set
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Children <IMicrosoftGraphTermStoreTerm[]>]: Children terms of set in term [store].
                        [CreatedDateTime <DateTime?>]: Date and time of set creation.
Read-only.
                        [Description <String>]: Description that gives details on the term usage.
                        [LocalizedNames <IMicrosoftGraphTermStoreLocalizedName[]>]: Name of the set for each languageTag.
                          [LanguageTag <String>]: The language tag for the label.
                          [Name <String>]: The name in the localized language.
                        [ParentGroup <IMicrosoftGraphTermStoreGroup>]: group
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [Id <String>]: The unique identifier for an entity.
Read-only.
                          [CreatedDateTime <DateTime?>]: Date and time of the group creation.
Read-only.
                          [Description <String>]: Description that gives details on the term usage.
                          [DisplayName <String>]: Name of the group.
                          [ParentSiteId <String>]: ID of the parent site of this group.
                          [Scope <String>]: termGroupScope
                          [Sets <IMicrosoftGraphTermStoreSet[]>]: All sets under the group in a term [store].
                        [Properties <IMicrosoftGraphKeyValue[]>]: Custom properties for the set.
                        [Relations <IMicrosoftGraphTermStoreRelation[]>]: Indicates which terms have been pinned or reused directly under the set.
                        [Terms <IMicrosoftGraphTermStoreTerm[]>]: All the terms under the set.
                      [ToTerm <IMicrosoftGraphTermStoreTerm>]: term
                    [Set <IMicrosoftGraphTermStoreSet>]: set
                  [ShowFullyQualifiedName <Boolean?>]: Specifies whether to display the entire term path or only the term label.
                  [TermSet <IMicrosoftGraphTermStoreSet>]: set
                [Text <IMicrosoftGraphTextColumn>]: textColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowMultipleLines <Boolean?>]: Whether to allow multiple lines of text.
                  [AppendChangesToExistingText <Boolean?>]: Whether updates to this column should replace existing text, or append to it.
                  [LinesForEditing <Int32?>]: The size of the text box.
                  [MaxLength <Int32?>]: The maximum number of characters for the value.
                  [TextType <String>]: The type of text being stored.
Must be one of plain or richText
                [Thumbnail <IMicrosoftGraphThumbnailColumn>]: thumbnailColumn
                  [(Any) <Object>]: This indicates any property can be added to this object.
                [Type <String>]: columnTypes
                [Validation <IMicrosoftGraphColumnValidation>]: columnValidation
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [DefaultLanguage <String>]: Default BCP 47 language tag for the description.
                  [Descriptions <IMicrosoftGraphDisplayNameLocalization[]>]: Localized messages that explain what is needed for this column's value to be considered valid.
User will be prompted with this message if validation fails.
                    [DisplayName <String>]: If present, the value of this field contains the displayName string that has been set for the language present in the languageTag field.
                    [LanguageTag <String>]: Provides the language culture-code and friendly name of the language that the displayName field has been provided in.
                  [Formula <String>]: The formula to validate column value.
For examples, see Examples of common formulas in lists.
              [ContentTypes <IMicrosoftGraphContentType[]>]: The collection of content types defined for this site.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AssociatedHubsUrls <String[]>]: List of canonical URLs for hub sites with which this content type is associated to.
This will contain all hub sites where this content type is queued to be enforced or is already enforced.
Enforcing a content type means that the content type is applied to the lists in the enforced sites.
                [Base <IMicrosoftGraphContentType>]: contentType
                [BaseTypes <IMicrosoftGraphContentType[]>]: The collection of content types that are ancestors of this content type.
                [ColumnLinks <IMicrosoftGraphColumnLink[]>]: The collection of columns that are required by this content type.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Name <String>]: The name of the column  in this content type.
                [ColumnPositions <IMicrosoftGraphColumnDefinition[]>]: Column order information in a content type.
                [Columns <IMicrosoftGraphColumnDefinition[]>]: The collection of column definitions for this content type.
                [Description <String>]: The descriptive text for the item.
                [DocumentSet <IMicrosoftGraphDocumentSet>]: documentSet
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AllowedContentTypes <IMicrosoftGraphContentTypeInfo[]>]: Content types allowed in document set.
                  [DefaultContents <IMicrosoftGraphDocumentSetContent[]>]: Default contents of document set.
                    [ContentType <IMicrosoftGraphContentTypeInfo>]: contentTypeInfo
                    [FileName <String>]: Name of the file in resource folder that should be added as a default content or a template in the document set.
                    [FolderName <String>]: Folder name in which the file will be placed when a new document set is created in the library.
                  [PropagateWelcomePageChanges <Boolean?>]: Specifies whether to push welcome page changes to inherited content types.
                  [SharedColumns <IMicrosoftGraphColumnDefinition[]>]: 
                  [ShouldPrefixNameToFile <Boolean?>]: Indicates whether to add the name of the document set to each file name.
                  [WelcomePageColumns <IMicrosoftGraphColumnDefinition[]>]: 
                  [WelcomePageUrl <String>]: Welcome page absolute URL.
                [DocumentTemplate <IMicrosoftGraphDocumentSetContent>]: documentSetContent
                [Group <String>]: The name of the group this content type belongs to.
Helps organize related content types.
                [Hidden <Boolean?>]: Indicates whether the content type is hidden in the list's 'New' menu.
                [InheritedFrom <IMicrosoftGraphItemReference>]: itemReference
                [IsBuiltIn <Boolean?>]: Specifies if a content type is a built-in content type.
                [Name <String>]: The name of the content type.
                [Order <IMicrosoftGraphContentTypeOrder>]: contentTypeOrder
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Default <Boolean?>]: Indicates whether this is the default content type
                  [Position <Int32?>]: Specifies the position in which the content type appears in the selection UI.
                [ParentId <String>]: The unique identifier of the content type.
                [PropagateChanges <Boolean?>]: If true, any changes made to the content type are pushed to inherited content types and lists that implement the content type.
                [ReadOnly <Boolean?>]: If true, the content type can't be modified unless this value is first set to false.
                [Sealed <Boolean?>]: If true, the content type can't be modified by users or through push-down operations.
Only site collection administrators can seal or unseal content types.
              [DisplayName <String>]: The full title for the site.
Read-only.
              [Drive <IMicrosoftGraphDrive>]: drive
              [Drives <IMicrosoftGraphDrive[]>]: The collection of drives (document libraries) under this site.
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
              [ExternalColumns <IMicrosoftGraphColumnDefinition[]>]: 
              [IsPersonalSite <Boolean?>]: Identifies whether the site is personal or not.
Read-only.
              [Items <IMicrosoftGraphBaseItem[]>]: Used to address any item contained in this site.
This collection can't be enumerated.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [CreatedByUser <IMicrosoftGraphUser>]: user
                [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                [Description <String>]: Provides a user-visible description of the item.
Optional.
                [ETag <String>]: ETag for the item.
Read-only.
                [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [LastModifiedByUser <IMicrosoftGraphUser>]: user
                [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                [Name <String>]: The name of the item.
Read-write.
                [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
              [Lists <IMicrosoftGraphList[]>]: The collection of lists under this site.
                [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [CreatedByUser <IMicrosoftGraphUser>]: user
                [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                [Description <String>]: Provides a user-visible description of the item.
Optional.
                [ETag <String>]: ETag for the item.
Read-only.
                [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [LastModifiedByUser <IMicrosoftGraphUser>]: user
                [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                [Name <String>]: The name of the item.
Read-write.
                [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Columns <IMicrosoftGraphColumnDefinition[]>]: The collection of field definitions for this list.
                [ContentTypes <IMicrosoftGraphContentType[]>]: The collection of content types present in this list.
                [DisplayName <String>]: The displayable title of the list.
                [Drive <IMicrosoftGraphDrive>]: drive
                [Items <IMicrosoftGraphListItem[]>]: All items contained in the list.
                [List <IMicrosoftGraphListInfo>]: listInfo
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ContentTypesEnabled <Boolean?>]: If true, indicates that content types are enabled for this list.
                  [Hidden <Boolean?>]: If true, indicates that the list isn't normally visible in the SharePoint user experience.
                  [Template <String>]: An enumerated value that represents the base list template used in creating the list.
Possible values include documentLibrary, genericList, task, survey, announcements, contacts, and more.
                [Operations <IMicrosoftGraphRichLongRunningOperation[]>]: The collection of long-running operations on the list.
                  [CreatedDateTime <DateTime?>]: The start time of the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                  [LastActionDateTime <DateTime?>]: The time of the last action in the operation.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                  [ResourceLocation <String>]: URI of the resource that the operation is performed on.
                  [Status <String>]: longRunningOperationStatus
                  [StatusDetail <String>]: Details about the status of the operation.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Error <IMicrosoftGraphPublicError>]: publicError
                  [PercentageComplete <Int32?>]: A value between 0 and 100 that indicates the progress of the operation.
                  [ResourceId <String>]: The unique identifier for the result.
                  [Type <String>]: The type of the operation.
                [Permissions <IMicrosoftGraphPermission[]>]: The set of permissions for the item.
Read-only.
Nullable.
                [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
                [Subscriptions <IMicrosoftGraphSubscription[]>]: The set of subscriptions on the list.
                [System <IMicrosoftGraphSystemFacet>]: systemFacet
                  [(Any) <Object>]: This indicates any property can be added to this object.
              [Onenote <IMicrosoftGraphOnenote>]: onenote
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Notebooks <IMicrosoftGraphNotebook[]>]: The collection of OneNote notebooks that are owned by the user or group.
Read-only.
Nullable.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [DisplayName <String>]: The name of the notebook.
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedDateTime <DateTime?>]: The date and time when the notebook was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [IsDefault <Boolean?>]: Indicates whether this is the user's default notebook.
Read-only.
                  [IsShared <Boolean?>]: Indicates whether the notebook is shared.
If true, the contents of the notebook can be seen by people other than the owner.
Read-only.
                  [Links <IMicrosoftGraphNotebookLinks>]: notebookLinks
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [OneNoteClientUrl <IMicrosoftGraphExternalLink>]: externalLink
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Href <String>]: The URL of the link.
                    [OneNoteWebUrl <IMicrosoftGraphExternalLink>]: externalLink
                  [SectionGroups <IMicrosoftGraphSectionGroup[]>]: The section groups in the notebook.
Read-only.
Nullable.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [DisplayName <String>]: The name of the notebook.
                    [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [LastModifiedDateTime <DateTime?>]: The date and time when the notebook was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                    [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [ParentNotebook <IMicrosoftGraphNotebook>]: notebook
                    [ParentSectionGroup <IMicrosoftGraphSectionGroup>]: sectionGroup
                    [SectionGroups <IMicrosoftGraphSectionGroup[]>]: The section groups in the section.
Read-only.
Nullable.
                    [SectionGroupsUrl <String>]: The URL for the sectionGroups navigation property, which returns all the section groups in the section group.
Read-only.
                    [Sections <IMicrosoftGraphOnenoteSection[]>]: The sections in the section group.
Read-only.
Nullable.
                      [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [DisplayName <String>]: The name of the notebook.
                      [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                      [LastModifiedDateTime <DateTime?>]: The date and time when the notebook was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                      [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                      [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [IsDefault <Boolean?>]: Indicates whether this is the user's default section.
Read-only.
                      [Links <IMicrosoftGraphSectionLinks>]: sectionLinks
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [OneNoteClientUrl <IMicrosoftGraphExternalLink>]: externalLink
                        [OneNoteWebUrl <IMicrosoftGraphExternalLink>]: externalLink
                      [Pages <IMicrosoftGraphOnenotePage[]>]: The collection of pages in the section.
 Read-only.
Nullable.
                        [CreatedDateTime <DateTime?>]: The date and time when the page was created.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                        [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                        [Id <String>]: The unique identifier for an entity.
Read-only.
                        [Content <Byte[]>]: The page's HTML content.
                        [ContentUrl <String>]: The URL for the page's HTML content.
 Read-only.
                        [CreatedByAppId <String>]: The unique identifier of the application that created the page.
Read-only.
                        [LastModifiedDateTime <DateTime?>]: The date and time when the page was last modified.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                        [Level <Int32?>]: The indentation level of the page.
Read-only.
                        [Links <IMicrosoftGraphPageLinks>]: pageLinks
                          [(Any) <Object>]: This indicates any property can be added to this object.
                          [OneNoteClientUrl <IMicrosoftGraphExternalLink>]: externalLink
                          [OneNoteWebUrl <IMicrosoftGraphExternalLink>]: externalLink
                        [Order <Int32?>]: The order of the page within its parent section.
Read-only.
                        [ParentNotebook <IMicrosoftGraphNotebook>]: notebook
                        [ParentSection <IMicrosoftGraphOnenoteSection>]: onenoteSection
                        [Title <String>]: The title of the page.
                        [UserTags <String[]>]: 
                      [PagesUrl <String>]: The pages endpoint where you can get details for all the pages in the section.
Read-only.
                      [ParentNotebook <IMicrosoftGraphNotebook>]: notebook
                      [ParentSectionGroup <IMicrosoftGraphSectionGroup>]: sectionGroup
                    [SectionsUrl <String>]: The URL for the sections navigation property, which returns all the sections in the section group.
Read-only.
                  [SectionGroupsUrl <String>]: The URL for the sectionGroups navigation property, which returns all the section groups in the notebook.
Read-only.
                  [Sections <IMicrosoftGraphOnenoteSection[]>]: The sections in the notebook.
Read-only.
Nullable.
                  [SectionsUrl <String>]: The URL for the sections navigation property, which returns all the sections in the notebook.
Read-only.
                  [UserRole <String>]: onenoteUserRole
                [Operations <IMicrosoftGraphOnenoteOperation[]>]: The status of OneNote operations.
Getting an operations collection isn't supported, but you can get the status of long-running operations if the Operation-Location header is returned in the response.
Read-only.
Nullable.
                  [CreatedDateTime <DateTime?>]: The start time of the operation.
                  [LastActionDateTime <DateTime?>]: The time of the last action of the operation.
                  [Status <String>]: operationStatus
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Error <IMicrosoftGraphOnenoteOperationError>]: onenoteOperationError
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Code <String>]: The error code.
                    [Message <String>]: The error message.
                  [PercentComplete <String>]: The operation percent complete if the operation is still in running status.
                  [ResourceId <String>]: The resource id.
                  [ResourceLocation <String>]: The resource URI for the object.
For example, the resource URI for a copied page or section.
                [Pages <IMicrosoftGraphOnenotePage[]>]: The pages in all OneNote notebooks that are owned by the user or group.
 Read-only.
Nullable.
                [Resources <IMicrosoftGraphOnenoteResource[]>]: The image and other file resources in OneNote pages.
Getting a resources collection isn't supported, but you can get the binary content of a specific resource.
Read-only.
Nullable.
                  [Self <String>]: The endpoint where you can get details about the page.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Content <Byte[]>]: The content stream
                  [ContentUrl <String>]: The URL for downloading the content
                [SectionGroups <IMicrosoftGraphSectionGroup[]>]: The section groups in all OneNote notebooks that are owned by the user or group.
 Read-only.
Nullable.
                [Sections <IMicrosoftGraphOnenoteSection[]>]: The sections in all OneNote notebooks that are owned by the user or group.
 Read-only.
Nullable.
              [Operations <IMicrosoftGraphRichLongRunningOperation[]>]: The collection of long-running operations on the site.
              [Pages <IMicrosoftGraphBaseSitePage[]>]: The collection of pages in the baseSitePages list in this site.
                [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [CreatedByUser <IMicrosoftGraphUser>]: user
                [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
                [Description <String>]: Provides a user-visible description of the item.
Optional.
                [ETag <String>]: ETag for the item.
Read-only.
                [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [LastModifiedByUser <IMicrosoftGraphUser>]: user
                [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
                [Name <String>]: The name of the item.
Read-write.
                [ParentReference <IMicrosoftGraphItemReference>]: itemReference
                [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [PageLayout <String>]: pageLayoutType
                [PublishingState <IMicrosoftGraphPublicationFacet>]: publicationFacet
                [Title <String>]: Title of the sitePage.
              [Permissions <IMicrosoftGraphPermission[]>]: The permissions associated with the site.
Nullable.
              [Root <IMicrosoftGraphRoot>]: root
              [SharepointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
              [SiteCollection <IMicrosoftGraphSiteCollection>]: siteCollection
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ArchivalDetails <IMicrosoftGraphSiteArchivalDetails>]: siteArchivalDetails
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ArchiveStatus <String>]: siteArchiveStatus
                [DataLocationCode <String>]: The geographic region code for where this site collection resides.
Only present for multi-geo tenants.
Read-only.
                [Hostname <String>]: The hostname for the site collection.
Read-only.
                [Root <IMicrosoftGraphRoot>]: root
              [Sites <IMicrosoftGraphSite[]>]: The collection of the sub-sites under this site.
              [TermStore <IMicrosoftGraphTermStore>]: store
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DefaultLanguageTag <String>]: Default language of the term store.
                [Groups <IMicrosoftGraphTermStoreGroup[]>]: Collection of all groups available in the term store.
                [LanguageTags <String[]>]: List of languages for the term store.
                [Sets <IMicrosoftGraphTermStoreSet[]>]: Collection of all sets available in the term store.
This relationship can only be used to load a specific term set.
              [TermStores <IMicrosoftGraphTermStore[]>]: The collection of termStores under this site.
            [GivenName <String>]: The given name (first name) of the user.
Maximum length is 64 characters.
Returned by default.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
            [HireDate <DateTime?>]: The hire date of the user.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014, is 2014-01-01T00:00:00Z.
Requires $select to retrieve.
 Note: This property is specific to SharePoint in Microsoft 365.
We recommend using the native employeeHireDate property to set and update hire date values using Microsoft Graph APIs.
            [Identities <IMicrosoftGraphObjectIdentity[]>]: Represents the identities that can be used to sign in to this user account.
Microsoft (also known as a local account), organizations, or social identity providers such as Facebook, Google, and Microsoft can provide identity and tie it to a user account.
It might contain multiple items with the same signInType value.
Requires $select to retrieve.
 Supports $filter (eq) with limitations.
              [Issuer <String>]: Specifies the issuer of the identity, for example facebook.com.
512 character limit.
For local accounts (where signInType isn't federated), this property is the local default domain name for the tenant, for example contoso.com.
 For guests from other Microsoft Entra organizations, this is the domain of the federated organization, for example contoso.com.
For more information about filtering behavior for this property, see Filtering on the identities property of a user.
              [IssuerAssignedId <String>]: Specifies the unique identifier assigned to the user by the issuer.
64 character limit.
The combination of issuer and issuerAssignedId must be unique within the organization.
Represents the sign-in name for the user, when signInType is set to emailAddress or userName (also known as local accounts).When signInType is set to: emailAddress (or a custom string that starts with emailAddress like emailAddress1), issuerAssignedId must be a valid email addressuserName, issuerAssignedId must begin with an alphabetical character or number, and can only contain alphanumeric characters and the following symbols: - or _  For more information about filtering behavior for this property, see Filtering on the identities property of a user.
              [SignInType <String>]: Specifies the user sign-in types in your directory, such as emailAddress, userName, federated, or userPrincipalName.
federated represents a unique identifier for a user from an issuer that can be in any format chosen by the issuer.
Setting or updating a userPrincipalName identity updates the value of the userPrincipalName property on the user object.
The validations performed on the userPrincipalName property on the user object, for example, verified domains and acceptable characters, are performed when setting or updating a userPrincipalName identity.
Extra validation is enforced on issuerAssignedId when the sign-in type is set to emailAddress or userName.
This property can also be set to any custom string.
 For more information about filtering behavior for this property, see Filtering on the identities property of a user.
            [IdentityParentId <String>]: 
            [ImAddresses <String[]>]: The instant message voice-over IP (VOIP) session initiation protocol (SIP) addresses for the user.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le, startsWith).
            [InferenceClassification <IMicrosoftGraphInferenceClassification>]: inferenceClassification
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Overrides <IMicrosoftGraphInferenceClassificationOverride[]>]: A set of overrides for a user to always classify messages from specific senders in certain ways: focused, or other.
Read-only.
Nullable.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [ClassifyAs <String>]: inferenceClassificationType
                [SenderEmailAddress <IMicrosoftGraphEmailAddress>]: emailAddress
            [Insights <IMicrosoftGraphItemInsights>]: itemInsights
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Shared <IMicrosoftGraphSharedInsight[]>]: Calculated relationship that identifies documents shared with or by the user.
This includes URLs, file attachments, and reference attachments to OneDrive for work or school and SharePoint files found in Outlook messages and meetings.
This also includes URLs and reference attachments to Teams conversations.
Ordered by recency of share.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [LastShared <IMicrosoftGraphSharingDetail>]: sharingDetail
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [SharedBy <IMicrosoftGraphInsightIdentity>]: insightIdentity
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Address <String>]: The email address of the user who shared the item.
                    [DisplayName <String>]: The display name of the user who shared the item.
                    [Id <String>]: The ID of the user who shared the item.
                  [SharedDateTime <DateTime?>]: The date and time the file was last shared.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [SharingReference <IMicrosoftGraphResourceReference>]: resourceReference
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Id <String>]: The item's unique identifier.
                    [Type <String>]: A string value that can be used to classify the item, such as 'microsoft.graph.driveItem'
                    [WebUrl <String>]: A URL leading to the referenced item.
                  [SharingSubject <String>]: The subject with which the document was shared.
                  [SharingType <String>]: Determines the way the document was shared.
Can be by a 1Link1, 1Attachment1, 1Group1, 1Site1.
                [LastSharedMethod <IMicrosoftGraphEntity>]: entity
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                [Resource <IMicrosoftGraphEntity>]: entity
                [ResourceReference <IMicrosoftGraphResourceReference>]: resourceReference
                [ResourceVisualization <IMicrosoftGraphResourceVisualization>]: resourceVisualization
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ContainerDisplayName <String>]: A string describing where the item is stored.
For example, the name of a SharePoint site or the user name identifying the owner of the OneDrive storing the item.
                  [ContainerType <String>]: Can be used for filtering by the type of container in which the file is stored.
Such as Site or OneDriveBusiness.
                  [ContainerWebUrl <String>]: A path leading to the folder in which the item is stored.
                  [MediaType <String>]: The item's media type.
Can be used for filtering for a specific type of file based on supported IANA Media Mime Types.
Not all Media Mime Types are supported.
                  [PreviewImageUrl <String>]: A URL leading to the preview image for the item.
                  [PreviewText <String>]: A preview text for the item.
                  [Title <String>]: The item's title text.
                  [Type <String>]: The item's media type.
Can be used for filtering for a specific file based on a specific type.
See the section Type property values for supported types.
                [SharingHistory <IMicrosoftGraphSharingDetail[]>]: 
              [Trending <IMicrosoftGraphTrending[]>]: Calculated relationship that identifies documents trending around a user.
Trending documents are calculated based on activity of the user's closest network of people and include files stored in OneDrive for work or school and SharePoint.
Trending insights help the user to discover potentially useful content that the user has access to, but has never viewed before.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [Resource <IMicrosoftGraphEntity>]: entity
                [ResourceReference <IMicrosoftGraphResourceReference>]: resourceReference
                [ResourceVisualization <IMicrosoftGraphResourceVisualization>]: resourceVisualization
                [Weight <Double?>]: Value indicating how much the document is currently trending.
The larger the number, the more the document is currently trending around the user (the more relevant it is).
Returned documents are sorted by this value.
              [Used <IMicrosoftGraphUsedInsight[]>]: Calculated relationship that identifies the latest documents viewed or modified by a user, including OneDrive for work or school and SharePoint documents, ranked by recency of use.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [LastUsed <IMicrosoftGraphUsageDetails>]: usageDetails
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [LastAccessedDateTime <DateTime?>]: The date and time the resource was last accessed by the user.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                  [LastModifiedDateTime <DateTime?>]: The date and time the resource was last modified by the user.
The timestamp represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
                [Resource <IMicrosoftGraphEntity>]: entity
                [ResourceReference <IMicrosoftGraphResourceReference>]: resourceReference
                [ResourceVisualization <IMicrosoftGraphResourceVisualization>]: resourceVisualization
              [Id <String>]: The unique identifier for an entity.
Read-only.
            [Interests <String[]>]: A list for the user to describe their interests.
Requires $select to retrieve.
            [IsManagementRestricted <Boolean?>]: true if the user is a member of a restricted management administrative unit.
If not set, the default value is null and the default behavior is false.
Read-only.
 To manage a user who is a member of a restricted management administrative unit, the administrator or calling app must be assigned a Microsoft Entra role at the scope of the restricted management administrative unit.
Requires $select to retrieve.
            [IsResourceAccount <Boolean?>]: Don't use – reserved for future use.
            [JobTitle <String>]: The user's job title.
Maximum length is 128 characters.
Returned by default.
Supports $filter (eq, ne, not , ge, le, in, startsWith, and eq on null values).
            [JoinedTeams <IMicrosoftGraphTeam[]>]: 
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AllChannels <IMicrosoftGraphChannel[]>]: List of channels either hosted in or shared with the team (incoming channels).
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AllMembers <IMicrosoftGraphConversationMember[]>]: A collection of membership records associated with the channel, including both direct and indirect members of shared channels.
                [CreatedDateTime <DateTime?>]: Read-only.
Timestamp at which the channel was created.
                [Description <String>]: Optional textual description for the channel.
                [DisplayName <String>]: Channel name as it will appear to the user in Microsoft Teams.
The maximum length is 50 characters.
                [Email <String>]: The email address for sending messages to the channel.
Read-only.
                [EnabledApps <IMicrosoftGraphTeamsApp[]>]: A collection of enabled apps in the channel.
                [FilesFolder <IMicrosoftGraphDriveItem>]: driveItem
                [IsArchived <Boolean?>]: Indicates whether the channel is archived.
Read-only.
                [IsFavoriteByDefault <Boolean?>]: Indicates whether the channel should be marked as recommended for all members of the team to show in their channel list.
Note: All recommended channels automatically show in the channels list for education and frontline worker users.
The property can only be set programmatically via the Create team method.
The default value is false.
                [LayoutType <String>]: channelLayoutType
                [Members <IMicrosoftGraphConversationMember[]>]: A collection of membership records associated with the channel.
                [MembershipType <String>]: channelMembershipType
                [Messages <IMicrosoftGraphChatMessage[]>]: A collection of all the messages in the channel.
A navigation property.
Nullable.
                [MigrationMode <String>]: migrationMode
                [OriginalCreatedDateTime <DateTime?>]: Timestamp of the original creation time for the channel.
The value is null if the channel never entered migration mode.
                [SharedWithTeams <IMicrosoftGraphSharedWithChannelTeamInfo[]>]: A collection of teams with which a channel is shared.
                  [DisplayName <String>]: The name of the team.
                  [Team <IMicrosoftGraphTeam>]: team
                  [TenantId <String>]: The ID of the Microsoft Entra tenant.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AllowedMembers <IMicrosoftGraphConversationMember[]>]: A collection of team members who have access to the shared channel.
                  [IsHostTeam <Boolean?>]: Indicates whether the team is the host of the channel.
                [Summary <IMicrosoftGraphChannelSummary>]: channelSummary
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [GuestsCount <Int32?>]: Count of guests in a channel.
                  [HasMembersFromOtherTenants <Boolean?>]: Indicates whether external members are included on the channel.
                  [MembersCount <Int32?>]: Count of members in a channel.
                  [OwnersCount <Int32?>]: Count of owners in a channel.
                [Tabs <IMicrosoftGraphTeamsTab[]>]: A collection of all the tabs in the channel.
A navigation property.
                [TenantId <String>]: The ID of the Microsoft Entra tenant.
                [WebUrl <String>]: A hyperlink that will go to the channel in Microsoft Teams.
This is the URL that you get when you right-click a channel in Microsoft Teams and select Get link to channel.
This URL should be treated as an opaque blob, and not parsed.
Read-only.
              [Channels <IMicrosoftGraphChannel[]>]: The collection of channels and messages associated with the team.
              [Classification <String>]: An optional label.
Typically describes the data or business sensitivity of the team.
Must match one of a preconfigured set in the tenant's directory.
              [CreatedDateTime <DateTime?>]: Timestamp at which the team was created.
              [Description <String>]: An optional description for the team.
Maximum length: 1,024 characters.
              [DisplayName <String>]: The name of the team.
              [FirstChannelName <String>]: The name of the first channel in the team.
This is an optional property, only used during team creation and isn't returned in methods to get and list teams.
              [FunSettings <IMicrosoftGraphTeamFunSettings>]: teamFunSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [AllowCustomMemes <Boolean?>]: If set to true, enables users to include custom memes.
                [AllowGiphy <Boolean?>]: If set to true, enables Giphy use.
                [AllowStickersAndMemes <Boolean?>]: If set to true, enables users to include stickers and memes.
                [GiphyContentRating <String>]: giphyRatingType
              [Group <IMicrosoftGraphGroup>]: group
              [GuestSettings <IMicrosoftGraphTeamGuestSettings>]: teamGuestSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [AllowCreateUpdateChannels <Boolean?>]: If set to true, guests can add and update channels.
                [AllowDeleteChannels <Boolean?>]: If set to true, guests can delete channels.
              [IncomingChannels <IMicrosoftGraphChannel[]>]: List of channels shared with the team.
              [InstalledApps <IMicrosoftGraphTeamsAppInstallation[]>]: The apps installed in this team.
              [InternalId <String>]: A unique ID for the team that was used in a few places such as the audit log/Office 365 Management Activity API.
              [IsArchived <Boolean?>]: Whether this team is in read-only mode.
              [MemberSettings <IMicrosoftGraphTeamMemberSettings>]: teamMemberSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [AllowAddRemoveApps <Boolean?>]: If set to true, members can add and remove apps.
                [AllowCreatePrivateChannels <Boolean?>]: If set to true, members can add and update private channels.
                [AllowCreateUpdateChannels <Boolean?>]: If set to true, members can add and update channels.
                [AllowCreateUpdateRemoveConnectors <Boolean?>]: If set to true, members can add, update, and remove connectors.
                [AllowCreateUpdateRemoveTabs <Boolean?>]: If set to true, members can add, update, and remove tabs.
                [AllowDeleteChannels <Boolean?>]: If set to true, members can delete channels.
              [Members <IMicrosoftGraphConversationMember[]>]: Members and owners of the team.
              [MessagingSettings <IMicrosoftGraphTeamMessagingSettings>]: teamMessagingSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [AllowChannelMentions <Boolean?>]: If set to true, @channel mentions are allowed.
                [AllowOwnerDeleteMessages <Boolean?>]: If set to true, owners can delete any message.
                [AllowTeamMentions <Boolean?>]: If set to true, @team mentions are allowed.
                [AllowUserDeleteMessages <Boolean?>]: If set to true, users can delete their messages.
                [AllowUserEditMessages <Boolean?>]: If set to true, users can edit their messages.
              [Operations <IMicrosoftGraphTeamsAsyncOperation[]>]: The async operations that ran or are running on this team.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AttemptsCount <Int32?>]: Number of times the operation was attempted before being marked successful or failed.
                [CreatedDateTime <DateTime?>]: Time when the operation was created.
                [Error <IMicrosoftGraphOperationError>]: operationError
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Code <String>]: Operation error code.
                  [Message <String>]: Operation error message.
                [LastActionDateTime <DateTime?>]: Time when the async operation was last updated.
                [OperationType <String>]: teamsAsyncOperationType
                [Status <String>]: teamsAsyncOperationStatus
                [TargetResourceId <String>]: The ID of the object that's created or modified as result of this async operation, typically a team.
                [TargetResourceLocation <String>]: The location of the object that's created or modified as result of this async operation.
This URL should be treated as an opaque value and not parsed into its component paths.
              [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: A collection of permissions granted to apps to access the team.
              [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
              [PrimaryChannel <IMicrosoftGraphChannel>]: channel
              [Schedule <IMicrosoftGraphSchedule>]: schedule
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DayNotes <IMicrosoftGraphDayNote[]>]: The day notes in the schedule.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DayNoteDate <DateTime?>]: The date of the day note.
                  [DraftDayNote <IMicrosoftGraphItemBody>]: itemBody
                  [SharedDayNote <IMicrosoftGraphItemBody>]: itemBody
                [Enabled <Boolean?>]: Indicates whether the schedule is enabled for the team.
Required.
                [IsActivitiesIncludedWhenCopyingShiftsEnabled <Boolean?>]: Indicates whether copied shifts include activities from the original shift.
                [OfferShiftRequests <IMicrosoftGraphOfferShiftRequest[]>]: The offer requests for shifts in the schedule.
                  [AssignedTo <String>]: scheduleChangeRequestActor
                  [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                  [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                  [State <String>]: scheduleChangeState
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [RecipientActionMessage <String>]: The message sent by the recipient regarding the request.
                  [RecipientUserId <String>]: The recipient's user ID.
                  [SenderShiftId <String>]: The sender's shift ID.
                [OfferShiftRequestsEnabled <Boolean?>]: Indicates whether offer shift requests are enabled for the schedule.
                [OpenShiftChangeRequests <IMicrosoftGraphOpenShiftChangeRequest[]>]: The open shift requests in the schedule.
                  [AssignedTo <String>]: scheduleChangeRequestActor
                  [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                  [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                  [State <String>]: scheduleChangeState
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [OpenShiftId <String>]: ID for the open shift.
                [OpenShifts <IMicrosoftGraphOpenShift[]>]: The set of open shifts in a scheduling group in the schedule.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DraftOpenShift <IMicrosoftGraphOpenShiftItem>]: openShiftItem
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Activities <IMicrosoftGraphShiftActivity[]>]: An incremental part of a shift which can cover details of when and where an employee is during their shift.
For example, an assignment or a scheduled break or lunch.
Required.
                      [Code <String>]: Customer defined code for the shiftActivity.
Required.
                      [DisplayName <String>]: The name of the shiftActivity.
Required.
                      [EndDateTime <DateTime?>]: The end date and time for the shiftActivity.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Required.
                      [IsPaid <Boolean?>]: Indicates whether the microsoft.graph.user should be paid for the activity during their shift.
Required.
                      [StartDateTime <DateTime?>]: The start date and time for the shiftActivity.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Required.
                      [Theme <String>]: scheduleEntityTheme
                    [DisplayName <String>]: The shift label of the shiftItem.
                    [Notes <String>]: The shift notes for the shiftItem.
                    [EndDateTime <DateTime?>]: 
                    [StartDateTime <DateTime?>]: 
                    [Theme <String>]: scheduleEntityTheme
                    [OpenSlotCount <Int32?>]: Count of the number of slots for the given open shift.
                  [IsStagedForDeletion <Boolean?>]: The openShift is marked for deletion, a process that is finalized when the schedule is shared.
                  [SchedulingGroupId <String>]: The ID of the schedulingGroup that contains the openShift.
                  [SharedOpenShift <IMicrosoftGraphOpenShiftItem>]: openShiftItem
                [OpenShiftsEnabled <Boolean?>]: Indicates whether open shifts are enabled for the schedule.
                [ProvisionStatus <String>]: operationStatus
                [SchedulingGroups <IMicrosoftGraphSchedulingGroup[]>]: The logical grouping of users in the schedule (usually by role).
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Code <String>]: The code for the schedulingGroup to represent an external identifier.
This field must be unique within the team in Microsoft Teams and uses an alphanumeric format, with a maximum of 100 characters.
                  [DisplayName <String>]: The display name for the schedulingGroup.
Required.
                  [UserIds <String[]>]: The list of user IDs that are a member of the schedulingGroup.
Required.
                [Shifts <IMicrosoftGraphShift[]>]: The shifts in the schedule.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DraftShift <IMicrosoftGraphShiftItem>]: shiftItem
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [EndDateTime <DateTime?>]: 
                    [StartDateTime <DateTime?>]: 
                    [Theme <String>]: scheduleEntityTheme
                    [Activities <IMicrosoftGraphShiftActivity[]>]: An incremental part of a shift which can cover details of when and where an employee is during their shift.
For example, an assignment or a scheduled break or lunch.
Required.
                    [DisplayName <String>]: The shift label of the shiftItem.
                    [Notes <String>]: The shift notes for the shiftItem.
                  [IsStagedForDeletion <Boolean?>]: The shift is marked for deletion, a process that is finalized when the schedule is shared.
                  [SchedulingGroupId <String>]: ID of the scheduling group the shift is part of.
Required.
                  [SharedShift <IMicrosoftGraphShiftItem>]: shiftItem
                  [UserId <String>]: ID of the user assigned to the shift.
Required.
                [StartDayOfWeek <String>]: dayOfWeek
                [SwapShiftsChangeRequests <IMicrosoftGraphSwapShiftsChangeRequest[]>]: The swap requests for shifts in the schedule.
                  [RecipientActionMessage <String>]: The message sent by the recipient regarding the request.
                  [RecipientUserId <String>]: The recipient's user ID.
                  [SenderShiftId <String>]: The sender's shift ID.
                  [AssignedTo <String>]: scheduleChangeRequestActor
                  [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                  [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                  [State <String>]: scheduleChangeState
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [RecipientShiftId <String>]: The recipient's Shift ID
                [SwapShiftsRequestsEnabled <Boolean?>]: Indicates whether swap shifts requests are enabled for the schedule.
                [TimeCards <IMicrosoftGraphTimeCard[]>]: The time cards in the schedule.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Breaks <IMicrosoftGraphTimeCardBreak[]>]: The list of breaks associated with the timeCard.
                    [BreakId <String>]: ID of the timeCardBreak.
                    [End <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [DateTime <DateTime?>]: The time the entry is recorded.
                      [IsAtApprovedLocation <Boolean?>]: Indicates whether this action happens at an approved location.
                      [Notes <IMicrosoftGraphItemBody>]: itemBody
                    [Notes <IMicrosoftGraphItemBody>]: itemBody
                    [Start <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                  [ClockInEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                  [ClockOutEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                  [ConfirmedBy <String>]: confirmedBy
                  [Notes <IMicrosoftGraphItemBody>]: itemBody
                  [OriginalEntry <IMicrosoftGraphTimeCardEntry>]: timeCardEntry
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Breaks <IMicrosoftGraphTimeCardBreak[]>]: The clock-in event of the timeCard.
                    [ClockInEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                    [ClockOutEvent <IMicrosoftGraphTimeCardEvent>]: timeCardEvent
                  [State <String>]: timeCardState
                  [UserId <String>]: User ID to which the timeCard belongs.
                [TimeClockEnabled <Boolean?>]: Indicates whether time clock is enabled for the schedule.
                [TimeClockSettings <IMicrosoftGraphTimeClockSettings>]: timeClockSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ApprovedLocation <IMicrosoftGraphGeoCoordinates>]: geoCoordinates
                [TimeOffReasons <IMicrosoftGraphTimeOffReason[]>]: The set of reasons for a time off in the schedule.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Code <String>]: The code of the timeOffReason to represent an external identifier.
This field must be unique within the team in Microsoft Teams and uses an alphanumeric format, with a maximum of 100 characters.
                  [DisplayName <String>]: The name of the timeOffReason.
Required.
                  [IconType <String>]: timeOffReasonIconType
                  [IsActive <Boolean?>]: Indicates whether the timeOffReason can be used when creating new entities or updating existing ones.
Required.
                [TimeOffRequests <IMicrosoftGraphTimeOffRequest[]>]: The time off requests in the schedule.
                  [AssignedTo <String>]: scheduleChangeRequestActor
                  [ManagerActionMessage <String>]: The message sent by the manager regarding the scheduleChangeRequest.
Optional.
                  [SenderMessage <String>]: The message sent by the sender of the scheduleChangeRequest.
Optional.
                  [State <String>]: scheduleChangeState
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [EndDateTime <DateTime?>]: The date and time the time off ends in ISO 8601 format and in UTC time.
                  [StartDateTime <DateTime?>]: The date and time the time off starts in ISO 8601 format and in UTC time.
                  [TimeOffReasonId <String>]: The reason for the time off.
                [TimeOffRequestsEnabled <Boolean?>]: Indicates whether time off requests are enabled for the schedule.
                [TimeZone <String>]: The time zone of the schedule team as an IANA time zone database (tz database) name; for example, America/Chicago.
For the full list of valid values, see List of tz database time zones.
Required.
                [TimesOff <IMicrosoftGraphTimeOff[]>]: The instances of times off in the schedule.
                  [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DraftTimeOff <IMicrosoftGraphTimeOffItem>]: timeOffItem
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [EndDateTime <DateTime?>]: 
                    [StartDateTime <DateTime?>]: 
                    [Theme <String>]: scheduleEntityTheme
                    [TimeOffReasonId <String>]: ID of the timeOffReason for this timeOffItem.
Required.
                  [IsStagedForDeletion <Boolean?>]: The timeOff is marked for deletion, a process that is finalized when the schedule is shared.
                  [SharedTimeOff <IMicrosoftGraphTimeOffItem>]: timeOffItem
                  [UserId <String>]: ID of the user assigned to the timeOff.
Required.
                [WorkforceIntegrationIds <String[]>]: The IDs for the workforce integrations associated with this schedule.
              [Specialization <String>]: teamSpecialization
              [Summary <IMicrosoftGraphTeamSummary>]: teamSummary
                [(Any) <Object>]: This indicates any property can be added to this object.
                [GuestsCount <Int32?>]: Count of guests in a team.
                [MembersCount <Int32?>]: Count of members in a team.
                [OwnersCount <Int32?>]: Count of owners in a team.
              [Tags <IMicrosoftGraphTeamworkTag[]>]: The tags associated with the team.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Description <String>]: The description of the tag as it appears to the user in Microsoft Teams.
A teamworkTag can't have more than 200 teamworkTagMembers.
                [DisplayName <String>]: The name of the tag as it appears to the user in Microsoft Teams.
                [MemberCount <Int32?>]: The number of users assigned to the tag.
                [Members <IMicrosoftGraphTeamworkTagMember[]>]: Users assigned to the tag.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [DisplayName <String>]: The member's display name.
                  [TenantId <String>]: The ID of the tenant that the tag member is a part of.
                  [UserId <String>]: The user ID of the member.
                [TagType <String>]: teamworkTagType
                [TeamId <String>]: ID of the team in which the tag is defined.
              [Template <IMicrosoftGraphTeamsTemplate>]: teamsTemplate
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
              [TenantId <String>]: The ID of the Microsoft Entra tenant.
              [Visibility <String>]: teamVisibilityType
              [WebUrl <String>]: A hyperlink that goes to the team in the Microsoft Teams client.
You get this URL when you right-click a team in the Microsoft Teams client and select Get link to team.
This URL should be treated as an opaque blob, and not parsed.
            [LastPasswordChangeDateTime <DateTime?>]: The time when this Microsoft Entra user last changed their password or when their password was created, whichever date the latest action was performed.
The date and time information uses ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Requires $select to retrieve.
            [LegalAgeGroupClassification <String>]: Used by enterprise applications to determine the legal age group of the user.
This property is read-only and calculated based on ageGroup and consentProvidedForMinor properties.
Allowed values: null, Undefined,  MinorWithOutParentalConsent, MinorWithParentalConsent, MinorNoParentalConsentRequired, NotAdult, and Adult.
For more information, see legal age group property definitions.
Requires $select to retrieve.
            [LicenseAssignmentStates <IMicrosoftGraphLicenseAssignmentState[]>]: State of license assignments for this user.
Also indicates licenses that are directly assigned or the user inherited through group memberships.
Read-only.
Requires $select to retrieve.
              [AssignedByGroup <String>]: Indicates whether the license is directly-assigned or inherited from a group.
If directly-assigned, this field is null; if inherited through a group membership, this field contains the ID of the group.
Read-Only.
              [DisabledPlans <String[]>]: The service plans that are disabled in this assignment.
Read-Only.
              [Error <String>]: License assignment failure error.
If the license is assigned successfully, this field will be Null.
Read-Only.
The possible values are CountViolation, MutuallyExclusiveViolation, DependencyViolation, ProhibitedInUsageLocationViolation, UniquenessViolation, and Other.
For more information on how to identify and resolve license assignment errors, see here.
              [LastUpdatedDateTime <DateTime?>]: The timestamp when the state of the license assignment was last updated.
              [SkuId <String>]: The unique identifier for the SKU.
Read-Only.
              [State <String>]: Indicate the current state of this assignment.
Read-Only.
The possible values are Active, ActiveWithError, Disabled, and Error.
            [LicenseDetails <IMicrosoftGraphLicenseDetails[]>]: A collection of this user's license details.
Read-only.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ServicePlans <IMicrosoftGraphServicePlanInfo[]>]: Information about the service plans assigned with the license.
Read-only.
Not nullable.
                [AppliesTo <String>]: The object the service plan can be assigned to.
The possible values are:User - service plan can be assigned to individual users.Company - service plan can be assigned to the entire tenant.
                [ProvisioningStatus <String>]: The provisioning status of the service plan.
The possible values are:Success - Service is fully provisioned.Disabled - Service is disabled.Error - The service plan isn't provisioned and is in an error state.PendingInput - The service isn't provisioned and is awaiting service confirmation.PendingActivation - The service is provisioned but requires explicit activation by an administrator (for example, Intune_O365 service plan)PendingProvisioning - Microsoft has added a new service to the product SKU and it isn't activated in the tenant.
                [ServicePlanId <String>]: The unique identifier of the service plan.
                [ServicePlanName <String>]: The name of the service plan.
              [SkuId <String>]: Unique identifier (GUID) for the service SKU.
Equal to the skuId property on the related subscribedSku object.
Read-only.
              [SkuPartNumber <String>]: Unique SKU display name.
Equal to the skuPartNumber on the related subscribedSku object; for example, AAD_Premium.
Read-only.
            [Mail <String>]: The SMTP address for the user, for example, jeff@contoso.com.
Changes to this property update the user's proxyAddresses collection to include the value as an SMTP address.
This property can't contain accent characters.
 NOTE: We don't recommend updating this property for Azure AD B2C user profiles.
Use the otherMails property instead.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, endsWith, and eq on null values).
            [MailFolders <IMicrosoftGraphMailFolder[]>]: The user's mail folders.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ChildFolderCount <Int32?>]: The number of immediate child mailFolders in the current mailFolder.
              [ChildFolders <IMicrosoftGraphMailFolder[]>]: The collection of child folders in the mailFolder.
              [DisplayName <String>]: The mailFolder's display name.
              [IsHidden <Boolean?>]: Indicates whether the mailFolder is hidden.
This property can be set only when creating the folder.
Find more information in Hidden mail folders.
              [MessageRules <IMicrosoftGraphMessageRule[]>]: The collection of rules that apply to the user's Inbox folder.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Actions <IMicrosoftGraphMessageRuleActions>]: messageRuleActions
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AssignCategories <String[]>]: A list of categories to be assigned to a message.
                  [CopyToFolder <String>]: The ID of a folder that a message is to be copied to.
                  [Delete <Boolean?>]: Indicates whether a message should be moved to the Deleted Items folder.
                  [ForwardAsAttachmentTo <IMicrosoftGraphRecipient[]>]: The email addresses of the recipients to which a message should be forwarded as an attachment.
                  [ForwardTo <IMicrosoftGraphRecipient[]>]: The email addresses of the recipients to which a message should be forwarded.
                  [MarkAsRead <Boolean?>]: Indicates whether a message should be marked as read.
                  [MarkImportance <String>]: importance
                  [MoveToFolder <String>]: The ID of the folder that a message will be moved to.
                  [PermanentDelete <Boolean?>]: Indicates whether a message should be permanently deleted and not saved to the Deleted Items folder.
                  [RedirectTo <IMicrosoftGraphRecipient[]>]: The email addresses to which a message should be redirected.
                  [StopProcessingRules <Boolean?>]: Indicates whether subsequent rules should be evaluated.
                [Conditions <IMicrosoftGraphMessageRulePredicates>]: messageRulePredicates
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [BodyContains <String[]>]: Represents the strings that should appear in the body of an incoming message in order for the condition or exception to apply.
                  [BodyOrSubjectContains <String[]>]: Represents the strings that should appear in the body or subject of an incoming message in order for the condition or exception to apply.
                  [Categories <String[]>]: Represents the categories that an incoming message should be labeled with in order for the condition or exception to apply.
                  [FromAddresses <IMicrosoftGraphRecipient[]>]: Represents the specific sender email addresses of an incoming message in order for the condition or exception to apply.
                  [HasAttachments <Boolean?>]: Indicates whether an incoming message must have attachments in order for the condition or exception to apply.
                  [HeaderContains <String[]>]: Represents the strings that appear in the headers of an incoming message in order for the condition or exception to apply.
                  [Importance <String>]: importance
                  [IsApprovalRequest <Boolean?>]: Indicates whether an incoming message must be an approval request in order for the condition or exception to apply.
                  [IsAutomaticForward <Boolean?>]: Indicates whether an incoming message must be automatically forwarded in order for the condition or exception to apply.
                  [IsAutomaticReply <Boolean?>]: Indicates whether an incoming message must be an auto reply in order for the condition or exception to apply.
                  [IsEncrypted <Boolean?>]: Indicates whether an incoming message must be encrypted in order for the condition or exception to apply.
                  [IsMeetingRequest <Boolean?>]: Indicates whether an incoming message must be a meeting request in order for the condition or exception to apply.
                  [IsMeetingResponse <Boolean?>]: Indicates whether an incoming message must be a meeting response in order for the condition or exception to apply.
                  [IsNonDeliveryReport <Boolean?>]: Indicates whether an incoming message must be a non-delivery report in order for the condition or exception to apply.
                  [IsPermissionControlled <Boolean?>]: Indicates whether an incoming message must be permission controlled (RMS-protected) in order for the condition or exception to apply.
                  [IsReadReceipt <Boolean?>]: Indicates whether an incoming message must be a read receipt in order for the condition or exception to apply.
                  [IsSigned <Boolean?>]: Indicates whether an incoming message must be S/MIME-signed in order for the condition or exception to apply.
                  [IsVoicemail <Boolean?>]: Indicates whether an incoming message must be a voice mail in order for the condition or exception to apply.
                  [MessageActionFlag <String>]: messageActionFlag
                  [NotSentToMe <Boolean?>]: Indicates whether the owner of the mailbox must not be a recipient of an incoming message in order for the condition or exception to apply.
                  [RecipientContains <String[]>]: Represents the strings that appear in either the toRecipients or ccRecipients properties of an incoming message in order for the condition or exception to apply.
                  [SenderContains <String[]>]: Represents the strings that appear in the from property of an incoming message in order for the condition or exception to apply.
                  [Sensitivity <String>]: sensitivity
                  [SentCcMe <Boolean?>]: Indicates whether the owner of the mailbox must be in the ccRecipients property of an incoming message in order for the condition or exception to apply.
                  [SentOnlyToMe <Boolean?>]: Indicates whether the owner of the mailbox must be the only recipient in an incoming message in order for the condition or exception to apply.
                  [SentToAddresses <IMicrosoftGraphRecipient[]>]: Represents the email addresses that an incoming message must have been sent to in order for the condition or exception to apply.
                  [SentToMe <Boolean?>]: Indicates whether the owner of the mailbox must be in the toRecipients property of an incoming message in order for the condition or exception to apply.
                  [SentToOrCcMe <Boolean?>]: Indicates whether the owner of the mailbox must be in either a toRecipients or ccRecipients property of an incoming message in order for the condition or exception to apply.
                  [SubjectContains <String[]>]: Represents the strings that appear in the subject of an incoming message in order for the condition or exception to apply.
                  [WithinSizeRange <IMicrosoftGraphSizeRange>]: sizeRange
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [MaximumSize <Int32?>]: The maximum size (in kilobytes) that an incoming message must have in order for a condition or exception to apply.
                    [MinimumSize <Int32?>]: The minimum size (in kilobytes) that an incoming message must have in order for a condition or exception to apply.
                [DisplayName <String>]: The display name of the rule.
                [Exceptions <IMicrosoftGraphMessageRulePredicates>]: messageRulePredicates
                [HasError <Boolean?>]: Indicates whether the rule is in an error condition.
Read-only.
                [IsEnabled <Boolean?>]: Indicates whether the rule is enabled to be applied to messages.
                [IsReadOnly <Boolean?>]: Indicates if the rule is read-only and cannot be modified or deleted by the rules REST API.
                [Sequence <Int32?>]: Indicates the order in which the rule is executed, among other rules.
              [Messages <IMicrosoftGraphMessage[]>]: The collection of messages in the mailFolder.
                [Categories <String[]>]: The categories associated with the item
                [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
                [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Attachments <IMicrosoftGraphAttachment[]>]: The fileAttachment and itemAttachment attachments for the message.
                [BccRecipients <IMicrosoftGraphRecipient[]>]: The Bcc: recipients for the message.
                [Body <IMicrosoftGraphItemBody>]: itemBody
                [BodyPreview <String>]: The first 255 characters of the message body.
It is in text format.
                [CcRecipients <IMicrosoftGraphRecipient[]>]: The Cc: recipients for the message.
                [ConversationId <String>]: The ID of the conversation the email belongs to.
                [ConversationIndex <Byte[]>]: Indicates the position of the message within the conversation.
                [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the message.
Nullable.
                [Flag <IMicrosoftGraphFollowupFlag>]: followupFlag
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [CompletedDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [DueDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [FlagStatus <String>]: followupFlagStatus
                  [StartDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                [From <IMicrosoftGraphRecipient>]: recipient
                [HasAttachments <Boolean?>]: Indicates whether the message has attachments.
This property doesn't include inline attachments, so if a message contains only inline attachments, this property is false.
To verify the existence of inline attachments, parse the body property to look for a src attribute, such as <IMG src='cid:image001.jpg@01D26CD8.6C05F070'>.
                [Importance <String>]: importance
                [InferenceClassification <String>]: inferenceClassificationType
                [InternetMessageHeaders <IMicrosoftGraphInternetMessageHeader[]>]: A collection of message headers defined by RFC5322.
The set includes message headers indicating the network path taken by a message from the sender to the recipient.
It can also contain custom message headers that hold app data for the message.
 Requires $select to retrieve.
Read-only.
                  [Name <String>]: Represents the key in a key-value pair.
                  [Value <String>]: The value in a key-value pair.
                [InternetMessageId <String>]: The message ID in the format specified by RFC2822.
                [IsDeliveryReceiptRequested <Boolean?>]: Indicates whether a read receipt is requested for the message.
                [IsDraft <Boolean?>]: Indicates whether the message is a draft.
A message is a draft if it hasn't been sent yet.
                [IsRead <Boolean?>]: Indicates whether the message has been read.
                [IsReadReceiptRequested <Boolean?>]: Indicates whether a read receipt is requested for the message.
                [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the message.
Nullable.
                [ParentFolderId <String>]: The unique identifier for the message's parent mailFolder.
                [ReceivedDateTime <DateTime?>]: The date and time the message was received.
 The date and time information uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [ReplyTo <IMicrosoftGraphRecipient[]>]: The email addresses to use when replying.
                [Sender <IMicrosoftGraphRecipient>]: recipient
                [SentDateTime <DateTime?>]: The date and time the message was sent.
 The date and time information uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the message.
Nullable.
                [Subject <String>]: The subject of the message.
                [ToRecipients <IMicrosoftGraphRecipient[]>]: The To: recipients for the message.
                [UniqueBody <IMicrosoftGraphItemBody>]: itemBody
                [WebLink <String>]: The URL to open the message in Outlook on the web.You can append an ispopout argument to the end of the URL to change how the message is displayed.
If ispopout is not present or if it is set to 1, then the message is shown in a popout window.
If ispopout is set to 0, the browser shows the message in the Outlook on the web review pane.The message opens in the browser if you are signed in to your mailbox via Outlook on the web.
You are prompted to sign in if you are not already signed in with the browser.This URL cannot be accessed from within an iFrame.NOTE: When using this URL to access a message from a mailbox with delegate permissions, both the signed-in user and the target mailbox must be in the same database region.
For example, an error is returned when a user with a mailbox in the EUR (Europe) region attempts to access messages from a mailbox in the NAM (North America) region.
              [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the mailFolder.
Read-only.
Nullable.
              [ParentFolderId <String>]: The unique identifier for the mailFolder's parent mailFolder.
              [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the mailFolder.
Read-only.
Nullable.
              [TotalItemCount <Int32?>]: The number of items in the mailFolder.
              [UnreadItemCount <Int32?>]: The number of items in the mailFolder marked as unread.
            [MailNickname <String>]: The mail alias for the user.
This property must be specified when a user is created.
Maximum length is 64 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [MailboxSettings <IMicrosoftGraphMailboxSettings>]: mailboxSettings
              [(Any) <Object>]: This indicates any property can be added to this object.
              [ArchiveFolder <String>]: Folder ID of an archive folder for the user.
              [AutomaticRepliesSetting <IMicrosoftGraphAutomaticRepliesSetting>]: automaticRepliesSetting
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ExternalAudience <String>]: externalAudienceScope
                [ExternalReplyMessage <String>]: The automatic reply to send to the specified external audience, if Status is AlwaysEnabled or Scheduled.
                [InternalReplyMessage <String>]: The automatic reply to send to the audience internal to the signed-in user's organization, if Status is AlwaysEnabled or Scheduled.
                [ScheduledEndDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                [ScheduledStartDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                [Status <String>]: automaticRepliesStatus
              [DateFormat <String>]: The date format for the user's mailbox.
              [DelegateMeetingMessageDeliveryOptions <String>]: delegateMeetingMessageDeliveryOptions
              [Language <IMicrosoftGraphLocaleInfo>]: localeInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [DisplayName <String>]: A name representing the user's locale in natural language, for example, 'English (United States)'.
                [Locale <String>]: A locale representation for the user, which includes the user's preferred language and country/region.
For example, 'en-us'.
The language component follows 2-letter codes as defined in ISO 639-1, and the country component follows 2-letter codes as defined in ISO 3166-1 alpha-2.
              [TimeFormat <String>]: The time format for the user's mailbox.
              [TimeZone <String>]: The default time zone for the user's mailbox.
              [UserPurpose <String>]: userPurpose
              [WorkingHours <IMicrosoftGraphWorkingHours>]: workingHours
                [(Any) <Object>]: This indicates any property can be added to this object.
                [DaysOfWeek <String[]>]: The days of the week on which the user works.
                [EndTime <String>]: The time of the day that the user stops working.
                [StartTime <String>]: The time of the day that the user starts working.
                [TimeZone <IMicrosoftGraphTimeZoneBase>]: timeZoneBase
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Name <String>]: The name of a time zone.
It can be a standard time zone name such as 'Hawaii-Aleutian Standard Time', or 'Customized Time Zone' for a custom time zone.
            [ManagedAppRegistrations <IMicrosoftGraphManagedAppRegistration[]>]: Zero or more managed app registrations that belong to the user.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AppIdentifier <IMicrosoftGraphMobileAppIdentifier>]: The identifier for a mobile app.
                [(Any) <Object>]: This indicates any property can be added to this object.
              [ApplicationVersion <String>]: App version
              [AppliedPolicies <IMicrosoftGraphManagedAppPolicy[]>]: Zero or more policys already applied on the registered app when it last synchronized with managment service.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [CreatedDateTime <DateTime?>]: The date and time the policy was created.
                [Description <String>]: The policy's description.
                [DisplayName <String>]: Policy display name.
                [LastModifiedDateTime <DateTime?>]: Last time the policy was modified.
                [Version <String>]: Version of the entity.
              [CreatedDateTime <DateTime?>]: Date and time of creation
              [DeviceName <String>]: Host device name
              [DeviceTag <String>]: App management SDK generated tag, which helps relate apps hosted on the same device.
Not guaranteed to relate apps in all conditions.
              [DeviceType <String>]: Host device type
              [FlaggedReasons <ManagedAppFlaggedReason[]>]: Zero or more reasons an app registration is flagged.
E.g.
app running on rooted device
              [IntendedPolicies <IMicrosoftGraphManagedAppPolicy[]>]: Zero or more policies admin intended for the app as of now.
              [LastSyncDateTime <DateTime?>]: Date and time of last the app synced with management service.
              [ManagementSdkVersion <String>]: App management SDK version
              [Operations <IMicrosoftGraphManagedAppOperation[]>]: Zero or more long running operations triggered on the app registration.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DisplayName <String>]: The operation name.
                [LastModifiedDateTime <DateTime?>]: The last time the app operation was modified.
                [State <String>]: The current state of the operation
                [Version <String>]: Version of the entity.
              [PlatformVersion <String>]: Operating System version
              [UserId <String>]: The user Id to who this app registration belongs.
              [Version <String>]: Version of the entity.
            [ManagedDevices <IMicrosoftGraphManagedDevice[]>]: The managed devices associated with the user.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ComplianceState <ComplianceState?>]: Compliance state.
              [ConfigurationManagerClientEnabledFeatures <IMicrosoftGraphConfigurationManagerClientEnabledFeatures>]: configuration Manager client enabled features
                [(Any) <Object>]: This indicates any property can be added to this object.
                [CompliancePolicy <Boolean?>]: Whether compliance policy is managed by Intune
                [DeviceConfiguration <Boolean?>]: Whether device configuration is managed by Intune
                [Inventory <Boolean?>]: Whether inventory is managed by Intune
                [ModernApps <Boolean?>]: Whether modern application is managed by Intune
                [ResourceAccess <Boolean?>]: Whether resource access is managed by Intune
                [WindowsUpdateForBusiness <Boolean?>]: Whether Windows Update for Business is managed by Intune
              [DeviceCategory <IMicrosoftGraphDeviceCategory>]: Device categories provides a way to organize your devices.
Using device categories, company administrators can define their own categories that make sense to their company. These categories can then be applied to a device in the Intune Azure console or selected by a user during device enrollment.
You can filter reports and create dynamic Azure Active Directory device groups based on device categories.
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Description <String>]: Optional description for the device category.
                [DisplayName <String>]: Display name for the device category.
              [DeviceCompliancePolicyStates <IMicrosoftGraphDeviceCompliancePolicyState[]>]: Device compliance policy states for this device.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DisplayName <String>]: The name of the policy for this policyBase
                [PlatformType <PolicyPlatformType?>]: Supported platform types for policies.
                [SettingCount <Int32?>]: Count of how many setting a policy holds
                [SettingStates <IMicrosoftGraphDeviceCompliancePolicySettingState[]>]: 
                  [CurrentValue <String>]: Current value of setting on device
                  [ErrorCode <Int64?>]: Error code for the setting
                  [ErrorDescription <String>]: Error description
                  [InstanceDisplayName <String>]: Name of setting instance that is being reported.
                  [Setting <String>]: The setting that is being reported
                  [SettingName <String>]: Localized/user friendly setting name that is being reported
                  [Sources <IMicrosoftGraphSettingSource[]>]: Contributing policies
                    [DisplayName <String>]: 
                    [Id <String>]: 
                    [SourceType <String>]: settingSourceType
                  [State <String>]: complianceStatus
                  [UserEmail <String>]: UserEmail
                  [UserId <String>]: UserId
                  [UserName <String>]: UserName
                  [UserPrincipalName <String>]: UserPrincipalName.
                [State <String>]: complianceStatus
                [Version <Int32?>]: The version of the policy
              [DeviceConfigurationStates <IMicrosoftGraphDeviceConfigurationState[]>]: Device configuration states for this device.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DisplayName <String>]: The name of the policy for this policyBase
                [PlatformType <PolicyPlatformType?>]: Supported platform types for policies.
                [SettingCount <Int32?>]: Count of how many setting a policy holds
                [SettingStates <IMicrosoftGraphDeviceConfigurationSettingState[]>]: 
                  [CurrentValue <String>]: Current value of setting on device
                  [ErrorCode <Int64?>]: Error code for the setting
                  [ErrorDescription <String>]: Error description
                  [InstanceDisplayName <String>]: Name of setting instance that is being reported.
                  [Setting <String>]: The setting that is being reported
                  [SettingName <String>]: Localized/user friendly setting name that is being reported
                  [Sources <IMicrosoftGraphSettingSource[]>]: Contributing policies
                  [State <String>]: complianceStatus
                  [UserEmail <String>]: UserEmail
                  [UserId <String>]: UserId
                  [UserName <String>]: UserName
                  [UserPrincipalName <String>]: UserPrincipalName.
                [State <String>]: complianceStatus
                [Version <Int32?>]: The version of the policy
              [DeviceEnrollmentType <DeviceEnrollmentType?>]: Possible ways of adding a mobile device to management.
              [DeviceHealthAttestationState <IMicrosoftGraphDeviceHealthAttestationState>]: deviceHealthAttestationState
                [(Any) <Object>]: This indicates any property can be added to this object.
                [AttestationIdentityKey <String>]: TWhen an Attestation Identity Key (AIK) is present on a device, it indicates that the device has an endorsement key (EK) certificate.
                [BitLockerStatus <String>]: On or Off of BitLocker Drive Encryption
                [BootAppSecurityVersion <String>]: The security version number of the Boot Application
                [BootDebugging <String>]: When bootDebugging is enabled, the device is used in development and testing
                [BootManagerSecurityVersion <String>]: The security version number of the Boot Application
                [BootManagerVersion <String>]: The version of the Boot Manager
                [BootRevisionListInfo <String>]: The Boot Revision List that was loaded during initial boot on the attested device
                [CodeIntegrity <String>]: When code integrity is enabled, code execution is restricted to integrity verified code
                [CodeIntegrityCheckVersion <String>]: The version of the Boot Manager
                [CodeIntegrityPolicy <String>]: The Code Integrity policy that is controlling the security of the boot environment
                [ContentNamespaceUrl <String>]: The DHA report version.
(Namespace version)
                [ContentVersion <String>]: The HealthAttestation state schema version
                [DataExcutionPolicy <String>]: DEP Policy defines a set of hardware and software technologies that perform additional checks on memory
                [DeviceHealthAttestationStatus <String>]: The DHA report version.
(Namespace version)
                [EarlyLaunchAntiMalwareDriverProtection <String>]: ELAM provides protection for the computers in your network when they start up
                [HealthAttestationSupportedStatus <String>]: This attribute indicates if DHA is supported for the device
                [HealthStatusMismatchInfo <String>]: This attribute appears if DHA-Service detects an integrity issue
                [IssuedDateTime <DateTime?>]: The DateTime when device was evaluated or issued to MDM
                [LastUpdateDateTime <String>]: The Timestamp of the last update.
                [OperatingSystemKernelDebugging <String>]: When operatingSystemKernelDebugging is enabled, the device is used in development and testing
                [OperatingSystemRevListInfo <String>]: The Operating System Revision List that was loaded during initial boot on the attested device
                [Pcr0 <String>]: The measurement that is captured in PCR[0]
                [PcrHashAlgorithm <String>]: Informational attribute that identifies the HASH algorithm that was used by TPM
                [ResetCount <Int64?>]: The number of times a PC device has hibernated or resumed
                [RestartCount <Int64?>]: The number of times a PC device has rebooted
                [SafeMode <String>]: Safe mode is a troubleshooting option for Windows that starts your computer in a limited state
                [SecureBoot <String>]: When Secure Boot is enabled, the core components must have the correct cryptographic signatures
                [SecureBootConfigurationPolicyFingerPrint <String>]: Fingerprint of the Custom Secure Boot Configuration Policy
                [TestSigning <String>]: When test signing is allowed, the device does not enforce signature validation during boot
                [TpmVersion <String>]: The security version number of the Boot Application
                [VirtualSecureMode <String>]: Indicates whether the device has Virtual Secure Mode (VSM) enabled.
Virtual Secure Mode (VSM) is a container that protects high value assets from a compromised kernel.
This property will be deprecated in beta from August 2023.
Support for this property will end in August 2025 for v1.0 API.
A new property virtualizationBasedSecurity is added and used instead.
The value used for virtualSecureMode will be passed by virtualizationBasedSecurity during the deprecation process.
Possible values are 'enabled', 'disabled' and 'notApplicable'.
'enabled' indicates Virtual Secure Mode (VSM) is enabled.
'disabled' indicates Virtual Secure Mode (VSM) is disabled.
'notApplicable' indicates the device is not a Windows 11 device.
Default value is 'notApplicable'.
                [WindowsPe <String>]: Operating system running with limited services that is used to prepare a computer for Windows
              [DeviceRegistrationState <DeviceRegistrationState?>]: Device registration status.
              [ExchangeAccessState <DeviceManagementExchangeAccessState?>]: Device Exchange Access State.
              [ExchangeAccessStateReason <DeviceManagementExchangeAccessStateReason?>]: Device Exchange Access State Reason.
              [LogCollectionRequests <IMicrosoftGraphDeviceLogCollectionResponse[]>]: List of log collection requests
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [EnrolledByUser <String>]: The User Principal Name (UPN) of the user that enrolled the device.
                [ExpirationDateTimeUtc <DateTime?>]: The DateTime of the expiration of the logs.
                [InitiatedByUserPrincipalName <String>]: The UPN for who initiated the request.
                [ManagedDeviceId <String>]: Indicates Intune device unique identifier.
                [ReceivedDateTimeUtc <DateTime?>]: The DateTime the request was received.
                [RequestedDateTimeUtc <DateTime?>]: The DateTime of the request.
                [SizeInKb <Double?>]: The size of the logs in KB.
Valid values -1.79769313486232E+308 to 1.79769313486232E+308
                [Status <AppLogUploadState?>]: AppLogUploadStatus
              [ManagedDeviceName <String>]: Automatically generated name to identify a device.
Can be overwritten to a user friendly name.
              [ManagedDeviceOwnerType <ManagedDeviceOwnerType?>]: Owner type of device.
              [ManagementAgent <ManagementAgentType?>]: managementAgentType
              [ManagementState <ManagementState?>]: Management state of device in Microsoft Intune.
              [Notes <String>]: Notes on the device created by IT Admin.
Default is null.
To retrieve actual values GET call needs to be made, with device id and included in select parameter.
Supports: $select.
$Search is not supported.
              [PartnerReportedThreatState <ManagedDevicePartnerReportedHealthState?>]: Available health states for the Device Health API
              [Users <IMicrosoftGraphUser[]>]: The primary users associated with the managed device.
              [WindowsProtectionState <IMicrosoftGraphWindowsProtectionState>]: Device protection status entity.
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AntiMalwareVersion <String>]: Current anti malware version
                [ControlledConfigurationEnabled <Boolean?>]: When TRUE indicates the Windows Defender controlled configuration feature is enabled, when FALSE indicates the Windows Defender controlled configuration feature is not enabled.
Defaults to setting on client device.
                [DetectedMalwareState <IMicrosoftGraphWindowsDeviceMalwareState[]>]: Device malware list
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AdditionalInformationUrl <String>]: Information URL to learn more about the malware
                  [Category <WindowsMalwareCategory?>]: Malware category id
                  [DetectionCount <Int32?>]: Number of times the malware is detected
                  [DisplayName <String>]: Malware name
                  [ExecutionState <WindowsMalwareExecutionState?>]: Malware execution status
                  [InitialDetectionDateTime <DateTime?>]: Initial detection datetime of the malware
                  [LastStateChangeDateTime <DateTime?>]: The last time this particular threat was changed
                  [Severity <WindowsMalwareSeverity?>]: Malware severity
                  [State <WindowsMalwareState?>]: Malware current status
                  [ThreatState <WindowsMalwareThreatState?>]: Malware threat status
                [DeviceState <WindowsDeviceHealthState?>]: Computer endpoint protection state
                [EngineVersion <String>]: Current endpoint protection engine's version
                [FullScanOverdue <Boolean?>]: When TRUE indicates full scan is overdue, when FALSE indicates full scan is not overdue.
Defaults to setting on client device.
                [FullScanRequired <Boolean?>]: When TRUE indicates full scan is required, when FALSE indicates full scan is not required.
Defaults to setting on client device.
                [IsVirtualMachine <Boolean?>]: When TRUE indicates the device is a virtual machine, when FALSE indicates the device is not a virtual machine.
Defaults to setting on client device.
                [LastFullScanDateTime <DateTime?>]: Last quick scan datetime
                [LastFullScanSignatureVersion <String>]: Last full scan signature version
                [LastQuickScanDateTime <DateTime?>]: Last quick scan datetime
                [LastQuickScanSignatureVersion <String>]: Last quick scan signature version
                [LastReportedDateTime <DateTime?>]: Last device health status reported time
                [MalwareProtectionEnabled <Boolean?>]: When TRUE indicates anti malware is enabled when FALSE indicates anti malware is not enabled.
                [NetworkInspectionSystemEnabled <Boolean?>]: When TRUE indicates network inspection system enabled, when FALSE indicates network inspection system is not enabled.
Defaults to setting on client device.
                [ProductStatus <WindowsDefenderProductStatus?>]: Product Status of Windows Defender
                [QuickScanOverdue <Boolean?>]: When TRUE indicates quick scan is overdue, when FALSE indicates quick scan is not overdue.
Defaults to setting on client device.
                [RealTimeProtectionEnabled <Boolean?>]: When TRUE indicates real time protection is enabled, when FALSE indicates real time protection is not enabled.
Defaults to setting on client device.
                [RebootRequired <Boolean?>]: When TRUE indicates reboot is required, when FALSE indicates when TRUE indicates reboot is not required.
Defaults to setting on client device.
                [SignatureUpdateOverdue <Boolean?>]: When TRUE indicates signature is out of date, when FALSE indicates signature is not out of date.
Defaults to setting on client device.
                [SignatureVersion <String>]: Current malware definitions version
                [TamperProtectionEnabled <Boolean?>]: When TRUE indicates the Windows Defender tamper protection feature is enabled, when FALSE indicates the Windows Defender tamper protection feature is not enabled.
Defaults to setting on client device.
            [Manager <IMicrosoftGraphDirectoryObject>]: directoryObject
            [MemberOf <IMicrosoftGraphDirectoryObject[]>]: The groups and directory roles that the user is a member of.
Read-only.
Nullable.
Supports $expand.
            [Messages <IMicrosoftGraphMessage[]>]: The messages in a mailbox or folder.
Read-only.
Nullable.
            [MobilePhone <String>]: The primary cellular telephone number for the user.
Read-only for users synced from the on-premises directory.
Maximum length is 64 characters.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values) and $search.
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
            [MySite <String>]: The URL for the user's site.
Requires $select to retrieve.
            [Notes <IMicrosoftGraphNote[]>]: The notes in the user's Notes folder.
Read-only.
Nullable.
              [Categories <String[]>]: The categories associated with the item
              [ChangeKey <String>]: Identifies the version of the item.
Every time the item is changed, changeKey changes as well.
This allows Exchange to apply changes to the correct version of the object.
Read-only.
              [CreatedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Attachments <IMicrosoftGraphAttachment[]>]: The file attachments for the note.
Only inline image attachments (image/png, image/jpeg, image/gif, or image/bmp) are supported, with a maximum size of 3 MB per attachment.
Use $expand to retrieve attachments.
              [Body <IMicrosoftGraphItemBody>]: itemBody
              [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the note.
              [MultiValueExtendedProperties <IMicrosoftGraphMultiValueLegacyExtendedProperty[]>]: The collection of multi-value extended properties defined for the note.
              [SingleValueExtendedProperties <IMicrosoftGraphSingleValueLegacyExtendedProperty[]>]: The collection of single-value extended properties defined for the note.
              [Subject <String>]: The title of the note.
Supports $filter (eq, ne, startsWith) and $orderby.
            [Oauth2PermissionGrants <IMicrosoftGraphOAuth2PermissionGrant[]>]: 
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ClientId <String>]: The object id (not appId) of the client service principal for the application that's authorized to act on behalf of a signed-in user when accessing an API.
Required.
Supports $filter (eq only).
              [ConsentType <String>]: Indicates if authorization is granted for the client application to impersonate all users or only a specific user.
AllPrincipals indicates authorization to impersonate all users.
Principal indicates authorization to impersonate a specific user.
Consent on behalf of all users can be granted by an administrator.
Nonadmin users might be authorized to consent on behalf of themselves in some cases, for some delegated permissions.
Required.
Supports $filter (eq only).
              [PrincipalId <String>]: The id of the user on behalf of whom the client is authorized to access the resource, when consentType is Principal.
If consentType is AllPrincipals this value is null.
Required when consentType is Principal.
Supports $filter (eq only).
              [ResourceId <String>]: The id of the resource service principal to which access is authorized.
This identifies the API that the client is authorized to attempt to call on behalf of a signed-in user.
Supports $filter (eq only).
              [Scope <String>]: A space-separated list of the claim values for delegated permissions that should be included in access tokens for the resource application (the API).
For example, openid User.Read GroupMember.Read.All.
Each claim value should match the value field of one of the delegated permissions defined by the API, listed in the oauth2PermissionScopes property of the resource service principal.
Must not exceed 3,850 characters in length.
            [OfficeLocation <String>]: The office location in the user's place of business.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [OnPremisesDistinguishedName <String>]: Contains the on-premises Active Directory distinguished name or DN.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
            [OnPremisesDomainName <String>]: Contains the on-premises domainFQDN, also called dnsDomainName synchronized from the on-premises directory.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
            [OnPremisesExtensionAttributes <IMicrosoftGraphOnPremisesExtensionAttributes>]: onPremisesExtensionAttributes
              [(Any) <Object>]: This indicates any property can be added to this object.
              [ExtensionAttribute1 <String>]: First customizable extension attribute.
              [ExtensionAttribute10 <String>]: Tenth customizable extension attribute.
              [ExtensionAttribute11 <String>]: Eleventh customizable extension attribute.
              [ExtensionAttribute12 <String>]: Twelfth customizable extension attribute.
              [ExtensionAttribute13 <String>]: Thirteenth customizable extension attribute.
              [ExtensionAttribute14 <String>]: Fourteenth customizable extension attribute.
              [ExtensionAttribute15 <String>]: Fifteenth customizable extension attribute.
              [ExtensionAttribute2 <String>]: Second customizable extension attribute.
              [ExtensionAttribute3 <String>]: Third customizable extension attribute.
              [ExtensionAttribute4 <String>]: Fourth customizable extension attribute.
              [ExtensionAttribute5 <String>]: Fifth customizable extension attribute.
              [ExtensionAttribute6 <String>]: Sixth customizable extension attribute.
              [ExtensionAttribute7 <String>]: Seventh customizable extension attribute.
              [ExtensionAttribute8 <String>]: Eighth customizable extension attribute.
              [ExtensionAttribute9 <String>]: Ninth customizable extension attribute.
            [OnPremisesImmutableId <String>]: This property is used to associate an on-premises Active Directory user account to their Microsoft Entra user object.
This property must be specified when creating a new user account in the Graph if you're using a federated domain for the user's userPrincipalName (UPN) property.
NOTE: The $ and _ characters can't be used when specifying this property.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
            [OnPremisesLastSyncDateTime <DateTime?>]: Indicates the last time at which the object was synced with the on-premises directory; for example: 2013-02-16T03:04:54Z.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in).
            [OnPremisesProvisioningErrors <IMicrosoftGraphOnPremisesProvisioningError[]>]: Errors when using Microsoft synchronization product during provisioning.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le).
              [Category <String>]: Category of the provisioning error.
Note: Currently, there is only one possible value.
Possible value: PropertyConflict - indicates a property value is not unique.
Other objects contain the same value for the property.
              [OccurredDateTime <DateTime?>]: The date and time at which the error occurred.
              [PropertyCausingError <String>]: Name of the directory property causing the error.
Current possible values: UserPrincipalName or ProxyAddress
              [Value <String>]: Value of the property causing the error.
            [OnPremisesSamAccountName <String>]: Contains the on-premises samAccountName synchronized from the on-premises directory.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith).
            [OnPremisesSecurityIdentifier <String>]: Contains the on-premises security identifier (SID) for the user that was synchronized from on-premises to the cloud.
Read-only.
Requires $select to retrieve.
Supports $filter (eq including on null values).
            [OnPremisesSyncBehavior <IMicrosoftGraphOnPremisesSyncBehavior>]: onPremisesSyncBehavior
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [IsCloudManaged <Boolean?>]: 
            [OnPremisesSyncEnabled <Boolean?>]: true if this user object is currently being synced from an on-premises Active Directory (AD); otherwise the user isn't being synced and can be managed in Microsoft Entra ID.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, in, and eq on null values).
            [OnPremisesUserPrincipalName <String>]: Contains the on-premises userPrincipalName synchronized from the on-premises directory.
The property is only populated for customers who are synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.
Read-only.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith).
            [Onenote <IMicrosoftGraphOnenote>]: onenote
            [OnlineMeetings <IMicrosoftGraphOnlineMeeting[]>]: Information about a meeting, including the URL used to join a meeting, the attendees list, and the description.
              [AllowAttendeeToEnableCamera <Boolean?>]: Indicates whether attendees can turn on their camera.
              [AllowAttendeeToEnableMic <Boolean?>]: Indicates whether attendees can turn on their microphone.
              [AllowBreakoutRooms <Boolean?>]: Indicates whether breakout rooms are enabled for the meeting.
              [AllowCopyingAndSharingMeetingContent <Boolean?>]: Indicates whether the ability to copy and share meeting content is enabled for the meeting.
              [AllowLiveShare <String>]: meetingLiveShareOptions
              [AllowMeetingChat <String>]: meetingChatMode
              [AllowParticipantsToChangeName <Boolean?>]: Specifies if participants are allowed to rename themselves in an instance of the meeting.
              [AllowPowerPointSharing <Boolean?>]: Indicates whether PowerPoint live is enabled for the meeting.
              [AllowRecording <Boolean?>]: Indicates whether recording is enabled for the meeting.
              [AllowTeamworkReactions <Boolean?>]: Indicates if Teams reactions are enabled for the meeting.
              [AllowTranscription <Boolean?>]: Indicates whether transcription is enabled for the meeting.
              [AllowWhiteboard <Boolean?>]: Indicates whether whiteboard is enabled for the meeting.
              [AllowedLobbyAdmitters <String>]: allowedLobbyAdmitterRoles
              [AllowedPresenters <String>]: onlineMeetingPresenters
              [AttendanceReports <IMicrosoftGraphMeetingAttendanceReport[]>]: The attendance reports of an online meeting.
Read-only.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AttendanceRecords <IMicrosoftGraphAttendanceRecord[]>]: List of attendance records of an attendance report.
Read-only.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AttendanceIntervals <IMicrosoftGraphAttendanceInterval[]>]: List of time periods between joining and leaving a meeting.
                    [DurationInSeconds <Int32?>]: Duration of the meeting interval in seconds; that is, the difference between joinDateTime and leaveDateTime.
                    [JoinDateTime <DateTime?>]: The time the attendee joined in UTC.
                    [LeaveDateTime <DateTime?>]: The time the attendee left in UTC.
                  [EmailAddress <String>]: Email address of the user associated with this attendance record.
                  [ExternalRegistrationInformation <IMicrosoftGraphVirtualEventExternalRegistrationInformation>]: virtualEventExternalRegistrationInformation
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Referrer <String>]: A URL or string that represents the location from which the registrant registered.
Optional.
                    [RegistrationId <String>]: The identifier for a virtualEventExternalRegistrationInformation object.
Optional.
If set, the maximum supported length is 256 characters.
                  [Identity <IMicrosoftGraphIdentity>]: identity
                  [RegistrationId <String>]: Unique identifier of a virtualEventRegistration that is available to all participants registered for the virtualEventWebinar.
                  [Role <String>]: Role of the attendee.
The possible values are: None, Attendee, Presenter, and Organizer.
                  [TotalAttendanceInSeconds <Int32?>]: Total duration of the attendances in seconds.
                [ExternalEventInformation <IMicrosoftGraphVirtualEventExternalInformation[]>]: The external information of a virtual event.
Returned only for event organizers or coorganizers.
Read-only.
                  [ApplicationId <String>]: Identifier of the application that hosts the externalEventId.
Read-only.
                  [ExternalEventId <String>]: The identifier for a virtualEventExternalInformation object that associates the virtual event with an event ID in an external application.
This association bundles all the information (both supported and not supported in virtualEvent) into one virtual event object.
Optional.
If set, the maximum supported length is 256 characters.
                [MeetingEndDateTime <DateTime?>]: UTC time when the meeting ended.
Read-only.
                [MeetingStartDateTime <DateTime?>]: UTC time when the meeting started.
Read-only.
                [TotalParticipantCount <Int32?>]: Total number of participants.
Read-only.
              [AudioConferencing <IMicrosoftGraphAudioConferencing>]: audioConferencing
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ConferenceId <String>]: The conference id of the online meeting.
                [DialinUrl <String>]: A URL to the externally-accessible web page that contains dial-in information.
                [TollFreeNumber <String>]: The toll-free number that connects to the Audio Conference Provider.
                [TollFreeNumbers <String[]>]: List of toll-free numbers that are displayed in the meeting invite.
                [TollNumber <String>]: The toll number that connects to the Audio Conference Provider.
                [TollNumbers <String[]>]: List of toll numbers that are displayed in the meeting invite.
              [ChatInfo <IMicrosoftGraphChatInfo>]: chatInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [MessageId <String>]: The unique identifier of a message in a Microsoft Teams channel.
                [ReplyChainMessageId <String>]: The ID of the reply message.
                [ThreadId <String>]: The unique identifier for a thread in Microsoft Teams.
              [ChatRestrictions <IMicrosoftGraphChatRestrictions>]: chatRestrictions
                [(Any) <Object>]: This indicates any property can be added to this object.
                [AllowTextOnly <Boolean?>]: Indicates whether only text is allowed in the meeting chat.
Optional.
              [CloudVideoInteropInfo <IMicrosoftGraphCloudVideoInteropInfo>]: cloudVideoInteropInfo
                [(Any) <Object>]: This indicates any property can be added to this object.
                [MoreInfoWebUrl <String>]: Provides other video teleconferencing (VTC) dial-in options.
Read-only.
                [TenantKey <String>]: The tenant key that is used to dial into the interactive voice response (IVR) of the partner CVI service.
                [VideoTeleconferenceId <String>]: The video teleconferencing ID.
Read-only.
              [ExpiryDateTime <DateTime?>]: Indicates the date and time when the meeting resource expires.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
              [IsEndToEndEncryptionEnabled <Boolean?>]: Indicates whether end-to-end encryption (E2EE) is enabled for the online meeting.
              [IsEntryExitAnnounced <Boolean?>]: Indicates whether to announce when callers join or leave.
              [JoinInformation <IMicrosoftGraphItemBody>]: itemBody
              [JoinMeetingIdSettings <IMicrosoftGraphJoinMeetingIdSettings>]: joinMeetingIdSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [IsPasscodeRequired <Boolean?>]: Indicates whether a passcode is required to join a meeting when using joinMeetingId.
Optional.
                [JoinMeetingId <String>]: The meeting ID to be used to join a meeting.
Optional.
Read-only.
                [Passcode <String>]: The passcode to join a meeting.
 Optional.
Read-only.
              [JoinWebUrl <String>]: The join URL of the online meeting.
Read-only.
              [LobbyBypassSettings <IMicrosoftGraphLobbyBypassSettings>]: lobbyBypassSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [IsDialInBypassEnabled <Boolean?>]: Specifies whether or not to always let dial-in callers bypass the lobby.
Optional.
                [Scope <String>]: lobbyBypassScope
              [MeetingOptionsWebUrl <String>]: Provides the URL to the Teams meeting options page for the specified meeting.
This link allows only the organizer to configure meeting settings.
              [MeetingSpokenLanguageTag <String>]: Specifies the spoken language used during the meeting for recording and transcription purposes.
              [MeetingType <String>]: onlineMeetingType
              [RecordAutomatically <Boolean?>]: Indicates whether to record the meeting automatically.
              [SensitivityLabelAssignment <IMicrosoftGraphOnlineMeetingSensitivityLabelAssignment>]: onlineMeetingSensitivityLabelAssignment
                [(Any) <Object>]: This indicates any property can be added to this object.
                [SensitivityLabelId <String>]: The ID of the sensitivity label that is applied to the Teams meeting.
              [ShareMeetingChatHistoryDefault <String>]: meetingChatHistoryDefaultMode
              [Subject <String>]: The subject of the online meeting.
              [VideoTeleconferenceId <String>]: The video teleconferencing ID.
Read-only.
              [WatermarkProtection <IMicrosoftGraphWatermarkProtectionValues>]: watermarkProtectionValues
                [(Any) <Object>]: This indicates any property can be added to this object.
                [IsEnabledForContentSharing <Boolean?>]: Indicates whether to apply a watermark to any shared content.
                [IsEnabledForVideo <Boolean?>]: Indicates whether to apply a watermark to everyone's video feed.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AttendeeReport <Byte[]>]: The content stream of the attendee report of a Microsoft Teams live event.
Read-only.
              [BroadcastSettings <IMicrosoftGraphBroadcastMeetingSettings>]: broadcastMeetingSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [AllowedAudience <String>]: broadcastMeetingAudience
                [Captions <IMicrosoftGraphBroadcastMeetingCaptionSettings>]: broadcastMeetingCaptionSettings
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [IsCaptionEnabled <Boolean?>]: Indicates whether captions are enabled for this Teams live event.
                  [SpokenLanguage <String>]: The spoken language.
                  [TranslationLanguages <String[]>]: The translation languages (choose up to 6).
                [IsAttendeeReportEnabled <Boolean?>]: Indicates whether attendee report is enabled for this Teams live event.
Default value is false.
                [IsQuestionAndAnswerEnabled <Boolean?>]: Indicates whether Q&A is enabled for this Teams live event.
Default value is false.
                [IsRecordingEnabled <Boolean?>]: Indicates whether recording is enabled for this Teams live event.
Default value is false.
                [IsVideoOnDemandEnabled <Boolean?>]: Indicates whether video on demand is enabled for this Teams live event.
Default value is false.
              [CreationDateTime <DateTime?>]: The meeting creation time in UTC.
Read-only.
              [EndDateTime <DateTime?>]: The meeting end time in UTC.
Required when you create an online meeting.
              [ExternalId <String>]: The external ID that is a custom identifier.
Optional.
              [IsBroadcast <Boolean?>]: Indicates whether this meeting is a Teams live event.
              [MeetingTemplateId <String>]: The ID of the meeting template.
              [Participants <IMicrosoftGraphMeetingParticipants>]: meetingParticipants
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Attendees <IMicrosoftGraphMeetingParticipantInfo[]>]: Information about the meeting attendees.
                  [Identity <IMicrosoftGraphIdentitySet>]: identitySet
                  [Role <String>]: onlineMeetingRole
                  [Upn <String>]: User principal name of the participant.
                [Organizer <IMicrosoftGraphMeetingParticipantInfo>]: meetingParticipantInfo
              [Recordings <IMicrosoftGraphCallRecording[]>]: The recordings of an online meeting.
Read-only.
              [StartDateTime <DateTime?>]: The meeting start time in UTC.
              [Transcripts <IMicrosoftGraphCallTranscript[]>]: The transcripts of an online meeting.
Read-only.
            [OtherMails <String[]>]: A list of other email addresses for the user; for example: ['bob@contoso.com', 'Robert@fabrikam.com'].
Can store up to 250 values, each with a limit of 250 characters.
NOTE: This property can't contain accent characters.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le, in, startsWith, endsWith, /$count eq 0, /$count ne 0).
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
            [Outlook <IMicrosoftGraphOutlookUser>]: outlookUser
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [MasterCategories <IMicrosoftGraphOutlookCategory[]>]: A list of categories defined for the user.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Color <String>]: categoryColor
                [DisplayName <String>]: A unique name that identifies a category in the user's mailbox.
After a category is created, the name cannot be changed.
Read-only.
            [OwnedDevices <IMicrosoftGraphDirectoryObject[]>]: Devices the user owns.
Read-only.
Nullable.
Supports $expand and $filter (/$count eq 0, /$count ne 0, /$count eq 1, /$count ne 1).
            [OwnedObjects <IMicrosoftGraphDirectoryObject[]>]: Directory objects the user owns.
Read-only.
Nullable.
Supports $expand, $select nested in $expand, and $filter (/$count eq 0, /$count ne 0, /$count eq 1, /$count ne 1).
            [PasswordPolicies <String>]: Specifies password policies for the user.
This value is an enumeration with one possible value being DisableStrongPassword, which allows weaker passwords than the default policy to be specified.
DisablePasswordExpiration can also be specified.
The two might be specified together; for example: DisablePasswordExpiration, DisableStrongPassword.
Requires $select to retrieve.
For more information on the default password policies, see Microsoft Entra password policies.
Supports $filter (ne, not, and eq on null values).
            [PasswordProfile <IMicrosoftGraphPasswordProfile>]: passwordProfile
              [(Any) <Object>]: This indicates any property can be added to this object.
              [ForceChangePasswordNextSignIn <Boolean?>]: true if the user must change their password on the next sign-in; otherwise false.
              [ForceChangePasswordNextSignInWithMfa <Boolean?>]: If true, at next sign-in, the user must perform a multifactor authentication (MFA) before being forced to change their password.
The behavior is identical to forceChangePasswordNextSignIn except that the user is required to first perform a multifactor authentication before password change.
After a password change, this property will be automatically reset to false.
If not set, default is false.
              [Password <String>]: The password for the user.
This property is required when a user is created.
It can be updated, but the user will be required to change the password on the next sign-in.
The password must satisfy minimum requirements as specified by the user's passwordPolicies property.
By default, a strong password is required.
            [PastProjects <String[]>]: A list for the user to enumerate their past projects.
Requires $select to retrieve.
            [People <IMicrosoftGraphPerson[]>]: People that are relevant to the user.
Read-only.
Nullable.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Birthday <String>]: The person's birthday.
              [CompanyName <String>]: The name of the person's company.
              [Department <String>]: The person's department.
              [DisplayName <String>]: The person's display name.
              [GivenName <String>]: The person's given name.
              [ImAddress <String>]: The instant message voice over IP (VOIP) session initiation protocol (SIP) address for the user.
Read-only.
              [IsFavorite <Boolean?>]: True if the user has flagged this person as a favorite.
              [JobTitle <String>]: The person's job title.
              [OfficeLocation <String>]: The location of the person's office.
              [PersonNotes <String>]: Free-form notes that the user has taken about this person.
              [PersonType <IMicrosoftGraphPersonType>]: personType
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Class <String>]: The type of data source, such as Person.
                [Subclass <String>]: The secondary type of data source, such as OrganizationUser.
              [Phones <IMicrosoftGraphPhone[]>]: The person's phone numbers.
              [PostalAddresses <IMicrosoftGraphLocation[]>]: The person's addresses.
              [Profession <String>]: The person's profession.
              [ScoredEmailAddresses <IMicrosoftGraphScoredEmailAddress[]>]: The person's email addresses.
                [Address <String>]: The email address.
                [ItemId <String>]: 
                [RelevanceScore <Double?>]: The relevance score of the email address.
A relevance score is used as a sort key, in relation to the other returned results.
A higher relevance score value corresponds to a more relevant result.
Relevance is determined by the user’s communication and collaboration patterns and business relationships.
                [SelectionLikelihood <String>]: selectionLikelihoodInfo
              [Surname <String>]: The person's surname.
              [UserPrincipalName <String>]: The user principal name (UPN) of the person.
The UPN is an Internet-style login name for the person based on the Internet standard RFC 822.
By convention, this should map to the person's email name.
The general format is alias@domain.
              [Websites <IMicrosoftGraphWebsite[]>]: The person's websites.
                [Address <String>]: The URL of the website.
                [DisplayName <String>]: The display name of the web site.
                [Type <String>]: websiteType
              [YomiCompany <String>]: The phonetic Japanese name of the person's company.
            [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: List all resource-specific permission grants of a user.
            [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
            [Photos <IMicrosoftGraphProfilePhoto[]>]: The collection of the user's profile photos in different sizes.
Read-only.
            [Planner <IMicrosoftGraphPlannerUser>]: plannerUser
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Plans <IMicrosoftGraphPlannerPlan[]>]: Read-only.
Nullable.
Returns the plannerTasks assigned to the user.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Buckets <IMicrosoftGraphPlannerBucket[]>]: Read-only.
Nullable.
Collection of buckets in the plan.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Name <String>]: Name of the bucket.
                  [OrderHint <String>]: Hint used to order items of this type in a list view.
For details about the supported format, see Using order hints in Planner.
                  [PlanId <String>]: Plan ID to which the bucket belongs.
                  [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
The collection of tasks in the bucket.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [ActiveChecklistItemCount <Int32?>]: Number of checklist items with value set to false, representing incomplete items.
                    [AppliedCategories <IMicrosoftGraphPlannerAppliedCategories>]: plannerAppliedCategories
                      [(Any) <Object>]: This indicates any property can be added to this object.
                    [AssignedToTaskBoardFormat <IMicrosoftGraphPlannerAssignedToTaskBoardTaskFormat>]: plannerAssignedToTaskBoardTaskFormat
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [OrderHintsByAssignee <IMicrosoftGraphPlannerOrderHintsByAssignee>]: plannerOrderHintsByAssignee
                        [(Any) <Object>]: This indicates any property can be added to this object.
                      [UnassignedOrderHint <String>]: Hint value used to order the task on the AssignedTo view of the Task Board when the task isn't assigned to anyone, or if the orderHintsByAssignee dictionary doesn't provide an order hint for the user the task is assigned to.
The format is defined as outlined here.
                    [AssigneePriority <String>]: Hint used to order items of this type in a list view.
The format is defined as outlined here.
                    [Assignments <IMicrosoftGraphPlannerAssignments>]: plannerAssignments
                      [(Any) <Object>]: This indicates any property can be added to this object.
                    [BucketId <String>]: Bucket ID to which the task belongs.
The bucket needs to be in the plan that the task is in.
It's 28 characters long and case-sensitive.
Format validation is done on the service.
                    [BucketTaskBoardFormat <IMicrosoftGraphPlannerBucketTaskBoardTaskFormat>]: plannerBucketTaskBoardTaskFormat
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [OrderHint <String>]: Hint used to order tasks in the bucket view of the task board.
For details about the supported format, see Using order hints in Planner.
                    [ChecklistItemCount <Int32?>]: Number of checklist items that are present on the task.
                    [CompletedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [CompletedDateTime <DateTime?>]: Read-only.
Date and time at which the 'percentComplete' of the task is set to '100'.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                    [ConversationThreadId <String>]: Thread ID of the conversation on the task.
This is the ID of the conversation thread object created in the group.
                    [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                    [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the task is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                    [Details <IMicrosoftGraphPlannerTaskDetails>]: plannerTaskDetails
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Checklist <IMicrosoftGraphPlannerChecklistItems>]: plannerChecklistItems
                        [(Any) <Object>]: This indicates any property can be added to this object.
                      [Description <String>]: Description of the task.
                      [PreviewType <String>]: plannerPreviewType
                      [References <IMicrosoftGraphPlannerExternalReferences>]: plannerExternalReferences
                        [(Any) <Object>]: This indicates any property can be added to this object.
                    [DueDateTime <DateTime?>]: Date and time at which the task is due.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
                    [HasDescription <Boolean?>]: Read-only.
Value is true if the details object of the task has a nonempty description and false otherwise.
                    [OrderHint <String>]: Hint used to order items of this type in a list view.
The format is defined as outlined here.
                    [PercentComplete <Int32?>]: Percentage of task completion.
When set to 100, the task is considered completed.
                    [PlanId <String>]: Plan ID to which the task belongs.
                    [PreviewType <String>]: plannerPreviewType
                    [Priority <Int32?>]: Priority of the task.
The valid range of values is between 0 and 10, with the increasing value being lower priority (0 has the highest priority and 10 has the lowest priority).
 Currently, Planner interprets values 0 and 1 as 'urgent', 2, 3 and 4 as 'important', 5, 6, and 7 as 'medium', and 8, 9, and 10 as 'low'.
 Additionally, Planner sets the value 1 for 'urgent', 3 for 'important', 5 for 'medium', and 9 for 'low'.
                    [ProgressTaskBoardFormat <IMicrosoftGraphPlannerProgressTaskBoardTaskFormat>]: plannerProgressTaskBoardTaskFormat
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [OrderHint <String>]: Hint value used to order the task on the progress view of the task board.
For details about the supported format, see Using order hints in Planner.
                    [ReferenceCount <Int32?>]: Number of external references that exist on the task.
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
                [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [CreatedDateTime <DateTime?>]: Read-only.
Date and time at which the plan is created.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z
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
                  [SharedWith <IMicrosoftGraphPlannerUserIds>]: plannerUserIds
                    [(Any) <Object>]: This indicates any property can be added to this object.
                [Owner <String>]: Use the container property instead.
ID of the group that owns the plan.
After it's set, this property can’t be updated.
This property won't return a valid group ID if the container of the plan isn't a group.
                [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
Collection of tasks in the plan.
                [Title <String>]: Required.
Title of the plan.
              [Tasks <IMicrosoftGraphPlannerTask[]>]: Read-only.
Nullable.
Returns the plannerPlans shared with the user.
            [PostalCode <String>]: The postal code for the user's postal address.
The postal code is specific to the user's country or region.
In the United States of America, this attribute contains the ZIP code.
Maximum length is 40 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [PreferredDataLocation <String>]: The preferred data location for the user.
For more information, see OneDrive Online Multi-Geo.
            [PreferredLanguage <String>]: The preferred language for the user.
The preferred language format is based on RFC 4646.
The name is a combination of an ISO 639 two-letter lowercase culture code associated with the language, and an ISO 3166 two-letter uppercase subculture code associated with the country or region.
Example: 'en-US', or 'es-ES'.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values)
            [PreferredName <String>]: The preferred name for the user.
Not Supported.
This attribute returns an empty string.Requires $select to retrieve.
            [Presence <IMicrosoftGraphPresence>]: presence
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Activity <String>]: The supplemental information to a user's availability.
Possible values are Available, Away, BeRightBack, Busy, DoNotDisturb, Offline, OutOfOffice, PresenceUnknown.
              [Availability <String>]: The base presence information for a user.
Possible values are Available, Away, BeRightBack, Busy, DoNotDisturb, Focusing, InACall, InAMeeting, Offline, Presenting, PresenceUnknown.
              [OutOfOfficeSettings <IMicrosoftGraphOutOfOfficeSettings>]: outOfOfficeSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [IsOutOfOffice <Boolean?>]: If true, either of the following is met:The current time falls within the out-of-office window configured in Outlook or Teams.An event marked as 'Show as Out of Office' appears on the user's calendar.Otherwise, false.
                [Message <String>]: The out-of-office message configured by the user in the Outlook client (Automatic replies) or the Teams client (Schedule out of office).
              [StatusMessage <IMicrosoftGraphPresenceStatusMessage>]: presenceStatusMessage
                [(Any) <Object>]: This indicates any property can be added to this object.
                [ExpiryDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                [Message <IMicrosoftGraphItemBody>]: itemBody
                [PublishedDateTime <DateTime?>]: Time in which the status message was published.Read-only.publishedDateTime isn't available when you request the presence of another user.
              [WorkLocation <IMicrosoftGraphUserWorkLocation>]: userWorkLocation
                [(Any) <Object>]: This indicates any property can be added to this object.
                [PlaceId <String>]: Identifier of the place, if applicable.
                [Source <String>]: workLocationSource
                [WorkLocationType <String>]: workLocationType
            [Print <IMicrosoftGraphUserPrint>]: userPrint
              [(Any) <Object>]: This indicates any property can be added to this object.
              [RecentPrinterShares <IMicrosoftGraphPrinterShare[]>]: 
                [Capabilities <IMicrosoftGraphPrinterCapabilities>]: printerCapabilities
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [BottomMargins <Int32[]>]: A list of supported bottom margins(in microns) for the printer.
                  [Collation <Boolean?>]: True if the printer supports collating when printing muliple copies of a multi-page document; false otherwise.
                  [ColorModes <String[]>]: The color modes supported by the printer.
Valid values are described in the following table.
                  [ContentTypes <String[]>]: A list of supported content (MIME) types that the printer supports.
It is not guaranteed that the Universal Print service supports printing all of these MIME types.
                  [CopiesPerJob <IMicrosoftGraphIntegerRange>]: integerRange
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [End <Int64?>]: The inclusive upper bound of the integer range.
                    [Start <Int64?>]: The inclusive lower bound of the integer range.
                  [Dpis <Int32[]>]: The list of print resolutions in DPI that are supported by the printer.
                  [DuplexModes <String[]>]: The list of duplex modes that are supported by the printer.
Valid values are described in the following table.
                  [FeedOrientations <String[]>]: The list of feed orientations that are supported by the printer.
                  [Finishings <String[]>]: Finishing processes the printer supports for a printed document.
                  [InputBins <String[]>]: Supported input bins for the printer.
                  [IsColorPrintingSupported <Boolean?>]: True if color printing is supported by the printer; false otherwise.
Read-only.
                  [IsPageRangeSupported <Boolean?>]: True if the printer supports printing by page ranges; false otherwise.
                  [LeftMargins <Int32[]>]: A list of supported left margins(in microns) for the printer.
                  [MediaColors <String[]>]: The media (for example, paper) colors supported by the printer.
                  [MediaSizes <String[]>]: The media sizes supported by the printer.
Supports standard size names for ISO and ANSI media sizes.
For the list of supported values, see mediaSizes values.
                  [MediaTypes <String[]>]: The media types supported by the printer.
                  [MultipageLayouts <String[]>]: The presentation directions supported by the printer.
Supported values are described in the following table.
                  [Orientations <String[]>]: The print orientations supported by the printer.
Valid values are described in the following table.
                  [OutputBins <String[]>]: The printer's supported output bins (trays).
                  [PagesPerSheet <Int32[]>]: Supported number of Input Pages to impose upon a single Impression.
                  [Qualities <String[]>]: The print qualities supported by the printer.
                  [RightMargins <Int32[]>]: A list of supported right margins(in microns) for the printer.
                  [Scalings <String[]>]: Supported print scalings.
                  [SupportsFitPdfToPage <Boolean?>]: True if the printer supports scaling PDF pages to match the print media size; false otherwise.
                  [TopMargins <Int32[]>]: A list of supported top margins(in microns) for the printer.
                [Defaults <IMicrosoftGraphPrinterDefaults>]: printerDefaults
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [ColorMode <String>]: printColorMode
                  [ContentType <String>]: The default content (MIME) type to use when processing documents.
                  [CopiesPerJob <Int32?>]: The default number of copies printed per job.
                  [Dpi <Int32?>]: The default resolution in DPI to use when printing the job.
                  [DuplexMode <String>]: printDuplexMode
                  [Finishings <String[]>]: The default set of finishings to apply to print jobs.
Valid values are described in the following table.
                  [FitPdfToPage <Boolean?>]: The default fitPdfToPage setting.
True to fit each page of a PDF document to a physical sheet of media; false to let the printer decide how to lay out impressions.
                  [InputBin <String>]: The default input bin that serves as the paper source.
                  [MediaColor <String>]: The default media (such as paper) color to print the document on.
                  [MediaSize <String>]: The default media size to use.
Supports standard size names for ISO and ANSI media sizes.
Valid values are listed in the printerCapabilities topic.
                  [MediaType <String>]: The default media (such as paper) type to print the document on.
                  [MultipageLayout <String>]: printMultipageLayout
                  [Orientation <String>]: printOrientation
                  [OutputBin <String>]: The default output bin to place completed prints into.
See the printer's capabilities for a list of supported output bins.
                  [PagesPerSheet <Int32?>]: The default number of document pages to print on each sheet.
                  [Quality <String>]: printQuality
                  [Scaling <String>]: printScaling
                [DisplayName <String>]: The name of the printer/printerShare.
                [IsAcceptingJobs <Boolean?>]: Specifies whether the printer/printerShare is currently accepting new print jobs.
                [Jobs <IMicrosoftGraphPrintJob[]>]: The list of jobs that are queued for printing by the printer/printerShare.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AcknowledgedDateTime <DateTime?>]: The dateTimeOffset when the job was acknowledged.
Read-only.
                  [Configuration <IMicrosoftGraphPrintJobConfiguration>]: printJobConfiguration
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Collate <Boolean?>]: Whether the printer should collate pages wehen printing multiple copies of a multi-page document.
                    [ColorMode <String>]: printColorMode
                    [Copies <Int32?>]: The number of copies that should be printed.
Read-only.
                    [Dpi <Int32?>]: The resolution to use when printing the job, expressed in dots per inch (DPI).
Read-only.
                    [DuplexMode <String>]: printDuplexMode
                    [FeedOrientation <String>]: printerFeedOrientation
                    [Finishings <String[]>]: Finishing processes to use when printing.
                    [FitPdfToPage <Boolean?>]: True to fit each page of a PDF document to a physical sheet of media; false to let the printer decide how to lay out impressions.
                    [InputBin <String>]: The input bin (tray) to use when printing.
See the printer's capabilities for a list of supported input bins.
                    [Margin <IMicrosoftGraphPrintMargin>]: printMargin
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Bottom <Int32?>]: The margin in microns from the bottom edge.
                      [Left <Int32?>]: The margin in microns from the left edge.
                      [Right <Int32?>]: The margin in microns from the right edge.
                      [Top <Int32?>]: The margin in microns from the top edge.
                    [MediaSize <String>]: The media size to use when printing.
Supports standard size names for ISO and ANSI media sizes.
Valid values listed in the printerCapabilities topic.
                    [MediaType <String>]: The default media (such as paper) type to print the document on.
                    [MultipageLayout <String>]: printMultipageLayout
                    [Orientation <String>]: printOrientation
                    [OutputBin <String>]: The output bin to place completed prints into.
See the printer's capabilities for a list of supported output bins.
                    [PageRanges <IMicrosoftGraphIntegerRange[]>]: The page ranges to print.
Read-only.
                    [PagesPerSheet <Int32?>]: The number of document pages to print on each sheet.
                    [Quality <String>]: printQuality
                    [Scaling <String>]: printScaling
                  [CreatedBy <IMicrosoftGraphUserIdentity>]: userIdentity
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [DisplayName <String>]: The display name of the identity.For drive items, the display name might not always be available or up to date.
For example, if a user changes their display name the API might show the new value in a future response, but the items associated with the user don't show up as changed when using delta.
                    [Id <String>]: Unique identifier for the identity or actor.
For example, in the access reviews decisions API, this property might record the id of the principal, that is, the group, user, or application that's subject to review.
                    [IPAddress <String>]: Indicates the client IP address associated with the user performing the activity (audit log only).
                    [UserPrincipalName <String>]: The userPrincipalName attribute of the user.
                  [CreatedDateTime <DateTime?>]: The DateTimeOffset when the job was created.
Read-only.
                  [Documents <IMicrosoftGraphPrintDocument[]>]: 
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [ContentType <String>]: The document's content (MIME) type.
Read-only.
                    [DisplayName <String>]: The document's name.
Read-only.
                    [DownloadedDateTime <DateTime?>]: The time the document was downloaded.
Read-only
                    [Size <Int64?>]: The document's size in bytes.
Read-only.
                    [UploadedDateTime <DateTime?>]: The time the document was uploaded.
Read-only
                  [ErrorCode <Int32?>]: The error code of the print job.
Read-only.
                  [IsFetchable <Boolean?>]: If true, document can be fetched by printer.
                  [RedirectedFrom <String>]: Contains the source job URL, if the job has been redirected from another printer.
                  [RedirectedTo <String>]: Contains the destination job URL, if the job has been redirected to another printer.
                  [Status <IMicrosoftGraphPrintJobStatus>]: printJobStatus
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [Description <String>]: A human-readable description of the print job's current processing state.
Read-only.
                    [Details <String[]>]: Additional details for print job state.
Valid values are described in the following table.
Read-only.
                    [IsAcquiredByPrinter <Boolean?>]: True if the job was acknowledged by a printer; false otherwise.
Read-only.
                    [State <String>]: printJobProcessingState
                  [Tasks <IMicrosoftGraphPrintTask[]>]: A list of printTasks that were triggered by this print job.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Definition <IMicrosoftGraphPrintTaskDefinition>]: printTaskDefinition
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [CreatedBy <IMicrosoftGraphAppIdentity>]: appIdentity
                        [(Any) <Object>]: This indicates any property can be added to this object.
                        [AppId <String>]: Refers to the unique ID representing application in Microsoft Entra ID.
                        [DisplayName <String>]: Refers to the application name displayed in the Microsoft Entra admin center.
                        [ServicePrincipalId <String>]: Refers to the unique ID for the service principal in Microsoft Entra ID.
                        [ServicePrincipalName <String>]: Refers to the Service Principal Name is the Application name in the tenant.
                      [DisplayName <String>]: The name of the printTaskDefinition.
                      [Tasks <IMicrosoftGraphPrintTask[]>]: A list of tasks that have been created based on this definition.
The list includes currently running tasks and recently completed tasks.
Read-only.
                    [ParentUrl <String>]: The URL for the print entity that triggered this task.
For example, https://graph.microsoft.com/v1.0/print/printers/{printerId}/jobs/{jobId}.
Read-only.
                    [Status <IMicrosoftGraphPrintTaskStatus>]: printTaskStatus
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Description <String>]: A human-readable description of the current processing state of the printTask.
                      [State <String>]: printTaskProcessingState
                    [Trigger <IMicrosoftGraphPrintTaskTrigger>]: printTaskTrigger
                      [(Any) <Object>]: This indicates any property can be added to this object.
                      [Id <String>]: The unique identifier for an entity.
Read-only.
                      [Definition <IMicrosoftGraphPrintTaskDefinition>]: printTaskDefinition
                      [Event <String>]: printEvent
                [Location <IMicrosoftGraphPrinterLocation>]: printerLocation
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [AltitudeInMeters <Int32?>]: The altitude, in meters, that the printer is located at.
                  [Building <String>]: The building that the printer is located in.
                  [City <String>]: The city that the printer is located in.
                  [CountryOrRegion <String>]: The country or region that the printer is located in.
                  [Floor <String>]: The floor that the printer is located on.
Only numerical values are supported right now.
                  [FloorDescription <String>]: The description of the floor that the printer is located on.
                  [Latitude <Double?>]: The latitude that the printer is located at.
                  [Longitude <Double?>]: The longitude that the printer is located at.
                  [Organization <String[]>]: The organizational hierarchy that the printer belongs to.
The elements should be in hierarchical order.
                  [PostalCode <String>]: The postal code that the printer is located in.
                  [RoomDescription <String>]: The description of the room that the printer is located in.
                  [RoomName <String>]: The room that the printer is located in.
Only numerical values are supported right now.
                  [Site <String>]: The site that the printer is located in.
                  [StateOrProvince <String>]: The state or province that the printer is located in.
                  [StreetAddress <String>]: The street address where the printer is located.
                  [Subdivision <String[]>]: The subdivision that the printer is located in.
The elements should be in hierarchical order.
                  [Subunit <String[]>]: 
                [Manufacturer <String>]: The manufacturer of the printer/printerShare.
                [Model <String>]: The model name of the printer/printerShare.
                [Status <IMicrosoftGraphPrinterStatus>]: printerStatus
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Description <String>]: A human-readable description of the printer's current processing state.
Read-only.
                  [Details <String[]>]: The list of details describing why the printer is in the current state.
Valid values are described in the following table.
Read-only.
                  [State <String>]: printerProcessingState
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [AllowAllUsers <Boolean?>]: If true, all users and groups will be granted access to this printer share.
This supersedes the allow lists defined by the allowedUsers and allowedGroups navigation properties.
                [AllowedGroups <IMicrosoftGraphGroup[]>]: The groups whose users have access to print using the printer.
                [AllowedUsers <IMicrosoftGraphUser[]>]: The users who have access to print using the printer.
                [CreatedDateTime <DateTime?>]: The DateTimeOffset when the printer share was created.
Read-only.
                [Printer <IMicrosoftGraphPrinter>]: printer
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Capabilities <IMicrosoftGraphPrinterCapabilities>]: printerCapabilities
                  [Defaults <IMicrosoftGraphPrinterDefaults>]: printerDefaults
                  [DisplayName <String>]: The name of the printer/printerShare.
                  [IsAcceptingJobs <Boolean?>]: Specifies whether the printer/printerShare is currently accepting new print jobs.
                  [Jobs <IMicrosoftGraphPrintJob[]>]: The list of jobs that are queued for printing by the printer/printerShare.
                  [Location <IMicrosoftGraphPrinterLocation>]: printerLocation
                  [Manufacturer <String>]: The manufacturer of the printer/printerShare.
                  [Model <String>]: The model name of the printer/printerShare.
                  [Status <IMicrosoftGraphPrinterStatus>]: printerStatus
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Connectors <IMicrosoftGraphPrintConnector[]>]: The connectors that are associated with the printer.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [AppVersion <String>]: The connector's version.
                    [DisplayName <String>]: The name of the connector.
                    [FullyQualifiedDomainName <String>]: The connector machine's hostname.
                    [Location <IMicrosoftGraphPrinterLocation>]: printerLocation
                    [OperatingSystem <String>]: The connector machine's operating system version.
                    [RegisteredDateTime <DateTime?>]: The DateTimeOffset when the connector was registered.
                  [HasPhysicalDevice <Boolean?>]: True if the printer has a physical device for printing.
Read-only.
                  [IsShared <Boolean?>]: True if the printer is shared; false otherwise.
Read-only.
                  [LastSeenDateTime <DateTime?>]: The most recent dateTimeOffset when a printer interacted with Universal Print.
Read-only.
                  [RegisteredDateTime <DateTime?>]: The DateTimeOffset when the printer was registered.
Read-only.
                  [Shares <IMicrosoftGraphPrinterShare[]>]: The list of printerShares that are associated with the printer.
Currently, only one printerShare can be associated with the printer.
Read-only.
Nullable.
                  [TaskTriggers <IMicrosoftGraphPrintTaskTrigger[]>]: A list of task triggers that are associated with the printer.
                [ViewPoint <IMicrosoftGraphPrinterShareViewpoint>]: printerShareViewpoint
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [LastUsedDateTime <DateTime?>]: Date and time when the printer was last used by the signed-in user.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
            [ProvisionedPlans <IMicrosoftGraphProvisionedPlan[]>]: The plans that are provisioned for the user.
Read-only.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le).
              [CapabilityStatus <String>]: Condition of the capability assignment.
The possible values are Enabled, Warning, Suspended, Deleted, LockedOut.
See a detailed description of each value.
              [ProvisioningStatus <String>]: The possible values are:Success - Service is fully provisioned.Disabled - Service is disabled.Error - The service plan isn't provisioned and is in an error state.PendingInput - The service isn't provisioned and is awaiting service confirmation.PendingActivation - The service is provisioned but requires explicit activation by an administrator (for example, Intune_O365 service plan)PendingProvisioning - Microsoft has added a new service to the product SKU and it isn't activated in the tenant.
              [Service <String>]: The name of the service; for example, 'AccessControlS2S'.
            [ProxyAddresses <String[]>]: For example: ['SMTP: bob@contoso.com', 'smtp: bob@sales.contoso.com'].
Changes to the mail property update this collection to include the value as an SMTP address.
For more information, see mail and proxyAddresses properties.
The proxy address prefixed with SMTP (capitalized) is the primary proxy address, while those addresses prefixed with smtp are the secondary proxy addresses.
For Azure AD B2C accounts, this property has a limit of 10 unique addresses.
Read-only in Microsoft Graph; you can update this property only through the Microsoft 365 admin center.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, not, ge, le, startsWith, endsWith, /$count eq 0, /$count ne 0).
            [RegisteredDevices <IMicrosoftGraphDirectoryObject[]>]: Devices that are registered for the user.
Read-only.
Nullable.
Supports $expand and returns up to 100 objects.
            [Responsibilities <String[]>]: A list for the user to enumerate their responsibilities.
Requires $select to retrieve.
            [Schools <String[]>]: A list for the user to enumerate the schools they attended.
Requires $select to retrieve.
            [ScopedRoleMemberOf <IMicrosoftGraphScopedRoleMembership[]>]: 
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AdministrativeUnitId <String>]: Unique identifier for the administrative unit that the directory role is scoped to
              [RoleId <String>]: Unique identifier for the directory role that the member is in.
              [RoleMemberInfo <IMicrosoftGraphIdentity>]: identity
            [SecurityIdentifier <String>]: Security identifier (SID) of the user, used in Windows scenarios.
Read-only.
Returned by default.
Supports $select and $filter (eq, not, ge, le, startsWith).
            [ServiceProvisioningErrors <IMicrosoftGraphServiceProvisioningError[]>]: Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.
 Supports $filter (eq, not, for isResolved and serviceInstance).
              [CreatedDateTime <DateTime?>]: The date and time at which the error occurred.
              [IsResolved <Boolean?>]: Indicates whether the error has been attended to.
              [ServiceInstance <String>]: Qualified service instance (for example, 'SharePoint/Dublin') that published the service error information.
            [Settings <IMicrosoftGraphUserSettings>]: userSettings
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [ContributionToContentDiscoveryAsOrganizationDisabled <Boolean?>]: Reflects the organization level setting controlling delegate access to the trending API.
When set to true, the organization doesn't have access to Office Delve.
The relevancy of the content displayed in Microsoft 365, for example in Suggested sites in SharePoint Home and the Discover view in OneDrive for work or school is affected for the whole organization.
This setting is read-only and can only be changed by administrators in the SharePoint admin center.
              [ContributionToContentDiscoveryDisabled <Boolean?>]: When set to true, the delegate access to the user's trending API is disabled.
When set to true, documents in the user's Office Delve are disabled.
When set to true, the relevancy of the content displayed in Microsoft 365, for example in Suggested sites in SharePoint Home and the Discover view in OneDrive for work or school is affected.
Users can control this setting in Office Delve.
              [Exchange <IMicrosoftGraphExchangeSettings>]: exchangeSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [PrimaryMailboxId <String>]: The unique identifier for the user's primary mailbox.
              [ItemInsights <IMicrosoftGraphUserInsightsSettings>]: userInsightsSettings
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [IsEnabled <Boolean?>]: True if the user's itemInsights and meeting hours insights are enabled; false if the user's itemInsights and meeting hours insights are disabled.
The default value is true.
Optional.
              [ShiftPreferences <IMicrosoftGraphShiftPreferences>]: shiftPreferences
                [(Any) <Object>]: This indicates any property can be added to this object.
                [CreatedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Availability <IMicrosoftGraphShiftAvailability[]>]: Availability of the user to be scheduled for work and its recurrence pattern.
                  [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
                  [TimeSlots <IMicrosoftGraphTimeRange[]>]: The time slot(s) preferred by the user.
                    [EndTime <String>]: End time for the time range.
                    [StartTime <String>]: Start time for the time range.
                  [TimeZone <String>]: Specifies the time zone for the indicated time.
              [Storage <IMicrosoftGraphUserStorage>]: userStorage
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Quota <IMicrosoftGraphUnifiedStorageQuota>]: unifiedStorageQuota
                  [(Any) <Object>]: This indicates any property can be added to this object.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [Deleted <Int64?>]: 
                  [ManageWebUrl <String>]: 
                  [Remaining <Int64?>]: 
                  [Services <IMicrosoftGraphServiceStorageQuotaBreakdown[]>]: 
                    [DisplayName <String>]: 
                    [ManageWebUrl <String>]: 
                    [Used <Int64?>]: 
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                  [State <String>]: 
                  [Total <Int64?>]: 
                  [Used <Int64?>]: 
              [Windows <IMicrosoftGraphWindowsSetting[]>]: The Windows settings of the user stored in the cloud.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Instances <IMicrosoftGraphWindowsSettingInstance[]>]: A collection of setting values for a given windowsSetting.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [CreatedDateTime <DateTime?>]: Set by the server.
Represents the dateTime in UTC when the object was created on the server.
                  [ExpirationDateTime <DateTime?>]: Set by the server.
The object expires at the specified dateTime in UTC, making it unavailable after that time.
                  [LastModifiedDateTime <DateTime?>]: Set by the server if not provided in the request from the Windows client device.
Refers to the user's Windows device that modified the object at the specified dateTime in UTC.
                  [Payload <String>]: Base64-encoded JSON setting value.
                [PayloadType <String>]: The type of setting payloads contained in the instances navigation property.
                [SettingType <String>]: windowsSettingType
                [WindowsDeviceId <String>]: A unique identifier for the device the setting might belong to if it is of the settingType backup.
              [WorkHoursAndLocations <IMicrosoftGraphWorkHoursAndLocationsSetting>]: workHoursAndLocationsSetting
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [MaxSharedWorkLocationDetails <String>]: maxWorkLocationDetails
                [Occurrences <IMicrosoftGraphWorkPlanOccurrence[]>]: Collection of work plan occurrences.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [PlaceId <String>]: Identifier of a place from the Microsoft Graph Places Directory API.
Only applicable when workLocationType is set to office.
                  [RecurrenceId <String>]: The identifier of the parent recurrence pattern that generated this occurrence.
The value is null for time-off occurrences because they don't have a parent recurrence.
                  [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [TimeOffDetails <IMicrosoftGraphTimeOffDetails>]: timeOffDetails
                    [(Any) <Object>]: This indicates any property can be added to this object.
                    [IsAllDay <Boolean?>]: Indicates whether the time-off entry spans the entire day.
                    [Subject <String>]: The subject or reason for the time-off entry.
                  [WorkLocationType <String>]: workLocationType
                [Recurrences <IMicrosoftGraphWorkPlanRecurrence[]>]: Collection of recurring work plans defined by the user.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [End <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [PlaceId <String>]: Identifier of a place from the Microsoft Graph Places Directory API.
Only applicable when workLocationType is set to office.
                  [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
                  [Start <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [WorkLocationType <String>]: workLocationType
            [ShowInAddressList <Boolean?>]: Do not use in Microsoft Graph.
Manage this property through the Microsoft 365 admin center instead.
Represents whether the user should be included in the Outlook global address list.
See Known issue.
            [SignInActivity <IMicrosoftGraphSignInActivity>]: signInActivity
              [(Any) <Object>]: This indicates any property can be added to this object.
              [LastNonInteractiveSignInDateTime <DateTime?>]: The last non-interactive sign-in date for a specific user.
You can use this field to calculate the last time a client attempted (either successfully or unsuccessfully) to sign in to the directory on behalf of a user.
Because some users may use clients to access tenant resources rather than signing into your tenant directly, you can use the non-interactive sign-in date to along with lastSignInDateTime to identify inactive users.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Microsoft Entra ID maintains non-interactive sign-ins going back to May 2020.
For more information about using the value of this property, see Manage inactive user accounts in Microsoft Entra ID.
              [LastNonInteractiveSignInRequestId <String>]: Request identifier of the last non-interactive sign-in performed by this user.
              [LastSignInDateTime <DateTime?>]: The last interactive sign-in date and time for a specific user.
This property records the last time a user attempted an interactive sign-in to the directory—whether the attempt was successful or not.
Note: Since unsuccessful attempts are also logged, this value might not accurately reflect actual system usage.
For tracking actual account access, please use the lastSuccessfulSignInDateTime property.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
              [LastSignInRequestId <String>]: Request identifier of the last interactive sign-in performed by this user.
              [LastSuccessfulSignInDateTime <DateTime?>]: The date and time of the user's most recent successful interactive or non-interactive sign-in.
Use this property if you need to determine when the account was truly accessed.
This field can be used to build reports, such as inactive users.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
Microsoft Entra ID maintains interactive sign-ins going back to April 2020.
For more information about using the value of this property, see Manage inactive user accounts in Microsoft Entra ID.
              [LastSuccessfulSignInRequestId <String>]: The request ID of the last successful sign-in.
            [SignInSessionsValidFromDateTime <DateTime?>]: Any refresh tokens or session tokens (session cookies) issued before this time are invalid.
Applications get an error when using an invalid refresh or session token to acquire a delegated access token (to access APIs such as Microsoft Graph).
If this happens, the application needs to acquire a new refresh token by requesting the authorized endpoint.
Read-only.
Use revokeSignInSessions to reset.
Requires $select to retrieve.
            [Skills <String[]>]: A list for the user to enumerate their skills.
Requires $select to retrieve.
            [Solutions <IMicrosoftGraphUserSolutionRoot>]: userSolutionRoot
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [WorkingTimeSchedule <IMicrosoftGraphWorkingTimeSchedule>]: workingTimeSchedule
                [(Any) <Object>]: This indicates any property can be added to this object.
                [Id <String>]: The unique identifier for an entity.
Read-only.
            [SponsorOf <IMicrosoftGraphDirectoryObject[]>]: Directory objects that this user sponsors, such as guest users, agent users, agent blueprints, agent blueprint principals, and agent identities.
If the user is a member of a group that's a sponsor, the objects sponsored by that group are also included.
Read-only.
Nullable.
Supports $filter, $count, $select, $expand, $top, and $skip.
            [Sponsors <IMicrosoftGraphDirectoryObject[]>]: The users and groups responsible for this guest's privileges in the tenant and keeping the guest's information and access updated.
(HTTP Methods: GET, POST, DELETE.).
Supports $expand.
            [State <String>]: The state or province in the user's address.
Maximum length is 128 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [StreetAddress <String>]: The street address of the user's place of business.
Maximum length is 1,024 characters.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [Surname <String>]: The user's surname (family name or last name).
Maximum length is 64 characters.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [Teamwork <IMicrosoftGraphUserTeamwork>]: userTeamwork
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [AssociatedTeams <IMicrosoftGraphAssociatedTeamInfo[]>]: The list of associatedTeamInfo objects that a user is associated with.
                [DisplayName <String>]: The name of the team.
                [Team <IMicrosoftGraphTeam>]: team
                [TenantId <String>]: The ID of the Microsoft Entra tenant.
                [Id <String>]: The unique identifier for an entity.
Read-only.
              [InstalledApps <IMicrosoftGraphUserScopeTeamsAppInstallation[]>]: The apps installed in the personal scope of this user.
                [ConsentedPermissionSet <IMicrosoftGraphTeamsAppPermissionSet>]: teamsAppPermissionSet
                [TeamsApp <IMicrosoftGraphTeamsApp>]: teamsApp
                [TeamsAppDefinition <IMicrosoftGraphTeamsAppDefinition>]: teamsAppDefinition
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [Chat <IMicrosoftGraphChat>]: chat
              [Locale <String>]: Represents the location that a user selected in Microsoft Teams and doesn't follow the Office's locale setting.
A user's locale is represented by their preferred language and country or region.
For example, en-us.
The language component follows two-letter codes as defined in ISO 639-1, and the country component follows two-letter codes as defined in ISO 3166-1 alpha-2.
              [Region <String>]: Represents the region of the organization or the user.
For users with multigeo licenses, the property contains the user's region (if available).
For users without multigeo licenses, the property contains the organization's region.The region value can be any region supported by the Teams payload.
The possible values are: Americas, Europe and MiddleEast, Asia Pacific, UAE, Australia, Brazil, Canada, Switzerland, Germany, France, India, Japan, South Korea, Norway, Singapore, United Kingdom, South Africa, Sweden, Qatar, Poland, Italy, Israel, Spain, Mexico, USGov Community Cloud, USGov Community Cloud High, USGov Department of Defense, and China.
            [Todo <IMicrosoftGraphTodo>]: todo
              [(Any) <Object>]: This indicates any property can be added to this object.
              [Id <String>]: The unique identifier for an entity.
Read-only.
              [Lists <IMicrosoftGraphTodoTaskList[]>]: The task lists in the users mailbox.
                [Id <String>]: The unique identifier for an entity.
Read-only.
                [DisplayName <String>]: The name of the task list.
                [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the task list.
Nullable.
                [IsOwner <Boolean?>]: True if the user is owner of the given task list.
                [IsShared <Boolean?>]: True if the task list is shared with other users
                [Tasks <IMicrosoftGraphTodoTask[]>]: The tasks in this task list.
Read-only.
Nullable.
                  [Id <String>]: The unique identifier for an entity.
Read-only.
                  [AttachmentSessions <IMicrosoftGraphAttachmentSession[]>]: 
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [Content <Byte[]>]: The content streams that are uploaded.
                    [ExpirationDateTime <DateTime?>]: The date and time in UTC when the upload session will expire.
The complete file must be uploaded before this expiration time is reached.
                    [NextExpectedRanges <String[]>]: Indicates a single value {start} that represents the location in the file where the next upload should begin.
                  [Attachments <IMicrosoftGraphAttachmentBase[]>]: A collection of file attachments for the task.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [ContentType <String>]: The MIME type.
                    [LastModifiedDateTime <DateTime?>]: The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2014 is 2014-01-01T00:00:00Z.
                    [Name <String>]: The display name of the attachment.
This doesn't need to be the actual file name.
                    [Size <Int32?>]: The length of the attachment in bytes.
                  [Body <IMicrosoftGraphItemBody>]: itemBody
                  [BodyLastModifiedDateTime <DateTime?>]: The date and time when the task body was last modified.
By default, it is in UTC.
You can provide a custom time zone in the request header.
The property value uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2020 would look like this: '2020-01-01T00:00:00Z'.
                  [Categories <String[]>]: The categories associated with the task.
Each category corresponds to the displayName property of an outlookCategory that the user has defined.
                  [ChecklistItems <IMicrosoftGraphChecklistItem[]>]: A collection of checklistItems linked to a task.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [CheckedDateTime <DateTime?>]: The date and time when the checklistItem was finished.
                    [CreatedDateTime <DateTime?>]: The date and time when the checklistItem was created.
                    [DisplayName <String>]: Indicates the title of the checklistItem.
                    [IsChecked <Boolean?>]: State that indicates whether the item is checked off or not.
                  [CompletedDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [CreatedDateTime <DateTime?>]: The date and time when the task was created.
By default, it is in UTC.
You can provide a custom time zone in the request header.
The property value uses ISO 8601 format.
For example, midnight UTC on Jan 1, 2020 would look like this: '2020-01-01T00:00:00Z'.
                  [DueDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the task.
Nullable.
                  [HasAttachments <Boolean?>]: Indicates whether the task has attachments.
                  [Importance <String>]: importance
                  [IsReminderOn <Boolean?>]: Set to true if an alert is set to remind the user of the task.
                  [LastModifiedDateTime <DateTime?>]: The date and time when the task was last modified.
By default, it is in UTC.
You can provide a custom time zone in the request header.
The property value uses ISO 8601 format and is always in UTC time.
For example, midnight UTC on Jan 1, 2020 would look like this: '2020-01-01T00:00:00Z'.
                  [LinkedResources <IMicrosoftGraphLinkedResource[]>]: A collection of resources linked to the task.
                    [Id <String>]: The unique identifier for an entity.
Read-only.
                    [ApplicationName <String>]: The app name of the source that sends the linkedResource.
                    [DisplayName <String>]: The title of the linkedResource.
                    [ExternalId <String>]: ID of the object that is associated with this task on the third-party/partner system.
                    [WebUrl <String>]: Deep link to the linkedResource.
                  [Recurrence <IMicrosoftGraphPatternedRecurrence>]: patternedRecurrence
                  [ReminderDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [StartDateTime <IMicrosoftGraphDateTimeZone>]: dateTimeTimeZone
                  [Status <String>]: taskStatus
                  [Title <String>]: A brief description of the task.
                [WellknownListName <String>]: wellknownListName
            [TransitiveMemberOf <IMicrosoftGraphDirectoryObject[]>]: The groups, including nested groups, and directory roles that a user is a member of.
Nullable.
            [UsageLocation <String>]: A two-letter country code (ISO standard 3166).
Required for users that are assigned licenses due to legal requirements to check for availability of services in countries/regions.
Examples include: US, JP, and GB.
Not nullable.
Requires $select to retrieve.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
            [UserPrincipalName <String>]: The user principal name (UPN) of the user.
The UPN is an Internet-style sign-in name for the user based on the Internet standard RFC 822.
By convention, this value should map to the user's email name.
The general format is alias@domain, where the domain must be present in the tenant's collection of verified domains.
This property is required when a user is created.
The verified domains for the tenant can be accessed from the verifiedDomains property of organization.NOTE: This property can't contain accent characters.
Only the following characters are allowed A - Z, a - z, 0 - 9, ', ., -, _, !, #, ^, ~,
 
For the complete list of allowed characters, see username policies.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, endsWith) and $orderby.
This property is subject to sensitive action restrictions; only specific privileged administrator roles can update it.
            [UserType <String>]: A string value that can be used to classify user types in your directory.
The possible values are Member and Guest.
Requires $select to retrieve.
Supports $filter (eq, ne, not, in, and eq on null values).
NOTE: For more information about the permissions for members and guests, see What are the default user permissions in Microsoft Entra ID?
          [CreatedDateTime <DateTime?>]: Date and time of item creation.
Read-only.
          [Description <String>]: Provides a user-visible description of the item.
Optional.
          [ETag <String>]: ETag for the item.
Read-only.
          [LastModifiedBy <IMicrosoftGraphIdentitySet>]: identitySet
          [LastModifiedByUser <IMicrosoftGraphUser>]: user
          [LastModifiedDateTime <DateTime?>]: Date and time the item was last modified.
Read-only.
          [Name <String>]: The name of the item.
Read-write.
          [ParentReference <IMicrosoftGraphItemReference>]: itemReference
          [WebUrl <String>]: URL that either displays the resource in the browser (for Office file formats), or is a direct link to the file (for other formats).
Read-only.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [Bundles <IMicrosoftGraphDriveItem[]>]: Collection of bundles (albums and multi-select-shared sets of items).
Only in personal OneDrive.
          [DriveType <String>]: Describes the type of drive represented by this resource.
OneDrive personal drives return personal.
OneDrive for Business returns business.
SharePoint document libraries return documentLibrary.
Read-only.
          [Following <IMicrosoftGraphDriveItem[]>]: The list of items the user is following.
Only in OneDrive for Business.
          [Items <IMicrosoftGraphDriveItem[]>]: All items contained in the drive.
Read-only.
Nullable.
          [List <IMicrosoftGraphList>]: list
          [Owner <IMicrosoftGraphIdentitySet>]: identitySet
          [Quota <IMicrosoftGraphQuota>]: quota
            [(Any) <Object>]: This indicates any property can be added to this object.
            [Deleted <Int64?>]: Total space consumed by files in the recycle bin, in bytes.
Read-only.
            [Remaining <Int64?>]: Total space remaining before reaching the capacity limit, in bytes.
Read-only.
            [State <String>]: Enumeration value that indicates the state of the storage space.
Read-only.
            [StoragePlanInformation <IMicrosoftGraphStoragePlanInformation>]: storagePlanInformation
              [(Any) <Object>]: This indicates any property can be added to this object.
              [UpgradeAvailable <Boolean?>]: Indicates whether there are higher storage quota plans available.
Read-only.
            [Total <Int64?>]: Total allowed storage space, in bytes.
Read-only.
            [Used <Int64?>]: Total space used, in bytes.
Read-only.
          [Root <IMicrosoftGraphDriveItem>]: driveItem
          [SharePointIds <IMicrosoftGraphSharepointIds>]: sharepointIds
          [Special <IMicrosoftGraphDriveItem[]>]: Collection of common folders available in OneDrive.
Read-only.
Nullable.
          [System <IMicrosoftGraphSystemFacet>]: systemFacet
        [Drives <IMicrosoftGraphDrive[]>]: The group's drives.
Read-only.
        [Events <IMicrosoftGraphEvent[]>]: The group's calendar events.
        [ExpirationDateTime <DateTime?>]: Timestamp of when the group is set to expire.
It's null for security groups, but for Microsoft 365 groups, it represents when the group is set to expire as defined in the groupLifecyclePolicy.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in).
Read-only.
        [Extensions <IMicrosoftGraphExtension[]>]: The collection of open extensions defined for the group.
Read-only.
Nullable.
        [GroupLifecyclePolicies <IMicrosoftGraphGroupLifecyclePolicy[]>]: The collection of lifecycle policies for this group.
Read-only.
Nullable.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [AlternateNotificationEmails <String>]: List of email address to send notifications for groups without owners.
Multiple email address can be defined by separating email address with a semicolon.
          [GroupLifetimeInDays <Int32?>]: Number of days before a group expires and needs to be renewed.
Once renewed, the group expiration is extended by the number of days defined.
          [ManagedGroupTypes <String>]: The group type for which the expiration policy applies.
Possible values are All, Selected or None.
        [GroupTypes <String[]>]: Specifies the group type and its membership.
If the collection contains Unified, the group is a Microsoft 365 group; otherwise, it's either a security group or a distribution group.
For details, see groups overview.If the collection includes DynamicMembership, the group has dynamic membership; otherwise, membership is static.
Returned by default.
Supports $filter (eq, not).
        [HasMembersWithLicenseErrors <Boolean?>]: Indicates whether there are members in this group that have license errors from its group-based license assignment.
This property is never returned on a GET operation.
You can use it as a $filter argument to get groups that have members with license errors (that is, filter for this property being true).
See an example.
Supports $filter (eq).
        [HideFromAddressLists <Boolean?>]: True if the group isn't displayed in certain parts of the Outlook UI: the Address Book, address lists for selecting message recipients, and the Browse Groups dialog for searching groups; otherwise, false.
The default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [HideFromOutlookClients <Boolean?>]: True if the group isn't displayed in Outlook clients, such as Outlook for Windows and Outlook on the web; otherwise, false.
The default value is false.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [InfoCatalogs <String[]>]: 
        [IsArchived <Boolean?>]: When a group is associated with a team, this property determines whether the team is in read-only mode.To read this property, use the /group/{groupId}/team endpoint or the Get team API.
To update this property, use the archiveTeam and unarchiveTeam APIs.
        [IsAssignableToRole <Boolean?>]: Indicates whether this group can be assigned to a Microsoft Entra role.
Optional.
This property can only be set while creating the group and is immutable.
If set to true, the securityEnabled property must also be set to true, visibility must be Hidden, and the group can't be a dynamic group (that is, groupTypes can't contain DynamicMembership).
Only callers with at least the Privileged Role Administrator role can set this property.
The caller must also be assigned the RoleManagement.ReadWrite.Directory permission to set this property or update the membership of such groups.
For more, see Using a group to manage Microsoft Entra role assignmentsUsing this feature requires a Microsoft Entra ID P1 license.
Returned by default.
Supports $filter (eq, ne, not).
        [IsFavorite <Boolean?>]: Indicates whether the user marked the group as favorite.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [IsManagementRestricted <Boolean?>]: Indicates whether the group is a member of a restricted management administrative unit.
If not set, the default value is null and the default behavior is false.
Read-only.
 To manage a group member of a restricted management administrative unit, the administrator or calling app must be assigned a Microsoft Entra role at the scope of the restricted management administrative unit.
Requires $select to retrieve.
        [IsSubscribedByMail <Boolean?>]: Indicates whether the signed-in user is subscribed to receive email conversations.
The default value is true.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [LicenseProcessingState <IMicrosoftGraphLicenseProcessingState>]: licenseProcessingState
          [(Any) <Object>]: This indicates any property can be added to this object.
          [State <String>]: 
        [Mail <String>]: The SMTP address for the group, for example, 'serviceadmins@contoso.com'.
Returned by default.
Read-only.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
        [MailEnabled <Boolean?>]: Specifies whether the group is mail-enabled.
Required.
Returned by default.
Supports $filter (eq, ne, not).
        [MailNickname <String>]: The mail alias for the group, unique for Microsoft 365 groups in the organization.
Maximum length is 64 characters.
This property can contain only characters in the ASCII character set 0 - 127 except the following characters: @ () / [] ' ; : <> , SPACE.
Required.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
        [MemberOf <IMicrosoftGraphDirectoryObject[]>]: Groups that this group is a member of.
HTTP Methods: GET (supported for all groups).
Read-only.
Nullable.
Supports $expand.
        [Members <IMicrosoftGraphDirectoryObject[]>]: The members of this group, who can be users, devices, other groups, or service principals.
Supports the List members, Add member, and Remove member operations.
Nullable.
Supports $expand including nested $select.
For example, /groups?$filter=startsWith(displayName,'Role')&$select=id,displayName&$expand=members($select=id,userPrincipalName,displayName).
        [MembersWithLicenseErrors <IMicrosoftGraphDirectoryObject[]>]: A list of group members with license errors from this group-based license assignment.
Read-only.
        [MembershipRule <String>]: The rule that determines members for this group if the group is a dynamic group (groupTypes contains DynamicMembership).
For more information about the syntax of the membership rule, see Membership Rules syntax.
Returned by default.
Supports $filter (eq, ne, not, ge, le, startsWith).
        [MembershipRuleProcessingState <String>]: Indicates whether the dynamic membership processing is on or paused.
Possible values are On or Paused.
Returned by default.
Supports $filter (eq, ne, not, in).
        [OnPremisesDomainName <String>]: Contains the on-premises domain FQDN, also called dnsDomainName synchronized from the on-premises directory.
The property is only populated for customers synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.Returned by default.
Read-only.
        [OnPremisesExtensionAttributes <IMicrosoftGraphOnPremisesExtensionAttributes>]: onPremisesExtensionAttributes
        [OnPremisesLastSyncDateTime <DateTime?>]: Indicates the last time at which the group was synced with the on-premises directory.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC time.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Read-only.
Supports $filter (eq, ne, not, ge, le, in).
        [OnPremisesNetBiosName <String>]: Contains the on-premises netBios name synchronized from the on-premises directory.
The property is only populated for customers synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.Returned by default.
Read-only.
        [OnPremisesProvisioningErrors <IMicrosoftGraphOnPremisesProvisioningError[]>]: Errors when using Microsoft synchronization product during provisioning.
Returned by default.
Supports $filter (eq, not).
        [OnPremisesSamAccountName <String>]: Contains the on-premises SAM account name synchronized from the on-premises directory.
The property is only populated for customers synchronizing their on-premises directory to Microsoft Entra ID via Microsoft Entra Connect.Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith).
Read-only.
        [OnPremisesSecurityIdentifier <String>]: Contains the on-premises security identifier (SID) for the group synchronized from on-premises to the cloud.
Read-only.
Returned by default.
Supports $filter (eq including on null values).
        [OnPremisesSyncBehavior <IMicrosoftGraphOnPremisesSyncBehavior>]: onPremisesSyncBehavior
        [OnPremisesSyncEnabled <Boolean?>]: true if this group is synced from an on-premises directory; false if this group was originally synced from an on-premises directory but is no longer synced; null if this object has never synced from an on-premises directory (default).
Returned by default.
Read-only.
Supports $filter (eq, ne, not, in, and eq on null values).
        [Onenote <IMicrosoftGraphOnenote>]: onenote
        [OrganizationId <String>]: 
        [Owners <IMicrosoftGraphDirectoryObject[]>]: The owners of the group who can be users or service principals.
Limited to 100 owners.
Nullable.
If this property isn't specified when creating a Microsoft 365 group the calling user (admin or non-admin) is automatically assigned as the group owner.
A non-admin user can't explicitly add themselves to this collection when they're creating the group.
For more information, see the related known issue.
For security groups, the admin user isn't automatically added to this collection.
For more information, see the related known issue.
Supports $filter (/$count eq 0, /$count ne 0, /$count eq 1, /$count ne 1); Supports $expand including nested $select.
For example, /groups?$filter=startsWith(displayName,'Role')&$select=id,displayName&$expand=owners($select=id,userPrincipalName,displayName).
        [PermissionGrants <IMicrosoftGraphResourceSpecificPermissionGrant[]>]: 
        [Photo <IMicrosoftGraphProfilePhoto>]: profilePhoto
        [Photos <IMicrosoftGraphProfilePhoto[]>]: The profile photos owned by the group.
Read-only.
Nullable.
        [Planner <IMicrosoftGraphPlannerGroup>]: plannerGroup
          [(Any) <Object>]: This indicates any property can be added to this object.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [Plans <IMicrosoftGraphPlannerPlan[]>]: Read-only.
Nullable.
Returns the plannerPlans owned by the group.
        [PreferredDataLocation <String>]: The preferred data location for the Microsoft 365 group.
By default, the group inherits the group creator's preferred data location.
To set this property, the calling app must be granted the Directory.ReadWrite.All permission and the user be assigned at least one of the following Microsoft Entra roles: User Account Administrator Directory Writer  Exchange Administrator  SharePoint Administrator  For more information about this property, see OneDrive Online Multi-Geo.
Nullable.
Returned by default.
        [PreferredLanguage <String>]: The preferred language for a Microsoft 365 group.
Should follow ISO 639-1 Code; for example, en-US.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in, startsWith, and eq on null values).
        [ProxyAddresses <String[]>]: Email addresses for the group that direct to the same group mailbox.
For example: ['SMTP: bob@contoso.com', 'smtp: bob@sales.contoso.com'].
The any operator is required to filter expressions on multi-valued properties.
Returned by default.
Read-only.
Not nullable.
Supports $filter (eq, not, ge, le, startsWith, endsWith, /$count eq 0, /$count ne 0).
        [RejectedSenders <IMicrosoftGraphDirectoryObject[]>]: The list of users or groups not allowed to create posts or calendar events in this group.
Nullable
        [RenewedDateTime <DateTime?>]: Timestamp of when the group was last renewed.
This value can't be modified directly and is only updated via the renew service action.
The Timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on January 1, 2014 is 2014-01-01T00:00:00Z.
Returned by default.
Supports $filter (eq, ne, not, ge, le, in).
Read-only.
        [ResourceBehaviorOptions <String[]>]: Specifies the group behaviors that can be set for a Microsoft 365 group during creation.
This property can be set only as part of creation (POST).
For the list of possible values, see Microsoft 365 group behaviors and provisioning options.
        [ResourceProvisioningOptions <String[]>]: Specifies the group resources that are associated with the Microsoft 365 group.
The possible value is Team.
For more information, see Microsoft 365 group behaviors and provisioning options.
Returned by default.
Supports $filter (eq, not, startsWith).
        [SecurityEnabled <Boolean?>]: Specifies whether the group is a security group.
Required.
Returned by default.
Supports $filter (eq, ne, not, in).
        [SecurityIdentifier <String>]: Security identifier of the group, used in Windows scenarios.
Read-only.
Returned by default.
        [ServiceProvisioningErrors <IMicrosoftGraphServiceProvisioningError[]>]: Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a group object.
 Supports $filter (eq, not, for isResolved and serviceInstance).
        [Settings <IMicrosoftGraphGroupSetting[]>]: Settings that can govern this group's behavior, like whether members can invite guests to the group.
Nullable.
          [Id <String>]: The unique identifier for an entity.
Read-only.
          [DisplayName <String>]: Display name of this group of settings, which comes from the associated template.
          [TemplateId <String>]: Unique identifier for the tenant-level groupSettingTemplates object that's been customized for this group-level settings object.
Read-only.
          [Values <IMicrosoftGraphSettingValue[]>]: Collection of name-value pairs corresponding to the name and defaultValue properties in the referenced groupSettingTemplates object.
            [Name <String>]: Name of the setting (as defined by the groupSettingTemplate).
            [Value <String>]: Value of the setting.
        [Sites <IMicrosoftGraphSite[]>]: The list of SharePoint sites in this group.
Access the default site with /sites/root.
        [Team <IMicrosoftGraphTeam>]: team
        [Theme <String>]: Specifies a Microsoft 365 group's color theme.
Possible values are Teal, Purple, Green, Blue, Pink, Orange, or Red.
Returned by default.
        [Threads <IMicrosoftGraphConversationThread[]>]: The group's conversation threads.
Nullable.
        [TransitiveMemberOf <IMicrosoftGraphDirectoryObject[]>]: The groups that a group is a member of, either directly or through nested membership.
Nullable.
        [TransitiveMembers <IMicrosoftGraphDirectoryObject[]>]: The direct and transitive members of a group.
Nullable.
        [UniqueName <String>]: The unique identifier that can be assigned to a group and used as an alternate key.
Immutable.
Read-only.
        [UnseenConversationsCount <Int32?>]: Count of conversations that have had one or more new posts delivered since the signed-in user's last visit to the group.
This property is the same as unseenCount.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [UnseenCount <Int32?>]: Count of conversations that have received new posts since the signed-in user last visited the group.
This property is the same as unseenConversationsCount.Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [UnseenMessagesCount <Int32?>]: Count of new posts that have been delivered to the group's conversations since the signed-in user's last visit to the group.
Requires $select to retrieve.
Supported only on the Get group API (GET /groups/{ID}).
        [Visibility <String>]: Specifies the group join policy and group content visibility for groups.
The possible values are: Private, Public, or HiddenMembership.
HiddenMembership can be set only for Microsoft 365 groups when the groups are created.
It can't be updated later.
Other values of visibility can be updated after group creation.
If visibility value isn't specified during group creation on Microsoft Graph, a security group is created as Private by default, and the Microsoft 365 group is Public.
Groups assignable to roles are always Private.
To learn more, see group visibility options.
Returned by default.
Nullable.
        [WelcomeMessageEnabled <Boolean?>]: 
      [GroupDisplayName <String>]: The display name of the security group referenced by the group navigation property.
Server-populated and read-only; returns null if the referenced group has been deleted.
      [RoleTemplates <IMicrosoftGraphRoleTemplate[]>]: A collection of role templates that define the roles to be assigned to the group in the governed tenant.
        [Id <String>]: The template ID of the Microsoft Entra role (e.g., 62e90394-69f5-4237-9190-012177145e10 for Global Administrator).
        [Name <String>]: The display name of the role (e.g., 'Global Administrator', 'Helpdesk Administrator').
    [Description <String>]: A description of the policy template.
Supports $filter (eq, ne) and $orderBy.
    [DisplayName <String>]: The display name of the policy template.
Supports $filter (eq, ne) and $orderBy.
    [GovernedTenantCanTerminate <Boolean?>]: Not implemented.
    [LastModifiedDateTime <DateTime?>]: The date and time when the template was last modified.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [MultiTenantApplicationsToProvision <IMicrosoftGraphMultiTenantApplicationsToProvision[]>]: A collection of multi-tenant applications to be provisioned in the governed tenant when the governance relationship is established.
      [AppId <String>]: The appId (client ID) of the multi-tenant application.
      [DisplayName <String>]: The display name of the application.
      [ObjectId <String>]: The object ID of the service principal in the governing tenant.
      [RequiredResourceAccesses <IMicrosoftGraphApplicationsRequiredResourceAccess[]>]: The collection of resource accesses (permissions) required by the application.
        [Permissions <IMicrosoftGraphApplicationResourcePermission[]>]: The collection of resource permissions required by the application.
          [Id <String>]: The unique identifier of the permission.
          [Name <String>]: The name of the permission.
          [Type <ApplicationPermissionType?>]: applicationPermissionType
        [ResourceAppId <String>]: The appId (client ID) of the resource that the application needs to access.
    [Version <String>]: The version of the policy template.
Version count increased by 1 when updated.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
  [GovernanceRelationships <IMicrosoftGraphGovernanceRelationship[]>]: Collection of governance relationships associated with the tenant.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CreatedType <RelationshipCreationType?>]: relationshipCreationType
    [CreationDateTime <DateTime?>]: The date and time when the relationship was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
For example, midnight UTC on Jan 1, 2026 is 2026-01-01T00:00:00Z.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [GovernedTenantId <String>]: The Microsoft Entra tenant ID of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
    [GovernedTenantName <String>]: The display name of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
    [GoverningTenantId <String>]: The Microsoft Entra tenant ID of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
    [GoverningTenantName <String>]: The display name of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
    [PolicySnapshot <IMicrosoftGraphRelationshipPolicy>]: relationshipPolicy
      [(Any) <Object>]: This indicates any property can be added to this object.
      [DelegatedAdministrationRoleAssignments <IMicrosoftGraphDelegatedAdministrationRoleAssignmentSnapshot[]>]: A snapshot of the delegated administration role assignments configured in this policy.
        [GroupDisplayName <String>]: The display name of the security group identified by groupId at the time the snapshot was created.
Read-only.
        [GroupId <String>]: The object ID of the role-assignable security group in the governing tenant that will be assigned the specified roles.
        [RoleTemplates <IMicrosoftGraphRoleTemplate[]>]: The collection of role templates that define the Microsoft Entra roles to be assigned.
      [GovernedTenantCanTerminate <Boolean?>]: Indicates whether the governed tenant can terminate the relationship.
      [MultiTenantApplicationsToProvision <IMicrosoftGraphMultiTenantApplicationsToProvisionSnapshot[]>]: A snapshot of the multi-tenant applications to be provisioned in the governed tenant.
        [AppId <String>]: The appId (client ID) of the multi-tenant application.
        [DisplayName <String>]: The display name of the application.
        [ObjectId <String>]: The object ID of the service principal in the governing tenant.
        [RequiredResourceAccesses <IMicrosoftGraphApplicationsRequiredResourceAccess[]>]: The collection of resource accesses (permissions) required by the application.
      [PolicyId <String>]: The identifier of the source policy template from which this snapshot was created.
    [Status <RelationshipStatus?>]: relationshipStatus
  [GovernanceRequests <IMicrosoftGraphGovernanceRequest[]>]: Collection of governance requests associated with the tenant.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [ExpirationDateTime <DateTime?>]: The date and time when the request expires if not accepted or rejected.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [GovernancePolicyTemplate <IMicrosoftGraphTenantGovernancePolicyTemplate>]: tenantGovernancePolicyTemplate
    [GovernedTenantId <String>]: The Microsoft Entra tenant ID of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
    [GovernedTenantName <String>]: The display name of the governed tenant.
Supports $filter (eq, ne) and $orderBy.
    [GoverningTenantId <String>]: The Microsoft Entra tenant ID of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
    [GoverningTenantName <String>]: The display name of the governing tenant.
Supports $filter (eq, ne) and $orderBy.
    [PolicySnapshot <IMicrosoftGraphRelationshipPolicy>]: relationshipPolicy
    [RequestDateTime <DateTime?>]: The date and time when the request was created.
The timestamp type represents date and time information using ISO 8601 format and is always in UTC.
Supports $filter (lt, le, gt, ge, eq, ne) and $orderBy.
    [Status <RequestStatus?>]: requestStatus
  [RelatedTenants <IMicrosoftGraphRelatedTenant[]>]: Collection of related tenants associated with the tenant.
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
      [Recent <IMicrosoftGraphMultiTenantApplicationMetricsRecent>]: multiTenantApplicationMetricsRecent
        [(Any) <Object>]: This indicates any property can be added to this object.
        [InboundMonthlyTotalApplications <Decimal?>]: The total number of inbound multi-tenant applications in the last month.
        [OutboundMonthlyTotalApplications <Decimal?>]: The total number of outbound multi-tenant applications in the last month.
        [WatermarkDateTime <DateTime?>]: The date and time when the metrics snapshot was taken.
        [Id <String>]: The unique identifier for an entity.
Read-only.
        [UpdateDateTime <DateTime?>]: Timestamp that represents when multitenant application metrics are aggregated and have sufficiently changed for the related tenant.
  [Settings <IMicrosoftGraphTenantGovernanceSetting>]: tenantGovernanceSetting
    [(Any) <Object>]: This indicates any property can be added to this object.
    [Id <String>]: The unique identifier for an entity.
Read-only.
    [CanReceiveInvitations <Boolean?>]: Indicates whether the tenant can receive governance invitations.
When set to false, the tenant cannot receive new governance invitations.
When set to true, other tenants can send your tenant invitations by providing your tenant id or domain name.
Default value is false.
    [IsRelatedTenantsEnabled <Boolean?>]: Indicates whether the related tenants feature is enabled for tenant discovery.
When set to false, related tenant APIs don't work.
This property can be enabled by calling the enableRelatedTenants action.
Default value is false.


## RELATED LINKS

- [](https://learn.microsoft.com/powershell/module/microsoft.graph.identity.directorymanagement/update-mgdirectory)






















