# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetASpecificTransactionByExternalTransactionId**](ExternalTxIdApi.md#GetASpecificTransactionByExternalTransactionId) | **Get** /transactions/external_tx_id/{externalTxId} | Get a specific transaction by external transaction ID
[**GetASpecificTransactionByExternalTransactionId_0**](ExternalTxIdApi.md#GetASpecificTransactionByExternalTransactionId_0) | **Get** /transactions/external_tx_id/{externalTxId} | Get a specific transaction by external transaction ID

# **GetASpecificTransactionByExternalTransactionId**
> InlineResponse20066 GetASpecificTransactionByExternalTransactionId(ctx, externalTxId)
Get a specific transaction by external transaction ID

Returns transaction by external transaction ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **externalTxId** | **string**| (Required) The external ID of the transaction to return | 

### Return type

[**InlineResponse20066**](inline_response_200_66.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetASpecificTransactionByExternalTransactionId_0**
> InlineResponse20066 GetASpecificTransactionByExternalTransactionId_0(ctx, externalTxId)
Get a specific transaction by external transaction ID

Returns transaction by external transaction ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **externalTxId** | **string**| (Required) The external ID of the transaction to return | 

### Return type

[**InlineResponse20066**](inline_response_200_66.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

