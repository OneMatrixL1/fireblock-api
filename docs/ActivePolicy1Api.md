# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetTheActivePolicyAndItsValidationByPolicyType**](ActivePolicy1Api.md#GetTheActivePolicyAndItsValidationByPolicyType) | **Get** /policy/active_policy | Get the active policy and its validation by policy type

# **GetTheActivePolicyAndItsValidationByPolicyType**
> InlineResponse200167 GetTheActivePolicyAndItsValidationByPolicyType(ctx, optional)
Get the active policy and its validation by policy type

Returns the active policy and its validation for a specific policy type.  **Note:** This endpoint is currently in beta and subject to change. If you want to participate in the Policies beta, contact your Fireblocks Customer Success Manager or send an email to csm@fireblocks.com.  Endpoint Permissions: Owner, Admin, Non-Signing Admin. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ActivePolicy1ApiGetTheActivePolicyAndItsValidationByPolicyTypeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ActivePolicy1ApiGetTheActivePolicyAndItsValidationByPolicyTypeOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **policyType** | **optional.String**| (Required) The policy type(s) to retrieve. Can be a single type or multiple types by repeating the parameter (e.g., ?policyType&#x3D;TRANSFER&amp;policyType&#x3D;MINT). | 

### Return type

[**InlineResponse200167**](inline_response_200_167.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

