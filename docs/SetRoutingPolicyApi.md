# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**UpdateNetworkConnectionRoutingPolicy**](SetRoutingPolicyApi.md#UpdateNetworkConnectionRoutingPolicy) | **Patch** /network_connections/{connectionId}/set_routing_policy | Update network connection routing policy.

# **UpdateNetworkConnectionRoutingPolicy**
> InlineResponse201 UpdateNetworkConnectionRoutingPolicy(ctx, connectionId, optional)
Update network connection routing policy.

Updates an existing network connection's routing policy.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **connectionId** | **string**| (Required) The ID of the network connection | 
 **optional** | ***SetRoutingPolicyApiUpdateNetworkConnectionRoutingPolicyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SetRoutingPolicyApiUpdateNetworkConnectionRoutingPolicyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ConnectionIdSetRoutingPolicyBody**](ConnectionIdSetRoutingPolicyBody.md)|  | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

