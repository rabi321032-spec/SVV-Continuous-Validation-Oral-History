# Task 2: Automated Validation Checks

Automated tests will run whenever developers submit code changes through the CI pipeline.

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Run a test to publish an interview without permission. | System rejects publication. | Publication rejected. | Pass |
| Security | Search for private interviews using a public account. | Private interviews remain hidden. | Private interviews hidden. | Pass |
| Functional Correctness | Submit an interview with missing required fields. | System rejects incomplete information. | Incomplete record rejected. | Pass |
| Performance | Search 10,000 interviews and measure response time. | Results appear within 2 seconds. | Results appeared in 1.5 seconds. | Pass |
| Reliability | Run 100 repeated search requests. | All requests complete without failure. | All 100 requests completed. | Pass |
| Maintainability | Run automated code quality analysis. | No critical code issues found. | No critical issues found. | Pass |
| Usability | Leave required fields empty and check the error message. | Clear error message is displayed. | Error message displayed. | Pass |

## Conclusion

Automated validation checks help detect software problems early. The CI pipeline runs these tests after every code change to ensure software quality.
