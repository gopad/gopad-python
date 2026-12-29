# AccessTokenCreated

An access token including its secret, which is never shown again

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | A ULID | 
**name** | **str** |  | 
**prefix** | **str** |  | 
**scope** | **str** |  | 
**expires_at** | **datetime** |  | [optional] 
**last_used_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 
**token** | **str** |  | 

## Example

```python
from gopad.models.access_token_created import AccessTokenCreated

# TODO update the JSON string below
json = "{}"
# create an instance of AccessTokenCreated from a JSON string
access_token_created_instance = AccessTokenCreated.from_json(json)
# print the JSON string representation of the object
print(AccessTokenCreated.to_json())

# convert the object into a dict
access_token_created_dict = access_token_created_instance.to_dict()
# create an instance of AccessTokenCreated from a dict
access_token_created_from_dict = AccessTokenCreated.from_dict(access_token_created_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


