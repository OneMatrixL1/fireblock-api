# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApproveProviderTermsOfService**](StakingApi.md#ApproveProviderTermsOfService) | **Post** /staking/providers/{providerId}/approveTermsOfService | Approve provider terms of service
[**ClaimAccruedRewards**](StakingApi.md#ClaimAccruedRewards) | **Post** /staking/chains/{chainDescriptor}/claim_rewards | Claim accrued rewards
[**ConsolidateStakingPositionsEthValidatorConsolidation**](StakingApi.md#ConsolidateStakingPositionsEthValidatorConsolidation) | **Post** /staking/chains/{chainDescriptor}/consolidate | Consolidate staking positions (ETH validator consolidation)
[**GetChainLevelStakingParameters**](StakingApi.md#GetChainLevelStakingParameters) | **Get** /staking/chains/{chainDescriptor}/chainInfo | Get chain-level staking parameters
[**GetPositionDetails**](StakingApi.md#GetPositionDetails) | **Get** /staking/positions/{id} | Get position details
[**GetPositionsSummary**](StakingApi.md#GetPositionsSummary) | **Get** /staking/positions/summary | Get positions summary
[**GetPositionsSummaryByVault**](StakingApi.md#GetPositionsSummaryByVault) | **Get** /staking/positions/summary/vaults | Get positions summary by vault
[**InitiateOrAddToExistingStake**](StakingApi.md#InitiateOrAddToExistingStake) | **Post** /staking/chains/{chainDescriptor}/stake | Initiate or add to existing stake
[**InitiateUnstake**](StakingApi.md#InitiateUnstake) | **Post** /staking/chains/{chainDescriptor}/unstake | Initiate unstake
[**ListStakingPositions**](StakingApi.md#ListStakingPositions) | **Get** /staking/positions | List staking positions
[**ListStakingProviders**](StakingApi.md#ListStakingProviders) | **Get** /staking/providers | List staking providers
[**ListSupportedStakingChains**](StakingApi.md#ListSupportedStakingChains) | **Get** /staking/chains | List supported staking chains
[**MergeStakingPositions**](StakingApi.md#MergeStakingPositions) | **Post** /staking/chains/{chainDescriptor}/merge | Merge staking positions
[**SplitAStakingPosition**](StakingApi.md#SplitAStakingPosition) | **Post** /staking/chains/{chainDescriptor}/split | Split a staking position
[**WithdrawStakedFunds**](StakingApi.md#WithdrawStakedFunds) | **Post** /staking/chains/{chainDescriptor}/withdraw | Withdraw staked funds

# **ApproveProviderTermsOfService**
> ApproveProviderTermsOfService(ctx, providerId, optional)
Approve provider terms of service

Approves the provider's terms of service. Must be called once before performing any staking operation with this provider.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **providerId** | **string**| (Required) Unique identifier of the staking provider. | 
 **optional** | ***StakingApiApproveProviderTermsOfServiceOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiApproveProviderTermsOfServiceOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ClaimAccruedRewards**
> ClaimAccruedRewards(ctx, chainDescriptor, optional)
Claim accrued rewards

Claims available staking rewards for the specified chain and vault. Supported chains: Solana and Polygon (Matic). Behavior depends on protocol reward distribution.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the claim rewards staking operation (e.g., MATIC/SOL). | 
 **optional** | ***StakingApiClaimAccruedRewardsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiClaimAccruedRewardsOpts struct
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
 **optional** | ***StakingApiConsolidateStakingPositionsEthValidatorConsolidationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiConsolidateStakingPositionsEthValidatorConsolidationOpts struct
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

# **InitiateOrAddToExistingStake**
> InlineResponse2019 InitiateOrAddToExistingStake(ctx, chainDescriptor, optional)
Initiate or add to existing stake

Creates a new staking position and returns its unique ID. For Ethereum compounding validator (EIP-7251): when the 'id' of an existing compounding validator position is provided, adds to that position; otherwise creates a new position. For Ethereum legacy validator: creates a new position regardless of existing delegations. For Cosmos chains and Ethereum liquid staking (Lido): automatically add to existing positions for the same validator provider and same vault account if one exists, otherwise create a new position. For Solana and Polygon: always create new positions regardless of existing delegations.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the stake staking operation (e.g., ATOM_COS/AXL/CELESTIA). | 
 **optional** | ***StakingApiInitiateOrAddToExistingStakeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiInitiateOrAddToExistingStakeOpts struct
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
 **optional** | ***StakingApiInitiateUnstakeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiInitiateUnstakeOpts struct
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

# **ListStakingPositions**
> []InlineResponse200130 ListStakingPositions(ctx, optional)
List staking positions

Returns all staking positions with core details: amounts, rewards, status, chain, and vault. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***StakingApiListStakingPositionsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiListStakingPositionsOpts struct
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

# **ListStakingProviders**
> []InlineResponse200131 ListStakingProviders(ctx, )
List staking providers

Returns all available staking providers with metadata such as name, ID, and supported chains. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse200131**](inline_response_200_131.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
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
 **optional** | ***StakingApiMergeStakingPositionsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiMergeStakingPositionsOpts struct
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
 **optional** | ***StakingApiSplitAStakingPositionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiSplitAStakingPositionOpts struct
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
 **optional** | ***StakingApiWithdrawStakedFundsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a StakingApiWithdrawStakedFundsOpts struct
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

