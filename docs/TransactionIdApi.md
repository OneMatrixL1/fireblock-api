# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**RetrieveTrustNetworkProofOfAddressSignature**](TransactionIdApi.md#RetrieveTrustNetworkProofOfAddressSignature) | **Get** /screening/travel_rule/providers/trust/proof_of_address/{transactionId} | Retrieve Trust Network Proof of Address Signature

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

