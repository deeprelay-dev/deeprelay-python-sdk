# PendingDeposit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount_cents** | **int** |  | 
**usable_at** | **datetime** | When this deposit can pay for a plan. | 

## Example

```python
from deeprelay_sdk.models.pending_deposit import PendingDeposit

# TODO update the JSON string below
json = "{}"
# create an instance of PendingDeposit from a JSON string
pending_deposit_instance = PendingDeposit.from_json(json)
# print the JSON string representation of the object
print(PendingDeposit.to_json())

# convert the object into a dict
pending_deposit_dict = pending_deposit_instance.to_dict()
# create an instance of PendingDeposit from a dict
pending_deposit_from_dict = PendingDeposit.from_dict(pending_deposit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


