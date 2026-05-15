# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetLayerzeroDvnConfiguration**](DvnsApi.md#GetLayerzeroDvnConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/dvns | Get LayerZero DVN configuration

# **GetLayerzeroDvnConfiguration**
> InlineResponse200107 GetLayerzeroDvnConfiguration(ctx, adapterTokenLinkId, optional)
Get LayerZero DVN configuration

Retrieve the DVN (Data Verification Network) configuration for a specific adapter. Returns DVN configurations for channels between the source adapter and its peers.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **adapterTokenLinkId** | **string**| (Required) The token link id of the adapter token link | 
 **optional** | ***DvnsApiGetLayerzeroDvnConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DvnsApiGetLayerzeroDvnConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **peerAdapterTokenLinkId** | **optional.String**| Optional peer adapter token link ID to filter results | 

### Return type

[**InlineResponse200107**](inline_response_200_107.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

