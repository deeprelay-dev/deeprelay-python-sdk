# SubscriptionRefusal

The most recent plan purchase that was stopped or did not start, until a plan starts or the notice is dismissed in the dashboard (30 days at most). `message` is ready to show; it says what happened and where the money went. Absent when there is nothing to report, while a plan is active, and on a paused account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **str** | What stopped it: &#x60;card&#x60; (a card or another payment method), &#x60;email&#x60; or &#x60;login&#x60; — that detail already backs a plan on another deeprelay account (one plan per person); &#x60;recent_plan&#x60; — a plan was recently started with these payment details on another account; &#x60;review&#x60; — the purchase was reviewed and could not be approved; &#x60;not_started&#x60; — a plan deposit arrived but the plan could not be started; &#x60;generic&#x60; — this account can&#39;t start a plan. | 
**rail** | **str** | How the purchase was being paid. | 
**at** | **datetime** | When the purchase was stopped. | 
**money_to** | **str** | Where the money went: &#x60;card&#x60; — refunded to the card or UPI account (5–10 business days); &#x60;balance&#x60; — on your deeprelay balance; &#x60;none&#x60; — nothing was charged; &#x60;pending&#x60; — the automatic return failed and our team will return it. | 
**amount_cents** | **int** | The amount, in minor units of &#x60;currency&#x60;, when known. | [optional] 
**currency** | **str** | Lower-case ISO currency of &#x60;amount_cents&#x60; (&#x60;usd&#x60;, &#x60;inr&#x60;). | [optional] 
**title** | **str** |  | 
**message** | **str** |  | 

## Example

```python
from deeprelay_sdk.models.subscription_refusal import SubscriptionRefusal

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionRefusal from a JSON string
subscription_refusal_instance = SubscriptionRefusal.from_json(json)
# print the JSON string representation of the object
print(SubscriptionRefusal.to_json())

# convert the object into a dict
subscription_refusal_dict = subscription_refusal_instance.to_dict()
# create an instance of SubscriptionRefusal from a dict
subscription_refusal_from_dict = SubscriptionRefusal.from_dict(subscription_refusal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


