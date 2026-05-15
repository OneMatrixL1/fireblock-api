# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAuditLogs**](AuditLogsApi.md#GetAuditLogs) | **Get** /management/audit_logs | Get audit logs

# **GetAuditLogs**
> InlineResponse20078 GetAuditLogs(ctx, optional)
Get audit logs

Get Audit logs for the last Day/Week.  - Please note that this endpoint is available only for API keys with Admin/Non Signing Admin permissions. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***AuditLogsApiGetAuditLogsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AuditLogsApiGetAuditLogsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **timePeriod** | **optional.String**| The last time period to fetch audit logs | 
 **cursor** | **optional.String**| The next id to start fetch audit logs from | 

### Return type

[**InlineResponse20078**](inline_response_200_78.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

