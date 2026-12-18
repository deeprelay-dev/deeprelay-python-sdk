# ModelPricingImageSizesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**size** | **str** | Size keyword as sent in &#x60;size&#x60; (e.g. 1.5K, 2K, 4K). | 
**width** | **int** |  | 
**height** | **int** |  | 
**per_image_microcents** | **int** | Per-image price at this size, in micro-cents (1e-6 cent). | 

## Example

```python
from deeprelay_sdk.models.model_pricing_image_sizes_inner import ModelPricingImageSizesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ModelPricingImageSizesInner from a JSON string
model_pricing_image_sizes_inner_instance = ModelPricingImageSizesInner.from_json(json)
# print the JSON string representation of the object
print(ModelPricingImageSizesInner.to_json())

# convert the object into a dict
model_pricing_image_sizes_inner_dict = model_pricing_image_sizes_inner_instance.to_dict()
# create an instance of ModelPricingImageSizesInner from a dict
model_pricing_image_sizes_inner_from_dict = ModelPricingImageSizesInner.from_dict(model_pricing_image_sizes_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


