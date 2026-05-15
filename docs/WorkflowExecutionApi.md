# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateWorkflowExecution**](WorkflowExecutionApi.md#CreateWorkflowExecution) | **Post** /payments/workflow_execution | Create workflow execution
[**ExecuteThePaymentsWorkflow**](WorkflowExecutionApi.md#ExecuteThePaymentsWorkflow) | **Post** /payments/workflow_execution/{workflowExecutionId}/actions/execute | Execute the payments workflow
[**GetWorkflowExecutionDetails**](WorkflowExecutionApi.md#GetWorkflowExecutionDetails) | **Get** /payments/workflow_execution/{workflowExecutionId} | Get workflow execution details

# **CreateWorkflowExecution**
> InlineResponse20075 CreateWorkflowExecution(ctx, optional)
Create workflow execution

Validate the \"workflow-config\" previously created by utilizing the unique \"configId\". This step requires the mandatory field amount, and allows for modifications to other fields defined via the \"workflow-config\" endpoint, including pre-screening preferences. A response containing the \"workflowExecutionId\" and detailing the validation status will be provided. Execution is ready when the \"workflow-execution\" status is READY_FOR_LAUNCH, at which point it can be initiated with \"POST /workflow-execution/{workflowExecutionId}/actions/execute\".

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WorkflowExecutionApiCreateWorkflowExecutionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WorkflowExecutionApiCreateWorkflowExecutionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of PaymentsWorkflowExecutionBody**](PaymentsWorkflowExecutionBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20075**](inline_response_200_75.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ExecuteThePaymentsWorkflow**
> InlineResponse20075 ExecuteThePaymentsWorkflow(ctx, workflowExecutionId, optional)
Execute the payments workflow

Launch the execution of a pre-configured workflow, identified by \"workflowExecutionId\", once it reaches the READY_FOR_LAUNCH state. The workflow undergoes several phases during execution - EXECUTION_IN_PROGRESS - Marks the start of the workflow execution. EXECUTION_COMPLETED or EXECUTION_FAILED - Indicates the execution has reached a final state.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **workflowExecutionId** | **string**| (Required)  | 
 **optional** | ***WorkflowExecutionApiExecuteThePaymentsWorkflowOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WorkflowExecutionApiExecuteThePaymentsWorkflowOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20075**](inline_response_200_75.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetWorkflowExecutionDetails**
> InlineResponse20075 GetWorkflowExecutionDetails(ctx, workflowExecutionId)
Get workflow execution details

Retrieve details of a previously initiated workflow execution by specifying the \"workflowExecutionId\"

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **workflowExecutionId** | **string**| (Required)  | 

### Return type

[**InlineResponse20075**](inline_response_200_75.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

