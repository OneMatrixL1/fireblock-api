# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SetDestinationTravelRuleMessageId**](TravelRuleMessageId1Api.md#SetDestinationTravelRuleMessageId) | **Post** /screening/trlink/transaction/{txId}/destination/travel_rule_message_id | Set destination travel rule message ID

# **SetDestinationTravelRuleMessageId**
> InlineResponse200164 SetDestinationTravelRuleMessageId(ctx, txId, optional)
Set destination travel rule message ID

Associates a Travel Rule Message ID with a specific destination in a multi-destination Fireblocks transaction. Matches destinations by amount and peer path.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction unique identifier | 
 **optional** | ***TravelRuleMessageId1ApiSetDestinationTravelRuleMessageIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TravelRuleMessageId1ApiSetDestinationTravelRuleMessageIdOpts struct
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

