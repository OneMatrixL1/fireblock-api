# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ConsolidateStakingPositionsEthValidatorConsolidation**](ConsolidateApi.md#ConsolidateStakingPositionsEthValidatorConsolidation) | **Post** /staking/chains/{chainDescriptor}/consolidate | Consolidate staking positions (ETH validator consolidation)

# **ConsolidateStakingPositionsEthValidatorConsolidation**
> InlineResponse2019 ConsolidateStakingPositionsEthValidatorConsolidation(ctx, chainDescriptor, optional)
Consolidate staking positions (ETH validator consolidation)

Consolidates the source staking position into the destination, merging the balance into the destination and closing the source position once complete. Both positions must be from the same validator provider and same vault account. On chain, this translates into a consolidation transaction, where the source validator is consolidated into the destination validator. Supported chains: Ethereum (ETH) only. </br>Endpoint Permission: Owner, Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the staking operation (e.g., ETH). | 
 **optional** | ***ConsolidateApiConsolidateStakingPositionsEthValidatorConsolidationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ConsolidateApiConsolidateStakingPositionsEthValidatorConsolidationOpts struct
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

