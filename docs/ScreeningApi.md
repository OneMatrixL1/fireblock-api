# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddJsondidkeyToVaspDetails**](ScreeningApi.md#AddJsondidkeyToVaspDetails) | **Put** /screening/travel_rule/vasp/update | Add jsonDidKey to VASP details
[**AmlViewPostScreeningPolicy**](ScreeningApi.md#AmlViewPostScreeningPolicy) | **Get** /screening/aml/post_screening_policy | AML - View Post-Screening Policy
[**AmlViewScreeningPolicy**](ScreeningApi.md#AmlViewScreeningPolicy) | **Get** /screening/aml/screening_policy | AML - View Screening Policy
[**AssessTravelRuleRequirement**](ScreeningApi.md#AssessTravelRuleRequirement) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm/assess | Assess Travel Rule requirement
[**AssignVaspToVault**](ScreeningApi.md#AssignVaspToVault) | **Post** /screening/travel_rule/vault/{vaultAccountId}/vasp | Assign VASP to vault
[**CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck**](ScreeningApi.md#CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck) | **Post** /screening/transaction/{txId}/bypass_screening_policy | Calling the \&quot;Bypass Screening Policy\&quot; API endpoint triggers a new transaction, with the API user as the initiator, bypassing the screening policy check
[**CancelTravelRuleMessage**](ScreeningApi.md#CancelTravelRuleMessage) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/cancel | Cancel Travel Rule Message
[**ConnectCustomerIntegration**](ScreeningApi.md#ConnectCustomerIntegration) | **Put** /screening/trlink/customers/integration/{customerIntegrationId} | Connect customer integration
[**CreateCustomer**](ScreeningApi.md#CreateCustomer) | **Post** /screening/trlink/customers | Create customer
[**CreateCustomerIntegration**](ScreeningApi.md#CreateCustomerIntegration) | **Post** /screening/trlink/customers/integration | Create customer integration
[**CreateTravelRuleMessage**](ScreeningApi.md#CreateTravelRuleMessage) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm | Create Travel Rule Message
[**CreateTrustNetworkProofOfAddress**](ScreeningApi.md#CreateTrustNetworkProofOfAddress) | **Post** /screening/travel_rule/providers/trust/proof_of_address | Create Trust Network Proof of Address
[**DeleteCustomer**](ScreeningApi.md#DeleteCustomer) | **Delete** /screening/trlink/customers/{customerId} | Delete customer
[**DisconnectCustomerIntegration**](ScreeningApi.md#DisconnectCustomerIntegration) | **Delete** /screening/trlink/customers/integration/{customerIntegrationId} | Disconnect customer integration
[**GetAllCustomers**](ScreeningApi.md#GetAllCustomers) | **Get** /screening/trlink/customers | Get all customers
[**GetAllVasps**](ScreeningApi.md#GetAllVasps) | **Get** /screening/travel_rule/vasp | Get All VASPs
[**GetAmlScreeningPolicyConfiguration**](ScreeningApi.md#GetAmlScreeningPolicyConfiguration) | **Get** /screening/aml/policy_configuration | Get AML Screening Policy Configuration
[**GetAssignedVaspToVault**](ScreeningApi.md#GetAssignedVaspToVault) | **Get** /screening/travel_rule/vault/{vaultAccountId}/vasp | Get assigned VASP to vault
[**GetCustomerById**](ScreeningApi.md#GetCustomerById) | **Get** /screening/trlink/customers/{customerId} | Get customer by ID
[**GetCustomerIntegrationById**](ScreeningApi.md#GetCustomerIntegrationById) | **Get** /screening/trlink/customers/{customerId}/integrations/{customerIntegrationId} | Get customer integration by ID
[**GetCustomerIntegrations**](ScreeningApi.md#GetCustomerIntegrations) | **Get** /screening/trlink/customers/{customerId}/integrations | Get customer integrations
[**GetPublicKeyForPiiEncryption**](ScreeningApi.md#GetPublicKeyForPiiEncryption) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/public_key | Get public key for PII encryption
[**GetSupportedAssetById**](ScreeningApi.md#GetSupportedAssetById) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/assets/{assetId} | Get supported asset by ID
[**GetTravelRuleScreeningPolicyConfiguration**](ScreeningApi.md#GetTravelRuleScreeningPolicyConfiguration) | **Get** /screening/travel_rule/policy_configuration | Get Travel Rule Screening Policy Configuration
[**GetTrlinkPolicy**](ScreeningApi.md#GetTrlinkPolicy) | **Get** /screening/trlink/policy | Get TRLink policy
[**GetTrmById**](ScreeningApi.md#GetTrmById) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId} | Get TRM by ID
[**GetVaspById**](ScreeningApi.md#GetVaspById) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/vasps/{vaspId} | Get VASP by ID
[**GetVaspDetails**](ScreeningApi.md#GetVaspDetails) | **Get** /screening/travel_rule/vasp/{did} | Get VASP details
[**ListAvailableTrsupportPartners**](ScreeningApi.md#ListAvailableTrsupportPartners) | **Get** /screening/trlink/partners | List available TRSupport partners
[**ListSupportedAssets**](ScreeningApi.md#ListSupportedAssets) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/assets | List supported assets
[**ListVasps**](ScreeningApi.md#ListVasps) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/vasps | List VASPs
[**ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction**](ScreeningApi.md#ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction) | **Get** /screening/transaction/{txId} | Provides all the compliance details for the given screened transaction.
[**RedirectTravelRuleMessage**](ScreeningApi.md#RedirectTravelRuleMessage) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/redirect | Redirect Travel Rule Message
[**RetrieveTrustNetworkProofOfAddressSignature**](ScreeningApi.md#RetrieveTrustNetworkProofOfAddressSignature) | **Get** /screening/travel_rule/providers/trust/proof_of_address/{transactionId} | Retrieve Trust Network Proof of Address Signature
[**SetAmlVerdictForManualScreeningVerdict**](ScreeningApi.md#SetAmlVerdictForManualScreeningVerdict) | **Post** /screening/aml/verdict/manual | Set AML Verdict for Manual Screening Verdict.
[**SetDestinationTravelRuleMessageId**](ScreeningApi.md#SetDestinationTravelRuleMessageId) | **Post** /screening/trlink/transaction/{txId}/destination/travel_rule_message_id | Set destination travel rule message ID
[**SetTransactionTravelRuleMessageId**](ScreeningApi.md#SetTransactionTravelRuleMessageId) | **Post** /screening/trlink/transaction/{txId}/travel_rule_message_id | Set transaction travel rule message ID
[**TenantScreeningConfiguration**](ScreeningApi.md#TenantScreeningConfiguration) | **Put** /screening/configurations | Tenant - Screening Configuration
[**TestConnection**](ScreeningApi.md#TestConnection) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/test_connection | Test connection
[**TravelRuleViewPostScreeningPolicy**](ScreeningApi.md#TravelRuleViewPostScreeningPolicy) | **Get** /screening/travel_rule/post_screening_policy | Travel Rule - View Post-Screening Policy
[**TravelRuleViewScreeningPolicy**](ScreeningApi.md#TravelRuleViewScreeningPolicy) | **Get** /screening/travel_rule/screening_policy | Travel Rule - View Screening Policy
[**UpdateAmlConfiguration**](ScreeningApi.md#UpdateAmlConfiguration) | **Put** /screening/aml/policy_configuration | Update AML Configuration
[**UpdateCustomer**](ScreeningApi.md#UpdateCustomer) | **Put** /screening/trlink/customers/{customerId} | Update customer
[**UpdateTravelRuleConfiguration**](ScreeningApi.md#UpdateTravelRuleConfiguration) | **Put** /screening/travel_rule/policy_configuration | Update Travel Rule Configuration
[**ValidateFullTravelRuleTransaction**](ScreeningApi.md#ValidateFullTravelRuleTransaction) | **Post** /screening/travel_rule/transaction/validate/full | Validate Full Travel Rule Transaction
[**ValidateTravelRuleTransaction**](ScreeningApi.md#ValidateTravelRuleTransaction) | **Post** /screening/travel_rule/transaction/validate | Validate Travel Rule Transaction

# **AddJsondidkeyToVaspDetails**
> VaspUpdateBody AddJsondidkeyToVaspDetails(ctx, optional)
Add jsonDidKey to VASP details

Update VASP Details.  Updates a VASP with the provided parameters. Use this endpoint to add your public jsonDIDkey generated by Notabene.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiAddJsondidkeyToVaspDetailsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiAddJsondidkeyToVaspDetailsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of VaspUpdateBody**](VaspUpdateBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**VaspUpdateBody**](vasp_update_body.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AmlViewPostScreeningPolicy**
> InlineResponse200145 AmlViewPostScreeningPolicy(ctx, )
AML - View Post-Screening Policy

Get the post-screening policy for AML.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200145**](inline_response_200_145.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AmlViewScreeningPolicy**
> InlineResponse200146 AmlViewScreeningPolicy(ctx, )
AML - View Screening Policy

Get the screening policy for AML.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200146**](inline_response_200_146.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AssessTravelRuleRequirement**
> InlineResponse200161 AssessTravelRuleRequirement(ctx, customerIntegrationId, optional)
Assess Travel Rule requirement

Assesses travel rule requirement for a transaction by validating stored credentials and determining whether Travel Rule compliance is required based on amount, jurisdiction, and partner thresholds.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***ScreeningApiAssessTravelRuleRequirementOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiAssessTravelRuleRequirementOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TrmAssessBody**](TrmAssessBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200161**](inline_response_200_161.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AssignVaspToVault**
> VaultAccountIdVaspBody AssignVaspToVault(ctx, vaultAccountId, optional)
Assign VASP to vault

Sets the VASP Did for a specific vault. Pass empty string to remove existing one.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
 **optional** | ***ScreeningApiAssignVaspToVaultOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiAssignVaspToVaultOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of VaultAccountIdVaspBody**](VaultAccountIdVaspBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**VaultAccountIdVaspBody**](vaultAccountId_vasp_body.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck**
> InlineResponse20069 CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck(ctx, txId, optional)
Calling the \"Bypass Screening Policy\" API endpoint triggers a new transaction, with the API user as the initiator, bypassing the screening policy check

This endpoint is restricted to Admin API users and is only applicable to outgoing transactions.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) The transaction id that was rejected by screening checks | 
 **optional** | ***ScreeningApiCallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheckOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiCallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheckOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20069**](inline_response_200_69.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CancelTravelRuleMessage**
> InlineResponse2022 CancelTravelRuleMessage(ctx, customerIntegrationId, trmId, optional)
Cancel Travel Rule Message

Cancels a travel rule message. The TRM status will be updated to cancelled and the partner will be notified.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
  **trmId** | **string**| (Required) Travel Rule Message unique identifier | 
 **optional** | ***ScreeningApiCancelTravelRuleMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiCancelTravelRuleMessageOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of TrmIdCancelBody**](TrmIdCancelBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2022**](inline_response_202_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ConnectCustomerIntegration**
> InlineResponse200152 ConnectCustomerIntegration(ctx, customerIntegrationId, optional)
Connect customer integration

Connects a customer integration by providing API credentials. Stores encrypted credentials and enables the integration for use.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***ScreeningApiConnectCustomerIntegrationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiConnectCustomerIntegrationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of IntegrationCustomerIntegrationIdBody**](IntegrationCustomerIntegrationIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200152**](inline_response_200_152.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateCustomer**
> InlineResponse200154 CreateCustomer(ctx, optional)
Create customer

Creates a new customer (legal entity/VASP) for TRSupport Travel Rule compliance operations. The customer represents your organization in the Travel Rule network and contains IVMS101-compliant identity information.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiCreateCustomerOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiCreateCustomerOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TrlinkCustomersBody**](TrlinkCustomersBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200154**](inline_response_200_154.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateCustomerIntegration**
> InlineResponse200152 CreateCustomerIntegration(ctx, optional)
Create customer integration

Creates a new TRSupport integration for a customer. This establishes a connection placeholder between a customer and a Travel Rule partner. Use the connect endpoint to provide credentials after creation.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiCreateCustomerIntegrationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiCreateCustomerIntegrationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of CustomersIntegrationBody**](CustomersIntegrationBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200152**](inline_response_200_152.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateTravelRuleMessage**
> InlineResponse2022 CreateTravelRuleMessage(ctx, customerIntegrationId, optional)
Create Travel Rule Message

Creates a new travel rule message with IVMS101-compliant PII data. Encrypts sensitive originator and beneficiary information before sending to partner.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***ScreeningApiCreateTravelRuleMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiCreateTravelRuleMessageOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of CustomerIntegrationIdTrmBody**](CustomerIntegrationIdTrmBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2022**](inline_response_202_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateTrustNetworkProofOfAddress**
> InlineResponse20112 CreateTrustNetworkProofOfAddress(ctx, optional)
Create Trust Network Proof of Address

Creates a cryptographic proof of address ownership for TRUST network.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiCreateTrustNetworkProofOfAddressOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiCreateTrustNetworkProofOfAddressOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TrustProofOfAddressBody**](TrustProofOfAddressBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20112**](inline_response_201_12.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteCustomer**
> DeleteCustomer(ctx, customerId)
Delete customer

Deletes a customer and all associated integrations. This action cannot be undone.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DisconnectCustomerIntegration**
> DisconnectCustomerIntegration(ctx, customerIntegrationId)
Disconnect customer integration

Disconnects a customer integration by removing stored credentials. The integration record is deleted and cannot be recovered.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAllCustomers**
> []InlineResponse200162 GetAllCustomers(ctx, )
Get all customers

Retrieves all customers associated with the authenticated tenant. Returns a list of legal entities configured for Travel Rule compliance.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse200162**](inline_response_200_162.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAllVasps**
> InlineResponse200143 GetAllVasps(ctx, optional)
Get All VASPs

Get All VASPs.  Returns a list of VASPs. VASPs can be searched and sorted.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiGetAllVaspsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiGetAllVaspsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order** | **optional.String**| Field to order by | 
 **pageSize** | **optional.String**| Records per page | 
 **fields** | **optional.String**| CSV of fields to return (all, \&quot;blank\&quot; or see list of all field names below) | 
 **search** | **optional.String**| Search query | 
 **reviewValue** | **optional.String**| Filter by the VASP&#x27;s review status. Possible values include: \&quot;TRUSTED\&quot;, \&quot;BLOCKED\&quot;, \&quot;MANUAL\&quot;, or \&quot;NULL\&quot;. When provided, only VASPs that match the specified reviewValue will be returned (i.e., VASPs that have already been reviewed to this status). | 
 **pageCursor** | **optional.String**| Cursor for pagination. When provided, the response will include the next page of results. | 

### Return type

[**InlineResponse200143**](inline_response_200_143.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAmlScreeningPolicyConfiguration**
> InlineResponse200147 GetAmlScreeningPolicyConfiguration(ctx, )
Get AML Screening Policy Configuration

Retrieves the configuration for Travel Rule screening policy.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200147**](inline_response_200_147.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAssignedVaspToVault**
> InlineResponse200144 GetAssignedVaspToVault(ctx, vaultAccountId)
Get assigned VASP to vault

Get assigned VASP Did for a specific vault. Returns empty string vaspDid value in response if none assigned.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 

### Return type

[**InlineResponse200144**](inline_response_200_144.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetCustomerById**
> InlineResponse200154 GetCustomerById(ctx, customerId)
Get customer by ID

Retrieves detailed information about a specific customer by their unique identifier.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 

### Return type

[**InlineResponse200154**](inline_response_200_154.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetCustomerIntegrationById**
> InlineResponse200152 GetCustomerIntegrationById(ctx, customerId, customerIntegrationId)
Get customer integration by ID

Retrieves detailed information about a specific customer integration.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 

### Return type

[**InlineResponse200152**](inline_response_200_152.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetCustomerIntegrations**
> []InlineResponse200153 GetCustomerIntegrations(ctx, customerId)
Get customer integrations

Retrieves all TRSupport integrations for a specific customer. Returns a list of partner integrations configured for Travel Rule compliance.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 

### Return type

[**[]InlineResponse200153**](inline_response_200_153.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetPublicKeyForPiiEncryption**
> InlineResponse200155 GetPublicKeyForPiiEncryption(ctx, customerIntegrationId)
Get public key for PII encryption

Retrieves the partner's public key in JWK format for encrypting PII data in Travel Rule Messages. Use this key to encrypt sensitive originator and beneficiary information before sending Travel Rule messages.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 

### Return type

[**InlineResponse200155**](inline_response_200_155.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetSupportedAssetById**
> InlineResponse200159 GetSupportedAssetById(ctx, customerIntegrationId, assetId)
Get supported asset by ID

Retrieves detailed information about a specific asset by its Fireblocks asset ID. Returns the transformed Fireblocks asset data, raw partner response, and support status.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
  **assetId** | **string**| (Required) Fireblocks asset ID | 

### Return type

[**InlineResponse200159**](inline_response_200_159.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTravelRuleScreeningPolicyConfiguration**
> InlineResponse200147 GetTravelRuleScreeningPolicyConfiguration(ctx, )
Get Travel Rule Screening Policy Configuration

Retrieves the configuration for Travel Rule screening policy.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200147**](inline_response_200_147.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTrlinkPolicy**
> InlineResponse200163 GetTrlinkPolicy(ctx, )
Get TRLink policy

Retrieves the complete TRSupport policy for the authenticated tenant, including pre-screening rules, post-screening rules, and missing TRM rules. Pre-screening rules determine whether transactions should be screened. Post-screening rules determine actions based on screening results. Missing TRM rules handle cases when screening data is unavailable.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200163**](inline_response_200_163.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTrmById**
> InlineResponse2022 GetTrmById(ctx, customerIntegrationId, trmId)
Get TRM by ID

Retrieves a Travel Rule Message by its unique identifier from the partner provider. Returns full TRM details including status, IVMS101 data, and transaction information.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
  **trmId** | **string**| (Required) Travel Rule Message unique identifier | 

### Return type

[**InlineResponse2022**](inline_response_202_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetVaspById**
> InlineResponse200157 GetVaspById(ctx, customerIntegrationId, vaspId)
Get VASP by ID

Retrieves detailed information about a specific VASP by its unique identifier. Returns VASP details including public key if available.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
  **vaspId** | **string**| (Required) VASP unique identifier (DID format) | 

### Return type

[**InlineResponse200157**](inline_response_200_157.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetVaspDetails**
> InlineResponse200142 GetVaspDetails(ctx, did, optional)
Get VASP details

Get VASP Details.  Returns information about a VASP that has the specified DID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **did** | **string**| (Required)  | 
 **optional** | ***ScreeningApiGetVaspDetailsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiGetVaspDetailsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **fields** | **optional.String**| A CSV of fields to return. Choose from the following options: | 

### Return type

[**InlineResponse200142**](inline_response_200_142.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListAvailableTrsupportPartners**
> []InlineResponse200151 ListAvailableTrsupportPartners(ctx, )
List available TRSupport partners

Retrieves a list of all available Travel Rule Support integration partners. Partners provide Travel Rule compliance services such as VASP discovery, TRM exchange, and PII encryption.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse200151**](inline_response_200_151.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListSupportedAssets**
> InlineResponse200160 ListSupportedAssets(ctx, customerIntegrationId, optional)
List supported assets

Retrieves a paginated list of assets supported by the partner integration. Includes a flag indicating whether the partner can handle assets not explicitly listed. Supports cursor-based pagination.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***ScreeningApiListSupportedAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiListSupportedAssetsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **optional.String**| Number of results per page (max 100) | 
 **pageCursor** | **optional.String**| Cursor for pagination (from previous response) | 

### Return type

[**InlineResponse200160**](inline_response_200_160.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListVasps**
> InlineResponse200158 ListVasps(ctx, customerIntegrationId, optional)
List VASPs

Retrieves a paginated list of VASPs (Virtual Asset Service Providers) available through the partner integration. Supports cursor-based pagination.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***ScreeningApiListVaspsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiListVaspsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **optional.String**| Number of results per page (max 100) | 
 **pageCursor** | **optional.String**| Cursor for pagination (from previous response) | 

### Return type

[**InlineResponse200158**](inline_response_200_158.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction**
> InlineResponse200150 ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction(ctx, txId)
Provides all the compliance details for the given screened transaction.

Provides all the compliance details for the given screened transaction.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction ID of the screened transaction | 

### Return type

[**InlineResponse200150**](inline_response_200_150.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RedirectTravelRuleMessage**
> InlineResponse2022 RedirectTravelRuleMessage(ctx, customerIntegrationId, trmId, optional)
Redirect Travel Rule Message

Redirects a Travel Rule Message to a subsidiary VASP. This operation requires the partner to support nested VASPs functionality.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
  **trmId** | **string**| (Required) Travel Rule Message unique identifier | 
 **optional** | ***ScreeningApiRedirectTravelRuleMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiRedirectTravelRuleMessageOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of TrmIdRedirectBody**](TrmIdRedirectBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2022**](inline_response_202_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveTrustNetworkProofOfAddressSignature**
> InlineResponse200148 RetrieveTrustNetworkProofOfAddressSignature(ctx, transactionId)
Retrieve Trust Network Proof of Address Signature

Retrieves the TRUST-compatible encoded signature for a proof of address transaction. Send this signature directly to TRUST for verification.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **transactionId** | **string**| (Required) Fireblocks transaction ID (UUID format) | 

### Return type

[**InlineResponse200148**](inline_response_200_148.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetAmlVerdictForManualScreeningVerdict**
> InlineResponse200149 SetAmlVerdictForManualScreeningVerdict(ctx, optional)
Set AML Verdict for Manual Screening Verdict.

Set AML verdict for incoming transactions when Manual Screening Verdict feature is enabled.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiSetAmlVerdictForManualScreeningVerdictOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiSetAmlVerdictForManualScreeningVerdictOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of VerdictManualBody**](VerdictManualBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200149**](inline_response_200_149.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetDestinationTravelRuleMessageId**
> InlineResponse200164 SetDestinationTravelRuleMessageId(ctx, txId, optional)
Set destination travel rule message ID

Associates a Travel Rule Message ID with a specific destination in a multi-destination Fireblocks transaction. Matches destinations by amount and peer path.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction unique identifier | 
 **optional** | ***ScreeningApiSetDestinationTravelRuleMessageIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiSetDestinationTravelRuleMessageIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of DestinationTravelRuleMessageIdBody**](DestinationTravelRuleMessageIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200164**](inline_response_200_164.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetTransactionTravelRuleMessageId**
> InlineResponse201 SetTransactionTravelRuleMessageId(ctx, txId, optional)
Set transaction travel rule message ID

Associates a Travel Rule Message ID with a Fireblocks transaction. This links the TRM compliance data to the blockchain transaction.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction unique identifier | 
 **optional** | ***ScreeningApiSetTransactionTravelRuleMessageIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiSetTransactionTravelRuleMessageIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TxIdTravelRuleMessageIdBody**](TxIdTravelRuleMessageIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **TenantScreeningConfiguration**
> ScreeningConfigurationsBody TenantScreeningConfiguration(ctx, optional)
Tenant - Screening Configuration

Update tenant screening configuration.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiTenantScreeningConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiTenantScreeningConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ScreeningConfigurationsBody**](ScreeningConfigurationsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**ScreeningConfigurationsBody**](screening_configurations_body.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **TestConnection**
> InlineResponse200156 TestConnection(ctx, customerIntegrationId, optional)
Test connection

Tests the connection to a customer integration by validating stored credentials and attempting communication with the Travel Rule partner. Returns connection status and any error messages.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***ScreeningApiTestConnectionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiTestConnectionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200156**](inline_response_200_156.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **TravelRuleViewPostScreeningPolicy**
> InlineResponse200145 TravelRuleViewPostScreeningPolicy(ctx, )
Travel Rule - View Post-Screening Policy

Get the post-screening policy for Travel Rule.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200145**](inline_response_200_145.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **TravelRuleViewScreeningPolicy**
> InlineResponse200146 TravelRuleViewScreeningPolicy(ctx, )
Travel Rule - View Screening Policy

Get the screening policy for Travel Rule.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200146**](inline_response_200_146.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateAmlConfiguration**
> InlineResponse200147 UpdateAmlConfiguration(ctx, optional)
Update AML Configuration

Updates bypass screening, inbound delay, or outbound delay configurations for AML.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiUpdateAmlConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiUpdateAmlConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200147**](inline_response_200_147.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateCustomer**
> InlineResponse200154 UpdateCustomer(ctx, customerId, optional)
Update customer

Updates an existing customer's information. All fields are optional - only provided fields will be updated.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 
 **optional** | ***ScreeningApiUpdateCustomerOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiUpdateCustomerOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of CustomersCustomerIdBody**](CustomersCustomerIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200154**](inline_response_200_154.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateTravelRuleConfiguration**
> InlineResponse200147 UpdateTravelRuleConfiguration(ctx, optional)
Update Travel Rule Configuration

Updates bypass screening, inbound delay, or outbound delay configurations for Travel Rule.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiUpdateTravelRuleConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiUpdateTravelRuleConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200147**](inline_response_200_147.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ValidateFullTravelRuleTransaction**
> InlineResponse200141 ValidateFullTravelRuleTransaction(ctx, optional)
Validate Full Travel Rule Transaction

Validate Full Travel Rule transactions.  Checks for all required information on the originator and beneficiary VASPs.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiValidateFullTravelRuleTransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiValidateFullTravelRuleTransactionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ValidateFullBody**](ValidateFullBody.md)|  | 
 **notation** | **optional.**| Specifies the notation of the transaction. Possible values are: - &#x60;notabene&#x60;: Uses Notabene notation (default behavior). - &#x60;fireblocks&#x60;: Uses Fireblocks notation, with automatic translation of asset tickers and amounts. - &#x60;&lt;none&gt;&#x60;: Defaults to &#x60;notabene&#x60; for backward compatibility. **Note:** The default value for the &#x60;notation&#x60; parameter will change from &#x60;notabene&#x60; to &#x60;fireblocks&#x60; Update your integrations accordingly. | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200141**](inline_response_200_141.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ValidateTravelRuleTransaction**
> InlineResponse200141 ValidateTravelRuleTransaction(ctx, optional)
Validate Travel Rule Transaction

Validate Travel Rule transactions. Checks what beneficiary VASP details are required by your jurisdiction and the beneficiary's jurisdiction. **Deprecation Notice** This endpoint will be deprecated soon in favor of the [validate full](https://developers.fireblocks.com/reference/validatefulltravelruletransaction) endpoint. Please update your integrations to use the  [validate full](https://developers.fireblocks.com/reference/validatefulltravelruletransaction) endpoint to ensure compatibility with future releases. Checks what beneficiary VASP details are required by your jurisdiction and the beneficiary's jurisdiction. Learn more about Fireblocks Travel Rule management in the following [guide](https://developers.fireblocks.com/docs/define-travel-rule-policies).  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ScreeningApiValidateTravelRuleTransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ScreeningApiValidateTravelRuleTransactionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TransactionValidateBody**](TransactionValidateBody.md)|  | 
 **notation** | **optional.**| Specifies the notation of the transaction. Possible values are: - &#x60;notabene&#x60;: Uses Notabene notation (default behavior). - &#x60;fireblocks&#x60;: Uses Fireblocks notation, with automatic translation of asset tickers and amounts. - &#x60;&lt;none&gt;&#x60;: Defaults to &#x60;notabene&#x60; for backward compatibility. **Note:** The default value for the &#x60;notation&#x60; parameter will change from &#x60;notabene&#x60; to &#x60;fireblocks&#x60; Update your integrations accordingly. | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200141**](inline_response_200_141.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

