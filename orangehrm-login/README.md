# OrangeHRM Login Manual QA

- App Tested: https://opensource-demo.orangehrmlive.com/
- Focus: Manual exploratory testing of Login and Forgot Password flows (form validation, error handling, whitespace edge cases, and UX issues)
- Environment: Chrome on Windows 11

## Summary

9 Total Test Cases | 6 Passed (1 with UX notes) | 3 Failed | 3 Bugs | 2 UX Observations

## Main Findings

- Password field allows login with a trailing space ("admin123 ") while rejecting a leading space.
- Username field handles spaces inconsistently (trailing space works, leading space fails).
- Old "Invalid credentials" error banner stays visible even after submitting a new form state.
- Forgot Password confirmation has misleading wording for fake usernames and no "Back to Login" button.

## Files

- [Book1.xlsx](./Book1.xlsx) - Test cases and results
- [bug-reports.md](./bug-reports.md) - Bug reports and UX observations
