# TrashedEntityXO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeletedBy** | Pointer to **string** |  | [optional] 
**DeletedByName** | Pointer to **string** |  | [optional] 
**DeletedOn** | Pointer to **time.Time** |  | [optional] 
**DisplayName** | Pointer to **string** |  | [optional] 
**EntityType** | Pointer to **string** |  | [optional] 
**Identifier** | Pointer to **string** |  | [optional] 
**Metadata** | Pointer to **map[string]map[string]interface{}** |  | [optional] 
**ParentComponentInTrash** | Pointer to **bool** |  | [optional] 

## Methods

### NewTrashedEntityXO

`func NewTrashedEntityXO() *TrashedEntityXO`

NewTrashedEntityXO instantiates a new TrashedEntityXO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTrashedEntityXOWithDefaults

`func NewTrashedEntityXOWithDefaults() *TrashedEntityXO`

NewTrashedEntityXOWithDefaults instantiates a new TrashedEntityXO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDeletedBy

`func (o *TrashedEntityXO) GetDeletedBy() string`

GetDeletedBy returns the DeletedBy field if non-nil, zero value otherwise.

### GetDeletedByOk

`func (o *TrashedEntityXO) GetDeletedByOk() (*string, bool)`

GetDeletedByOk returns a tuple with the DeletedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedBy

`func (o *TrashedEntityXO) SetDeletedBy(v string)`

SetDeletedBy sets DeletedBy field to given value.

### HasDeletedBy

`func (o *TrashedEntityXO) HasDeletedBy() bool`

HasDeletedBy returns a boolean if a field has been set.

### GetDeletedByName

`func (o *TrashedEntityXO) GetDeletedByName() string`

GetDeletedByName returns the DeletedByName field if non-nil, zero value otherwise.

### GetDeletedByNameOk

`func (o *TrashedEntityXO) GetDeletedByNameOk() (*string, bool)`

GetDeletedByNameOk returns a tuple with the DeletedByName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedByName

`func (o *TrashedEntityXO) SetDeletedByName(v string)`

SetDeletedByName sets DeletedByName field to given value.

### HasDeletedByName

`func (o *TrashedEntityXO) HasDeletedByName() bool`

HasDeletedByName returns a boolean if a field has been set.

### GetDeletedOn

`func (o *TrashedEntityXO) GetDeletedOn() time.Time`

GetDeletedOn returns the DeletedOn field if non-nil, zero value otherwise.

### GetDeletedOnOk

`func (o *TrashedEntityXO) GetDeletedOnOk() (*time.Time, bool)`

GetDeletedOnOk returns a tuple with the DeletedOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeletedOn

`func (o *TrashedEntityXO) SetDeletedOn(v time.Time)`

SetDeletedOn sets DeletedOn field to given value.

### HasDeletedOn

`func (o *TrashedEntityXO) HasDeletedOn() bool`

HasDeletedOn returns a boolean if a field has been set.

### GetDisplayName

`func (o *TrashedEntityXO) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *TrashedEntityXO) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *TrashedEntityXO) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.

### HasDisplayName

`func (o *TrashedEntityXO) HasDisplayName() bool`

HasDisplayName returns a boolean if a field has been set.

### GetEntityType

`func (o *TrashedEntityXO) GetEntityType() string`

GetEntityType returns the EntityType field if non-nil, zero value otherwise.

### GetEntityTypeOk

`func (o *TrashedEntityXO) GetEntityTypeOk() (*string, bool)`

GetEntityTypeOk returns a tuple with the EntityType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEntityType

`func (o *TrashedEntityXO) SetEntityType(v string)`

SetEntityType sets EntityType field to given value.

### HasEntityType

`func (o *TrashedEntityXO) HasEntityType() bool`

HasEntityType returns a boolean if a field has been set.

### GetIdentifier

`func (o *TrashedEntityXO) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *TrashedEntityXO) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *TrashedEntityXO) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *TrashedEntityXO) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### GetMetadata

`func (o *TrashedEntityXO) GetMetadata() map[string]map[string]interface{}`

GetMetadata returns the Metadata field if non-nil, zero value otherwise.

### GetMetadataOk

`func (o *TrashedEntityXO) GetMetadataOk() (*map[string]map[string]interface{}, bool)`

GetMetadataOk returns a tuple with the Metadata field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetadata

`func (o *TrashedEntityXO) SetMetadata(v map[string]map[string]interface{})`

SetMetadata sets Metadata field to given value.

### HasMetadata

`func (o *TrashedEntityXO) HasMetadata() bool`

HasMetadata returns a boolean if a field has been set.

### GetParentComponentInTrash

`func (o *TrashedEntityXO) GetParentComponentInTrash() bool`

GetParentComponentInTrash returns the ParentComponentInTrash field if non-nil, zero value otherwise.

### GetParentComponentInTrashOk

`func (o *TrashedEntityXO) GetParentComponentInTrashOk() (*bool, bool)`

GetParentComponentInTrashOk returns a tuple with the ParentComponentInTrash field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentComponentInTrash

`func (o *TrashedEntityXO) SetParentComponentInTrash(v bool)`

SetParentComponentInTrash sets ParentComponentInTrash field to given value.

### HasParentComponentInTrash

`func (o *TrashedEntityXO) HasParentComponentInTrash() bool`

HasParentComponentInTrash returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


