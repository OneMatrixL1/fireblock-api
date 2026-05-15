# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetThePublicKeyForADerivationPath**](PublicKeyInfo1Api.md#GetThePublicKeyForADerivationPath) | **Get** /vault/public_key_info | Get the public key for a derivation path

# **GetThePublicKeyForADerivationPath**
> InlineResponse2008 GetThePublicKeyForADerivationPath(ctx, optional)
Get the public key for a derivation path

Gets the public key information based on derivation path and signing algorithm. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***PublicKeyInfo1ApiGetThePublicKeyForADerivationPathOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a PublicKeyInfo1ApiGetThePublicKeyForADerivationPathOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **derivationPath** | **optional.String**| (Required)  | 
 **algorithm** | **optional.String**| (Required)  | 
 **compressed** | **optional.String**|  | 

### Return type

[**InlineResponse2008**](inline_response_200_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

