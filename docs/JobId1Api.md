# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetTheJobStatusOfTheBulkDepositAddressCreation**](JobId1Api.md#GetTheJobStatusOfTheBulkDepositAddressCreation) | **Get** /vault/accounts/addresses/bulk/{jobId} | Get the job status of the bulk deposit address creation

# **GetTheJobStatusOfTheBulkDepositAddressCreation**
> InlineResponse20012 GetTheJobStatusOfTheBulkDepositAddressCreation(ctx, jobId)
Get the job status of the bulk deposit address creation

Returns the current status of (or an error for) the specified deposit addresss bulk creation job.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor, and Viewer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **jobId** | **string**| (Required) The ID of the job to create addresses | 

### Return type

[**InlineResponse20012**](inline_response_200_12.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

