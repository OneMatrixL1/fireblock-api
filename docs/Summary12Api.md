# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetPositionsSummary**](Summary12Api.md#GetPositionsSummary) | **Get** /staking/positions/summary | Get positions summary
[**GetPositionsSummaryByVault**](Summary12Api.md#GetPositionsSummaryByVault) | **Get** /staking/positions/summary/vaults | Get positions summary by vault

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

