# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetTheActiveDraftByPolicyType**](Policy1Api.md#GetTheActiveDraftByPolicyType) | **Get** /policy/draft | Get the active draft by policy type
[**GetTheActivePolicyAndItsValidationByPolicyType**](Policy1Api.md#GetTheActivePolicyAndItsValidationByPolicyType) | **Get** /policy/active_policy | Get the active policy and its validation by policy type
[**SendPublishRequestForACertainDraftId1**](Policy1Api.md#SendPublishRequestForACertainDraftId1) | **Post** /policy/draft | Send publish request for a certain draft id
[**UpdateTheDraftWithANewSetOfRulesByPolicyTypes**](Policy1Api.md#UpdateTheDraftWithANewSetOfRulesByPolicyTypes) | **Put** /policy/draft | Update the draft with a new set of rules by policy types

# **GetTheActiveDraftByPolicyType**
> InlineResponse200168 GetTheActiveDraftByPolicyType(ctx, optional)
Get the active draft by policy type

Returns the active draft and its validation for a specific policy type. </br> **Note:** These endpoints are currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Policy1ApiGetTheActiveDraftByPolicyTypeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Policy1ApiGetTheActiveDraftByPolicyTypeOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **policyType** | **optional.String**| (Required) The policy type(s) to retrieve. Can be a single type or multiple types by repeating the parameter (e.g., ?policyType&#x3D;TRANSFER&amp;policyType&#x3D;MINT). | 

### Return type

[**InlineResponse200168**](inline_response_200_168.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTheActivePolicyAndItsValidationByPolicyType**
> InlineResponse200167 GetTheActivePolicyAndItsValidationByPolicyType(ctx, optional)
Get the active policy and its validation by policy type

Returns the active policy and its validation for a specific policy type.  **Note:** This endpoint is currently in beta and subject to change. If you want to participate in the Policies beta, contact your Fireblocks Customer Success Manager or send an email to csm@fireblocks.com.  Endpoint Permissions: Owner, Admin, Non-Signing Admin. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Policy1ApiGetTheActivePolicyAndItsValidationByPolicyTypeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Policy1ApiGetTheActivePolicyAndItsValidationByPolicyTypeOpts struct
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

# **SendPublishRequestForACertainDraftId1**
> InlineResponse20114 SendPublishRequestForACertainDraftId1(ctx, optional)
Send publish request for a certain draft id

Send publish request of certain draft id and returns the response. </br> **Note:** These endpoints are currently in beta and might be subject to changes. If you want to participate and learn more about the Fireblocks Policy Editor, please contact your Fireblocks Customer Success Manager or send an email to CSM@fireblocks.com. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Policy1ApiSendPublishRequestForACertainDraftId1Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Policy1ApiSendPublishRequestForACertainDraftId1Opts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of PolicyDraftBody1**](PolicyDraftBody1.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20114**](inline_response_201_14.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateTheDraftWithANewSetOfRulesByPolicyTypes**
> InlineResponse200168 UpdateTheDraftWithANewSetOfRulesByPolicyTypes(ctx, optional)
Update the draft with a new set of rules by policy types

Update the draft and return its validation for specific policy types. </br> **Note:** These endpoints are currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Policy1ApiUpdateTheDraftWithANewSetOfRulesByPolicyTypesOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Policy1ApiUpdateTheDraftWithANewSetOfRulesByPolicyTypesOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of PolicyDraftBody**](PolicyDraftBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200168**](inline_response_200_168.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

