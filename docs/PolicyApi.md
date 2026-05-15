# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetTrlinkPolicy**](PolicyApi.md#GetTrlinkPolicy) | **Get** /screening/trlink/policy | Get TRLink policy

# **GetTrlinkPolicy**
> InlineResponse200163 GetTrlinkPolicy(ctx, )
Get TRLink policy

Retrieves the complete TRSupport policy for the authenticated tenant, including pre-screening rules, post-screening rules, and missing TRM rules. Pre-screening rules determine whether transactions should be screened. Post-screening rules determine actions based on screening results. Missing TRM rules handle cases when screening data is unavailable.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200163**](inline_response_200_163.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

