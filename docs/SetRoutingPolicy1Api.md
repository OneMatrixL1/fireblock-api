# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**UpdateNetworkIdRoutingPolicy**](SetRoutingPolicy1Api.md#UpdateNetworkIdRoutingPolicy) | **Patch** /network_ids/{networkId}/set_routing_policy | Update network id routing policy.

# **UpdateNetworkIdRoutingPolicy**
> InlineResponse201 UpdateNetworkIdRoutingPolicy(ctx, networkId, optional)
Update network id routing policy.

Updates the routing policy of a specified network ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **networkId** | **string**| (Required) The ID of the network | 
 **optional** | ***SetRoutingPolicy1ApiUpdateNetworkIdRoutingPolicyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SetRoutingPolicy1ApiUpdateNetworkIdRoutingPolicyOpts struct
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

