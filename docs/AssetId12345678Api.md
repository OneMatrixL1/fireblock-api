# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ValidateDestinationAddress**](AssetId12345678Api.md#ValidateDestinationAddress) | **Get** /transactions/validate_address/{assetId}/{address} | Validate destination address

# **ValidateDestinationAddress**
> InlineResponse20067 ValidateDestinationAddress(ctx, assetId, address)
Validate destination address

Checks if an address is valid and active (for XRP, DOT, XLM, and EOS). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **assetId** | **string**| (Required) The asset of the address | 
  **address** | **string**| (Required) The address to validate | 

### Return type

[**InlineResponse20067**](inline_response_200_67.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

