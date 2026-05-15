# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateANewNetworkConnection**](NetworkConnectionsApi.md#CreateANewNetworkConnection) | **Post** /network_connections | Create a new network connection
[**DeleteANetworkConnectionById**](NetworkConnectionsApi.md#DeleteANetworkConnectionById) | **Delete** /network_connections/{connectionId} | Delete a network connection by ID
[**GetANetworkConnection**](NetworkConnectionsApi.md#GetANetworkConnection) | **Get** /network_connections/{connectionId} | Get a network connection
[**ListNetworkConnections**](NetworkConnectionsApi.md#ListNetworkConnections) | **Get** /network_connections | List network connections
[**RetrieveThirdPartyNetworkRoutingValidation**](NetworkConnectionsApi.md#RetrieveThirdPartyNetworkRoutingValidation) | **Get** /network_connections/{connectionId}/is_third_party_routing/{assetType} | Retrieve third-party network routing validation
[**UpdateNetworkConnectionRoutingPolicy**](NetworkConnectionsApi.md#UpdateNetworkConnectionRoutingPolicy) | **Patch** /network_connections/{connectionId}/set_routing_policy | Update network connection routing policy.

# **CreateANewNetworkConnection**
> InlineResponse20041 CreateANewNetworkConnection(ctx, optional)
Create a new network connection

Initiates a new network connection. **Note:** This API call is subject to Flexible Routing Schemes.  Your routing policy defines how your transactions are routed. You can choose 1 of the 3 different schemes mentioned below for each asset type:   - **None**; Defines the profile routing to no destination for that asset type. Incoming transactions to asset types routed to `None` will fail.   - **Custom**; Route to an account that you choose. If you remove the account, incoming transactions will fail until you choose another one.   - **Default**; Use the routing specified by the network profile the connection is connected to. This scheme is also referred to as \"Profile Routing\"  Default Workspace Presets:   - Network Profile Crypto → **Custom**   - Network Profile FIAT → **None**   - Network Connection Crypto → **Default**   - Network Connection FIAT → **Default**  Supported asset groups for routing police can be found at `/network_ids/routing_policy_asset_groups`      - **Note**: By default, Custom routing scheme uses (`dstId` = `0`, `dstType` = `VAULT`). 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NetworkConnectionsApiCreateANewNetworkConnectionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkConnectionsApiCreateANewNetworkConnectionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of NetworkConnectionsBody**](NetworkConnectionsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20041**](inline_response_200_41.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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

# **ListNetworkConnections**
> []InlineResponse20042 ListNetworkConnections(ctx, )
List network connections

Returns all network connections.  **Note:** This API call is subject to Flexible Routing Schemes.  Your routing policy defines how your transactions are routed. You can choose 1 of the 3 different schemes mentioned below for each asset type:   - **None**; Defines the profile routing to no destination for that asset type. Incoming transactions to asset types routed to `None` will fail.   - **Custom**; Route to an account that you choose. If you remove the account, incoming transactions will fail until you choose another one.   - **Default**; Use the routing specified by the network profile the connection is connected to. This scheme is also referred to as \"Profile Routing\"  Default Workspace Presets:   - Network Profile Crypto → **Custom**   - Network Profile FIAT → **None**   - Network Connection Crypto → **Default**   - Network Connection FIAT → **Default**

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse20042**](inline_response_200_42.md)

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
 **optional** | ***NetworkConnectionsApiUpdateNetworkConnectionRoutingPolicyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NetworkConnectionsApiUpdateNetworkConnectionRoutingPolicyOpts struct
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

