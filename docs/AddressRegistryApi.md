# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**LookUpLegalEntityByAddressAndAsset**](AddressRegistryApi.md#LookUpLegalEntityByAddressAndAsset) | **Get** /address_registry/legal_entity | Look up legal entity by address and asset

# **LookUpLegalEntityByAddressAndAsset**
> InlineResponse200140 LookUpLegalEntityByAddressAndAsset(ctx, optional)
Look up legal entity by address and asset

Returns the legal entity (company name, jurisdiction, companyId) for the given blockchain address and optional asset. Both the requester and the owner of the address must be opted in to the address registry.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***AddressRegistryApiLookUpLegalEntityByAddressAndAssetOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AddressRegistryApiLookUpLegalEntityByAddressAndAssetOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **address** | **optional.String**| (Required) Blockchain address to look up | 
 **asset** | **optional.String**| Asset ID (e.g. ETH, BTC). Optional. | 

### Return type

[**InlineResponse200140**](inline_response_200_140.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

