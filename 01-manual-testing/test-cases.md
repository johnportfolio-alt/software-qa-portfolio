
# Test Cases – Sauce Demo E-commerce Website

## Test Environment
- Application: Sauce Demo
- Testing type: Manual functional testing
- Testing approach: Exploratory testing

## Test Execution Results

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC001 | Log in with demo credentials | User accesses the product page | Login successful | PASS |
| TC002 | Add Sauce Labs Backpack to cart | Product is added | Product added successfully | PASS |
| TC003 | Add Sauce Labs Bike Light to cart | Product is added | Product added successfully | PASS |
| TC004 | Add Sauce Labs Bolt T-Shirt to cart | Product is added | Button did not respond during initial testing | FAIL |
| TC005 | Add Sauce Labs Fleece Jacket to cart | Product is added | Button did not respond during initial testing | FAIL |
| TC006 | Add Test.allTheThings() T-Shirt (Red) to cart | Product is added | Button did not respond during initial testing | FAIL |

## Observations

- Login functionality worked successfully.
- Some products were added to the shopping cart successfully.
- Three products showed unexpected Add to Cart behaviour during the initial testing session.
- The behaviour was observed repeatedly during that session.

## Conclusion

Initial testing identified inconsistent behaviour in the Add to Cart functionality.

Further investigation and retesting would be required to determine the cause and whether the behaviour is reproducible.
