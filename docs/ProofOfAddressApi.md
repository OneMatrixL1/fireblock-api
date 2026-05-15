# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateTrustNetworkProofOfAddress**](ProofOfAddressApi.md#CreateTrustNetworkProofOfAddress) | **Post** /screening/travel_rule/providers/trust/proof_of_address | Create Trust Network Proof of Address
[**RetrieveTrustNetworkProofOfAddressSignature**](ProofOfAddressApi.md#RetrieveTrustNetworkProofOfAddressSignature) | **Get** /screening/travel_rule/providers/trust/proof_of_address/{transactionId} | Retrieve Trust Network Proof of Address Signature

# **CreateTrustNetworkProofOfAddress**
> InlineResponse20112 CreateTrustNetworkProofOfAddress(ctx, optional)
Create Trust Network Proof of Address

Creates a cryptographic proof of address ownership for TRUST network.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ProofOfAddressApiCreateTrustNetworkProofOfAddressOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ProofOfAddressApiCreateTrustNetworkProofOfAddressOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TrustProofOfAddressBody**](TrustProofOfAddressBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20112**](inline_response_201_12.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveTrustNetworkProofOfAddressSignature**
> InlineResponse200148 RetrieveTrustNetworkProofOfAddressSignature(ctx, transactionId)
Retrieve Trust Network Proof of Address Signature

Retrieves the TRUST-compatible encoded signature for a proof of address transaction. Send this signature directly to TRUST for verification.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **transactionId** | **string**| (Required) Fireblocks transaction ID (UUID format) | 

### Return type

[**InlineResponse200148**](inline_response_200_148.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

