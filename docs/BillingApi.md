# deeprelay_sdk.BillingApi

All URIs are relative to *https://api.deeprelay.ai/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_crypto_deposit**](BillingApi.md#create_crypto_deposit) | **POST** /billing/deposits/crypto | Create a stablecoin deposit
[**create_subscription_checkout**](BillingApi.md#create_subscription_checkout) | **POST** /billing/subscription/checkout | Start a subscription checkout session
[**create_subscription_portal**](BillingApi.md#create_subscription_portal) | **POST** /billing/subscription/portal | Open the billing portal to cancel or manage the subscription
[**delete_spending_limit**](BillingApi.md#delete_spending_limit) | **DELETE** /billing/spending-limit | Clear the org spending limit
[**get_balance**](BillingApi.md#get_balance) | **GET** /billing/balance | Get the org credit balance
[**get_deposit**](BillingApi.md#get_deposit) | **GET** /billing/deposits/{id} | Get one stablecoin deposit
[**get_referral**](BillingApi.md#get_referral) | **GET** /referrals | Get the org referral code, invite link, terms and stats
[**get_spending_limit**](BillingApi.md#get_spending_limit) | **GET** /billing/spending-limit | Get the org spending limit
[**get_subscription**](BillingApi.md#get_subscription) | **GET** /billing/subscription | Get the org subscription status and quota usage
[**list_deposits**](BillingApi.md#list_deposits) | **GET** /billing/deposits | List stablecoin deposits
[**pay_plan_from_balance**](BillingApi.md#pay_plan_from_balance) | **POST** /billing/subscription/pay-from-balance | Pay for a plan from deposited balance
[**set_renew_from_balance**](BillingApi.md#set_renew_from_balance) | **PUT** /billing/subscription/renew-from-balance | Choose whether the plan renews from balance
[**update_spending_limit**](BillingApi.md#update_spending_limit) | **PUT** /billing/spending-limit | Set the org spending limit
[**upgrade_subscription**](BillingApi.md#upgrade_subscription) | **POST** /billing/subscription/upgrade | Upgrade the subscription to a bigger plan


# **create_crypto_deposit**
> CryptoDeposit create_crypto_deposit(create_crypto_deposit_request)

Create a stablecoin deposit

Creates a deposit intent and returns the payment address and the exact token amount to send. Requires the `billing:write` scope; any member of the organization may add funds. Send the exact `pay_amount` of `asset` on `chain` and no other network — funds sent on a different network are not detected automatically. Returns 404 when stablecoin deposits are not enabled for this deployment.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.create_crypto_deposit_request import CreateCryptoDepositRequest
from deeprelay_sdk.models.crypto_deposit import CryptoDeposit
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    create_crypto_deposit_request = deeprelay_sdk.CreateCryptoDepositRequest() # CreateCryptoDepositRequest | 

    try:
        # Create a stablecoin deposit
        api_response = api_instance.create_crypto_deposit(create_crypto_deposit_request)
        print("The response of BillingApi->create_crypto_deposit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->create_crypto_deposit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_crypto_deposit_request** | [**CreateCryptoDepositRequest**](CreateCryptoDepositRequest.md)|  | 

### Return type

[**CryptoDeposit**](CryptoDeposit.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**400** | &#x60;validation-error&#x60; — &#x60;amount_cents&#x60; is below the configured minimum. &#x60;unsupported-chain-asset&#x60; — the chain/asset pair is not available. &#x60;amount-below-minimum&#x60;: the amount is below the network&#39;s current minimum, which moves with network fees; &#x60;detail&#x60; quotes it when known. Raise the amount or choose another chain. &#x60;invalid-request&#x60; — malformed JSON body.  |  -  |
**403** | &#x60;org-frozen&#x60; — the organization cannot add funds; contact support. |  -  |
**404** | Error response (RFC 7807) |  -  |
**429** | &#x60;too-many-open-deposits&#x60;: the organization already holds 10 unpaid, unexpired deposits. No &#x60;Retry-After&#x60;: retrying does not help until one is paid or expires. Requests over the general rate limit also answer 429, with &#x60;Retry-After&#x60;. |  -  |
**503** | &#x60;payment-source-unavailable&#x60; — deposits are temporarily unavailable; retry shortly. |  -  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_subscription_checkout**
> SubscriptionCheckoutSession create_subscription_checkout(subscription_checkout_request=subscription_checkout_request)

Start a subscription checkout session

Opens a hosted checkout session for a subscription plan and returns its URL. Requires the `billing:write` scope AND organization-admin privileges — subscribing spends organization money.

This endpoint does NOT subscribe anyone. Checkout is a hosted page that needs a browser and a card, so the caller's job is to put the returned URL in front of a human. The subscription becomes active when payment completes, which is not synchronous with this call: poll `/billing/subscription` to confirm.

`success_url` and `cancel_url` are optional and fall back to the deployment's configured redirects, which is what lets a command-line client start a purchase without having any URLs of its own. An empty request body is valid and means "use every default". When sent, they must be on the deployment's dashboard origin, else 422 `validation_failed`.

`plan_key` names the plan to buy: `flat` (Base, the default when the field is omitted) or `plus`. It pins the plan the client DISPLAYED — an unknown key, or a plan this deployment does not offer, is a 400 rather than a silent purchase of a different tier. The `plans` array on `/billing/subscription` lists the accepted keys.

One subscription per organization: a second checkout while an entitling subscription exists is a 409. To move an existing subscription to a bigger plan use `/billing/subscription/upgrade`.

No new plan while one is unpaid: when the organization's plan had a renewal fail (`past_due` or `unpaid`, confirmed against the payment provider), every method (`card`, `upi`, `deposit`) answers 409 `renewal_due` with the detail "Your plan's last payment failed. Fix payment to keep it, or cancel it first." While a first payment for a plan is still processing (a UPI debit not yet settled), every method answers 409 `payment_processing` with the detail "A payment for your plan is still processing. Wait for it to finish before starting another plan." A first payment that was declined or abandoned never blocks a retry. No checkout session is created when either applies.

One plan per person (https://deeprelay.ai/terms#plans): a checkout that starts a NEW plan must send `"one_plan_confirmed": true`, the buyer's confirmation that this is their only deeprelay plan, else 400 `one_plan_confirmation_required` before anything is charged. A currency switch and the renewal of a plan billed through the previous payment account do not need it.

`method` picks how the plan is paid: `card` (dollars, card or Link; the default) or `upi` (rupees, UPI AutoPay, India). On an organization that already subscribes, an explicit `method` in the other currency is a switch, not a second subscription: the link saves the new card or UPI AutoPay mandate (nothing is charged), and once that completes the same plan is moved to the new currency, first charged on the current renewal date (that month is already paid). The answer then carries `switch_to` and `first_charge_at`. A switch is refused (409) within two days of renewal, while the plan is set to cancel, while an upgrade waits on its UPI payment, and in the currency the plan already uses. While new payments are paused on the organization (three declined card payments within an hour, or several different cards declined), a new checkout (a switch included) is refused with 429 `checkout_paused`, a Retry-After and the detail "Too many failed payment attempts. Please try again later or contact support."; renewing a plan billed through the previous payment account is never refused.

Card check before a first plan (not enabled yet): when the deployment turns on its card check, a new card plan's `checkout_url` may be a card-confirmation page (nothing is charged there) instead of the plan's payment page. The plan is then started and charged by the server once that page completes, so poll `/billing/subscription` as usual. A card refused at that step is not charged and appears as `last_refusal` with nothing charged. UPI checkouts and currency switches are unaffected. The request and response shapes do not change.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.subscription_checkout_request import SubscriptionCheckoutRequest
from deeprelay_sdk.models.subscription_checkout_session import SubscriptionCheckoutSession
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    subscription_checkout_request = deeprelay_sdk.SubscriptionCheckoutRequest() # SubscriptionCheckoutRequest |  (optional)

    try:
        # Start a subscription checkout session
        api_response = api_instance.create_subscription_checkout(subscription_checkout_request=subscription_checkout_request)
        print("The response of BillingApi->create_subscription_checkout:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->create_subscription_checkout: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_checkout_request** | [**SubscriptionCheckoutRequest**](SubscriptionCheckoutRequest.md)|  | [optional] 

### Return type

[**SubscriptionCheckoutSession**](SubscriptionCheckoutSession.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | &#x60;one_plan_confirmation_required&#x60; — a new plan was requested without &#x60;\&quot;one_plan_confirmed\&quot;: true&#x60;; &#x60;email_not_permanent&#x60; — a new plan for a payer whose email is disposable (deposits and pay-as-you-go are unaffected); &#x60;unknown_plan&#x60; — an unknown &#x60;plan_key&#x60;, or a plan this deployment does not offer |  -  |
**403** | Not an organization admin; &#x60;identity_refused&#x60; — this account can&#39;t start a plan (pay-as-you-go still works; nothing was charged) |  -  |
**409** | The organization already has an active subscription; &#x60;renewal_due&#x60;: the organization&#39;s plan had a renewal fail (past_due or unpaid). Fix the payment or cancel the plan before starting a new one. No checkout session is created; &#x60;payment_processing&#x60;: a first payment for a plan is still processing; wait for it to finish. No checkout session is created; &#x60;offer_unavailable&#x60; — a first-month sale price applies but can&#39;t be applied right now (&#x60;method: deposit&#x60;). No checkout session is created and nothing was charged; the detail says to contact support; &#x60;plan_identity_in_use&#x60; — one plan per person: the card, payer email or login already backs a plan on another deeprelay account. Nothing was charged; the detail says what to do (use or cancel the plan on that account). If the card is refused only once it is entered on the payment page, the charge is refunded and the purchase appears as &#x60;last_refusal&#x60; on &#x60;/billing/subscription&#x60;. |  -  |
**503** | Subscription billing is not configured on this deployment |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_subscription_portal**
> SubscriptionPortalSession create_subscription_portal(subscription_portal_request=subscription_portal_request)

Open the billing portal to cancel or manage the subscription

Returns a URL for the hosted billing portal: where a customer cancels the subscription, resumes one they cancelled, changes payment method, or downloads invoices. Requires the `billing:write` scope AND organization-admin privileges.

Cancellation lives here rather than on its own endpoint because it is one surface with the rest of the billing lifecycle. The common reason a subscription is about to lapse is a declined card, and the fix for that is a new card, not a cancellation — sending a customer somewhere that can only cancel would lose renewals.

Cancelling in the portal ends the subscription at the close of the current period; coverage continues until then and `/billing/subscription` reports `cancel_at_period_end: true`.

An organization that has never paid for anything gets 404: there is no billing account to manage, and this endpoint deliberately does not create one as a side effect of looking.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.subscription_portal_request import SubscriptionPortalRequest
from deeprelay_sdk.models.subscription_portal_session import SubscriptionPortalSession
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    subscription_portal_request = deeprelay_sdk.SubscriptionPortalRequest() # SubscriptionPortalRequest |  (optional)

    try:
        # Open the billing portal to cancel or manage the subscription
        api_response = api_instance.create_subscription_portal(subscription_portal_request=subscription_portal_request)
        print("The response of BillingApi->create_subscription_portal:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->create_subscription_portal: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_portal_request** | [**SubscriptionPortalRequest**](SubscriptionPortalRequest.md)|  | [optional] 

### Return type

[**SubscriptionPortalSession**](SubscriptionPortalSession.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Not an organization admin |  -  |
**404** | The organization has no billing account yet |  -  |
**503** | Subscription billing is not configured on this deployment |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_spending_limit**
> delete_spending_limit()

Clear the org spending limit

Removes the organization's monthly spending limit and daily spend cap entirely. Requires the `billing:write` scope AND org-admin privileges (a non-admin member gets 403). Returns 404 when no limit is configured. This is the only way to remove a limit through the API, because `PUT` floors `monthly_limit_dollars` at 1.00 and so cannot express "no limit".


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)

    try:
        # Clear the org spending limit
        api_instance.delete_spending_limit()
    except Exception as e:
        print("Exception when calling BillingApi->delete_spending_limit: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**403** | Error response (RFC 7807) |  -  |
**404** | Error response (RFC 7807) |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance**
> Balance get_balance()

Get the org credit balance

Returns the organization's credit balance, its auto-pay configuration, and the live burn rate. Requires the `billing:read` scope. The organization is taken from the authenticated API key, never from a parameter.

Divide `balance_cents` by `burn_cents_per_hour` for the remaining runway in hours. The quotient is undefined in three cases a caller must keep apart: `burn_cents_per_hour` is 0 (nothing running, so the balance funds unbounded idle time), it is `null` (the burn rate could not be determined — NOT the same as idle), or the balance is already at or below zero.

This is the balance itself — for spend against a configured cap see `/billing/spending-limit`, and for past consumption see `/usage`.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.balance import Balance
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)

    try:
        # Get the org credit balance
        api_response = api_instance.get_balance()
        print("The response of BillingApi->get_balance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->get_balance: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Balance**](Balance.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_deposit**
> CryptoDeposit get_deposit(id)

Get one stablecoin deposit

Returns a single deposit belonging to the caller's organization. Requires the `billing:read` scope. A deposit belonging to another organization returns the same `404 deposit-not-found` as one that does not exist — deliberately, so this endpoint cannot be used to test whether a deposit id is real. Also 404 when stablecoin deposits are not enabled for this deployment.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.crypto_deposit import CryptoDeposit
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    id = 'id_example' # str | The deposit id.

    try:
        # Get one stablecoin deposit
        api_response = api_instance.get_deposit(id)
        print("The response of BillingApi->get_deposit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->get_deposit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **str**| The deposit id. | 

### Return type

[**CryptoDeposit**](CryptoDeposit.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | &#x60;deposit-not-found&#x60; — no such deposit, or it belongs to another organization. &#x60;not-found&#x60; — the feature is not enabled.  |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_referral**
> Referral get_referral()

Get the org referral code, invite link, terms and stats

Returns the organization's shareable referral code and invite link (minting the code on first read), the program terms, the referrer's stats, and — when this organization itself signed up through someone else's link — its own progress toward the referee reward. Requires the `billing:read` scope. The organization is taken from the authenticated API key, never from a parameter.

The program: share the invite link; once a friend who signed up through it has made `qualify_deposit_cents` of net real deposits (card, auto-pay or crypto, less refunds), the referrer receives `reward_cents` and the friend receives `referee_reward_cents`, both as non-withdrawable credit, after a `hold_days` chargeback hold. Both rewards are reversed if the qualifying deposit is later refunded. The deposit commission is retired and `commission_pct` is 0; when it is non-zero the referrer also earns that percent of every real deposit the friend makes. `commission_earned_cents` still reports commission earned before retirement. Program rewards never apply to the subscription. The terms ride on the wire so a client never hard-codes the amounts.

`referred` is ABSENT (not null) for an organization nobody referred — key on its presence. This is the same contract the dashboard's referral card reads.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.referral import Referral
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)

    try:
        # Get the org referral code, invite link, terms and stats
        api_response = api_instance.get_referral()
        print("The response of BillingApi->get_referral:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->get_referral: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Referral**](Referral.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_spending_limit**
> SpendingLimit get_spending_limit()

Get the org spending limit

Returns the organization's monthly spending limit and opt-in daily spend cap, with the current month and day spend. Requires the `billing:read` scope. Returns 404 when no limit is configured.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.spending_limit import SpendingLimit
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)

    try:
        # Get the org spending limit
        api_response = api_instance.get_spending_limit()
        print("The response of BillingApi->get_spending_limit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->get_spending_limit: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**SpendingLimit**](SpendingLimit.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Error response (RFC 7807) |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_subscription**
> Subscription get_subscription()

Get the org subscription status and quota usage

Returns the organization's subscription: whether it is entitled, the current billing period, the plan it is on and that plan's configured quota, and — for an entitled subscription — consumption against the limits the server enforces on every request. Requires the `billing:read` scope. The organization is taken from the authenticated API key, never from a parameter.

`plan` and `quota` describe the plan the organization IS on (the Base plan for an organization that never subscribed). `plans` lists every plan this deployment offers — Base, then Plus — each with its price and quota, so a client can render an upgrade offer without a second call.

An organization that never subscribed is NOT an error. It gets 200 with `subscribed: false`, `status: "none"` and the quota the Base plan would provide, so a client can answer "what does the plan include" without a second endpoint and without an error path.

Read `subscribed`, not `status`, to decide whether the plan applies: `status` carries the billing provider's vocabulary, and the two can disagree — an `active` subscription just past its period end still entitles for a short grace window (renewal-webhook lag), while `past_due` and `canceled` never entitle.

`usage` is present only for an entitled subscription whose meter could be read. An absent `usage` NEVER means "nothing used" — reading it as zero would report a full quota to an organization that has none left.

This is the plan's meter. For pay-as-you-go credit see `/billing/balance`, for spend against a self-set cap see `/billing/spending-limit`, and for past consumption see `/usage`.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.subscription import Subscription
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)

    try:
        # Get the org subscription status and quota usage
        api_response = api_instance.get_subscription()
        print("The response of BillingApi->get_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->get_subscription: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**Subscription**](Subscription.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_deposits**
> ListDeposits200Response list_deposits()

List stablecoin deposits

Returns the organization's stablecoin deposits, newest first, capped at 50. Requires the `billing:read` scope. The organization is taken from the authenticated API key, never from a parameter. Returns 404 when stablecoin deposits are not enabled for this deployment.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.list_deposits200_response import ListDeposits200Response
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)

    try:
        # List stablecoin deposits
        api_response = api_instance.list_deposits()
        print("The response of BillingApi->list_deposits:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->list_deposits: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**ListDeposits200Response**](ListDeposits200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Error response (RFC 7807) |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pay_plan_from_balance**
> Subscription pay_plan_from_balance(pay_from_balance_request)

Pay for a plan from deposited balance

Starts a plan, or upgrades to a bigger one, paid in full from the organization's deposited balance instead of a card. Requires the `billing:write` scope AND organization-admin privileges.

Only deposited cash can pay: card and UPI deposits once they are 24 hours old, auto-pay top-ups, and settled crypto deposits. Free credit never can — referral bonuses and commissions, promo deposit matches, credit codes, post rewards and other staff grants, downtime credits and manual adjustments. Inference spends free credit first, so cash is what remains after usage has used up free credit. Payment is all-or-nothing at the plan's US-dollar price: there is no balance-plus-card split.

With no active subscription the call starts `plan_key` and the new plan renews from balance by default (see `renew-from-balance`). With one, `plan_key` must be a bigger plan and the call is an upgrade on the same terms as `/billing/subscription/upgrade`: the full new price now and a new billing period from now. A plan set to end at the period close is resumed by the paid upgrade, as it is there; if the payment falls back to the saved payment method (502 `paid_by_card`) it stays set to end.

One plan per person (https://deeprelay.ai/terms#plans): a call that starts a NEW plan must send `"one_plan_confirmed": true`, else 400 `one_plan_confirmation_required` before the balance is touched. An upgrade, or paying a plan's unpaid renewal, does not need it.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.pay_from_balance_request import PayFromBalanceRequest
from deeprelay_sdk.models.subscription import Subscription
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    pay_from_balance_request = deeprelay_sdk.PayFromBalanceRequest() # PayFromBalanceRequest | 

    try:
        # Pay for a plan from deposited balance
        api_response = api_instance.pay_plan_from_balance(pay_from_balance_request)
        print("The response of BillingApi->pay_plan_from_balance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->pay_plan_from_balance: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pay_from_balance_request** | [**PayFromBalanceRequest**](PayFromBalanceRequest.md)|  | 

### Return type

[**Subscription**](Subscription.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK — the subscription after the payment |  -  |
**400** | &#x60;one_plan_confirmation_required&#x60; — a new plan was requested without &#x60;\&quot;one_plan_confirmed\&quot;: true&#x60;; &#x60;email_not_permanent&#x60; — a new plan for a payer whose email is disposable (deposits and pay-as-you-go are unaffected); &#x60;unknown_plan&#x60; — an unknown &#x60;plan_key&#x60;, or a plan this deployment does not offer |  -  |
**402** | &#x60;insufficient_balance&#x60; — deposited cash does not cover the plan price. Nothing was charged. A new deposit can pay for usage right away but can pay for a plan only 24 hours after it lands, and free credit never pays for a plan. When only that 24-hour rule stands in the way, the detail starts with the time (UTC) from which your deposits cover the price, and says to pay by card to start now; otherwise it says how much of the balance is free credit or a deposit still inside its wait. &#x60;balance_payment.pending_schedule&#x60; on &#x60;/billing/subscription&#x60; carries the same unlock times. |  -  |
**403** | Not an organization admin, or the account is paused (&#x60;account_frozen&#x60;); &#x60;identity_refused&#x60; — this account can&#39;t start a plan (pay-as-you-go still works) |  -  |
**409** | &#x60;plan_identity_in_use&#x60; — one plan per person: the card, payer email or login already backs a plan on another deeprelay account. For this code and &#x60;identity_refused&#x60; the detail says where the money is: nothing was charged when the refusal came before payment, the amount was returned to your deeprelay balance when it came after, or, if that return failed, that our team will return it. &#x60;not_an_upgrade&#x60; — the target is the current plan or a smaller one; &#x60;not_usd_plan&#x60; — the plan is billed in rupees through UPI; &#x60;renew_with_card&#x60; — the plan was billed through a previous payment account; &#x60;switch_in_progress&#x60;; &#x60;price_changed&#x60;; &#x60;renewal_due&#x60; — the plan&#39;s last renewal is unpaid (pay it for the same plan first); &#x60;payment_processing&#x60;: a first payment for a plan (by card or UPI) is still processing, wait for it to finish; &#x60;offer_unavailable&#x60; — the first-month sale price can no longer be applied, so no plan was started at another price and the balance was not charged (contact support, who will honour the price shown); &#x60;payment_in_progress&#x60; — another plan payment is settling, or a plan is already active; &#x60;payment_unresolved&#x60; — an earlier plan payment from balance never finished and support must resolve it (the balance was not charged again) |  -  |
**422** | plan_key is missing |  -  |
**502** | &#x60;payment_failed&#x60; — the payment could not be completed and the balance was not charged; &#x60;paid_by_card&#x60; — an upgrade could not be paid from balance, the balance was not charged and the upgrade went to the saved payment method; &#x60;payment_pending&#x60; — the balance was taken and the payment is still being confirmed with the payment provider (check the plan shortly, then contact support) |  -  |
**503** | Subscription billing is not configured on this deployment |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_renew_from_balance**
> Subscription set_renew_from_balance(renew_from_balance_request)

Choose whether the plan renews from balance

When on, each renewal is paid from deposited cash (see `pay-from-balance` for what counts) if it covers the full price; otherwise the card on file is charged and the organization's admins are emailed, or, with no card, the renewal fails and the email asks them to add funds. On by default for a plan started from balance, off for a plan started by card or UPI. US-dollar plans only. Requires the `billing:write` scope AND organization-admin privileges.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.renew_from_balance_request import RenewFromBalanceRequest
from deeprelay_sdk.models.subscription import Subscription
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    renew_from_balance_request = deeprelay_sdk.RenewFromBalanceRequest() # RenewFromBalanceRequest | 

    try:
        # Choose whether the plan renews from balance
        api_response = api_instance.set_renew_from_balance(renew_from_balance_request)
        print("The response of BillingApi->set_renew_from_balance:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->set_renew_from_balance: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **renew_from_balance_request** | [**RenewFromBalanceRequest**](RenewFromBalanceRequest.md)|  | 

### Return type

[**Subscription**](Subscription.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK — the subscription with the new setting |  -  |
**403** | Not an organization admin |  -  |
**409** | &#x60;not_subscribed&#x60; — no active subscription; &#x60;not_usd_plan&#x60; — the plan is billed in rupees; &#x60;renew_with_card&#x60; — the plan was billed through a previous payment account |  -  |
**422** | enabled is missing |  -  |
**503** | Subscription billing is not configured on this deployment |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_spending_limit**
> SpendingLimit update_spending_limit(update_spending_limit_request)

Set the org spending limit

Sets the monthly spending limit and optionally sets or clears the opt-in daily spend cap. Requires the `billing:write` scope AND org-admin privileges (a non-admin member gets 403). `daily_limit_dollars` uses pointer semantics: omit to leave the cap unchanged, 0 to clear it, a positive value to set it.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.spending_limit import SpendingLimit
from deeprelay_sdk.models.update_spending_limit_request import UpdateSpendingLimitRequest
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    update_spending_limit_request = deeprelay_sdk.UpdateSpendingLimitRequest() # UpdateSpendingLimitRequest | 

    try:
        # Set the org spending limit
        api_response = api_instance.update_spending_limit(update_spending_limit_request)
        print("The response of BillingApi->update_spending_limit:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->update_spending_limit: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_spending_limit_request** | [**UpdateSpendingLimitRequest**](UpdateSpendingLimitRequest.md)|  | 

### Return type

[**SpendingLimit**](SpendingLimit.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Error response (RFC 7807) |  -  |
**422** | Error response (RFC 7807) |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upgrade_subscription**
> Subscription upgrade_subscription(subscription_upgrade_request)

Upgrade the subscription to a bigger plan

Moves the organization's EXISTING subscription onto a bigger plan. Requires the `billing:write` scope AND organization-admin privileges — an upgrade charges the organization's card on file.

Unlike checkout, no hosted page is involved: the subscription's price is swapped, the new plan's FULL price is charged immediately (whenever in the cycle the upgrade happens), and a new billing period starts now. There is no credit for the unused remainder of the old plan's period, and the usage meters start from zero on the new plan because every quota window is summed over the current period. The response is the post-upgrade subscription, in the same shape as `/billing/subscription`.

`plan_key` is required and names the target plan (`plus`). The target must be bigger than the plan the organization is on: upgrading to the current plan or to a smaller one is a 409 `not_an_upgrade` — downgrades go through the billing portal. An organization with no entitling subscription gets 409 `not_subscribed` and should use checkout instead. A subscription set to end at the period close can be upgraded. An upgrade that is paid at once resumes it: it renews monthly from the upgrade date and can be cancelled again at any time. An upgrade that waits (`pending_upgrade` in the response: a bank confirmation or a UPI payment) does not resume it, then or when the payment later completes. Whenever the response, or the subscription after a waiting upgrade has applied, still shows `cancel_at_period_end: true`, call `/billing/subscription/resume` to keep the plan renewing.

A plan with no saved payment method (one paid by deposit or from balance) has nothing for this call to charge: it is a 409 `payment_method_required` and NOTHING changes. Pay for the upgrade with `/billing/subscription/pay-from-balance`, or add a payment method for the plan first.

If the charge cannot be collected (card declined) the call is a 402 `payment_failed` and NOTHING changes — the organization stays on its current plan. Fix the card in the billing portal and retry.


### Example

* Bearer (deeprelay_live_<24-base62>) Authentication (bearerAuth):

```python
import deeprelay_sdk
from deeprelay_sdk.models.subscription import Subscription
from deeprelay_sdk.models.subscription_upgrade_request import SubscriptionUpgradeRequest
from deeprelay_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.deeprelay.ai/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = deeprelay_sdk.Configuration(
    host = "https://api.deeprelay.ai/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (deeprelay_live_<24-base62>): bearerAuth
configuration = deeprelay_sdk.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with deeprelay_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = deeprelay_sdk.BillingApi(api_client)
    subscription_upgrade_request = deeprelay_sdk.SubscriptionUpgradeRequest() # SubscriptionUpgradeRequest | 

    try:
        # Upgrade the subscription to a bigger plan
        api_response = api_instance.upgrade_subscription(subscription_upgrade_request)
        print("The response of BillingApi->upgrade_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BillingApi->upgrade_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_upgrade_request** | [**SubscriptionUpgradeRequest**](SubscriptionUpgradeRequest.md)|  | 

### Return type

[**Subscription**](Subscription.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK — the subscription after the upgrade |  -  |
**400** | Unknown plan_key, or a plan this deployment does not offer |  -  |
**402** | Payment for the new plan failed; the current plan is unchanged |  -  |
**403** | Not an organization admin |  -  |
**409** | &#x60;not_subscribed&#x60; — no active subscription to upgrade (use checkout); &#x60;not_an_upgrade&#x60; — the target is the current plan or a smaller one; &#x60;payment_method_required&#x60; — the plan has no saved payment method to charge (pay from balance, or add a payment method first); nothing changed |  -  |
**422** | plan_key is missing |  -  |
**503** | Subscription billing is not configured on this deployment |  -  |
**429** | Rate limit exceeded (RFC 7807). Retry-After header indicates seconds to wait. |  * Retry-After - Seconds the client should wait before retrying. <br>  |
**0** | Error response (RFC 7807) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

