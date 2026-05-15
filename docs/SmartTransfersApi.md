# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddExternalRefId**](SmartTransfersApi.md#AddExternalRefId) | **Put** /smart-transfers/{ticketId}/external-id | Add external ref. ID
[**CancelTicket**](SmartTransfersApi.md#CancelTicket) | **Put** /smart-transfers/{ticketId}/cancel | Cancel Ticket
[**CreateLegTerm**](SmartTransfersApi.md#CreateLegTerm) | **Post** /smart-transfers/{ticketId}/terms | Create leg (term)
[**CreateTicket**](SmartTransfersApi.md#CreateTicket) | **Post** /smart-transfers | Create Ticket
[**DefineFundingSource**](SmartTransfersApi.md#DefineFundingSource) | **Put** /smart-transfers/{ticketId}/terms/{termId}/fund | Define funding source
[**DeleteTicketLegTerm**](SmartTransfersApi.md#DeleteTicketLegTerm) | **Delete** /smart-transfers/{ticketId}/terms/{termId} | Delete ticket leg (term)
[**FindTicket**](SmartTransfersApi.md#FindTicket) | **Get** /smart-transfers | Find Ticket
[**FundDvpTicket**](SmartTransfersApi.md#FundDvpTicket) | **Put** /smart_transfers/{ticketId}/dvp/fund | Fund dvp ticket
[**FundTicketManually**](SmartTransfersApi.md#FundTicketManually) | **Put** /smart-transfers/{ticketId}/fulfill | Fund ticket manually
[**GetSmartTransferTicketTerm**](SmartTransfersApi.md#GetSmartTransferTicketTerm) | **Get** /smart-transfers/{ticketId}/terms/{termId} | Get Smart Transfer ticket term
[**GetSmartTransfersStatistic**](SmartTransfersApi.md#GetSmartTransfersStatistic) | **Get** /smart_transfers/statistic | Get smart transfers statistic
[**GetUserGroup1**](SmartTransfersApi.md#GetUserGroup1) | **Get** /smart-transfers/settings/user-groups | Get user group
[**ManuallyAddTermTransaction**](SmartTransfersApi.md#ManuallyAddTermTransaction) | **Put** /smart-transfers/{ticketId}/terms/{termId}/manually-fund | Manually add term transaction
[**SearchTicketById**](SmartTransfersApi.md#SearchTicketById) | **Get** /smart-transfers/{ticketId} | Search Ticket by ID
[**SetExpiration**](SmartTransfersApi.md#SetExpiration) | **Put** /smart-transfers/{ticketId}/expires-in | Set expiration
[**SetFundingSourceAndApproval**](SmartTransfersApi.md#SetFundingSourceAndApproval) | **Put** /smart_transfers/{ticketId}/terms/{termId}/dvp/approve | Set funding source and approval
[**SetUserGroup**](SmartTransfersApi.md#SetUserGroup) | **Post** /smart-transfers/settings/user-groups | Set user group
[**SubmitTicket**](SmartTransfersApi.md#SubmitTicket) | **Put** /smart-transfers/{ticketId}/submit | Submit ticket
[**UpdateTicketLegTerm**](SmartTransfersApi.md#UpdateTicketLegTerm) | **Put** /smart-transfers/{ticketId}/terms/{termId} | Update ticket leg (term)

# **AddExternalRefId**
> InlineResponse200169 AddExternalRefId(ctx, ticketId, optional)
Add external ref. ID

Set external id Smart Transfer ticket. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***SmartTransfersApiAddExternalRefIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiAddExternalRefIdOpts struct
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
 **optional** | ***SmartTransfersApiCancelTicketOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiCancelTicketOpts struct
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
 **optional** | ***SmartTransfersApiCreateLegTermOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiCreateLegTermOpts struct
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

# **CreateTicket**
> InlineResponse200169 CreateTicket(ctx, optional)
Create Ticket

Creates a new Smart Transfer ticket. Learn more about Fireblocks Smart Transfers [here](https://developers.fireblocks.com/docs/execute-smart-transfers).  **Note:** The `DVP` value is in Early Access and should only be used if Fireblocks has enabled it in your workspace. Contact your Customer Success Manager for more information.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***SmartTransfersApiCreateTicketOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiCreateTicketOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of SmarttransfersBody**](SmarttransfersBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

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
 **optional** | ***SmartTransfersApiDefineFundingSourceOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiDefineFundingSourceOpts struct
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

# **FindTicket**
> InlineResponse200171 FindTicket(ctx, optional)
Find Ticket

Find tickets by their title or ticker. You can also query all tickets without filters by not providing any input parameters. **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***SmartTransfersApiFindTicketOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiFindTicketOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **optional.String**| Search string - counterparty name or asset or ticketId. Optional | 
 **networkId** | **optional.String**| NetworkId that is used in the ticket . Optional | 
 **createdByMe** | **optional.String**| Filter created tickets by created by self or by others. Optional | 
 **expiresAfter** | **optional.String**| Lower bound of search range. Optional | 
 **expiresBefore** | **optional.String**| Upper bound of search range. Optional | 
 **type_** | **optional.String**| Type of transfer. ASYNC executes transfers as they are funded, DVP executes all terms (legs) as one dvp transfer | 
 **externalRefId** | **optional.String**| External ref. ID that workspace can use to identify ticket outside of Fireblocks system. | 
 **after** | **optional.String**| ID of the record after which to fetch $limit records | 
 **limit** | **optional.String**| Number of records to fetch. By default, it is 100 | 
 **sortBy** | **optional.String**| Sort by field | 
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 

### Return type

[**InlineResponse200171**](inline_response_200_171.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **FundDvpTicket**
> InlineResponse200169 FundDvpTicket(ctx, ticketId, optional)
Fund dvp ticket

Create or fulfill dvp ticket order

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
 **optional** | ***SmartTransfersApiFundDvpTicketOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiFundDvpTicketOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of DvpFundBody**](DvpFundBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200169**](inline_response_200_169.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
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
 **optional** | ***SmartTransfersApiFundTicketManuallyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiFundTicketManuallyOpts struct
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

# **GetSmartTransfersStatistic**
> InlineResponse200172 GetSmartTransfersStatistic(ctx, )
Get smart transfers statistic

Get smart transfer statistic

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200172**](inline_response_200_172.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetUserGroup1**
> InlineResponse200170 GetUserGroup1(ctx, )
Get user group

Get Smart Transfer user groups. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200170**](inline_response_200_170.md)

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
 **optional** | ***SmartTransfersApiManuallyAddTermTransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiManuallyAddTermTransactionOpts struct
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
 **optional** | ***SmartTransfersApiSetExpirationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiSetExpirationOpts struct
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

# **SetFundingSourceAndApproval**
> InlineResponse20115 SetFundingSourceAndApproval(ctx, ticketId, termId, optional)
Set funding source and approval

Set funding source for ticket term and creating approving transaction for contract to transfer asset

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
  **termId** | **string**| (Required)  | 
 **optional** | ***SmartTransfersApiSetFundingSourceAndApprovalOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiSetFundingSourceAndApprovalOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of DvpApproveBody**](DvpApproveBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20115**](inline_response_201_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetUserGroup**
> InlineResponse200170 SetUserGroup(ctx, optional)
Set user group

Set Smart Transfers user group to receive email notifications for Smart Transfers. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***SmartTransfersApiSetUserGroupOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiSetUserGroupOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of SettingsUsergroupsBody**](SettingsUsergroupsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200170**](inline_response_200_170.md)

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
 **optional** | ***SmartTransfersApiSubmitTicketOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiSubmitTicketOpts struct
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
 **optional** | ***SmartTransfersApiUpdateTicketLegTermOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SmartTransfersApiUpdateTicketLegTermOpts struct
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

