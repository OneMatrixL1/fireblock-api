# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SetDestinationTravelRuleMessageId**](Transaction12Api.md#SetDestinationTravelRuleMessageId) | **Post** /screening/trlink/transaction/{txId}/destination/travel_rule_message_id | Set destination travel rule message ID
[**SetTransactionTravelRuleMessageId**](Transaction12Api.md#SetTransactionTravelRuleMessageId) | **Post** /screening/trlink/transaction/{txId}/travel_rule_message_id | Set transaction travel rule message ID

# **SetDestinationTravelRuleMessageId**
> InlineResponse200164 SetDestinationTravelRuleMessageId(ctx, txId, optional)
Set destination travel rule message ID

Associates a Travel Rule Message ID with a specific destination in a multi-destination Fireblocks transaction. Matches destinations by amount and peer path.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction unique identifier | 
 **optional** | ***Transaction12ApiSetDestinationTravelRuleMessageIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Transaction12ApiSetDestinationTravelRuleMessageIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of DestinationTravelRuleMessageIdBody**](DestinationTravelRuleMessageIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200164**](inline_response_200_164.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetTransactionTravelRuleMessageId**
> InlineResponse201 SetTransactionTravelRuleMessageId(ctx, txId, optional)
Set transaction travel rule message ID

Associates a Travel Rule Message ID with a Fireblocks transaction. This links the TRM compliance data to the blockchain transaction.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction unique identifier | 
 **optional** | ***Transaction12ApiSetTransactionTravelRuleMessageIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Transaction12ApiSetTransactionTravelRuleMessageIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TxIdTravelRuleMessageIdBody**](TxIdTravelRuleMessageIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

