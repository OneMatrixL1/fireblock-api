# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BulkCreationOfNewVaultAccounts**](BulkApi.md#BulkCreationOfNewVaultAccounts) | **Post** /vault/accounts/bulk | Bulk creation of new vault accounts
[**GetJobStatusOfBulkCreationOfNewVaultAccounts**](BulkApi.md#GetJobStatusOfBulkCreationOfNewVaultAccounts) | **Get** /vault/accounts/bulk/{jobId} | Get job status of bulk creation of new vault accounts

# **BulkCreationOfNewVaultAccounts**
> InlineResponse20011 BulkCreationOfNewVaultAccounts(ctx, optional)
Bulk creation of new vault accounts

Create multiple vault accounts by running an async job.       - The HBAR, TON, SUI, TERRA, ALGO, and DOT blockchains are not supported. - These endpoints are currently in beta and might be subject to changes. - Limited to a maximum of 10,000 accounts per operation.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***BulkApiBulkCreationOfNewVaultAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BulkApiBulkCreationOfNewVaultAccountsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of AccountsBulkBody**](AccountsBulkBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20011**](inline_response_200_11.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetJobStatusOfBulkCreationOfNewVaultAccounts**
> InlineResponse20010 GetJobStatusOfBulkCreationOfNewVaultAccounts(ctx, jobId)
Get job status of bulk creation of new vault accounts

Returns the current status of (or error for) the specified vault account bulk creation job.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **jobId** | **string**| (Required) The ID of the job to create addresses | 

### Return type

[**InlineResponse20010**](inline_response_200_10.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

