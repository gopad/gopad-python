# CreateProfileTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**scope** | **str** |  | [optional] 
**expires_at** | **datetime** |  | [optional] 

## Example

```python
from gopad.models.create_profile_token_request import CreateProfileTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateProfileTokenRequest from a JSON string
create_profile_token_request_instance = CreateProfileTokenRequest.from_json(json)
# print the JSON string representation of the object
print(CreateProfileTokenRequest.to_json())

# convert the object into a dict
create_profile_token_request_dict = create_profile_token_request_instance.to_dict()
# create an instance of CreateProfileTokenRequest from a dict
create_profile_token_request_from_dict = CreateProfileTokenRequest.from_dict(create_profile_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


