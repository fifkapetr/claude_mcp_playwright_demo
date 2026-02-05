# claude_mcp_playwright_demo

## Overview

This repository demonstrates how to use **Claude Code with MCP Playwright** to automate manual testing of frontend applications. It contains test cases, instructions, and bug reports generated through Claude's automated testing capabilities.

## Purpose

Share results and instructions for executing manual tests using Claude Code with Playwright integration. This demo showcases how Claude can act as an automated software tester, execute test cases, and report bugs found during testing.

## Claude Testing Prompt

```
You are a software tester testing frontend applications. Your goal is to
execute the test case described in a file <pmtool_login_tc.md> and report bugs.
```

## Preconditions

Before running the tests, ensure you have the following setup:

1. **Claude Code** - Access to Claude Code environment
2. **Playwright MCP Installed** - Install the Playwright MCP extension in Claude Code:
   ```bash
   claude mcp add playwright npx @playwright/mcp@latest
   ```

## Repository Contents

- **pmtool_login_tc.md** - Test case specifications for login functionality
- **bug_report_pmtool_login_tc001_20260205.md** - Sample bug report generated from test execution
- **bugs/** - Directory containing detailed bug reports and screenshots
