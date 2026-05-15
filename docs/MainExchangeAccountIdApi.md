# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FindASpecificCollateralExchangeAccount**](MainExchangeAccountIdApi.md#FindASpecificCollateralExchangeAccount) | **Get** /off_exchange/collateral_accounts/{mainExchangeAccountId} | Find a specific collateral exchange account

# **FindASpecificCollateralExchangeAccount**
> InlineResponse20030 FindASpecificCollateralExchangeAccount(ctx, mainExchangeAccountId)
Find a specific collateral exchange account

Returns a collateral account by mainExchangeAccountId. Learn more about Fireblocks Off Exchange in the following [guide](https://developers.fireblocks.com/docs/off-exchange). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **mainExchangeAccountId** | **string**| (Required) The id of the main exchange account for which the requested collateral account is associated with | 

### Return type

[**InlineResponse20030**](inline_response_200_30.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

