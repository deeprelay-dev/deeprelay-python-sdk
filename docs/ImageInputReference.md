# ImageInputReference


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**image_url** | **str** | An https URL or a base64 data URI (data:image/jpeg|png|webp;base64,...). | 

## Example

```python
from deeprelay_sdk.models.image_input_reference import ImageInputReference

# TODO update the JSON string below
json = "{}"
# create an instance of ImageInputReference from a JSON string
image_input_reference_instance = ImageInputReference.from_json(json)
# print the JSON string representation of the object
print(ImageInputReference.to_json())

# convert the object into a dict
image_input_reference_dict = image_input_reference_instance.to_dict()
# create an instance of ImageInputReference from a dict
image_input_reference_from_dict = ImageInputReference.from_dict(image_input_reference_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


