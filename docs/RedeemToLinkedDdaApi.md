# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**RedeemFundsToDda**](RedeemToLinkedDdaApi.md#RedeemFundsToDda) | **Post** /fiat_accounts/{accountId}/redeem_to_linked_dda | Redeem funds to DDA

# **RedeemFundsToDda**
> InlineResponse201 RedeemFundsToDda(ctx, accountId, optional)
Redeem funds to DDA

Redeems funds to the linked DDA.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the fiat account to use | 
 **optional** | ***RedeemToLinkedDdaApiRedeemFundsToDdaOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a RedeemToLinkedDdaApiRedeemFundsToDdaOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of AccountIdRedeemToLinkedDdaBody**](AccountIdRedeemToLinkedDdaBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

