# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteANetworkConnectionById**](ConnectionIdApi.md#DeleteANetworkConnectionById) | **Delete** /network_connections/{connectionId} | Delete a network connection by ID
[**GetANetworkConnection**](ConnectionIdApi.md#GetANetworkConnection) | **Get** /network_connections/{connectionId} | Get a network connection
[**RetrieveThirdPartyNetworkRoutingValidation**](ConnectionIdApi.md#RetrieveThirdPartyNetworkRoutingValidation) | **Get** /network_connections/{connectionId}/is_third_party_routing/{assetType} | Retrieve third-party network routing validation
[**UpdateNetworkConnectionRoutingPolicy**](ConnectionIdApi.md#UpdateNetworkConnectionRoutingPolicy) | **Patch** /network_connections/{connectionId}/set_routing_policy | Update network connection routing policy.

# **DeleteANetworkConnectionById**
> InlineResponse201 DeleteANetworkConnectionById(ctx, connectionId)
Delete a network connection by ID

Deletes an existing network connection specified by its connection ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **connectionId** | **string**| (Required) The ID of the network connection to delete | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetANetworkConnection**
> InlineResponse20041 GetANetworkConnection(ctx, connectionId)
Get a network connection

Gets a network connection by ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **connectionId** | **string**| (Required) The ID of the network connection to delete | 

### Return type

[**InlineResponse20041**](inline_response_200_41.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveThirdPartyNetworkRoutingValidation**
> InlineResponse20040 RetrieveThirdPartyNetworkRoutingValidation(ctx, connectionId, assetType)
Retrieve third-party network routing validation

The Fireblocks Network allows for flexibility around incoming deposits. A receiver can receive network deposits to locations other than Fireblocks. This endpoint validates whether future transactions are routed to the displayed recipient or to a 3rd party.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **connectionId** | **string**| (Required) The ID of the network connection | 
  **assetType** | **string**| (Required) The destination asset type | 

### Return type

[**InlineResponse20040**](inline_response_200_40.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateNetworkConnectionRoutingPolicy**
> InlineResponse201 UpdateNetworkConnectionRoutingPolicy(ctx, connectionId, optional)
Update network connection routing policy.

Updates an existing network connection's routing policy.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **connectionId** | **string**| (Required) The ID of the network connection | 
 **optional** | ***ConnectionIdApiUpdateNetworkConnectionRoutingPolicyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ConnectionIdApiUpdateNetworkConnectionRoutingPolicyOpts struct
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

