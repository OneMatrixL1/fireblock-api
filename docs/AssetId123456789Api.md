# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetGasStationSettingsByAsset**](AssetId123456789Api.md#GetGasStationSettingsByAsset) | **Get** /gas_station/{assetId} | Get gas station settings by asset

# **GetGasStationSettingsByAsset**
> InlineResponse20076 GetGasStationSettingsByAsset(ctx, assetId)
Get gas station settings by asset

Returns gas station settings and balances for a requested asset. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **assetId** | **string**| (Required) The ID of the asset | 

### Return type

[**InlineResponse20076**](inline_response_200_76.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

