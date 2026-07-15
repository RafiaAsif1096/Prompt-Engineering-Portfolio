# Debug Code Prompt

## Use Case

Find and fix errors in code.

---

## Prompt

You are an experienced JavaScript developer.

Debug the following code.

Explain:

- What is wrong?
- Why it happened?
- Corrected code.

Code:

```javascript
function add(a,b){
return a+b
console.log(add(5))
```

---

## Why this Prompt Works

The AI is instructed to explain the bug instead of only fixing it.

---

## Example Output

The function call is missing one argument and the return statement prevents the console.log from executing.