# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ValidateLayerzeroChannelConfiguration**](ValidateApi.md#ValidateLayerzeroChannelConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/validate | Validate LayerZero channel configuration

# **ValidateLayerzeroChannelConfiguration**
> InlineResponse200109 ValidateLayerzeroChannelConfiguration(ctx, optional)
Validate LayerZero channel configuration

Validate the LayerZero channel configuration between adapters. This endpoint checks if the channel configuration is correct and returns any validation errors.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ValidateApiValidateLayerzeroChannelConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ValidateApiValidateLayerzeroChannelConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **adapterTokenLinkId** | **optional.String**| (Required) The token link ID of the adapter | 
 **peerAdapterTokenLinkId** | **optional.String**| (Required) Peer adapter token link ID to validate against | 

### Return type

[**InlineResponse200109**](inline_response_200_109.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

