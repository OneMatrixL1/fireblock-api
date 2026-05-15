# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ActivateAWalletInAVaultAccount**](VaultApi.md#ActivateAWalletInAVaultAccount) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/activate | Activate a wallet in a vault account
[**AssignAmlCustomerReferenceId**](VaultApi.md#AssignAmlCustomerReferenceId) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/set_customer_ref_id | Assign AML customer reference ID
[**AttachOrDetachTagsFromVaultAccounts**](VaultApi.md#AttachOrDetachTagsFromVaultAccounts) | **Post** /vault/accounts/attached_tags | Attach or detach tags from vault accounts
[**BulkCreationOfNewDepositAddresses**](VaultApi.md#BulkCreationOfNewDepositAddresses) | **Post** /vault/accounts/addresses/bulk | Bulk creation of new deposit addresses
[**BulkCreationOfNewVaultAccounts**](VaultApi.md#BulkCreationOfNewVaultAccounts) | **Post** /vault/accounts/bulk | Bulk creation of new vault accounts
[**ConvertASegwitAddressToLegacyFormat**](VaultApi.md#ConvertASegwitAddressToLegacyFormat) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId}/create_legacy | Convert a segwit address to legacy format
[**CreateANewVaultAccount**](VaultApi.md#CreateANewVaultAccount) | **Post** /vault/accounts | Create a new vault account
[**CreateANewVaultWallet**](VaultApi.md#CreateANewVaultWallet) | **Post** /vault/accounts/{vaultAccountId}/{assetId} | Create a new vault wallet
[**CreateNewAssetDepositAddress**](VaultApi.md#CreateNewAssetDepositAddress) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/addresses | Create new asset deposit address
[**GetAVaultAccountById**](VaultApi.md#GetAVaultAccountById) | **Get** /vault/accounts/{vaultAccountId} | Get a vault account by ID
[**GetAddressesPaginated**](VaultApi.md#GetAddressesPaginated) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/addresses_paginated | Get addresses (Paginated)
[**GetAnAssetSPublicKey**](VaultApi.md#GetAnAssetSPublicKey) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/{change}/{addressIndex}/public_key_info | Get an asset&#x27;s public key
[**GetAssetAddresses**](VaultApi.md#GetAssetAddresses) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/addresses | Get asset addresses
[**GetAssetBalanceForChosenAssets**](VaultApi.md#GetAssetBalanceForChosenAssets) | **Get** /vault/assets | Get asset balance for chosen assets
[**GetJobStatusOfBulkCreationOfNewVaultAccounts**](VaultApi.md#GetJobStatusOfBulkCreationOfNewVaultAccounts) | **Get** /vault/accounts/bulk/{jobId} | Get job status of bulk creation of new vault accounts
[**GetMaxSpendableAmountInATransaction**](VaultApi.md#GetMaxSpendableAmountInATransaction) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/max_spendable_amount | Get max spendable amount in a transaction
[**GetMaximumBip44IndexUsed**](VaultApi.md#GetMaximumBip44IndexUsed) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/max_bip44_index_used | Get maximum BIP44 index used
[**GetTheAssetBalanceForAVaultAccount**](VaultApi.md#GetTheAssetBalanceForAVaultAccount) | **Get** /vault/accounts/{vaultAccountId}/{assetId} | Get the asset balance for a vault account
[**GetTheJobStatusOfTheBulkDepositAddressCreation**](VaultApi.md#GetTheJobStatusOfTheBulkDepositAddressCreation) | **Get** /vault/accounts/addresses/bulk/{jobId} | Get the job status of the bulk deposit address creation
[**GetThePublicKeyForADerivationPath**](VaultApi.md#GetThePublicKeyForADerivationPath) | **Get** /vault/public_key_info | Get the public key for a derivation path
[**GetUtxoUnspentInputsInformation**](VaultApi.md#GetUtxoUnspentInputsInformation) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/unspent_inputs | Get UTXO unspent inputs information
[**GetVaultAccounts**](VaultApi.md#GetVaultAccounts) | **Get** /vault/accounts | Get vault accounts
[**GetVaultAccountsPaginated**](VaultApi.md#GetVaultAccountsPaginated) | **Get** /vault/accounts_paged | Get vault accounts (Paginated)
[**GetVaultBalanceByAnAsset**](VaultApi.md#GetVaultBalanceByAnAsset) | **Get** /vault/assets/{assetId} | Get vault balance by an asset
[**GetVaultWalletsPaginated**](VaultApi.md#GetVaultWalletsPaginated) | **Get** /vault/asset_wallets | Get vault wallets (Paginated)
[**HideAVaultAccountInTheConsole**](VaultApi.md#HideAVaultAccountInTheConsole) | **Post** /vault/accounts/{vaultAccountId}/hide | Hide a vault account in the console
[**RefreshAssetBalanceData**](VaultApi.md#RefreshAssetBalanceData) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/balance | Refresh asset balance data
[**RenameAVaultAccount**](VaultApi.md#RenameAVaultAccount) | **Put** /vault/accounts/{vaultAccountId} | Rename a vault account
[**SetAnAmlKytIdForAVaultAccount**](VaultApi.md#SetAnAmlKytIdForAVaultAccount) | **Post** /vault/accounts/{vaultAccountId}/set_customer_ref_id | Set an AML/KYT ID for a vault account
[**SetAutoFuelingToOnOrOff**](VaultApi.md#SetAutoFuelingToOnOrOff) | **Post** /vault/accounts/{vaultAccountId}/set_auto_fuel | Set auto fueling to on or off
[**UnhideAVaultAccountInTheConsole**](VaultApi.md#UnhideAVaultAccountInTheConsole) | **Post** /vault/accounts/{vaultAccountId}/unhide | Unhide a vault account in the console
[**UpdateAddressDescription**](VaultApi.md#UpdateAddressDescription) | **Put** /vault/accounts/{vaultAccountId}/{assetId}/addresses/{addressId} | Update address description

# **ActivateAWalletInAVaultAccount**
> InlineResponse200 ActivateAWalletInAVaultAccount(ctx, vaultAccountId, assetId, optional)
Activate a wallet in a vault account

Initiates activation for a wallet in a vault account.  Activation is required for tokens that need an on-chain transaction for creation (XLM tokens, SOL tokens etc). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return, or &#x27;default&#x27; for the default vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***VaultApiActivateAWalletInAVaultAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiActivateAWalletInAVaultAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **blockchainWalletType** | **optional.String**| Optional immutable blockchain wallet type to store per tenant+vault | 
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200**](inline_response_200.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AssignAmlCustomerReferenceId**
> InlineResponse201 AssignAmlCustomerReferenceId(ctx, vaultAccountId, assetId, addressId, optional)
Assign AML customer reference ID

Sets an AML/KYT customer reference ID for a specific address. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
  **addressId** | **string**| (Required) The address for which to add a description. For XRP, use &lt;address&gt;:&lt;tag&gt;, for all other assets, use only the address | 
 **optional** | ***VaultApiAssignAmlCustomerReferenceIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiAssignAmlCustomerReferenceIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **body** | [**optional.Interface of AddressIdSetCustomerRefIdBody**](AddressIdSetCustomerRefIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AttachOrDetachTagsFromVaultAccounts**
> InlineResponse20013 AttachOrDetachTagsFromVaultAccounts(ctx, optional)
Attach or detach tags from vault accounts

Attach or detach one or more tags from the requested vault accounts. Endpoint Permission: For protected tags: Owner, Admin, Non-Signing Admin. For non protected tags: Owner, Admin, Non-Signing Admin, Signer, Editor, Approver.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiAttachOrDetachTagsFromVaultAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiAttachOrDetachTagsFromVaultAccountsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of AccountsAttachedTagsBody**](AccountsAttachedTagsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20013**](inline_response_200_13.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **BulkCreationOfNewDepositAddresses**
> InlineResponse20011 BulkCreationOfNewDepositAddresses(ctx, optional)
Bulk creation of new deposit addresses

**For UTXO blockchains only.**  Create multiple deposit addresses by running an async job. - The target Vault account should already have a UTXO asset wallet with a permanent address. - Limited to a maximum of 10,000 addresses per operation. Use multiple operations for the same Vault account/permanent address if needed.  **Endpoint Permissions:** Admin, Non-Signing Admin. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiBulkCreationOfNewDepositAddressesOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiBulkCreationOfNewDepositAddressesOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of AddressesBulkBody**](AddressesBulkBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20011**](inline_response_200_11.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **BulkCreationOfNewVaultAccounts**
> InlineResponse20011 BulkCreationOfNewVaultAccounts(ctx, optional)
Bulk creation of new vault accounts

Create multiple vault accounts by running an async job.       - The HBAR, TON, SUI, TERRA, ALGO, and DOT blockchains are not supported. - These endpoints are currently in beta and might be subject to changes. - Limited to a maximum of 10,000 accounts per operation.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiBulkCreationOfNewVaultAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiBulkCreationOfNewVaultAccountsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of AccountsBulkBody**](AccountsBulkBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20011**](inline_response_200_11.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ConvertASegwitAddressToLegacyFormat**
> InlineResponse2002 ConvertASegwitAddressToLegacyFormat(ctx, vaultAccountId, assetId, addressId, optional)
Convert a segwit address to legacy format

Converts an existing segwit address to the legacy format. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
  **addressId** | **string**| (Required) The segwit address to translate | 
 **optional** | ***VaultApiConvertASegwitAddressToLegacyFormatOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiConvertASegwitAddressToLegacyFormatOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2002**](inline_response_200_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateANewVaultAccount**
> InlineResponse2009 CreateANewVaultAccount(ctx, optional)
Create a new vault account

Creates a new vault account with the requested name. **Note: ** Vault account names should consist of ASCII characters only. Learn more about Fireblocks Vault Accounts in the following [guide](https://developers.fireblocks.com/reference/create-vault-account). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiCreateANewVaultAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiCreateANewVaultAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of VaultAccountsBody**](VaultAccountsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2009**](inline_response_200_9.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateANewVaultWallet**
> InlineResponse200 CreateANewVaultWallet(ctx, vaultAccountId, assetId, optional)
Create a new vault wallet

Creates a wallet for a specific asset in a vault account. Learn more about Fireblocks Vault Wallets in the following [guide](https://developers.fireblocks.com/reference/create-vault-wallet). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return, or &#x27;default&#x27; for the default vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***VaultApiCreateANewVaultWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiCreateANewVaultWalletOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of VaultAccountIdAssetIdBody**](VaultAccountIdAssetIdBody.md)|  | 
 **blockchainWalletType** | **optional.**| Optional immutable blockchain wallet type to store per tenant+vault | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200**](inline_response_200.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateNewAssetDepositAddress**
> InlineResponse2002 CreateNewAssetDepositAddress(ctx, vaultAccountId, assetId, optional)
Create new asset deposit address

Creates a new deposit address for an asset of a vault account. Should be used for UTXO or Tag/Memo based assets ONLY.  Requests with account based assets will fail.  </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***VaultApiCreateNewAssetDepositAddressOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiCreateNewAssetDepositAddressOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of AssetIdAddressesBody**](AssetIdAddressesBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2002**](inline_response_200_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAVaultAccountById**
> InlineResponse2009 GetAVaultAccountById(ctx, vaultAccountId)
Get a vault account by ID

Get a vault account by its unique ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to edit | 

### Return type

[**InlineResponse2009**](inline_response_200_9.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAddressesPaginated**
> InlineResponse2004 GetAddressesPaginated(ctx, vaultAccountId, assetId, optional)
Get addresses (Paginated)

Returns a paginated response of the addresses for a given vault account and asset. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***VaultApiGetAddressesPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetAddressesPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **limit** | **optional.String**|  | 
 **before** | **optional.String**|  | 
 **after** | **optional.String**|  | 

### Return type

[**InlineResponse2004**](inline_response_200_4.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAnAssetSPublicKey**
> InlineResponse2008 GetAnAssetSPublicKey(ctx, vaultAccountId, assetId, change, addressIndex, optional)
Get an asset's public key

Get the public key information for a specific asset in a vault account. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required)  | 
  **assetId** | **string**| (Required)  | 
  **change** | **string**| (Required)  | 
  **addressIndex** | **string**| (Required)  | 
 **optional** | ***VaultApiGetAnAssetSPublicKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetAnAssetSPublicKeyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




 **compressed** | **optional.String**|  | 

### Return type

[**InlineResponse2008**](inline_response_200_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAssetAddresses**
> []InlineResponse2003 GetAssetAddresses(ctx, vaultAccountId, assetId)
Get asset addresses

DEPRECATED!  - If your application logic or scripts rely on the deprecated endpoint, you should update to account for GET/V1/vault/accounts/{vaultAccountId}/{assetId}/addresses_paginated before Mar 31,2024. - All workspaces created after Mar 31,2024. will have it disabled. If it is disabled for your workspace and you attempt to use it, you will receive the following error message: \"This endpoint is unavailable. - Please use the GET /v1/vault/accounts/{vaultAccountId}/{assetId}/addresses_paginated endpoint to return all the wallet addresses associated with the specified vault account and asset in a paginated list.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return | 
  **assetId** | **string**| (Required) The ID of the asset | 

### Return type

[**[]InlineResponse2003**](inline_response_200_3.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAssetBalanceForChosenAssets**
> []VaultaccountsAssets GetAssetBalanceForChosenAssets(ctx, optional)
Get asset balance for chosen assets

Gets the assets amount summary for all accounts or filtered accounts.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiGetAssetBalanceForChosenAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetAssetBalanceForChosenAssetsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountNamePrefix** | **optional.String**|  | 
 **accountNameSuffix** | **optional.String**|  | 

### Return type

[**[]VaultaccountsAssets**](vaultaccounts_assets.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetJobStatusOfBulkCreationOfNewVaultAccounts**
> InlineResponse20010 GetJobStatusOfBulkCreationOfNewVaultAccounts(ctx, jobId)
Get job status of bulk creation of new vault accounts

Returns the current status of (or error for) the specified vault account bulk creation job.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **jobId** | **string**| (Required) The ID of the job to create addresses | 

### Return type

[**InlineResponse20010**](inline_response_200_10.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetMaxSpendableAmountInATransaction**
> InlineResponse2005 GetMaxSpendableAmountInATransaction(ctx, vaultAccountId, assetId, optional)
Get max spendable amount in a transaction

**UTXO assets only.**  Retrieve the maximum amount of the specified asset that can be spent in a single transaction from the specified vault account.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account, or &#x27;default&#x27; for the default vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***VaultApiGetMaxSpendableAmountInATransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetMaxSpendableAmountInATransactionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **manualSignging** | **optional.String**| False by default. The maximum number of inputs depends if the transaction will be signed by an automated co-signer server or on a mobile device. | 

### Return type

[**InlineResponse2005**](inline_response_200_5.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetMaximumBip44IndexUsed**
> InlineResponse2006 GetMaximumBip44IndexUsed(ctx, vaultAccountId, assetId)
Get maximum BIP44 index used

Retrieves the maximum BIP44 address index and change address index used for a specific asset in a vault account (BIP44 standard).

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 

### Return type

[**InlineResponse2006**](inline_response_200_6.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTheAssetBalanceForAVaultAccount**
> InlineResponse2001 GetTheAssetBalanceForAVaultAccount(ctx, vaultAccountId, assetId)
Get the asset balance for a vault account

Returns a specific vault wallet balance information for a specific asset.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor,   Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return, or &#x27;default&#x27; for the default vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 

### Return type

[**InlineResponse2001**](inline_response_200_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTheJobStatusOfTheBulkDepositAddressCreation**
> InlineResponse20012 GetTheJobStatusOfTheBulkDepositAddressCreation(ctx, jobId)
Get the job status of the bulk deposit address creation

Returns the current status of (or an error for) the specified deposit addresss bulk creation job.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor, and Viewer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **jobId** | **string**| (Required) The ID of the job to create addresses | 

### Return type

[**InlineResponse20012**](inline_response_200_12.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetThePublicKeyForADerivationPath**
> InlineResponse2008 GetThePublicKeyForADerivationPath(ctx, optional)
Get the public key for a derivation path

Gets the public key information based on derivation path and signing algorithm. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiGetThePublicKeyForADerivationPathOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetThePublicKeyForADerivationPathOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **derivationPath** | **optional.String**| (Required)  | 
 **algorithm** | **optional.String**| (Required)  | 
 **compressed** | **optional.String**|  | 

### Return type

[**InlineResponse2008**](inline_response_200_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetUtxoUnspentInputsInformation**
> []InlineResponse2007 GetUtxoUnspentInputsInformation(ctx, vaultAccountId, assetId)
Get UTXO unspent inputs information

Returns unspent inputs information of an UTXO asset in a vault account.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 

### Return type

[**[]InlineResponse2007**](inline_response_200_7.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetVaultAccounts**
> []InlineResponse20014 GetVaultAccounts(ctx, optional)
Get vault accounts

DEPRECATED - Please use `/vault/accounts_paged` endpoint instead. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiGetVaultAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetVaultAccountsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **namePrefix** | **optional.String**|  | 
 **nameSuffix** | **optional.String**|  | 
 **minAmountThreshold** | **optional.String**|  | 
 **assetId** | **optional.String**|  | 

### Return type

[**[]InlineResponse20014**](inline_response_200_14.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetVaultAccountsPaginated**
> InlineResponse20015 GetVaultAccountsPaginated(ctx, optional)
Get vault accounts (Paginated)

Gets all vault accounts in your workspace. This endpoint returns a limited amount of results with a quick response time. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiGetVaultAccountsPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetVaultAccountsPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **namePrefix** | **optional.String**|  | 
 **nameSuffix** | **optional.String**|  | 
 **minAmountThreshold** | **optional.String**| Specifying minAmountThreshold will filter accounts whose total balance is greater than this value; otherwise, it returns all accounts. The amount set in this parameter represents the native asset amount, not its USD value. | 
 **assetId** | **optional.String**|  | 
 **orderBy** | **optional.String**|  | 
 **before** | **optional.String**|  | 
 **after** | **optional.String**|  | 
 **limit** | **optional.String**|  | 
 **tagIds** | **optional.String**| DEPRECATED - use includeTagIds instead | 
 **includeTagIds** | **optional.String**| List of tag IDs to include. Vault accounts with any of these tags will be included | 
 **excludeTagIds** | **optional.String**| List of tag IDs to exclude. Vault accounts with any of these tags will be filtered out | 

### Return type

[**InlineResponse20015**](inline_response_200_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetVaultBalanceByAnAsset**
> InlineResponse2001 GetVaultBalanceByAnAsset(ctx, assetId)
Get vault balance by an asset

Get the total balance of an asset across all the vault accounts.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **assetId** | **string**| (Required)  | 

### Return type

[**InlineResponse2001**](inline_response_200_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetVaultWalletsPaginated**
> InlineResponse20016 GetVaultWalletsPaginated(ctx, optional)
Get vault wallets (Paginated)

Get all vault wallets of the vault accounts in your workspace.  A vault wallet is an asset in a vault account.   This method allows fast traversal of all account balances. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***VaultApiGetVaultWalletsPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiGetVaultWalletsPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **totalAmountLargerThan** | **optional.String**| When specified, only vault wallets with total balance greater than this amount are returned. | 
 **assetId** | **optional.String**| When specified, only vault wallets with the specified ID are returned. | 
 **orderBy** | **optional.String**|  | 
 **before** | **optional.String**| Fetches the next paginated response before this element.  This element is a cursor and is returned at the response of the previous page.  | 
 **after** | **optional.String**| Fetches the next paginated response after this element. This element is a cursor and is returned at the response of the previous page. | 
 **limit** | **optional.String**| The maximum number of vault wallets in a single response.   The default is 200 and the maximum is 1000.  | 

### Return type

[**InlineResponse20016**](inline_response_200_16.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **HideAVaultAccountInTheConsole**
> InlineResponse201 HideAVaultAccountInTheConsole(ctx, vaultAccountId, optional)
Hide a vault account in the console

Hides the requested vault account from the web console view. This operation is required when creating thousands of vault accounts to serve your end-users. Used for preventing the web console to be swamped with too much vault accounts. Learn more in the following [guide](https://developers.fireblocks.com/docs/create-direct-custody-wallets#hiding-vault-accounts). NOTE: Hiding the vault account from the web console will also hide all the related transactions to/from this vault. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The vault account to hide | 
 **optional** | ***VaultApiHideAVaultAccountInTheConsoleOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiHideAVaultAccountInTheConsoleOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RefreshAssetBalanceData**
> InlineResponse2001 RefreshAssetBalanceData(ctx, vaultAccountId, assetId, optional)
Refresh asset balance data

Updates the balance of a specific asset in a vault account.  This API endpoint is subject to a strict rate limit. Should be used by clients in very specific scenarios.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***VaultApiRefreshAssetBalanceDataOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiRefreshAssetBalanceDataOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2001**](inline_response_200_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RenameAVaultAccount**
> InlineResponse2011 RenameAVaultAccount(ctx, vaultAccountId, optional)
Rename a vault account

Renames the requested vault account. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to edit | 
 **optional** | ***VaultApiRenameAVaultAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiRenameAVaultAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of AccountsVaultAccountIdBody**](AccountsVaultAccountIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2011**](inline_response_201_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetAnAmlKytIdForAVaultAccount**
> InlineResponse201 SetAnAmlKytIdForAVaultAccount(ctx, vaultAccountId, optional)
Set an AML/KYT ID for a vault account

Assigns an AML/KYT customer reference ID for the vault account. Learn more about Fireblocks AML management in the following [guide](https://developers.fireblocks.com/docs/define-aml-policies). </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The vault account ID | 
 **optional** | ***VaultApiSetAnAmlKytIdForAVaultAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiSetAnAmlKytIdForAVaultAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of VaultAccountIdSetCustomerRefIdBody**](VaultAccountIdSetCustomerRefIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetAutoFuelingToOnOrOff**
> InlineResponse201 SetAutoFuelingToOnOrOff(ctx, vaultAccountId, optional)
Set auto fueling to on or off

Toggles the auto fueling property of the vault account to enabled or disabled. Vault Accounts with 'autoFuel=true' are monitored and auto fueled by the Fireblocks Gas Station. Learn more about the Fireblocks Gas Station in the following [guide](https://developers.fireblocks.com/docs/work-with-gas-station). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The vault account ID | 
 **optional** | ***VaultApiSetAutoFuelingToOnOrOffOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiSetAutoFuelingToOnOrOffOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of VaultAccountIdSetAutoFuelBody**](VaultAccountIdSetAutoFuelBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UnhideAVaultAccountInTheConsole**
> InlineResponse201 UnhideAVaultAccountInTheConsole(ctx, vaultAccountId, optional)
Unhide a vault account in the console

Makes a hidden vault account visible in web console view. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The vault account to unhide | 
 **optional** | ***VaultApiUnhideAVaultAccountInTheConsoleOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiUnhideAVaultAccountInTheConsoleOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateAddressDescription**
> InlineResponse201 UpdateAddressDescription(ctx, vaultAccountId, assetId, addressId, optional)
Update address description

Updates the description of an existing address of an asset in a vault account. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
  **addressId** | **string**| (Required) The address for which to add a description. For XRP, use &lt;address&gt;:&lt;tag&gt;, for all other assets, use only the address | 
 **optional** | ***VaultApiUpdateAddressDescriptionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a VaultApiUpdateAddressDescriptionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **body** | [**optional.Interface of AddressesAddressIdBody**](AddressesAddressIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

