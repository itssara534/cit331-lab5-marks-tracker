## Predictions (Task 1)

| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | ... | 101 |
| C2 | ... | 102 |
| C3 | ... | 1 |
| C4 | ... | true |
| C5 | ... | false |
| Order of D1 to D5 | ... | D1, D2, D3, D5, D4 |
## Hoisting

Console showed:
50
Uncaught ReferenceError: Cannot access 'isPass' before initialization

A function declaration is hoisted fully (can be called before it's written), but a const arrow function is only hoisted as an uninitialized binding, so calling it before its line throws.