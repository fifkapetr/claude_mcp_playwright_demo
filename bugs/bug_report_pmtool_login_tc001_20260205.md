# Bug Report: pmtool_login_tc001

**Test Case**: pmtool_login_tc001
**URL**: https://tredgate.com/pmtool/
**Date**: 2026-02-05

## Summary

Validation of login page content revealed 4 bugs: incorrect header text, missing Sign Up button, incorrect Login button text, and extra footer content.

## Bugs

| Title | Description | Timestamp | Severity | Screenshot |
|-------|-------------|-----------|----------|------------|
| Incorrect header text | Expected header text: "Tredgate Pmtool". Actual header text: "Login". The main page header does not match the expected branding. | 2026-02-05T00:00:00Z | Medium | [screenshot](screenshots/screenshot_pmtool_login_tc001_20260205.png) |
| Missing Sign Up button | Expected a "Sign Up" button to be present on the login page. The button is completely missing from the page. Users cannot register from the login page. | 2026-02-05T00:00:00Z | High | [screenshot](screenshots/screenshot_pmtool_login_tc001_20260205.png) |
| Incorrect Login button text | Expected button text: "LOG IN" (uppercase). Actual button text: "Login" (title case). The button text casing does not match specifications. | 2026-02-05T00:00:00Z | Low | [screenshot](screenshots/screenshot_pmtool_login_tc001_20260205.png) |
| Extra footer content | Found unexpected "Powered by Rukovoditel" text and link in the footer. This element is not specified in the expected Page Content. | 2026-02-05T00:00:00Z | Low | [screenshot](screenshots/screenshot_pmtool_login_tc001_20260205.png) |

## Elements Verified (Passed)

- Logo image: Present
- Username input with placeholder "Username": Present
- Password input with placeholder "Password": Present
- Remember Me checkbox with label: Present
- Password forgotten link with text "Password forgotten?": Present
