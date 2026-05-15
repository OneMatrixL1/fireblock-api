# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AssignVaspToVault**](VaultAccountId1Api.md#AssignVaspToVault) | **Post** /screening/travel_rule/vault/{vaultAccountId}/vasp | Assign VASP to vault
[**GetAssignedVaspToVault**](VaultAccountId1Api.md#GetAssignedVaspToVault) | **Get** /screening/travel_rule/vault/{vaultAccountId}/vasp | Get assigned VASP to vault

# **AssignVaspToVault**
> VaultAccountIdVaspBody AssignVaspToVault(ctx, vaultAccountId, optional)
Assign VASP to vault

Sets the VASP Did for a specific vault. Pass empty string to remove existing one.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
 **optional** | ***VaultAccountId1ApiAssignVaspToVaultOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultAccountId1ApiAssignVaspToVaultOpts struct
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

