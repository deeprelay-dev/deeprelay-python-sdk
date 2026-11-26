# PayFromBalanceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan_key** | **str** | The plan to pay for (&#x60;base&#x60; or &#x60;plus&#x60;). With an active subscription it must be bigger than the current plan. | 
**one_plan_confirmed** | **bool** | The buyer&#39;s confirmation that this is their only deeprelay plan (one plan per person, https://deeprelay.ai/terms#plans). Required as &#x60;true&#x60; when the call starts a new plan, else 400 &#x60;one_plan_confirmation_required&#x60;; ignored for an upgrade or an unpaid renewal. | [optional] 

## Example

```python
from deeprelay_sdk.models.pay_from_balance_request import PayFromBalanceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PayFromBalanceRequest from a JSON string
pay_from_balance_request_instance = PayFromBalanceRequest.from_json(json)
# print the JSON string representation of the object
print(PayFromBalanceRequest.to_json())

# convert the object into a dict
pay_from_balance_request_dict = pay_from_balance_request_instance.to_dict()
# create an instance of PayFromBalanceRequest from a dict
pay_from_balance_request_from_dict = PayFromBalanceRequest.from_dict(pay_from_balance_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


