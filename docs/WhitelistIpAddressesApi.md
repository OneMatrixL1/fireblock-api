# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetWhitelistedIpAddressesForAnApiKey**](WhitelistIpAddressesApi.md#GetWhitelistedIpAddressesForAnApiKey) | **Get** /management/api_users/{userId}/whitelist_ip_addresses | Get whitelisted ip addresses for an API Key

# **GetWhitelistedIpAddressesForAnApiKey**
> InlineResponse20081 GetWhitelistedIpAddressesForAnApiKey(ctx, userId)
Get whitelisted ip addresses for an API Key

Get a list of the whitelisted IP addresses for a specific API Key - Please note that this endpoint is available only for API keys with Admin/Non Signing Admin permissions. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **userId** | **string**| (Required) The ID of the api user | 

### Return type

[**InlineResponse20081**](inline_response_200_81.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

