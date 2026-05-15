# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddExternalRefId**](TicketIdApi.md#AddExternalRefId) | **Put** /smart-transfers/{ticketId}/external-id | Add external ref. ID
[**CancelTicket**](TicketIdApi.md#CancelTicket) | **Put** /smart-transfers/{ticketId}/cancel | Cancel Ticket
[**CreateLegTerm**](TicketIdApi.md#CreateLegTerm) | **Post** /smart-transfers/{ticketId}/terms | Create leg (term)
[**DefineFundingSource**](TicketIdApi.md#DefineFundingSource) | **Put** /smart-transfers/{ticketId}/terms/{termId}/fund | Define funding source
[**DeleteTicketLegTerm**](TicketIdApi.md#DeleteTicketLegTerm) | **Delete** /smart-transfers/{ticketId}/terms/{termId} | Delete ticket leg (term)
[**FundTicketManually**](TicketIdApi.md#FundTicketManually) | **Put** /smart-transfers/{ticketId}/fulfill | Fund ticket manually
[**GetSmartTransferTicketTerm**](TicketIdApi.md#GetSmartTransferTicketTerm) | **Get** /smart-transfers/{ticketId}/terms/{termId} | Get Smart Transfer ticket term
[**ManuallyAddTermTransaction**](TicketIdApi.md#ManuallyAddTermTransaction) | **Put** /smart-transfers/{ticketId}/terms/{termId}/manually-fund | Manually add term transaction
[**SearchTicketById**](TicketIdApi.md#SearchTicketById) | **Get** /smart-transfers/{ticketId} | Search Ticket by ID
[**SetExpiration**](TicketIdApi.md#SetExpiration) | **Put** /smart-transfers/{ticketId}/expires-in | Set expiration
[**SubmitTicket**](TicketIdApi.md#SubmitTicket) | **Put** /smart-transfers/{ticketId}/submit | Submit ticket
[**UpdateTicketLegTerm**](TicketIdApi.md#UpdateTicketLegTerm) | **Put** /smart-transfers/{ticketId}/terms/{termId} | Update ticket leg (term)

# **AddExternalRefId**
> InlineResponse200169 AddExternalRefId(ctx, ticketId, optional)
Add external ref. ID

Set external id Smart Transfer ticket. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***TicketIdApiAddExternalRefIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiAddExternalRefIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TicketIdExternalidBody**](TicketIdExternalidBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CancelTicket**
> InlineResponse200169 CancelTicket(ctx, ticketId, optional)
Cancel Ticket

Cancel Smart Transfer ticket. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***TicketIdApiCancelTicketOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiCancelTicketOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateLegTerm**
> InlineResponse20115 CreateLegTerm(ctx, ticketId, optional)
Create leg (term)

Creates new smart transfer ticket term (when the ticket status is DRAFT). Learn more about Fireblocks Smart Transfers in the following [guide](https://developers.fireblocks.com/docs/execute-smart-transfers). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***TicketIdApiCreateLegTermOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiCreateLegTermOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TicketIdTermsBody**](TicketIdTermsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20115**](inline_response_201_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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
 **optional** | ***TicketIdApiDefineFundingSourceOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiDefineFundingSourceOpts struct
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

# **FundTicketManually**
> InlineResponse200169 FundTicketManually(ctx, ticketId, optional)
Fund ticket manually

Manually fulfill ticket, in case when all terms (legs) are funded manually. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***TicketIdApiFundTicketManuallyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiFundTicketManuallyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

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
 **optional** | ***TicketIdApiManuallyAddTermTransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiManuallyAddTermTransactionOpts struct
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

# **SearchTicketById**
> InlineResponse200169 SearchTicketById(ctx, ticketId)
Search Ticket by ID

Find Smart Transfer ticket by id. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetExpiration**
> InlineResponse200169 SetExpiration(ctx, ticketId, optional)
Set expiration

Set expiration date on Smart Transfer ticket. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***TicketIdApiSetExpirationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiSetExpirationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TicketIdExpiresinBody**](TicketIdExpiresinBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SubmitTicket**
> InlineResponse200169 SubmitTicket(ctx, ticketId, optional)
Submit ticket

Submit Smart Transfer ticket - change status into ready for approval if auto approval is not turned on, or OPEN if auto approval is on. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***TicketIdApiSubmitTicketOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiSubmitTicketOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TicketIdSubmitBody**](TicketIdSubmitBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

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
 **optional** | ***TicketIdApiUpdateTicketLegTermOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TicketIdApiUpdateTicketLegTermOpts struct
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

