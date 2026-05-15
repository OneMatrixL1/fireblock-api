# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeployLayerzeroAdapters**](MultichainApi.md#DeployLayerzeroAdapters) | **Post** /tokenization/multichain/bridge/layerzero | Deploy LayerZero adapters
[**GetDeterministicAddressForContractDeployment**](MultichainApi.md#GetDeterministicAddressForContractDeployment) | **Post** /tokenization/multichain/deterministic_address | Get deterministic address for contract deployment
[**GetLayerzeroDvnConfiguration**](MultichainApi.md#GetLayerzeroDvnConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/dvns | Get LayerZero DVN configuration
[**GetLayerzeroPeers**](MultichainApi.md#GetLayerzeroPeers) | **Get** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/peers | Get LayerZero peers
[**IssueATokenOnOneOrMoreBlockchains**](MultichainApi.md#IssueATokenOnOneOrMoreBlockchains) | **Post** /tokenization/multichain/tokens | Issue a token on one or more blockchains
[**ReissueAMultichainToken**](MultichainApi.md#ReissueAMultichainToken) | **Post** /tokenization/multichain/reissue/token/{tokenLinkId} | Reissue a multichain token
[**RemoveLayerzeroAdapters**](MultichainApi.md#RemoveLayerzeroAdapters) | **Delete** /tokenization/multichain/bridge/layerzero | Remove LayerZero adapters
[**RemoveLayerzeroPeers**](MultichainApi.md#RemoveLayerzeroPeers) | **Delete** /tokenization/multichain/bridge/layerzero/config/peers | Remove LayerZero peers
[**SetLayerzeroDvnConfiguration**](MultichainApi.md#SetLayerzeroDvnConfiguration) | **Post** /tokenization/multichain/bridge/layerzero/config/dvns | Set LayerZero DVN configuration
[**SetLayerzeroPeers**](MultichainApi.md#SetLayerzeroPeers) | **Post** /tokenization/multichain/bridge/layerzero/config/peers | Set LayerZero peers
[**ValidateLayerzeroChannelConfiguration**](MultichainApi.md#ValidateLayerzeroChannelConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/validate | Validate LayerZero channel configuration

# **DeployLayerzeroAdapters**
> []InlineResponse200110 DeployLayerzeroAdapters(ctx, optional)
Deploy LayerZero adapters

Deploy LayerZero adapters for multichain token bridging functionality. This endpoint creates adapter contracts that enable cross-chain token transfers.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***MultichainApiDeployLayerzeroAdaptersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiDeployLayerzeroAdaptersOpts struct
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

# **GetDeterministicAddressForContractDeployment**
> InlineResponse200104 GetDeterministicAddressForContractDeployment(ctx, optional)
Get deterministic address for contract deployment

Get a deterministic address for contract deployment. The address is derived from the contract's bytecode and  provided salt. This endpoint is used to get the address of a contract that will be deployed in the future.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***MultichainApiGetDeterministicAddressForContractDeploymentOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiGetDeterministicAddressForContractDeploymentOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of MultichainDeterministicAddressBody**](MultichainDeterministicAddressBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200104**](inline_response_200_104.md)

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
 **optional** | ***MultichainApiGetLayerzeroDvnConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiGetLayerzeroDvnConfigurationOpts struct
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

# **IssueATokenOnOneOrMoreBlockchains**
> []InlineResponse2018 IssueATokenOnOneOrMoreBlockchains(ctx, optional)
Issue a token on one or more blockchains

Facilitates the creation of a new token on one or more blockchains.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***MultichainApiIssueATokenOnOneOrMoreBlockchainsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiIssueATokenOnOneOrMoreBlockchainsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of MultichainTokensBody**](MultichainTokensBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**[]InlineResponse2018**](inline_response_201_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReissueAMultichainToken**
> []InlineResponse2018 ReissueAMultichainToken(ctx, tokenLinkId, optional)
Reissue a multichain token

Reissue a multichain token. This endpoint allows you to reissue a token on one or more blockchains. The token must be initially issued using the issueTokenMultiChain endpoint.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **tokenLinkId** | **string**| (Required) The ID of the token link | 
 **optional** | ***MultichainApiReissueAMultichainTokenOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiReissueAMultichainTokenOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TokenTokenLinkIdBody**](TokenTokenLinkIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**[]InlineResponse2018**](inline_response_201_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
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
 **optional** | ***MultichainApiRemoveLayerzeroAdaptersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiRemoveLayerzeroAdaptersOpts struct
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
 **optional** | ***MultichainApiRemoveLayerzeroPeersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiRemoveLayerzeroPeersOpts struct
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
 **optional** | ***MultichainApiSetLayerzeroDvnConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiSetLayerzeroDvnConfigurationOpts struct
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
 **optional** | ***MultichainApiSetLayerzeroPeersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiSetLayerzeroPeersOpts struct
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
 **optional** | ***MultichainApiValidateLayerzeroChannelConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MultichainApiValidateLayerzeroChannelConfigurationOpts struct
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

