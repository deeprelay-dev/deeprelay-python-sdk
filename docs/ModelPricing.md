# ModelPricing


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** |  | [optional] 
**input_per_1m_tokens_cents** | **int** |  | [optional] 
**output_per_1m_tokens_cents** | **int** |  | [optional] 
**cached_input_per_1m_tokens_microcents** | **int** | Exact per-1M-token rate in micro-cents (1e-6 cent) for the cache-HIT part of a chat prompt (usage.prompt_tokens_details.cached_tokens). Present only on models with a published cached-input rate; absent means no discount — every prompt token bills at input_per_1m_tokens_cents. Treat this field as the presence signal: cached rates are routinely sub-cent, so the rounded cents field below is often omitted. | [optional] 
**cached_input_per_1m_tokens_cents** | **int** | cached_input_per_1m_tokens_microcents rounded to whole cents; omitted when the exact rate rounds below half a cent. | [optional] 
**per_image_cents** | **int** |  | [optional] 
**per_image_microcents** | **int** | Exact per-image rate in micro-cents (1e-6 cent). Prefer this for image models — per_image_cents rounds sub-cent prices to 0. | [optional] 
**per_mpxl_microcents** | **int** | Price per output megapixel in micro-cents (1e-6 cent) for image models metered per megapixel. Mutually exclusive with the per-image fields. | [optional] 
**per_video_microcents** | **int** | Representative per-clip price in micro-cents (1e-6 cent) for video models — a \&quot;from\&quot; price taken from the provider&#39;s published example rate. | [optional] 
**per_video_second_cents** | **int** |  | [optional] 
**per_video_second_microcents** | **int** | Exact per-second-of-output-video rate in micro-cents (1e-6 cent). Prefer this for video models. | [optional] 
**per_input_image_microcents** | **int** | Image models with edits: price per source image of an edit (POST /images/edits) in micro-cents (1e-6 cent), charged per output image for each source after &#x60;free_input_images&#x60;. Omitted when source images are not billed. | [optional] 
**free_input_images** | **int** | Source images per output image that are not charged &#x60;per_input_image_microcents&#x60;. | [optional] 
**video_resolutions** | [**List[ModelPricingVideoResolutionsInner]**](ModelPricingVideoResolutionsInner.md) | Video models priced per output resolution: the per-second rate of every resolution &#x60;POST /videos&#x60; takes, low to high. &#x60;per_video_second_microcents&#x60; is the default resolution&#39;s rate. | [optional] 
**image_sizes** | [**List[ModelPricingImageSizesInner]**](ModelPricingImageSizesInner.md) | Image models priced by output size: each named size, the exact dimensions it renders at, and its per-image price, low to high. &#x60;per_image_microcents&#x60; is the default size&#39;s price; any other WIDTHxHEIGHT is priced by the tier its pixel count falls in. | [optional] 
**per_search_microcents** | **int** | Pay-as-you-go price of one server-side web search, in micro-cents (1e-6 cent); 200000 is $2.00 per 1,000 searches. Present only on models with &#x60;web_search: true&#x60;. Charged once per search that returns results, on top of the token cost; a failed search is free. The search results the model reads are ordinary prompt tokens at the input rate. Searches inside a subscriber&#39;s monthly allowance are covered by the plan, and searches past it (when the organization opted in on &#x60;/search/settings&#x60;) bill at the separate overflow price shown there, not at this rate. | [optional] 
**period** | **str** | Present only on a model priced by time of day. Which side of the peak schedule the instant this response was rendered falls on; the flat rate fields above are the rates in effect at that instant. A request is billed at the rate in effect when it ARRIVES (UTC), so a caller planning a call for later should price it from &#x60;peak&#x60; / &#x60;off_peak&#x60; and &#x60;peak_windows_utc&#x60;. | [optional] 
**peak_windows_utc** | [**List[PeakWindow]**](PeakWindow.md) | The UTC ranges during which the &#x60;peak&#x60; rates apply, start inclusive and end exclusive (\&quot;24:00\&quot; is a valid end; a range whose end sorts before its start wraps midnight). A range with &#x60;days&#x60; applies only on those ISO weekdays; without &#x60;days&#x60; it applies every day. Present only on a model priced by time of day. | [optional] 
**peak** | [**ModelRate**](ModelRate.md) |  | [optional] 
**off_peak** | [**ModelRate**](ModelRate.md) |  | [optional] 
**batch** | [**ModelBatchPricing**](ModelBatchPricing.md) |  | [optional] 

## Example

```python
from deeprelay_sdk.models.model_pricing import ModelPricing

# TODO update the JSON string below
json = "{}"
# create an instance of ModelPricing from a JSON string
model_pricing_instance = ModelPricing.from_json(json)
# print the JSON string representation of the object
print(ModelPricing.to_json())

# convert the object into a dict
model_pricing_dict = model_pricing_instance.to_dict()
# create an instance of ModelPricing from a dict
model_pricing_from_dict = ModelPricing.from_dict(model_pricing_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


