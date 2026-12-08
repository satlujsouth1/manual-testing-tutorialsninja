# Test Plan – TutorialsNinja Demo Store

## Project overview

| Item | Detail |
| --- | --- |
| Application under test | [TutorialsNinja Demo Store](https://tutorialsninja.com/demo/) |
| Type | Web e-commerce (OpenCart) |
| Objective | Verify that a customer can register, log in, search, add products to cart and check out without defects |
| In scope | Register, Login, Search, Product details and Cart, Checkout (guest and registered) |
| Out of scope | Real payments, admin panel, performance and security testing, automation |
| Tools | Chrome, Firefox, Edge; Excel or Google Sheets for test cases; JIRA (free plan) for bugs; Snipping Tool for screenshots |
| Duration | 5 working days |
| Role | Manual tester (solo) |

## Approach

Testing is black-box and requirement-based, run in one cycle of execution plus one retest cycle after fixes.

- **Test types:** smoke, functional, UI, negative, boundary value, cross-browser, regression (retest after fix)
- **Test design techniques:** equivalence partitioning, boundary value analysis, error guessing
- **Environment:** Windows 11; Chrome, Firefox and Edge (latest); desktop 1366x768 plus mobile view via Chrome DevTools
- **Test data:** fresh email per registration (e.g. qa.test+01@gmail.com), product names such as MacBook, iPhone, Canon EOS 5D

## Entry criteria

- Site is reachable and the smoke test passes
- Test cases are written and reviewed

## Exit criteria

- 100% of planned test cases executed
- No open Critical or High bugs; Medium and Low bugs documented
- Test summary report shared

## Risks

| Risk | Mitigation |
| --- | --- |
| Demo site is shared and data can be reset by others | Create fresh test data at the start of each session |
| Site is down or slow | Retry later; log downtime in the summary |
| No real requirement document | Derive expected results from standard e-commerce behaviour and on-screen messages; note assumptions |
