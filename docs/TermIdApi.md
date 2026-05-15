# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DefineFundingSource**](TermIdApi.md#DefineFundingSource) | **Put** /smart-transfers/{ticketId}/terms/{termId}/fund | Define funding source
[**DeleteTicketLegTerm**](TermIdApi.md#DeleteTicketLegTerm) | **Delete** /smart-transfers/{ticketId}/terms/{termId} | Delete ticket leg (term)
[**GetSmartTransferTicketTerm**](TermIdApi.md#GetSmartTransferTicketTerm) | **Get** /smart-transfers/{ticketId}/terms/{termId} | Get Smart Transfer ticket term
[**ManuallyAddTermTransaction**](TermIdApi.md#ManuallyAddTermTransaction) | **Put** /smart-transfers/{ticketId}/terms/{termId}/manually-fund | Manually add term transaction
[**UpdateTicketLegTerm**](TermIdApi.md#UpdateTicketLegTerm) | **Put** /smart-transfers/{ticketId}/terms/{termId} | Update ticket leg (term)

# **DefineFundingSource**
> InlineResponse20115 DefineFundingSource(ctx, ticketId, termId, optional)
Define funding source

Set funding source for ticket term (in case of ASYNC tickets, this will execute transfer immediately). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
  **termId** | **string**| (Required)  | 
 **optional** | ***TermIdApiDefineFundingSourceOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TermIdApiDefineFundingSourceOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of TermIdFundBody**](TermIdFundBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20115**](inline_response_201_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteTicketLegTerm**
> DeleteTicketLegTerm(ctx, ticketId, termId)
Delete ticket leg (term)

Delete ticket term when ticket is in DRAFT status

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
  **termId** | **string**| (Required)  | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetSmartTransferTicketTerm**
> InlineResponse20115 GetSmartTransferTicketTerm(ctx, ticketId, termId)
Get Smart Transfer ticket term

Find a specific term of a specific Smart Transfer ticket. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
  **termId** | **string**| (Required)  | 

### Return type

[**InlineResponse20115**](inline_response_201_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ManuallyAddTermTransaction**
> InlineResponse20115 ManuallyAddTermTransaction(ctx, ticketId, termId, optional)
Manually add term transaction

Manually set ticket term transaction. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
  **termId** | **string**| (Required)  | 
 **optional** | ***TermIdApiManuallyAddTermTransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TermIdApiManuallyAddTermTransactionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of TermIdManuallyfundBody**](TermIdManuallyfundBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20115**](inline_response_201_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateTicketLegTerm**
> InlineResponse20115 UpdateTicketLegTerm(ctx, ticketId, termId, optional)
Update ticket leg (term)

Update ticket term (when ticket status is DRAFT)

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
  **termId** | **string**| (Required)  | 
 **optional** | ***TermIdApiUpdateTicketLegTermOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TermIdApiUpdateTicketLegTermOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of TermsTermIdBody**](TermsTermIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20115**](inline_response_201_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

