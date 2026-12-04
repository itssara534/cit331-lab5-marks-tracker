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
## Storage and security

1. Why did the hostile record not appear?
   `loadRecords()` filters every stored item through `isValidRecord`, which runs the same `validateRecord` rules as the form — the malicious record failed validation and was dropped.

2. Which two defences protected you: validating on load, and textContent?
   Validating on load rejected the bad record before it ever reached the page; `textContent` (instead of `innerHTML`) means even if bad text got through, it would render as plain text, never execute as HTML/script.

3. Why is validating on the client alone never enough?
   Client-side JavaScript can be bypassed or edited by the user directly (DevTools, editing localStorage, calling functions in the Console), so a real backend must validate again before trusting or storing any data.
   ## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | double(4) returned undefined | Arrow function with braces but no return statement | Removed braces: `(n) => n * 2` |
| 2 | sortNumbers gave [1,10,100,9] | sort() with no compare function sorts as text | Added `(a, b) => a - b` |
| 3 | isPass(50) returned false | `>` excludes exactly 50 | Changed to `>=` |
| 4 | total([1,2,3]) returned NaN | Loop read one index past the end | Changed `<=` to `<` |
| 5 | average([]) threw an error | reduce() with no initial value fails on an empty array | Added empty check + starting value `0` |
| 6 | removeId kept every item and changed their ids | `=` assigns instead of comparing | Changed to `!==` |
| 7 | cheapNames returned undefined | forEach() returns undefined, not a new array | Changed to `.map()` |
| 8 | withMarks changed the original record too | `const copy = record` copies the reference, not the object | Used spread: `{ ...record, obtained: marks }` |
| 9 | parseOrEmpty crashed on invalid text | JSON.parse throws on bad input | Wrapped in try/catch, return `[]` on error |
| 10 | isCourseCode("CIT3315") wrongly returned true | Regex missing `^` and `$` anchors | Added anchors: `/^[A-Z]{3}\d{3}$/` |