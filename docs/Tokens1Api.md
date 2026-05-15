# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**IssueATokenOnOneOrMoreBlockchains**](Tokens1Api.md#IssueATokenOnOneOrMoreBlockchains) | **Post** /tokenization/multichain/tokens | Issue a token on one or more blockchains

# **IssueATokenOnOneOrMoreBlockchains**
> []InlineResponse2018 IssueATokenOnOneOrMoreBlockchains(ctx, optional)
Issue a token on one or more blockchains

Facilitates the creation of a new token on one or more blockchains.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Tokens1ApiIssueATokenOnOneOrMoreBlockchainsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Tokens1ApiIssueATokenOnOneOrMoreBlockchainsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of MultichainTokensBody**](MultichainTokensBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**[]InlineResponse2018**](inline_response_201_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

