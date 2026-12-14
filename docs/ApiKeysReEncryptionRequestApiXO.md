# ApiKeysReEncryptionRequestApiXO

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AlgorithmForDecryption** | Pointer to **string** | Optional - The algorithm to be used to decrypt the principals. Defaults to the current secrets algorithm (nexus.security.secrets.algorithm.target, PBKDF2WithHmacSHA256 if not set) | [optional] 
**IterationsForDecryption** | Pointer to **int32** | Optional - The iterations to be used to decrypt the principals. Defaults to the current secrets iterations (nexus.security.secrets.iterations.target, 10000 if not set) when the algorithm is the current secrets algorithm, otherwise to that algorithm&#39;s default | [optional] 
**NotifyEmail** | Pointer to **string** | Optional - Email to notify when task finishes | [optional] 

## Methods

### NewApiKeysReEncryptionRequestApiXO

`func NewApiKeysReEncryptionRequestApiXO() *ApiKeysReEncryptionRequestApiXO`

NewApiKeysReEncryptionRequestApiXO instantiates a new ApiKeysReEncryptionRequestApiXO object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiKeysReEncryptionRequestApiXOWithDefaults

`func NewApiKeysReEncryptionRequestApiXOWithDefaults() *ApiKeysReEncryptionRequestApiXO`

NewApiKeysReEncryptionRequestApiXOWithDefaults instantiates a new ApiKeysReEncryptionRequestApiXO object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAlgorithmForDecryption

`func (o *ApiKeysReEncryptionRequestApiXO) GetAlgorithmForDecryption() string`

GetAlgorithmForDecryption returns the AlgorithmForDecryption field if non-nil, zero value otherwise.

### GetAlgorithmForDecryptionOk

`func (o *ApiKeysReEncryptionRequestApiXO) GetAlgorithmForDecryptionOk() (*string, bool)`

GetAlgorithmForDecryptionOk returns a tuple with the AlgorithmForDecryption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlgorithmForDecryption

`func (o *ApiKeysReEncryptionRequestApiXO) SetAlgorithmForDecryption(v string)`

SetAlgorithmForDecryption sets AlgorithmForDecryption field to given value.

### HasAlgorithmForDecryption

`func (o *ApiKeysReEncryptionRequestApiXO) HasAlgorithmForDecryption() bool`

HasAlgorithmForDecryption returns a boolean if a field has been set.

### GetIterationsForDecryption

`func (o *ApiKeysReEncryptionRequestApiXO) GetIterationsForDecryption() int32`

GetIterationsForDecryption returns the IterationsForDecryption field if non-nil, zero value otherwise.

### GetIterationsForDecryptionOk

`func (o *ApiKeysReEncryptionRequestApiXO) GetIterationsForDecryptionOk() (*int32, bool)`

GetIterationsForDecryptionOk returns a tuple with the IterationsForDecryption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIterationsForDecryption

`func (o *ApiKeysReEncryptionRequestApiXO) SetIterationsForDecryption(v int32)`

SetIterationsForDecryption sets IterationsForDecryption field to given value.

### HasIterationsForDecryption

`func (o *ApiKeysReEncryptionRequestApiXO) HasIterationsForDecryption() bool`

HasIterationsForDecryption returns a boolean if a field has been set.

### GetNotifyEmail

`func (o *ApiKeysReEncryptionRequestApiXO) GetNotifyEmail() string`

GetNotifyEmail returns the NotifyEmail field if non-nil, zero value otherwise.

### GetNotifyEmailOk

`func (o *ApiKeysReEncryptionRequestApiXO) GetNotifyEmailOk() (*string, bool)`

GetNotifyEmailOk returns a tuple with the NotifyEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotifyEmail

`func (o *ApiKeysReEncryptionRequestApiXO) SetNotifyEmail(v string)`

SetNotifyEmail sets NotifyEmail field to given value.

### HasNotifyEmail

`func (o *ApiKeysReEncryptionRequestApiXO) HasNotifyEmail() bool`

HasNotifyEmail returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


