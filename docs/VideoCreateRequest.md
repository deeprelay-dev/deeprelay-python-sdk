# VideoCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** | Customer-facing video model id (e.g. deeprelay/wan-2.2-t2v) or alias. | 
**prompt** | **str** | Text description of the video to generate. | 
**size** | **str** | Output video dimensions as WxH (e.g. 1280x720). | [optional] 
**seconds** | **int** | Output video duration in seconds (the billable unit). | [optional] 
**resolution** | **str** | Output resolution, for models with a &#x60;resolution&#x60; parameter descriptor: one of its enum values (&#x60;480p&#x60;, &#x60;720p&#x60;, &#x60;1080p&#x60;, &#x60;4k&#x60;; matched case-insensitively). Omitted means the descriptor default (720p). Each resolution bills its own per-second rate (&#x60;pricing.video_resolutions&#x60;), locked on the job at create. A value outside the enum, or &#x60;resolution&#x60; on a model without the descriptor, is a 400. | [optional] 
**input_reference** | **str** | Image-to-video: the first frame, as an https URL or a base64 data URI (data:image/jpeg|png|webp;base64,...), at most 10 MiB. The object form {\&quot;image_url\&quot;: \&quot;...\&quot;} is also accepted. Only for models listing &#x60;input_reference&#x60; in &#x60;supported_parameters&#x60;. Never echoed back on the job object. | [optional] 
**last_frame** | **str** | The frame the clip ends on, same forms as &#x60;input_reference&#x60;, which it requires. Only for models listing &#x60;last_frame&#x60;. | [optional] 

## Example

```python
from deeprelay_sdk.models.video_create_request import VideoCreateRequest

# TODO update the JSON string below
json = "{}"
# create an instance of VideoCreateRequest from a JSON string
video_create_request_instance = VideoCreateRequest.from_json(json)
# print the JSON string representation of the object
print(VideoCreateRequest.to_json())

# convert the object into a dict
video_create_request_dict = video_create_request_instance.to_dict()
# create an instance of VideoCreateRequest from a dict
video_create_request_from_dict = VideoCreateRequest.from_dict(video_create_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


