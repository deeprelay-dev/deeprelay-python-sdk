# Subscription

The organization's subscription: entitlement, billing period, the plan it is on with that plan's configured quota, consumption against it, and the plans this deployment offers. The console and this endpoint assemble it from the same source, so the two surfaces cannot report different numbers. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subscribed** | **bool** | Whether the organization is entitled to the plan right now. Only an &#x60;active&#x60; or &#x60;trialing&#x60; subscription entitles, including a short grace window past the period end that absorbs renewal webhook lag; a failed payment (&#x60;past_due&#x60;) cuts access immediately. Render from this; do not re-derive entitlement from &#x60;status&#x60; and the period bounds. | 
**status** | **str** | Raw subscription status — \&quot;active\&quot;, \&quot;trialing\&quot;, \&quot;past_due\&quot;, \&quot;canceled\&quot; and so on — or \&quot;none\&quot; when the organization never subscribed. | 
**cancel_at_period_end** | **bool** | Whether the subscription stops at the end of the current period instead of renewing. | 
**current_period_start** | **datetime** | Start of the current billing period. Absent until the billing provider has reported a period for this subscription. | [optional] 
**current_period_end** | **datetime** | End of the current billing period. Absent under the same condition as current_period_start. | [optional] 
**plan** | [**SubscriptionPlan**](SubscriptionPlan.md) |  | 
**quota** | [**SubscriptionQuota**](SubscriptionQuota.md) |  | 
**usage** | [**SubscriptionUsage**](SubscriptionUsage.md) |  | [optional] 
**plans** | [**List[SubscriptionTier]**](SubscriptionTier.md) | Every plan this deployment offers, smallest first (Base, then Plus when it is configured), each with its price and quota. The keys are the accepted &#x60;plan_key&#x60; values for checkout and upgrade. Empty when nothing can be bought here. | 
**renew_from_balance** | **bool** | Whether each renewal is paid from deposited balance when it covers the full price (see &#x60;/billing/subscription/renew-from-balance&#x60;). | 
**balance_payment** | [**SubscriptionBalancePayment**](SubscriptionBalancePayment.md) |  | [optional] 
**first_month_percent_off** | **int** | A time-boxed discount on the first month of a NEW plan, in percent (for example 50). Present only while the offer is live and the organization would start a new plan (never subscribed, or not entitled and not owing a failed renewal); omitted otherwise. Upgrades and renewals are billed at the full price, and a UPI plan does not get it. | [optional] 
**first_month_prices** | **Dict[str, int]** | While a first-month offer is live and applies to this organization: the first month&#39;s price in US cents per plan key. A plan that is not discounted is absent. This is the amount the checkout charges, on every payment method including a deposit checkout (&#x60;method: deposit&#x60;) and paying from balance. A plan whose discount would bring the first month below the $0.50 minimum charge is sold at its regular price and is absent. Omitted whenever &#x60;first_month_percent_off&#x60; is, and when no plan is discounted. | [optional] 
**under_review** | **bool** | true while the plan is paused for review; pay-as-you-go keeps working; allowance is credited for the time under review. Plan-covered requests are billed as pay-as-you-go meanwhile, and one the wallet cannot pay fails with 403 &#x60;plan_under_review&#x60;. Always false for an organization that is not entitled. | [optional] 
**last_refusal** | [**SubscriptionRefusal**](SubscriptionRefusal.md) |  | [optional] 

## Example

```python
from deeprelay_sdk.models.subscription import Subscription

# TODO update the JSON string below
json = "{}"
# create an instance of Subscription from a JSON string
subscription_instance = Subscription.from_json(json)
# print the JSON string representation of the object
print(Subscription.to_json())

# convert the object into a dict
subscription_dict = subscription_instance.to_dict()
# create an instance of Subscription from a dict
subscription_from_dict = Subscription.from_dict(subscription_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


