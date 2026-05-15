# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**UpdateNetworkIdSDiscoverability**](SetDiscoverabilityApi.md#UpdateNetworkIdSDiscoverability) | **Patch** /network_ids/{networkId}/set_discoverability | Update network ID&#x27;s discoverability.

# **UpdateNetworkIdSDiscoverability**
> InlineResponse201 UpdateNetworkIdSDiscoverability(ctx, networkId, optional)
Update network ID's discoverability.

Update whether or not the network ID is discoverable by others.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **networkId** | **string**| (Required) The ID of the network | 
 **optional** | ***SetDiscoverabilityApiUpdateNetworkIdSDiscoverabilityOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SetDiscoverabilityApiUpdateNetworkIdSDiscoverabilityOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of NetworkIdSetDiscoverabilityBody**](NetworkIdSetDiscoverabilityBody.md)|  | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

