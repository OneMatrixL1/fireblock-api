# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SetAmlVerdictForManualScreeningVerdict**](VerdictApi.md#SetAmlVerdictForManualScreeningVerdict) | **Post** /screening/aml/verdict/manual | Set AML Verdict for Manual Screening Verdict.

# **SetAmlVerdictForManualScreeningVerdict**
> InlineResponse200149 SetAmlVerdictForManualScreeningVerdict(ctx, optional)
Set AML Verdict for Manual Screening Verdict.

Set AML verdict for incoming transactions when Manual Screening Verdict feature is enabled.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VerdictApiSetAmlVerdictForManualScreeningVerdictOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VerdictApiSetAmlVerdictForManualScreeningVerdictOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of VerdictManualBody**](VerdictManualBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200149**](inline_response_200_149.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

