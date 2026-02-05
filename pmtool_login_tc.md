**Description**: Validate login page content for PMTool application.
**TestCase Name:**: pmtool_login_tc001
**URL**: https://tredgate.com/pmtool/

## Steps:

1. Navigate to URL
2. Check visible elements if there are visible and have correct content

## Expected Results:

1. PMTool app is opened
2. Elements are visible with correct content

## Page Content:

- Logo; image
- Header, text: `Tredgate Pmtool`
- Username, input, placeholder: `Username`
- Password, input, placeholder: `Password`
- Remember me, checkbox, label: `Remember Me`
- Register, button, text: `Sign Up`
- Login, button, text: `LOG IN`
- Password forgotten, anchor, text: `Password forgotten?`

## Instructions:

1. Check all elements in a page.
2. Report a bug if:
   a. Element is missing
   b. Content is not correct
   c. Extra elements not mentioned in Page Content
3. Bug report structure
   a. Create a new file with name: `bugs/bug_report_<TestCase Name>_<timestamp>.md`
   b. Bugs stored in MD table
   c. Columns: title (short), description, timestamp, severity (low, medium, high), screenshot (path to screenshot)
   d. Create a screenshot of the page in the bugs/screenshots/ folder with name: `screenshot_<TestCase Name>_<timestamp>.png`
4. Use Playwright MCP to work with a browser.
