# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreatesANewNetworkId**](NetworkIdsApi.md#CreatesANewNetworkId) | **Post** /network_ids | Creates a new Network ID
[**DeleteSpecificNetworkId**](NetworkIdsApi.md#DeleteSpecificNetworkId) | **Delete** /network_ids/{networkId} | Delete specific network ID.
[**GetAllNetworkIds**](NetworkIdsApi.md#GetAllNetworkIds) | **Get** /network_ids | Get all network IDs
[**GetBothLocalIdsAndDiscoverableRemoteIds**](NetworkIdsApi.md#GetBothLocalIdsAndDiscoverableRemoteIds) | **Get** /network_ids/search | Get both local IDs and discoverable remote IDs
[**ReturnAllEnabledRoutingPolicyAssetGroups**](NetworkIdsApi.md#ReturnAllEnabledRoutingPolicyAssetGroups) | **Get** /network_ids/routing_policy_asset_groups | Return all enabled routing policy asset groups
[**ReturnSpecificNetworkId**](NetworkIdsApi.md#ReturnSpecificNetworkId) | **Get** /network_ids/{networkId} | Return specific network ID.
[**UpdateNetworkIdRoutingPolicy**](NetworkIdsApi.md#UpdateNetworkIdRoutingPolicy) | **Patch** /network_ids/{networkId}/set_routing_policy | Update network id routing policy.
[**UpdateNetworkIdSDiscoverability**](NetworkIdsApi.md#UpdateNetworkIdSDiscoverability) | **Patch** /network_ids/{networkId}/set_discoverability | Update network ID&#x27;s discoverability.
[**UpdateNetworkIdSName**](NetworkIdsApi.md#UpdateNetworkIdSName) | **Patch** /network_ids/{networkId}/set_name | Update network ID&#x27;s name.

# **CreatesANewNetworkId**
> InlineResponse20044 CreatesANewNetworkId(ctx, optional)
Creates a new Network ID

Create a new Network ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NetworkIdsApiCreatesANewNetworkIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdsApiCreatesANewNetworkIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of NetworkIdsBody**](NetworkIdsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20044**](inline_response_200_44.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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

# **GetAllNetworkIds**
> []InlineResponse20045 GetAllNetworkIds(ctx, )
Get all network IDs

Retrieves a list of all local and discoverable remote network IDs.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse20045**](inline_response_200_45.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetBothLocalIdsAndDiscoverableRemoteIds**
> InlineResponse20043 GetBothLocalIdsAndDiscoverableRemoteIds(ctx, optional)
Get both local IDs and discoverable remote IDs

Retrieves a list of all local and discoverable remote network IDs. Can be filtered. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NetworkIdsApiGetBothLocalIdsAndDiscoverableRemoteIdsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdsApiGetBothLocalIdsAndDiscoverableRemoteIdsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **optional.String**| Search string - displayName networkId. Optional | 
 **excludeSelf** | **optional.String**| Exclude your networkIds. Optional, default false | 
 **onlySelf** | **optional.String**| Include just your networkIds. Optional, default false | 
 **excludeConnected** | **optional.String**| Exclude connected networkIds. Optional, default false | 
 **pageCursor** | **optional.String**| ID of the record after which to fetch $limit records | 
 **pageSize** | **optional.String**| Number of records to fetch. By default, it is 50 | 

### Return type

[**InlineResponse20043**](inline_response_200_43.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnAllEnabledRoutingPolicyAssetGroups**
> []string ReturnAllEnabledRoutingPolicyAssetGroups(ctx, )
Return all enabled routing policy asset groups

Returns all enabled routing policy asset groups

### Required Parameters
This endpoint does not need any parameter.

### Return type

**[]string**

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
 **optional** | ***NetworkIdsApiUpdateNetworkIdRoutingPolicyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdsApiUpdateNetworkIdRoutingPolicyOpts struct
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
 **optional** | ***NetworkIdsApiUpdateNetworkIdSDiscoverabilityOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdsApiUpdateNetworkIdSDiscoverabilityOpts struct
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
 **optional** | ***NetworkIdsApiUpdateNetworkIdSNameOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkIdsApiUpdateNetworkIdSNameOpts struct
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

