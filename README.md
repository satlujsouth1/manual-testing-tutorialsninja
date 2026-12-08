# Manual Testing Mini Project – TutorialsNinja E-commerce Demo

Manual functional testing of the core customer flows of the [TutorialsNinja Demo Store](https://tutorialsninja.com/demo/), an OpenCart-based practice e-commerce site.

**Author:** Shailender Kumar · Manual QA Tester · [Shailenderkumar88@gmail.com](mailto:Shailenderkumar88@gmail.com)

## Objective

Verify that a customer can register, log in, search, add products to the cart and check out without defects.

## Scope

| In scope | Out of scope |
| --- | --- |
| Register, Login, Search, Product details and Cart, Checkout (guest and registered) | Real payments, admin panel, performance and security testing, automation |

## Repository structure

```
manual-testing-tutorialsninja/
├── README.md                         Project overview (this file)
├── docs/
│   └── test-plan.md                  Approach, test types, environment, entry/exit criteria, risks
├── test-cases/
│   ├── test-scenarios.csv            25 test scenarios across 5 modules
│   └── test-cases.csv                Detailed test cases with steps, data, expected result, status
├── bug-reports/
│   └── bug-report-template.md        Bug fields, severity guide, and logged bugs
├── reports/
│   ├── test-summary-report.md        Execution metrics and go / no-go recommendation
│   └── rtm.csv                       Requirement traceability matrix
└── screenshots/                      Evidence for logged bugs
```

## Techniques used

- Equivalence partitioning
- Boundary value analysis (registration field lengths, cart quantity)
- Error guessing and negative testing
- Cross-browser testing (Chrome, Firefox, Edge, mobile view)

## Tools

Chrome, Firefox, Edge · Excel / Google Sheets · JIRA (free plan) · Snipping Tool

## Results

See [reports/test-summary-report.md](reports/test-summary-report.md).
