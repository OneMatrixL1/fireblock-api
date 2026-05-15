# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetChainLevelStakingParameters**](ChainInfoApi.md#GetChainLevelStakingParameters) | **Get** /staking/chains/{chainDescriptor}/chainInfo | Get chain-level staking parameters

# **GetChainLevelStakingParameters**
> InlineResponse200126 GetChainLevelStakingParameters(ctx, chainDescriptor)
Get chain-level staking parameters

Returns chain-specific staking information such as epoch/slot cadence, lockup or unbonding periods, fee/reward mechanics, and other operational constraints.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the chain info staking operation (e.g., ETH/MATIC/SOL). | 

### Return type

[**InlineResponse200126**](inline_response_200_126.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

