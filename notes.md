<<<<<<< Updated upstream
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
=======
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
## Objects and JSON (Task 2)

1. G2 and G3 look similar. Why did only G3 change the original object?
   Spread (`{ ...record }`) creates a new object, so changing `copy` left `record` untouched. `same = record` just copies the reference, so `same` and `record` point to the same object — changing one changes both.

2. Why is F2 undefined, and how would you fix it?
   Arrow functions don't have their own `this`; `read` as an arrow picks up `this` from the surrounding scope, not `broken`. Fix: write `read()` as a shorthand method instead of an arrow.

3. When is ?? better than || ?
   When 0, "" or false are valid values you want to keep. `||` replaces any falsy value; `??` only replaces `null`/`undefined`.

4. Which error name did JSON.parse produce for single-quoted text?
   SyntaxError.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
   `JSON.stringify` turns an object/array into a text string to save; `JSON.parse` turns that text back into an object/array when reading it back.
>>>>>>> Stashed changes

## Sorting

Without copying the array first, sort() rearranges the real `records` array in place — changing the view (choosing a sort order) silently changed the underlying data. Always sort a copy (`[...records]`) so the original stays untouched.
## Validation

Without the `^` and `$` anchors, the regex only needs to find a matching substring anywhere in the text, so "123CIT331" is accepted because "CIT331" appears inside it. Anchors force the whole string to match the pattern exactly.