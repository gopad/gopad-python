# CreateWorkspaceDocumentRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **str** |  | [optional] 
**title** | **str** |  | [optional] 
**content** | **str** |  | [optional] 

## Example

```python
from gopad.models.create_workspace_document_request import CreateWorkspaceDocumentRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateWorkspaceDocumentRequest from a JSON string
create_workspace_document_request_instance = CreateWorkspaceDocumentRequest.from_json(json)
# print the JSON string representation of the object
print(CreateWorkspaceDocumentRequest.to_json())

# convert the object into a dict
create_workspace_document_request_dict = create_workspace_document_request_instance.to_dict()
# create an instance of CreateWorkspaceDocumentRequest from a dict
create_workspace_document_request_from_dict = CreateWorkspaceDocumentRequest.from_dict(create_workspace_document_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


