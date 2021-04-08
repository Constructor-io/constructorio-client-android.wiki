## 

First setup Charles

## SDK Configuration:

Little not on 
Check an input focus event (`https://ac.cnstrc.com/behavior?...&action=focus`)

| Expectation | URL Parameters | Required |
|-|-|-|
| We should see the expected hostname  | defaults to `ac.cnstrc.com`| yes |
| We should see the expected API key | `key` in query string | yes |
| We should see segments to target search redirects | `us` in query string | highly suggested 
| We should see test name and test cells | `ef-testname=testcell` in query string | if A/B testing |

## User States and Personalization

Check an input focus event (`https://ac.cnstrc.com/behavior?...&action=focus`)

| Expectation | Details | Requirement  |
|-|-|-|
| We should see a user identifier for personalization when logged in | `ui` in query string | should be present |
| We should not see a user identifier for personalization when logged out | `ui` in query string | should be missing |

# Validate Input Focus

> * We should see a focus event whenever focusing in the search bar (`https://ac.cnstrc.com/behavior?...&action=focus`)
> * We should see a focus event containing the text within the search bar (`term` query string parameter)

# Validate Selecting an Suggestion

> * We should see the autocomplete select event fire
> * We should see the search submit event fire

# Validate Submitting a Search

> * We should not see the autocomplete select event fire (`https://ac.cnstrc.com/autocomplete/[term]/search`)
> * We should see the search submit event fire

# Validate Viewing a Search Result

> * We should see the search result loaded event fire (`https://ac.cnstrc.com/behavior?...&action=search-results`)
> * We should see term and result count in query params

# Validate Search Result Clicked

> * We should see the search result click event fire (`https://ac.cnstrc.com/autocomplete/[term]/click_through`)
> * We should see customer id and name in query params

# Validate Browse Result Loaded

> * We should see the browse result loaded event fire (`https://ac.cnstrc.com/v2/behavioral_action/browse_result_load`)
> * We should see customer id and name in query params

# Validate Browse Result Clicked

> * We should see the browse result click event fire (`https://ac.cnstrc.com/v2/behavioral_action/browse_result_click`)
> * We should see customer id and name in query params

# Validate Add to Cart

> * We should see the conversion event fire (`https://ac.cnstrc.com/autocomplete/[term]/click_through`)
> * We should see customer id and name in query params

# Validate Purchase

> * We should see the purchase event fire (`https://ac.cnstrc.com/v2/behavioral_action/purchase`)
> * We should see customer id and name in query params