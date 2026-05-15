# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetWalletLatestBackupDetails**](LatestApi.md#GetWalletLatestBackupDetails) | **Get** /ncw/wallets/{walletId}/backup/latest | Get wallet Latest Backup details

# **GetWalletLatestBackupDetails**
> InlineResponse20022 GetWalletLatestBackupDetails(ctx, walletId)
Get wallet Latest Backup details

Get wallet Latest Backup details, including the deviceId, and backup time

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 

### Return type

[**InlineResponse20022**](inline_response_200_22.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

