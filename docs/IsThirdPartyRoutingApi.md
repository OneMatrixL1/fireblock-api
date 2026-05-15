# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**RetrieveThirdPartyNetworkRoutingValidation**](IsThirdPartyRoutingApi.md#RetrieveThirdPartyNetworkRoutingValidation) | **Get** /network_connections/{connectionId}/is_third_party_routing/{assetType} | Retrieve third-party network routing validation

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

