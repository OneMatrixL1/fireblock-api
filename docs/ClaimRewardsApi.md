# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ClaimAccruedRewards**](ClaimRewardsApi.md#ClaimAccruedRewards) | **Post** /staking/chains/{chainDescriptor}/claim_rewards | Claim accrued rewards

# **ClaimAccruedRewards**
> ClaimAccruedRewards(ctx, chainDescriptor, optional)
Claim accrued rewards

Claims available staking rewards for the specified chain and vault. Supported chains: Solana and Polygon (Matic). Behavior depends on protocol reward distribution.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the claim rewards staking operation (e.g., MATIC/SOL). | 
 **optional** | ***ClaimRewardsApiClaimAccruedRewardsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ClaimRewardsApiClaimAccruedRewardsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ChainDescriptorClaimRewardsBody**](ChainDescriptorClaimRewardsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

