# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetBothLocalIdsAndDiscoverableRemoteIds**](SearchApi.md#GetBothLocalIdsAndDiscoverableRemoteIds) | **Get** /network_ids/search | Get both local IDs and discoverable remote IDs

# **GetBothLocalIdsAndDiscoverableRemoteIds**
> InlineResponse20043 GetBothLocalIdsAndDiscoverableRemoteIds(ctx, optional)
Get both local IDs and discoverable remote IDs

Retrieves a list of all local and discoverable remote network IDs. Can be filtered. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***SearchApiGetBothLocalIdsAndDiscoverableRemoteIdsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SearchApiGetBothLocalIdsAndDiscoverableRemoteIdsOpts struct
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

