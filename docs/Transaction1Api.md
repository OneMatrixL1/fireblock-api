# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck**](Transaction1Api.md#CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck) | **Post** /screening/transaction/{txId}/bypass_screening_policy | Calling the \&quot;Bypass Screening Policy\&quot; API endpoint triggers a new transaction, with the API user as the initiator, bypassing the screening policy check
[**ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction**](Transaction1Api.md#ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction) | **Get** /screening/transaction/{txId} | Provides all the compliance details for the given screened transaction.

# **CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck**
> InlineResponse20069 CallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheck(ctx, txId, optional)
Calling the \"Bypass Screening Policy\" API endpoint triggers a new transaction, with the API user as the initiator, bypassing the screening policy check

This endpoint is restricted to Admin API users and is only applicable to outgoing transactions.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) The transaction id that was rejected by screening checks | 
 **optional** | ***Transaction1ApiCallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheckOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Transaction1ApiCallingTheBypassScreeningPolicyApiEndpointTriggersANewTransactionWithTheApiUserAsTheInitiatorBypassingTheScreeningPolicyCheckOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20069**](inline_response_200_69.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction**
> InlineResponse200150 ProvidesAllTheComplianceDetailsForTheGivenScreenedTransaction(ctx, txId)
Provides all the compliance details for the given screened transaction.

Provides all the compliance details for the given screened transaction.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) Fireblocks transaction ID of the screened transaction | 

### Return type

[**InlineResponse200150**](inline_response_200_150.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

