# ListServiceAccounts200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**service_accounts** | [**List[ServiceAccount]**](ServiceAccount.md) |  | 

## Example

```python
from gopad.models.list_service_accounts200_response import ListServiceAccounts200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListServiceAccounts200Response from a JSON string
list_service_accounts200_response_instance = ListServiceAccounts200Response.from_json(json)
# print the JSON string representation of the object
print(ListServiceAccounts200Response.to_json())

# convert the object into a dict
list_service_accounts200_response_dict = list_service_accounts200_response_instance.to_dict()
# create an instance of ListServiceAccounts200Response from a dict
list_service_accounts200_response_from_dict = ListServiceAccounts200Response.from_dict(list_service_accounts200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


