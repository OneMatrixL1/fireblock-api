# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AssignAmlCustomerReferenceId**](AddressIdApi.md#AssignAmlCustomerReferenceId) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/set_customer_ref_id | Assign AML customer reference ID
[**ConvertASegwitAddressToLegacyFormat**](AddressIdApi.md#ConvertASegwitAddressToLegacyFormat) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/create_legacy | Convert a segwit address to legacy format
[**UpdateAddressDescription**](AddressIdApi.md#UpdateAddressDescription) | **Put** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId} | Update address description

# **AssignAmlCustomerReferenceId**
> InlineResponse201 AssignAmlCustomerReferenceId(ctx, vaultAccountId, assetId, addressId, optional)
Assign AML customer reference ID

Sets an AML/KYT customer reference ID for a specific address. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
  **addressId** | **string**| (Required) The address for which to add a description. For XRP, use &lt;address&gt;:&lt;tag&gt;, for all other assets, use only the address | 
 **optional** | ***AddressIdApiAssignAmlCustomerReferenceIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AddressIdApiAssignAmlCustomerReferenceIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **body** | [**optional.Interface of AddressIdSetCustomerRefIdBody**](AddressIdSetCustomerRefIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ConvertASegwitAddressToLegacyFormat**
> InlineResponse2002 ConvertASegwitAddressToLegacyFormat(ctx, vaultAccountId, assetId, addressId, optional)
Convert a segwit address to legacy format

Converts an existing segwit address to the legacy format. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
  **addressId** | **string**| (Required) The segwit address to translate | 
 **optional** | ***AddressIdApiConvertASegwitAddressToLegacyFormatOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AddressIdApiConvertASegwitAddressToLegacyFormatOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2002**](inline_response_200_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateAddressDescription**
> InlineResponse201 UpdateAddressDescription(ctx, vaultAccountId, assetId, addressId, optional)
Update address description

Updates the description of an existing address of an asset in a vault account. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
  **addressId** | **string**| (Required) The address for which to add a description. For XRP, use &lt;address&gt;:&lt;tag&gt;, for all other assets, use only the address | 
 **optional** | ***AddressIdApiUpdateAddressDescriptionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AddressIdApiUpdateAddressDescriptionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **body** | [**optional.Interface of AddressesAddressIdBody**](AddressesAddressIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

