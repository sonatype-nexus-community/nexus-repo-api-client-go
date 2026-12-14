# \TrashAPI

All URIs are relative to */service/rest*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateTrashBulkPurge**](TrashAPI.md#CreateTrashBulkPurge) | **Post** /v1/trash/bulk-purge | 
[**CreateTrashBulkRestore**](TrashAPI.md#CreateTrashBulkRestore) | **Post** /v1/trash/bulk-restore | 
[**CreateTrashRestore**](TrashAPI.md#CreateTrashRestore) | **Post** /v1/trash/{entityType}/{identifier}/restore | 
[**DeleteTrash**](TrashAPI.md#DeleteTrash) | **Delete** /v1/trash/{entityType}/{identifier} | 
[**DeleteTrashPurge**](TrashAPI.md#DeleteTrashPurge) | **Delete** /v1/trash/{entityType}/{identifier}/purge | 
[**GetTrash**](TrashAPI.md#GetTrash) | **Get** /v1/trash/{entityType}/{identifier} | 
[**GetTrashCount**](TrashAPI.md#GetTrashCount) | **Get** /v1/trash/{entityType}/count | 
[**ListTrashBrowseAll**](TrashAPI.md#ListTrashBrowseAll) | **Get** /v1/trash/browse-all | 
[**ListTrashByEntityType**](TrashAPI.md#ListTrashByEntityType) | **Get** /v1/trash/{entityType} | 



## CreateTrashBulkPurge

> BulkActionResponseXO CreateTrashBulkPurge(ctx).BulkActionRequestXO(bulkActionRequestXO).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	bulkActionRequestXO := *sonatyperepo.NewBulkActionRequestXO() // BulkActionRequestXO |  (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.TrashAPI.CreateTrashBulkPurge(context.Background()).BulkActionRequestXO(bulkActionRequestXO).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.CreateTrashBulkPurge``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateTrashBulkPurge`: BulkActionResponseXO
	fmt.Fprintf(os.Stdout, "Response from `TrashAPI.CreateTrashBulkPurge`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTrashBulkPurgeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkActionRequestXO** | [**BulkActionRequestXO**](BulkActionRequestXO.md) |  | 

### Return type

[**BulkActionResponseXO**](BulkActionResponseXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateTrashBulkRestore

> BulkActionResponseXO CreateTrashBulkRestore(ctx).BulkActionRequestXO(bulkActionRequestXO).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	bulkActionRequestXO := *sonatyperepo.NewBulkActionRequestXO() // BulkActionRequestXO |  (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.TrashAPI.CreateTrashBulkRestore(context.Background()).BulkActionRequestXO(bulkActionRequestXO).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.CreateTrashBulkRestore``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateTrashBulkRestore`: BulkActionResponseXO
	fmt.Fprintf(os.Stdout, "Response from `TrashAPI.CreateTrashBulkRestore`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateTrashBulkRestoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bulkActionRequestXO** | [**BulkActionRequestXO**](BulkActionRequestXO.md) |  | 

### Return type

[**BulkActionResponseXO**](BulkActionResponseXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateTrashRestore

> CreateTrashRestore(ctx, entityType, identifier).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	entityType := "entityType_example" // string | 
	identifier := "identifier_example" // string | 

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	r, err := apiClient.TrashAPI.CreateTrashRestore(context.Background(), entityType, identifier).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.CreateTrashRestore``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**entityType** | **string** |  | 
**identifier** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateTrashRestoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteTrash

> DeleteTrash(ctx, entityType, identifier).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	entityType := "entityType_example" // string | 
	identifier := "identifier_example" // string | 

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	r, err := apiClient.TrashAPI.DeleteTrash(context.Background(), entityType, identifier).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.DeleteTrash``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**entityType** | **string** |  | 
**identifier** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteTrashRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteTrashPurge

> DeleteTrashPurge(ctx, entityType, identifier).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	entityType := "entityType_example" // string | 
	identifier := "identifier_example" // string | 

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	r, err := apiClient.TrashAPI.DeleteTrashPurge(context.Background(), entityType, identifier).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.DeleteTrashPurge``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**entityType** | **string** |  | 
**identifier** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteTrashPurgeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

 (empty response body)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTrash

> TrashedEntityXO GetTrash(ctx, entityType, identifier).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	entityType := "entityType_example" // string | 
	identifier := "identifier_example" // string | 

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.TrashAPI.GetTrash(context.Background(), entityType, identifier).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.GetTrash``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTrash`: TrashedEntityXO
	fmt.Fprintf(os.Stdout, "Response from `TrashAPI.GetTrash`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**entityType** | **string** |  | 
**identifier** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTrashRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**TrashedEntityXO**](TrashedEntityXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTrashCount

> int32 GetTrashCount(ctx, entityType).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	entityType := "entityType_example" // string | 

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.TrashAPI.GetTrashCount(context.Background(), entityType).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.GetTrashCount``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTrashCount`: int32
	fmt.Fprintf(os.Stdout, "Response from `TrashAPI.GetTrashCount`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**entityType** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTrashCountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**int32**

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListTrashBrowseAll

> TrashedEntityPageXO ListTrashBrowseAll(ctx).Offset(offset).Limit(limit).Sort(sort).EntityType(entityType).Format(format).DeletedBy(deletedBy).RepositoryId(repositoryId).Q(q).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	offset := int32(56) // int32 |  (optional) (default to 0)
	limit := int32(56) // int32 |  (optional) (default to 100)
	sort := "sort_example" // string |  (optional) (default to "deletedOn:desc")
	entityType := []string{"Inner_example"} // []string |  (optional)
	format := []string{"Inner_example"} // []string |  (optional)
	deletedBy := []string{"Inner_example"} // []string |  (optional)
	repositoryId := "repositoryId_example" // string |  (optional)
	q := "q_example" // string |  (optional)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.TrashAPI.ListTrashBrowseAll(context.Background()).Offset(offset).Limit(limit).Sort(sort).EntityType(entityType).Format(format).DeletedBy(deletedBy).RepositoryId(repositoryId).Q(q).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.ListTrashBrowseAll``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListTrashBrowseAll`: TrashedEntityPageXO
	fmt.Fprintf(os.Stdout, "Response from `TrashAPI.ListTrashBrowseAll`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListTrashBrowseAllRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int32** |  | [default to 0]
 **limit** | **int32** |  | [default to 100]
 **sort** | **string** |  | [default to &quot;deletedOn:desc&quot;]
 **entityType** | **[]string** |  | 
 **format** | **[]string** |  | 
 **deletedBy** | **[]string** |  | 
 **repositoryId** | **string** |  | 
 **q** | **string** |  | 

### Return type

[**TrashedEntityPageXO**](TrashedEntityPageXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListTrashByEntityType

> []TrashedEntityXO ListTrashByEntityType(ctx, entityType).Limit(limit).Execute()



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	sonatyperepo "github.com/sonatype-nexus-community/nexus-repo-api-client-go/v397"
)

func main() {
	entityType := "entityType_example" // string | 
	limit := int32(56) // int32 |  (optional) (default to 100)

	configuration := sonatyperepo.NewConfiguration()
	apiClient := sonatyperepo.NewAPIClient(configuration)
	resp, r, err := apiClient.TrashAPI.ListTrashByEntityType(context.Background(), entityType).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `TrashAPI.ListTrashByEntityType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListTrashByEntityType`: []TrashedEntityXO
	fmt.Fprintf(os.Stdout, "Response from `TrashAPI.ListTrashByEntityType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**entityType** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListTrashByEntityTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** |  | [default to 100]

### Return type

[**[]TrashedEntityXO**](TrashedEntityXO.md)

### Authorization

[BasicAuth](../README.md#BasicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

