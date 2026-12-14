# BulkActionResponseXO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Failed** | Pointer to [**[]BulkActionResultXO**](BulkActionResultXO.md) |  | [optional] 
**Successful** | Pointer to [**[]BulkActionResultXO**](BulkActionResultXO.md) |  | [optional] 

## Methods

### NewBulkActionResponseXO

`func NewBulkActionResponseXO() *BulkActionResponseXO`

NewBulkActionResponseXO instantiates a new BulkActionResponseXO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBulkActionResponseXOWithDefaults

`func NewBulkActionResponseXOWithDefaults() *BulkActionResponseXO`

NewBulkActionResponseXOWithDefaults instantiates a new BulkActionResponseXO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFailed

`func (o *BulkActionResponseXO) GetFailed() []BulkActionResultXO`

GetFailed returns the Failed field if non-nil, zero value otherwise.

### GetFailedOk

`func (o *BulkActionResponseXO) GetFailedOk() (*[]BulkActionResultXO, bool)`

GetFailedOk returns a tuple with the Failed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailed

`func (o *BulkActionResponseXO) SetFailed(v []BulkActionResultXO)`

SetFailed sets Failed field to given value.

### HasFailed

`func (o *BulkActionResponseXO) HasFailed() bool`

HasFailed returns a boolean if a field has been set.

### GetSuccessful

`func (o *BulkActionResponseXO) GetSuccessful() []BulkActionResultXO`

GetSuccessful returns the Successful field if non-nil, zero value otherwise.

### GetSuccessfulOk

`func (o *BulkActionResponseXO) GetSuccessfulOk() (*[]BulkActionResultXO, bool)`

GetSuccessfulOk returns a tuple with the Successful field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessful

`func (o *BulkActionResponseXO) SetSuccessful(v []BulkActionResultXO)`

SetSuccessful sets Successful field to given value.

### HasSuccessful

`func (o *BulkActionResponseXO) HasSuccessful() bool`

HasSuccessful returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


