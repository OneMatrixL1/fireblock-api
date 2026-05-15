# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeployLayerzeroAdapters**](LayerzeroApi.md#DeployLayerzeroAdapters) | **Post** /tokenization/multichain/bridge/layerzero | Deploy LayerZero adapters
[**GetLayerzeroDvnConfiguration**](LayerzeroApi.md#GetLayerzeroDvnConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/dvns | Get LayerZero DVN configuration
[**GetLayerzeroPeers**](LayerzeroApi.md#GetLayerzeroPeers) | **Get** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/peers | Get LayerZero peers
[**RemoveLayerzeroAdapters**](LayerzeroApi.md#RemoveLayerzeroAdapters) | **Delete** /tokenization/multichain/bridge/layerzero | Remove LayerZero adapters
[**RemoveLayerzeroPeers**](LayerzeroApi.md#RemoveLayerzeroPeers) | **Delete** /tokenization/multichain/bridge/layerzero/config/peers | Remove LayerZero peers
[**SetLayerzeroDvnConfiguration**](LayerzeroApi.md#SetLayerzeroDvnConfiguration) | **Post** /tokenization/multichain/bridge/layerzero/config/dvns | Set LayerZero DVN configuration
[**SetLayerzeroPeers**](LayerzeroApi.md#SetLayerzeroPeers) | **Post** /tokenization/multichain/bridge/layerzero/config/peers | Set LayerZero peers
[**ValidateLayerzeroChannelConfiguration**](LayerzeroApi.md#ValidateLayerzeroChannelConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/validate | Validate LayerZero channel configuration

# **DeployLayerzeroAdapters**
> []InlineResponse200110 DeployLayerzeroAdapters(ctx, optional)
Deploy LayerZero adapters

Deploy LayerZero adapters for multichain token bridging functionality. This endpoint creates adapter contracts that enable cross-chain token transfers.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***LayerzeroApiDeployLayerzeroAdaptersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a LayerzeroApiDeployLayerzeroAdaptersOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of BridgeLayerzeroBody**](BridgeLayerzeroBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**[]InlineResponse200110**](inline_response_200_110.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetLayerzeroDvnConfiguration**
> InlineResponse200107 GetLayerzeroDvnConfiguration(ctx, adapterTokenLinkId, optional)
Get LayerZero DVN configuration

Retrieve the DVN (Data Verification Network) configuration for a specific adapter. Returns DVN configurations for channels between the source adapter and its peers.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **adapterTokenLinkId** | **string**| (Required) The token link id of the adapter token link | 
 **optional** | ***LayerzeroApiGetLayerzeroDvnConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a LayerzeroApiGetLayerzeroDvnConfigurationOpts struct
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

# **GetLayerzeroPeers**
> InlineResponse200106 GetLayerzeroPeers(ctx, adapterTokenLinkId)
Get LayerZero peers

Retrieve the LayerZero peers configured for a specific adapter. Returns information about peer relationships for cross-chain communication.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **adapterTokenLinkId** | **string**| (Required) The token link id of the adapter token link | 

### Return type

[**InlineResponse200106**](inline_response_200_106.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RemoveLayerzeroAdapters**
> InlineResponse200111 RemoveLayerzeroAdapters(ctx, optional)
Remove LayerZero adapters

Remove LayerZero adapters by deactivating and unlinking them. This endpoint revokes roles and deactivates the specified adapter contracts.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***LayerzeroApiRemoveLayerzeroAdaptersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a LayerzeroApiRemoveLayerzeroAdaptersOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of BridgeLayerzeroBody1**](BridgeLayerzeroBody1.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200111**](inline_response_200_111.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RemoveLayerzeroPeers**
> InlineResponse200105 RemoveLayerzeroPeers(ctx, optional)
Remove LayerZero peers

Remove LayerZero peers to disconnect adapter contracts. This endpoint removes peer relationships between LayerZero adapters.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***LayerzeroApiRemoveLayerzeroPeersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a LayerzeroApiRemoveLayerzeroPeersOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ConfigPeersBody1**](ConfigPeersBody1.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200105**](inline_response_200_105.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetLayerzeroDvnConfiguration**
> InlineResponse200108 SetLayerzeroDvnConfiguration(ctx, optional)
Set LayerZero DVN configuration

Configure DVN settings for LayerZero adapters. This endpoint sets up the DVN configuration for message verification between source and destination adapters.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***LayerzeroApiSetLayerzeroDvnConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a LayerzeroApiSetLayerzeroDvnConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ConfigDvnsBody**](ConfigDvnsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200108**](inline_response_200_108.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetLayerzeroPeers**
> InlineResponse200105 SetLayerzeroPeers(ctx, optional)
Set LayerZero peers

Set LayerZero peers to establish connections between adapter contracts. This endpoint creates peer relationships that enable cross-chain communication. It sets the destination adapter as a peer of the source adapter. If `bidirectional` is true, it also sets the source adapter as a peer of the destination adapter(s).

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***LayerzeroApiSetLayerzeroPeersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a LayerzeroApiSetLayerzeroPeersOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ConfigPeersBody**](ConfigPeersBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200105**](inline_response_200_105.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ValidateLayerzeroChannelConfiguration**
> InlineResponse200109 ValidateLayerzeroChannelConfiguration(ctx, optional)
Validate LayerZero channel configuration

Validate the LayerZero channel configuration between adapters. This endpoint checks if the channel configuration is correct and returns any validation errors.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***LayerzeroApiValidateLayerzeroChannelConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a LayerzeroApiValidateLayerzeroChannelConfigurationOpts struct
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

