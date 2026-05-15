# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetPositionDetails**](PositionsApi.md#GetPositionDetails) | **Get** /staking/positions/{id} | Get position details
[**GetPositionsSummary**](PositionsApi.md#GetPositionsSummary) | **Get** /staking/positions/summary | Get positions summary
[**GetPositionsSummaryByVault**](PositionsApi.md#GetPositionsSummaryByVault) | **Get** /staking/positions/summary/vaults | Get positions summary by vault
[**ListStakingPositions**](PositionsApi.md#ListStakingPositions) | **Get** /staking/positions | List staking positions

# **GetPositionDetails**
> InlineResponse200129 GetPositionDetails(ctx, id)
Get position details

Returns full details for a single staking position: amounts, rewards, status, chain, and vault.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) Unique identifier of the staking position. | 

### Return type

[**InlineResponse200129**](inline_response_200_129.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetPositionsSummary**
> InlineResponse200128 GetPositionsSummary(ctx, )
Get positions summary

Returns an aggregated cross-vault summary: active/inactive counts, total staked, and total rewards per chain.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200128**](inline_response_200_128.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetPositionsSummaryByVault**
> InlineResponse200127 GetPositionsSummaryByVault(ctx, )
Get positions summary by vault

Returns per-vault aggregates: status breakdown, total staked, and total rewards per chain.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200127**](inline_response_200_127.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListStakingPositions**
> []InlineResponse200130 ListStakingPositions(ctx, optional)
List staking positions

Returns all staking positions with core details: amounts, rewards, status, chain, and vault. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***PositionsApiListStakingPositionsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a PositionsApiListStakingPositionsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chainDescriptor** | **optional.String**| Protocol identifier to filter positions (e.g., ATOM_COS/AXL/CELESTIA}). If omitted, positions across all supported chains are returned. | 

### Return type

[**[]InlineResponse200130**](inline_response_200_130.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

