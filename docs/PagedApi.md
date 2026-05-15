# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListConnectedExchangeAccounts**](PagedApi.md#ListConnectedExchangeAccounts) | **Get** /exchange_accounts/paged | List connected exchange accounts

# **ListConnectedExchangeAccounts**
> InlineResponse20028 ListConnectedExchangeAccounts(ctx, optional)
List connected exchange accounts

Returns a list of the connected exchange accounts in your workspace. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***PagedApiListConnectedExchangeAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a PagedApiListConnectedExchangeAccountsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **before** | **optional.String**|  | 
 **after** | **optional.String**|  | 
 **limit** | **optional.String**| (Required) number of exchanges per page | 

### Return type

[**InlineResponse20028**](inline_response_200_28.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

