# ListWorkspaceDocuments200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** |  | 
**limit** | **int** |  | 
**offset** | **int** |  | 
**documents** | [**List[Document]**](Document.md) |  | 

## Example

```python
from gopad.models.list_workspace_documents200_response import ListWorkspaceDocuments200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ListWorkspaceDocuments200Response from a JSON string
list_workspace_documents200_response_instance = ListWorkspaceDocuments200Response.from_json(json)
# print the JSON string representation of the object
print(ListWorkspaceDocuments200Response.to_json())

# convert the object into a dict
list_workspace_documents200_response_dict = list_workspace_documents200_response_instance.to_dict()
# create an instance of ListWorkspaceDocuments200Response from a dict
list_workspace_documents200_response_from_dict = ListWorkspaceDocuments200Response.from_dict(list_workspace_documents200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


