# ImagesEditsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** | Customer-facing image model id that lists &#x60;image&#x60; in supported_parameters (e.g. deeprelay/seedream-4.5). | 
**prompt** | **str** | The edit to make. | 
**images** | [**List[ImageInputReference]**](ImageInputReference.md) | Source images. At least one source is required, in &#x60;images&#x60; or &#x60;image&#x60;. | [optional] 
**image** | **List[str]** | Source images as https URLs or data URIs. A single string is also accepted. Combined with &#x60;images&#x60; (those first). | [optional] 
**n** | **int** | Number of images to generate. Defaults to 1. | [optional] [default to 1]
**size** | **str** | Output image size. A model whose &#x60;size&#x60; parameter descriptor lists named sizes (for example &#x60;1.5K&#x60;, &#x60;2K&#x60;, &#x60;4K&#x60;) takes those keywords or WIDTHxHEIGHT; each is priced by its tier (&#x60;pricing.image_sizes&#x60; and per_image_microcents), and omitted means the descriptor default (2K). A size the model cannot price is a 400. Other models take WxH (e.g. 1024x1024). | [optional] 
**response_format** | **str** | Only b64_json is supported. | [optional] [default to 'b64_json']

## Example

```python
from deeprelay_sdk.models.images_edits_request import ImagesEditsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ImagesEditsRequest from a JSON string
images_edits_request_instance = ImagesEditsRequest.from_json(json)
# print the JSON string representation of the object
print(ImagesEditsRequest.to_json())

# convert the object into a dict
images_edits_request_dict = images_edits_request_instance.to_dict()
# create an instance of ImagesEditsRequest from a dict
images_edits_request_from_dict = ImagesEditsRequest.from_dict(images_edits_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


