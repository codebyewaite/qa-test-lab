# Login Feature Test Plan

## Objective
Validate that authentication behaves correctly for valid, invalid, incomplete, and restricted-account scenarios.

## Core Scenarios
| ID | Scenario | Expected |
|---|---|---|
| LOGIN-001 | Valid credentials | User signs in |
| LOGIN-002 | Incorrect password | Clear error, no login |
| LOGIN-003 | Empty email | Required-field validation |
| LOGIN-004 | Invalid email format | Format validation |
| LOGIN-005 | Empty password | Required-field validation |
| LOGIN-006 | Disabled account | Access denied appropriately |
| LOGIN-007 | Repeated submission | No duplicate/unexpected session behavior |

## Regression Checklist
- Login
- Logout
- Password reset
- Session persistence
- Error messaging
- Keyboard navigation
- Supported browsers
