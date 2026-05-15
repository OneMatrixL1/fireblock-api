# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AssessTravelRuleRequirement**](TrlinkApi.md#AssessTravelRuleRequirement) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm/assess | Assess Travel Rule requirement
[**CancelTravelRuleMessage**](TrlinkApi.md#CancelTravelRuleMessage) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/cancel | Cancel Travel Rule Message
[**ConnectCustomerIntegration**](TrlinkApi.md#ConnectCustomerIntegration) | **Put** /screening/trlink/customers/integration/{customerIntegrationId} | Connect customer integration
[**CreateCustomer**](TrlinkApi.md#CreateCustomer) | **Post** /screening/trlink/customers | Create customer
[**CreateCustomerIntegration**](TrlinkApi.md#CreateCustomerIntegration) | **Post** /screening/trlink/customers/integration | Create customer integration
[**CreateTravelRuleMessage**](TrlinkApi.md#CreateTravelRuleMessage) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm | Create Travel Rule Message
[**DeleteCustomer**](TrlinkApi.md#DeleteCustomer) | **Delete** /screening/trlink/customers/{customerId} | Delete customer
[**DisconnectCustomerIntegration**](TrlinkApi.md#DisconnectCustomerIntegration) | **Delete** /screening/trlink/customers/integration/{customerIntegrationId} | Disconnect customer integration
[**GetAllCustomers**](TrlinkApi.md#GetAllCustomers) | **Get** /screening/trlink/customers | Get all customers
[**GetCustomerById**](TrlinkApi.md#GetCustomerById) | **Get** /screening/trlink/customers/{customerId} | Get customer by ID
[**GetCustomerIntegrationById**](TrlinkApi.md#GetCustomerIntegrationById) | **Get** /screening/trlink/customers/{customerId}/integrations/{customerIntegrationId} | Get customer integration by ID
[**GetCustomerIntegrations**](TrlinkApi.md#GetCustomerIntegrations) | **Get** /screening/trlink/customers/{customerId}/integrations | Get customer integrations
[**GetPublicKeyForPiiEncryption**](TrlinkApi.md#GetPublicKeyForPiiEncryption) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/public_key | Get public key for PII encryption
[**GetSupportedAssetById**](TrlinkApi.md#GetSupportedAssetById) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/assets/{assetId} | Get supported asset by ID
[**GetTrlinkPolicy**](TrlinkApi.md#GetTrlinkPolicy) | **Get** /screening/trlink/policy | Get TRLink policy
[**GetTrmById**](TrlinkApi.md#GetTrmById) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId} | Get TRM by ID
[**GetVaspById**](TrlinkApi.md#GetVaspById) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/vasps/{vaspId} | Get VASP by ID
[**ListAvailableTrsupportPartners**](TrlinkApi.md#ListAvailableTrsupportPartners) | **Get** /screening/trlink/partners | List available TRSupport partners
[**ListSupportedAssets**](TrlinkApi.md#ListSupportedAssets) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/assets | List supported assets
[**ListVasps**](TrlinkApi.md#ListVasps) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/vasps | List VASPs
[**RedirectTravelRuleMessage**](TrlinkApi.md#RedirectTravelRuleMessage) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/trm/{trmId}/redirect | Redirect Travel Rule Message
[**SetDestinationTravelRuleMessageId**](TrlinkApi.md#SetDestinationTravelRuleMessageId) | **Post** /screening/trlink/transaction/{txId}/destination/travel_rule_message_id | Set destination travel rule message ID
[**SetTransactionTravelRuleMessageId**](TrlinkApi.md#SetTransactionTravelRuleMessageId) | **Post** /screening/trlink/transaction/{txId}/travel_rule_message_id | Set transaction travel rule message ID
[**TestConnection**](TrlinkApi.md#TestConnection) | **Post** /screening/trlink/customers/integration/{customerIntegrationId}/test_connection | Test connection
[**UpdateCustomer**](TrlinkApi.md#UpdateCustomer) | **Put** /screening/trlink/customers/{customerId} | Update customer

# **AssessTravelRuleRequirement**
> InlineResponse200161 AssessTravelRuleRequirement(ctx, customerIntegrationId, optional)
Assess Travel Rule requirement

Assesses travel rule requirement for a transaction by validating stored credentials and determining whether Travel Rule compliance is required based on amount, jurisdiction, and partner thresholds.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***TrlinkApiAssessTravelRuleRequirementOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiAssessTravelRuleRequirementOpts struct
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
 **optional** | ***TrlinkApiCancelTravelRuleMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiCancelTravelRuleMessageOpts struct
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
 **optional** | ***TrlinkApiConnectCustomerIntegrationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiConnectCustomerIntegrationOpts struct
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
 **optional** | ***TrlinkApiCreateCustomerOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiCreateCustomerOpts struct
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
 **optional** | ***TrlinkApiCreateCustomerIntegrationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiCreateCustomerIntegrationOpts struct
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
 **optional** | ***TrlinkApiCreateTravelRuleMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiCreateTravelRuleMessageOpts struct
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
 **optional** | ***TrlinkApiListSupportedAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiListSupportedAssetsOpts struct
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
 **optional** | ***TrlinkApiListVaspsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiListVaspsOpts struct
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
 **optional** | ***TrlinkApiRedirectTravelRuleMessageOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiRedirectTravelRuleMessageOpts struct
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

# **SetDestinationTravelRuleMessageId**
> InlineResponse200164 SetDestinationTravelRuleMessageId(ctx, txId, optional)
Set destination travel rule message ID

Associates a Travel Rule Message ID with a specific destination in a multi-destination Fireblocks transaction. Matches destinations by amount and peer path.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction unique identifier | 
 **optional** | ***TrlinkApiSetDestinationTravelRuleMessageIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiSetDestinationTravelRuleMessageIdOpts struct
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
 **optional** | ***TrlinkApiSetTransactionTravelRuleMessageIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiSetTransactionTravelRuleMessageIdOpts struct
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

# **TestConnection**
> InlineResponse200156 TestConnection(ctx, customerIntegrationId, optional)
Test connection

Tests the connection to a customer integration by validating stored credentials and attempting communication with the Travel Rule partner. Returns connection status and any error messages.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***TrlinkApiTestConnectionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiTestConnectionOpts struct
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

# **UpdateCustomer**
> InlineResponse200154 UpdateCustomer(ctx, customerId, optional)
Update customer

Updates an existing customer's information. All fields are optional - only provided fields will be updated.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 
 **optional** | ***TrlinkApiUpdateCustomerOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TrlinkApiUpdateCustomerOpts struct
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

