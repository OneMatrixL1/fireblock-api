# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteSpecificNetworkId**](NetworkIdApi.md#DeleteSpecificNetworkId) | **Delete** /network_ids/{networkId} | Delete specific network ID.
[**ReturnSpecificNetworkId**](NetworkIdApi.md#ReturnSpecificNetworkId) | **Get** /network_ids/{networkId} | Return specific network ID.
[**UpdateNetworkIdRoutingPolicy**](NetworkIdApi.md#UpdateNetworkIdRoutingPolicy) | **Patch** /network_ids/{networkId}/set_routing_policy | Update network id routing policy.
[**UpdateNetworkIdSDiscoverability**](NetworkIdApi.md#UpdateNetworkIdSDiscoverability) | **Patch** /network_ids/{networkId}/set_discoverability | Update network ID&#x27;s discoverability.
[**UpdateNetworkIdSName**](NetworkIdApi.md#UpdateNetworkIdSName) | **Patch** /network_ids/{networkId}/set_name | Update network ID&#x27;s name.

# **DeleteSpecificNetworkId**
> InlineResponse201 DeleteSpecificNetworkId(ctx, networkId)
Delete specific network ID.

Deletes a network by its ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **networkId** | **string**| (Required) The ID of the network | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnSpecificNetworkId**
> InlineResponse20044 ReturnSpecificNetworkId(ctx, networkId)
Return specific network ID.

Returns specific network ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **networkId** | **string**| (Required) The ID of the network | 

### Return type

[**InlineResponse20044**](inline_response_200_44.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateNetworkIdRoutingPolicy**
> InlineResponse201 UpdateNetworkIdRoutingPolicy(ctx, networkId, optional)
Update network id routing policy.

Updates the routing policy of a specified network ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **networkId** | **string**| (Required) The ID of the network | 
 **optional** | ***NetworkIdApiUpdateNetworkIdRoutingPolicyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdApiUpdateNetworkIdRoutingPolicyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of NetworkIdSetRoutingPolicyBody**](NetworkIdSetRoutingPolicyBody.md)|  | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateNetworkIdSDiscoverability**
> InlineResponse201 UpdateNetworkIdSDiscoverability(ctx, networkId, optional)
Update network ID's discoverability.

Update whether or not the network ID is discoverable by others.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **networkId** | **string**| (Required) The ID of the network | 
 **optional** | ***NetworkIdApiUpdateNetworkIdSDiscoverabilityOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdApiUpdateNetworkIdSDiscoverabilityOpts struct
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

# **UpdateNetworkIdSName**
> InlineResponse201 UpdateNetworkIdSName(ctx, networkId, optional)
Update network ID's name.

Updates name of a specified network ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **networkId** | **string**| (Required) The ID of the network | 
 **optional** | ***NetworkIdApiUpdateNetworkIdSNameOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdApiUpdateNetworkIdSNameOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of NetworkIdSetNameBody**](NetworkIdSetNameBody.md)|  | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

