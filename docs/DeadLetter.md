# DeadLetter

A job of the queue that could not be worked, without its payload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sequence** | **int** |  | 
**queue** | **str** |  | 
**error** | **str** |  | 
**attempts** | **int** |  | 
**failed_at** | **datetime** |  | 
**trace_id** | **str** |  | [optional] 
**message_id** | **str** |  | [optional] 
**size** | **int** |  | 

## Example

```python
from gopad.models.dead_letter import DeadLetter

# TODO update the JSON string below
json = "{}"
# create an instance of DeadLetter from a JSON string
dead_letter_instance = DeadLetter.from_json(json)
# print the JSON string representation of the object
print(DeadLetter.to_json())

# convert the object into a dict
dead_letter_dict = dead_letter_instance.to_dict()
# create an instance of DeadLetter from a dict
dead_letter_from_dict = DeadLetter.from_dict(dead_letter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


