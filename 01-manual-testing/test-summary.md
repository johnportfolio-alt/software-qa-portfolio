# Test Summary – Sauce Demo E-commerce Website

## 1. Project Overview

This project involved manual functional and exploratory testing of the Sauce Demo e-commerce application.

The objective was to evaluate essential shopping functionality, identify unexpected behaviour and document findings.

## 2. Testing Scope

The following areas were tested:

- User login
- Product browsing
- Product selection
- Add to Cart functionality
- Shopping cart behaviour

## 3. Test Execution Results

| Test ID | Test Scenario | Result |
|---|---|---|
| TC001 | User login | PASS |
| TC002 | Add Backpack to cart | PASS |
| TC003 | Add Bike Light to cart | PASS |
| TC004 | Add Bolt T-Shirt to cart | FAIL |
| TC005 | Add Fleece Jacket to cart | FAIL |
| TC006 | Add Red T-Shirt to cart | FAIL |

**Total test cases:** 6  
**Passed:** 3  
**Failed:** 3  
**Pass rate:** 50%

## 4. Key Findings

Testing identified inconsistent behaviour in the Add to Cart functionality.

Three products showed unexpected behaviour:
- Sauce Labs Bolt T-Shirt
- Sauce Labs Fleece Jacket
- Test.allTheThings() T-Shirt (Red)

The Add to Cart button did not respond for these products during repeated attempts.

Other products, including the Sauce Labs Backpack and Sauce Labs Bike Light, were added successfully.

## 5. Defect Summary

One defect report was documented covering the affected products.

**Defect ID:** BUG-001  
**Title:** Add to Cart button does not respond for selected products.  
**Status:** Reproducible during testing.

## 6. Conclusion

The testing exercise demonstrated the importance of checking individual product functionality rather than assuming that a feature works consistently across an application.

Further investigation is required to establish the underlying cause of the observed behaviour.

## 7. Skills Demonstrated

- Manual functional testing
- Exploratory testing
- Test case execution
- Defect identification
- Bug documentation
- Test result analysis
