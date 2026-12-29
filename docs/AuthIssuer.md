# AuthIssuer

An OpenID Connect issuer a client can sign in at

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**display** | **str** |  | [optional] 
**icon** | **str** |  | [optional] 
**issuer** | **str** |  | 
**client_id** | **str** |  | 
**scopes** | **List[str]** |  | [optional] 

## Example

```python
from gopad.models.auth_issuer import AuthIssuer

# TODO update the JSON string below
json = "{}"
# create an instance of AuthIssuer from a JSON string
auth_issuer_instance = AuthIssuer.from_json(json)
# print the JSON string representation of the object
print(AuthIssuer.to_json())

# convert the object into a dict
auth_issuer_dict = auth_issuer_instance.to_dict()
# create an instance of AuthIssuer from a dict
auth_issuer_from_dict = AuthIssuer.from_dict(auth_issuer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


