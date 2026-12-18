# ModelPricingVideoResolutionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resolution** | **str** | Resolution as sent in &#x60;resolution&#x60; (e.g. 480p, 720p, 1080p, 4k). | 
**per_video_second_microcents** | **int** | Per-second-of-output rate at this resolution, in micro-cents (1e-6 cent). | 

## Example

```python
from deeprelay_sdk.models.model_pricing_video_resolutions_inner import ModelPricingVideoResolutionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ModelPricingVideoResolutionsInner from a JSON string
model_pricing_video_resolutions_inner_instance = ModelPricingVideoResolutionsInner.from_json(json)
# print the JSON string representation of the object
print(ModelPricingVideoResolutionsInner.to_json())

# convert the object into a dict
model_pricing_video_resolutions_inner_dict = model_pricing_video_resolutions_inner_instance.to_dict()
# create an instance of ModelPricingVideoResolutionsInner from a dict
model_pricing_video_resolutions_inner_from_dict = ModelPricingVideoResolutionsInner.from_dict(model_pricing_video_resolutions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


