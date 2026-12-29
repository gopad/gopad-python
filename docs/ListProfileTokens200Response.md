# ListProfileTokens200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tokens** | [**List[AccessToken]**](AccessToken.md) |  | 

## Example

```python
from gopad.models.list_profile_tokens200_response import ListProfileTokens200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListProfileTokens200Response from a JSON string
list_profile_tokens200_response_instance = ListProfileTokens200Response.from_json(json)
# print the JSON string representation of the object
print(ListProfileTokens200Response.to_json())

# convert the object into a dict
list_profile_tokens200_response_dict = list_profile_tokens200_response_instance.to_dict()
# create an instance of ListProfileTokens200Response from a dict
list_profile_tokens200_response_from_dict = ListProfileTokens200Response.from_dict(list_profile_tokens200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


