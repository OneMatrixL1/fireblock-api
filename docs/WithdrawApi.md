# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**WithdrawStakedFunds**](WithdrawApi.md#WithdrawStakedFunds) | **Post** /staking/chains/{chainDescriptor}/withdraw | Withdraw staked funds

# **WithdrawStakedFunds**
> WithdrawStakedFunds(ctx, chainDescriptor, optional)
Withdraw staked funds

Withdraws funds that have completed the unbonding period. Typically requires the position to be deactivated first (unstake → unbond → withdraw). Amount and timing vary by chain protocol.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **chainDescriptor** | **string**| (Required) Protocol identifier for the withdraw staking operation (e.g., ATOM_COS/ETH/STETH_ETH). | 
 **optional** | ***WithdrawApiWithdrawStakedFundsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WithdrawApiWithdrawStakedFundsOpts struct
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

