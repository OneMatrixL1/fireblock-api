# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ClaimAccruedRewards**](ChainsApi.md#ClaimAccruedRewards) | **Post** /staking/chains/{chainDescriptor}/claim_rewards | Claim accrued rewards
[**ConsolidateStakingPositionsEthValidatorConsolidation**](ChainsApi.md#ConsolidateStakingPositionsEthValidatorConsolidation) | **Post** /staking/chains/{chainDescriptor}/consolidate | Consolidate staking positions (ETH validator consolidation)
[**GetChainLevelStakingParameters**](ChainsApi.md#GetChainLevelStakingParameters) | **Get** /staking/chains/{chainDescriptor}/chainInfo | Get chain-level staking parameters
[**InitiateOrAddToExistingStake**](ChainsApi.md#InitiateOrAddToExistingStake) | **Post** /staking/chains/{chainDescriptor}/stake | Initiate or add to existing stake
[**InitiateUnstake**](ChainsApi.md#InitiateUnstake) | **Post** /staking/chains/{chainDescriptor}/unstake | Initiate unstake
[**ListSupportedStakingChains**](ChainsApi.md#ListSupportedStakingChains) | **Get** /staking/chains | List supported staking chains
[**MergeStakingPositions**](ChainsApi.md#MergeStakingPositions) | **Post** /staking/chains/{chainDescriptor}/merge | Merge staking positions
[**SplitAStakingPosition**](ChainsApi.md#SplitAStakingPosition) | **Post** /staking/chains/{chainDescriptor}/split | Split a staking position
[**WithdrawStakedFunds**](ChainsApi.md#WithdrawStakedFunds) | **Post** /staking/chains/{chainDescriptor}/withdraw | Withdraw staked funds

# **ClaimAccruedRewards**
> ClaimAccruedRewards(ctx, chainDescriptor, optional)
Claim accrued rewards

Claims available staking rewards for the specified chain and vault. Supported chains: Solana and Polygon (Matic). Behavior depends on protocol reward distribution.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the claim rewards staking operation (e.g., MATIC/SOL). | 
 **optional** | ***ChainsApiClaimAccruedRewardsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ChainsApiClaimAccruedRewardsOpts struct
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

# **ConsolidateStakingPositionsEthValidatorConsolidation**
> InlineResponse2019 ConsolidateStakingPositionsEthValidatorConsolidation(ctx, chainDescriptor, optional)
Consolidate staking positions (ETH validator consolidation)

Consolidates the source staking position into the destination, merging the balance into the destination and closing the source position once complete. Both positions must be from the same validator provider and same vault account. On chain, this translates into a consolidation transaction, where the source validator is consolidated into the destination validator. Supported chains: Ethereum (ETH) only. </br>Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the staking operation (e.g., ETH). | 
 **optional** | ***ChainsApiConsolidateStakingPositionsEthValidatorConsolidationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ChainsApiConsolidateStakingPositionsEthValidatorConsolidationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ChainDescriptorConsolidateBody**](ChainDescriptorConsolidateBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2019**](inline_response_201_9.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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

# **InitiateOrAddToExistingStake**
> InlineResponse2019 InitiateOrAddToExistingStake(ctx, chainDescriptor, optional)
Initiate or add to existing stake

Creates a new staking position and returns its unique ID. For Ethereum compounding validator (EIP-7251): when the 'id' of an existing compounding validator position is provided, adds to that position; otherwise creates a new position. For Ethereum legacy validator: creates a new position regardless of existing delegations. For Cosmos chains and Ethereum liquid staking (Lido): automatically add to existing positions for the same validator provider and same vault account if one exists, otherwise create a new position. For Solana and Polygon: always create new positions regardless of existing delegations.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the stake staking operation (e.g., ATOM_COS/AXL/CELESTIA). | 
 **optional** | ***ChainsApiInitiateOrAddToExistingStakeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ChainsApiInitiateOrAddToExistingStakeOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ChainDescriptorStakeBody**](ChainDescriptorStakeBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2019**](inline_response_201_9.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **InitiateUnstake**
> InitiateUnstake(ctx, chainDescriptor, optional)
Initiate unstake

Submits a chain-specific unstake request.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the unstake staking operation (e.g., SOL/SOL_TEST/MATIC). | 
 **optional** | ***ChainsApiInitiateUnstakeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ChainsApiInitiateUnstakeOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ChainDescriptorUnstakeBody**](ChainDescriptorUnstakeBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListSupportedStakingChains**
> []string ListSupportedStakingChains(ctx, )
List supported staking chains

Returns an alphabetical list of blockchains supported for staking by the current workspace context. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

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

# **MergeStakingPositions**
> InlineResponse2019 MergeStakingPositions(ctx, chainDescriptor, optional)
Merge staking positions

Merges the source stake account into the destination, consolidating the balance into the destination and closing the source account once complete. Both accounts must be from the same validator provider and of same vault account.. Supported chains: Solana (SOL). </br>Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the merge staking operation (e.g., SOL). | 
 **optional** | ***ChainsApiMergeStakingPositionsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ChainsApiMergeStakingPositionsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ChainDescriptorMergeBody**](ChainDescriptorMergeBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2019**](inline_response_201_9.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SplitAStakingPosition**
> InlineResponse2019 SplitAStakingPosition(ctx, chainDescriptor, optional)
Split a staking position

Splits a staking position by creating a new stake account with the requested amount, while keeping the original account with the remaining balance. Supported chains: Solana (SOL).

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the staking operation (e.g., SOL). | 
 **optional** | ***ChainsApiSplitAStakingPositionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ChainsApiSplitAStakingPositionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ChainDescriptorSplitBody**](ChainDescriptorSplitBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2019**](inline_response_201_9.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **WithdrawStakedFunds**
> WithdrawStakedFunds(ctx, chainDescriptor, optional)
Withdraw staked funds

Withdraws funds that have completed the unbonding period. Typically requires the position to be deactivated first (unstake → unbond → withdraw). Amount and timing vary by chain protocol.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the withdraw staking operation (e.g., ATOM_COS/ETH/STETH_ETH). | 
 **optional** | ***ChainsApiWithdrawStakedFundsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ChainsApiWithdrawStakedFundsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ChainDescriptorWithdrawBody**](ChainDescriptorWithdrawBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

