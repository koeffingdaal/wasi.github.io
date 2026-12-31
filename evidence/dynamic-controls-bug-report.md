# Bug Report - Dynamic Controls

**BUG-003 - Text field enables too late under slow network**
Severity: Medium | Priority: P2 | Status: Open

**Environment:** Playwright/Selenium, demo page, delayed network

**Steps:** Select Enable; immediately assert that the text field is editable.

**Actual:** Assertion can run before the loading state completes.

**Expected:** Test waits for the enabled state or a timeout clearly identifies the failure.
