# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetJobStatusOfBulkCreationOfNewVaultAccounts**](JobIdApi.md#GetJobStatusOfBulkCreationOfNewVaultAccounts) | **Get** /vault/accounts/bulk/{jobId} | Get job status of bulk creation of new vault accounts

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

