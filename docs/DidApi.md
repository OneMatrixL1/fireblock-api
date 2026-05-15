# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetVaspDetails**](DidApi.md#GetVaspDetails) | **Get** /screening/travel_rule/vasp/{did} | Get VASP details

# **GetVaspDetails**
> InlineResponse200142 GetVaspDetails(ctx, did, optional)
Get VASP details

Get VASP Details.  Returns information about a VASP that has the specified DID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **did** | **string**| (Required)  | 
 **optional** | ***DidApiGetVaspDetailsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DidApiGetVaspDetailsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **fields** | **optional.String**| A CSV of fields to return. Choose from the following options: | 

### Return type

[**InlineResponse200142**](inline_response_200_142.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

