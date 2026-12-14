# Project
- webs/todo-app.html is a to-do list page. The user serves it with `npx serve webs` at http://localhost:3000/todo-app.html. Never start a server yourself and never open file:// URLs.
# MCPs
- GitHub MCP: configured globally; use it to read, create and close the issues of this repository. The token is read from ~/.secrets/github_token. Never write the token in any file.
- Playwright MCP: available to inspect, debug and interact with the page in a real browser.
- computer-use MCP: desktop control, only for the apps listed in COMPUTER_USE_ALLOWED_APPS. Disable it ("disabled": true) when not in use.
# Fixing an issue
1. Reproduce the bug with the Playwright MCP before touching the code.
2. Fix only that bug.
3. Reload the page and repeat the same test with Playwright.
4. Commit with a message in English ending in "Fixes #N", where N is the issue number, and push.