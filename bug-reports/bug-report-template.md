# Bug Reports

Log every failed test case as a bug with the fields below and attach a screenshot from the `screenshots/` folder. Severity is the impact on the system; priority is how soon it must be fixed.

## Bug report fields

| Field | What to write |
| --- | --- |
| Bug ID | BUG-01, BUG-02 … |
| Title | One line: what fails, where (e.g. "Cart accepts negative quantity on update") |
| Linked test case | TC ID that failed |
| Environment | Browser + version, OS, screen size |
| Steps to reproduce | Numbered, exact clicks and data |
| Expected result | Copied from the test case |
| Actual result | What really happened, in plain words |
| Severity | Critical / High / Medium / Low |
| Priority | P1 / P2 / P3 |
| Attachment | Screenshot or screen recording |
| Status | New > Open > Fixed > Retest > Closed (or Reopened) |

## Severity guide

| Severity | Meaning | Example on this site |
| --- | --- | --- |
| Critical | Core flow blocked, no workaround | Order cannot be placed at all |
| High | Major feature wrong | Cart total calculated incorrectly |
| Medium | Feature works but with wrong behaviour | Wrong validation message |
| Low | Cosmetic | Misaligned button, spelling mistake |

## Logged bugs

<!-- Copy this block for each bug you actually reproduce. -->

### BUG-01: <title>

- **Linked test case:**
- **Environment:**
- **Steps to reproduce:**
  1.
  2.
- **Expected result:**
- **Actual result:**
- **Severity:**
- **Priority:**
- **Attachment:** ![screenshot](../screenshots/BUG-01.png)
- **Status:** New
