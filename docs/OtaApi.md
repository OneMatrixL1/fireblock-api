# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**EnableOrDisableTransactionsToOta**](OtaApi.md#EnableOrDisableTransactionsToOta) | **Put** /management/ota | Enable or disable transactions to OTA
[**ReturnsCurrentOtaStatus**](OtaApi.md#ReturnsCurrentOtaStatus) | **Get** /management/ota | Returns current OTA status

# **EnableOrDisableTransactionsToOta**
> InlineResponse202 EnableOrDisableTransactionsToOta(ctx, optional)
Enable or disable transactions to OTA

Enable or disable transactions to One Time Addresses (Non Whitelisted addresses). Learn more about [One Time Addresses](https://support.fireblocks.io/hc/en-us/articles/4409104568338-One-Time-Address-OTA-feature)

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***OtaApiEnableOrDisableTransactionsToOtaOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a OtaApiEnableOrDisableTransactionsToOtaOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ManagementOtaBody**](ManagementOtaBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse202**](inline_response_202.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnsCurrentOtaStatus**
> ValidationKeysKeyIdBody ReturnsCurrentOtaStatus(ctx, )
Returns current OTA status

Returns current OTA status

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**ValidationKeysKeyIdBody**](validation_keys_keyId_body.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

