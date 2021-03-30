## SDK Configuration:

Check an input focus event (`https://ac.cnstrc.com/behavior?...&action=focus`)

| Expectation | Details | Required |
|-|-|-|
| We should see the expected hostname  | defaults to `ac.cnstrc.com`| yes |
| We should see the expected API key for the given environment | `key` query string parameter | yes |
| We should see user segments to target search redirect behaviors | `us` query string parameter | highly suggested 
| We should see test name and test cells | `ef-testname=testcell` query string parameter | if running an A/B test |

## Logged in Personalization

Check an input focus event (`https://ac.cnstrc.com/behavior?...&action=focus`)

| Expectation | Details | Requirement##  |
|-|-|-|
| We should see a user identifier for personalization when logged in | `ui` query string parameter | should be present |
| We should not see a user identifier for personalization when logged out | `ui` query string parameter | should be missing |

### Validate Input Focus

> * We should see a focus event whenever focusing in the search bar 
> * We should see a focus event containing the text within the search bar (`term` query string parameter)

# Validate Selecting an Suggestion

> * We should see the autocomplete select event fire
> * We should see the search submit event fire

# Validate Submitting a Search

> * We should not see the autocomplete select event fire
> * We should see the search submit event fire

# Validate Viewing a Search Result

> * We should see the search result loaded event fire

# Validate Search Result Clicked

# Validate Browse Result Loaded

# Validate Browse Result Clicked

# Validate Add to Cart

# Validate Purchase