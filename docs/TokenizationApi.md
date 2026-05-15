# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**BurnTokens**](TokenizationApi.md#BurnTokens) | **Post** /tokenization/collections/{id}/tokens/burn | Burn tokens
[**CreateANewCollection**](TokenizationApi.md#CreateANewCollection) | **Post** /tokenization/collections | Create a new collection
[**DeleteACollectionLink**](TokenizationApi.md#DeleteACollectionLink) | **Delete** /tokenization/collections/{id} | Delete a collection link
[**DeleteAContractTemplateById**](TokenizationApi.md#DeleteAContractTemplateById) | **Delete** /tokenization/templates/{contractTemplateId} | Delete a contract template by id
[**DeployContract**](TokenizationApi.md#DeployContract) | **Post** /tokenization/templates/{contractTemplateId}/deploy | Deploy contract
[**DeployLayerzeroAdapters**](TokenizationApi.md#DeployLayerzeroAdapters) | **Post** /tokenization/multichain/bridge/layerzero | Deploy LayerZero adapters
[**FetchTheContractAbi**](TokenizationApi.md#FetchTheContractAbi) | **Post** /tokenization/contracts/fetch_abi | Fetch the contract ABI
[**GetACollectionById**](TokenizationApi.md#GetACollectionById) | **Get** /tokenization/collections/{id} | Get a collection by id
[**GetCollectionTokenDetails**](TokenizationApi.md#GetCollectionTokenDetails) | **Get** /tokenization/collections/{id}/tokens/{tokenId} | Get collection token details
[**GetCollections**](TokenizationApi.md#GetCollections) | **Get** /tokenization/collections | Get collections
[**GetDeterministicAddressForContractDeployment**](TokenizationApi.md#GetDeterministicAddressForContractDeployment) | **Post** /tokenization/multichain/deterministic_address | Get deterministic address for contract deployment
[**GetLayerzeroDvnConfiguration**](TokenizationApi.md#GetLayerzeroDvnConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/dvns | Get LayerZero DVN configuration
[**GetLayerzeroPeers**](TokenizationApi.md#GetLayerzeroPeers) | **Get** /tokenization/multichain/bridge/layerzero/config/{adapterTokenLinkId}/peers | Get LayerZero peers
[**GetSupportedBlockchainsForTheTemplate**](TokenizationApi.md#GetSupportedBlockchainsForTheTemplate) | **Get** /tokenization/templates/{contractTemplateId}/supported_blockchains | Get supported blockchains for the template
[**GetTheTotalCountOfLinkedTokens**](TokenizationApi.md#GetTheTotalCountOfLinkedTokens) | **Get** /tokenization/tokens/count | Get the total count of linked tokens
[**IssueANewToken**](TokenizationApi.md#IssueANewToken) | **Post** /tokenization/tokens | Issue a new token
[**IssueATokenOnOneOrMoreBlockchains**](TokenizationApi.md#IssueATokenOnOneOrMoreBlockchains) | **Post** /tokenization/multichain/tokens | Issue a token on one or more blockchains
[**LinkAContract**](TokenizationApi.md#LinkAContract) | **Post** /tokenization/tokens/link | Link a contract
[**ListAllContractTemplates**](TokenizationApi.md#ListAllContractTemplates) | **Get** /tokenization/templates | List all contract templates
[**ListAllLinkedTokens**](TokenizationApi.md#ListAllLinkedTokens) | **Get** /tokenization/tokens | List all linked tokens
[**ListDeployedContractsData**](TokenizationApi.md#ListDeployedContractsData) | **Get** /tokenization/contracts | List deployed contracts data
[**MintTokens**](TokenizationApi.md#MintTokens) | **Post** /tokenization/collections/{id}/tokens/mint | Mint tokens
[**ReissueAMultichainToken**](TokenizationApi.md#ReissueAMultichainToken) | **Post** /tokenization/multichain/reissue/token/{tokenLinkId} | Reissue a multichain token
[**RemoveLayerzeroAdapters**](TokenizationApi.md#RemoveLayerzeroAdapters) | **Delete** /tokenization/multichain/bridge/layerzero | Remove LayerZero adapters
[**RemoveLayerzeroPeers**](TokenizationApi.md#RemoveLayerzeroPeers) | **Delete** /tokenization/multichain/bridge/layerzero/config/peers | Remove LayerZero peers
[**ReturnALinkedToken**](TokenizationApi.md#ReturnALinkedToken) | **Get** /tokenization/tokens/{id} | Return a linked token
[**ReturnContractTemplateById**](TokenizationApi.md#ReturnContractTemplateById) | **Get** /tokenization/templates/{contractTemplateId} | Return contract template by id
[**ReturnContractTemplateSConstructor**](TokenizationApi.md#ReturnContractTemplateSConstructor) | **Get** /tokenization/templates/{contractTemplateId}/constructor | Return contract template&#x27;s constructor
[**ReturnContractTemplateSFunction**](TokenizationApi.md#ReturnContractTemplateSFunction) | **Get** /tokenization/templates/{contractTemplateId}/function | Return contract template&#x27;s function
[**ReturnDeployedContractData**](TokenizationApi.md#ReturnDeployedContractData) | **Get** /tokenization/contracts/{assetId}/{contractAddress} | Return deployed contract data
[**ReturnDeployedContractDataById**](TokenizationApi.md#ReturnDeployedContractDataById) | **Get** /tokenization/contracts/{id} | Return deployed contract data by id
[**SaveContractAbi**](TokenizationApi.md#SaveContractAbi) | **Post** /tokenization/contracts/abi | Save contract ABI
[**SetLayerzeroDvnConfiguration**](TokenizationApi.md#SetLayerzeroDvnConfiguration) | **Post** /tokenization/multichain/bridge/layerzero/config/dvns | Set LayerZero DVN configuration
[**SetLayerzeroPeers**](TokenizationApi.md#SetLayerzeroPeers) | **Post** /tokenization/multichain/bridge/layerzero/config/peers | Set LayerZero peers
[**UnlinkAToken**](TokenizationApi.md#UnlinkAToken) | **Delete** /tokenization/tokens/{id} | Unlink a token
[**UploadContractTemplate**](TokenizationApi.md#UploadContractTemplate) | **Post** /tokenization/templates | Upload contract template
[**ValidateLayerzeroChannelConfiguration**](TokenizationApi.md#ValidateLayerzeroChannelConfiguration) | **Get** /tokenization/multichain/bridge/layerzero/validate | Validate LayerZero channel configuration

# **BurnTokens**
> InlineResponse2021 BurnTokens(ctx, id, optional)
Burn tokens

Burn tokens in a collection

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The collection link id | 
 **optional** | ***TokenizationApiBurnTokensOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiBurnTokensOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TokensBurnBody**](TokensBurnBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2021**](inline_response_202_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateANewCollection**
> InlineResponse200112 CreateANewCollection(ctx, optional)
Create a new collection

Create a new collection and link it as a token. </br>Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, and Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiCreateANewCollectionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiCreateANewCollectionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TokenizationCollectionsBody**](TokenizationCollectionsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200112**](inline_response_200_112.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteACollectionLink**
> DeleteACollectionLink(ctx, id)
Delete a collection link

Delete a collection link

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The token link id | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteAContractTemplateById**
> DeleteAContractTemplateById(ctx, contractTemplateId)
Delete a contract template by id

Delete a contract by id. allowed only for private contract templates. Notice: it is irreversible!

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeployContract**
> InlineResponse2021 DeployContract(ctx, contractTemplateId, optional)
Deploy contract

Deploy a new contract by contract template id. If you wish to deploy a token (ERC20, ERC721 etc), and create asset please use POST /tokenization

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***TokenizationApiDeployContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiDeployContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ContractTemplateIdDeployBody**](ContractTemplateIdDeployBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2021**](inline_response_202_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeployLayerzeroAdapters**
> []InlineResponse200110 DeployLayerzeroAdapters(ctx, optional)
Deploy LayerZero adapters

Deploy LayerZero adapters for multichain token bridging functionality. This endpoint creates adapter contracts that enable cross-chain token transfers.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiDeployLayerzeroAdaptersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiDeployLayerzeroAdaptersOpts struct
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

# **FetchTheContractAbi**
> InlineResponse20099 FetchTheContractAbi(ctx, optional)
Fetch the contract ABI

Fetch the ABI. If not found fetch the ABI from the block explorer

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiFetchTheContractAbiOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiFetchTheContractAbiOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ContractsFetchAbiBody**](ContractsFetchAbiBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20099**](inline_response_200_99.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetACollectionById**
> InlineResponse200112 GetACollectionById(ctx, id)
Get a collection by id

Get a collection by id

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The token link id | 

### Return type

[**InlineResponse200112**](inline_response_200_112.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetCollectionTokenDetails**
> InlineResponse200112 GetCollectionTokenDetails(ctx, id, tokenId)
Get collection token details

Get collection token details by id

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The collection link id | 
  **tokenId** | **string**| (Required) The tokenId as it appears on the blockchain | 

### Return type

[**InlineResponse200112**](inline_response_200_112.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetCollections**
> InlineResponse200113 GetCollections(ctx, optional)
Get collections

Get collections (paginated). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiGetCollectionsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiGetCollectionsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Page cursor to get the next page, for example - \&quot;MjAyMy0xMi0xMyAyMDozNjowOC4zMDI&#x3D;:MTEwMA&#x3D;&#x3D;\&quot; | 
 **pageSize** | **optional.String**| Number of items per page (max 100), requesting more then 100 will return 100 items | 

### Return type

[**InlineResponse200113**](inline_response_200_113.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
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
 **optional** | ***TokenizationApiGetDeterministicAddressForContractDeploymentOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiGetDeterministicAddressForContractDeploymentOpts struct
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
 **optional** | ***TokenizationApiGetLayerzeroDvnConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiGetLayerzeroDvnConfigurationOpts struct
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

# **GetSupportedBlockchainsForTheTemplate**
> InlineResponse20095 GetSupportedBlockchainsForTheTemplate(ctx, contractTemplateId)
Get supported blockchains for the template

Get supported blockchains for the template

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 

### Return type

[**InlineResponse20095**](inline_response_200_95.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTheTotalCountOfLinkedTokens**
> InlineResponse200101 GetTheTotalCountOfLinkedTokens(ctx, )
Get the total count of linked tokens

Get the total count of linked tokens

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200101**](inline_response_200_101.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **IssueANewToken**
> InlineResponse200102 IssueANewToken(ctx, optional)
Issue a new token

Facilitates the creation of a new token, supporting both EVM-based and Stellar/Ripple platforms. For EVM, it deploys the corresponding contract template to the blockchain and links the token to the workspace. For Stellar/Ripple, it links a newly created token directly to the workspace without deploying a contract. Returns the token link with status \"PENDING\" until the token is deployed or \"SUCCESS\" if no deployment is needed. </br>Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, and Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiIssueANewTokenOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiIssueANewTokenOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TokenizationTokensBody**](TokenizationTokensBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200102**](inline_response_200_102.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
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
 **optional** | ***TokenizationApiIssueATokenOnOneOrMoreBlockchainsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiIssueATokenOnOneOrMoreBlockchainsOpts struct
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

# **LinkAContract**
> InlineResponse200102 LinkAContract(ctx, optional)
Link a contract

Link an a contract

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiLinkAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiLinkAContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TokensLinkBody**](TokensLinkBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200102**](inline_response_200_102.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListAllContractTemplates**
> InlineResponse20097 ListAllContractTemplates(ctx, optional)
List all contract templates

Return minimal representation of all the contract templates available for the workspace. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiListAllContractTemplatesOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiListAllContractTemplatesOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **optional.String**| Items per page (max 100) | 
 **offset** | **optional.String**| Paging offset | 
 **pageCursor** | **optional.String**| Page cursor to get the next page | 
 **pageSize** | **optional.String**| Number of items per page, requesting more then max will return max items | 
 **type_** | **optional.String**| The type of the contract templates you wish to retrieve. Can accept one type, more or none | 
 **initializationPhase** | **optional.String**| For standalone contracts use ON_DEPLOYMENT and for contracts that are behind proxies use POST_DEPLOYMENT | 

### Return type

[**InlineResponse20097**](inline_response_200_97.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListAllLinkedTokens**
> InlineResponse200103 ListAllLinkedTokens(ctx, optional)
List all linked tokens

Return all linked tokens (paginated)

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiListAllLinkedTokensOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiListAllLinkedTokensOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Page cursor to get the next page | 
 **pageSize** | **optional.String**| Number of items per page, requesting more then max will return max items | 

### Return type

[**InlineResponse200103**](inline_response_200_103.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListDeployedContractsData**
> InlineResponse200100 ListDeployedContractsData(ctx, optional)
List deployed contracts data

Return a filtered lean representation of the deployed contracts data on all blockchains (paginated)

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiListDeployedContractsDataOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiListDeployedContractsDataOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Page cursor to get the next page | 
 **pageSize** | **optional.String**| Number of items per page, requesting more then max will return max items | 
 **contractAddress** | **optional.String**| The contract&#x27;s onchain address | 
 **baseAssetId** | **optional.String**|  | 
 **contractTemplateId** | **optional.String**|  | 

### Return type

[**InlineResponse200100**](inline_response_200_100.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **MintTokens**
> InlineResponse2021 MintTokens(ctx, id, optional)
Mint tokens

Mint tokens and upload metadata

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The collection link id | 
 **optional** | ***TokenizationApiMintTokensOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiMintTokensOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TokensMintBody**](TokensMintBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2021**](inline_response_202_1.md)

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
 **optional** | ***TokenizationApiReissueAMultichainTokenOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiReissueAMultichainTokenOpts struct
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
 **optional** | ***TokenizationApiRemoveLayerzeroAdaptersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiRemoveLayerzeroAdaptersOpts struct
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
 **optional** | ***TokenizationApiRemoveLayerzeroPeersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiRemoveLayerzeroPeersOpts struct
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

# **ReturnALinkedToken**
> InlineResponse200102 ReturnALinkedToken(ctx, id)
Return a linked token

Return a linked token, with its status and metadata.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The token link id | 

### Return type

[**InlineResponse200102**](inline_response_200_102.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnContractTemplateById**
> InlineResponse20096 ReturnContractTemplateById(ctx, contractTemplateId)
Return contract template by id

Return detailed information about the contract template

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 

### Return type

[**InlineResponse20096**](inline_response_200_96.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnContractTemplateSConstructor**
> InlineResponse20094 ReturnContractTemplateSConstructor(ctx, contractTemplateId, optional)
Return contract template's constructor

Return contract template's constructor ABI

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***TokenizationApiReturnContractTemplateSConstructorOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiReturnContractTemplateSConstructorOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **withDocs** | **optional.String**| true if you want to get the abi with its docs | 

### Return type

[**InlineResponse20094**](inline_response_200_94.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnContractTemplateSFunction**
> InlineResponse20094 ReturnContractTemplateSFunction(ctx, contractTemplateId, optional)
Return contract template's function

Return contract template`s function ABI by signature

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***TokenizationApiReturnContractTemplateSFunctionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiReturnContractTemplateSFunctionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **functionSignature** | **optional.String**| (Required)  | 

### Return type

[**InlineResponse20094**](inline_response_200_94.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnDeployedContractData**
> InlineResponse20098 ReturnDeployedContractData(ctx, assetId, contractAddress)
Return deployed contract data

Return deployed contract data by blockchain native asset id and contract address

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **assetId** | **string**| (Required)  | 
  **contractAddress** | **string**| (Required) The contract&#x27;s onchain address | 

### Return type

[**InlineResponse20098**](inline_response_200_98.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnDeployedContractDataById**
> InlineResponse20098 ReturnDeployedContractDataById(ctx, id)
Return deployed contract data by id

Return deployed contract data by id

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The deployed contract data identifier | 

### Return type

[**InlineResponse20098**](inline_response_200_98.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SaveContractAbi**
> InlineResponse20099 SaveContractAbi(ctx, optional)
Save contract ABI

Save contract ABI for the tenant

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiSaveContractAbiOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiSaveContractAbiOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ContractsAbiBody**](ContractsAbiBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20099**](inline_response_200_99.md)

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
 **optional** | ***TokenizationApiSetLayerzeroDvnConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiSetLayerzeroDvnConfigurationOpts struct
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
 **optional** | ***TokenizationApiSetLayerzeroPeersOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiSetLayerzeroPeersOpts struct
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

# **UnlinkAToken**
> UnlinkAToken(ctx, id)
Unlink a token

Unlink a token. The token will be unlinked from the workspace. The token will not be deleted on chain nor the refId, only the link to the workspace will be removed.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The token link id | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UploadContractTemplate**
> InlineResponse20096 UploadContractTemplate(ctx, optional)
Upload contract template

Upload a new contract template. This contract template will be available for the workspace

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TokenizationApiUploadContractTemplateOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiUploadContractTemplateOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TokenizationTemplatesBody**](TokenizationTemplatesBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20096**](inline_response_200_96.md)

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
 **optional** | ***TokenizationApiValidateLayerzeroChannelConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TokenizationApiValidateLayerzeroChannelConfigurationOpts struct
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

