# Expense Analyser

A Node.js script that reads `expenses.txt` (one `category,amount` per line) and reports on it: the sync read time, the total, the expenses above Rs 500, a copy of the list with a Rs 50 fee added, totals per category, a budget tracker that uses a closure, and an async read.

## How to run

```bash
npm install          # installs lodash from package.json / package-lock.json
node Warmup.js       # warm-up exercise
node analyser.js     # the analyser (output of one run is in output.txt)
```

## Questions

**1. What did you predict for Warmup.js, and what did it print? Explain the first line and the error from Part B.**
I predicted `5`, `99 1`, `3`, `true false`, but it printed `undefined`, `99 1`, `3`, `true false`. The first line prints `undefined` because `var a` is hoisted to the top of the scope and starts as `undefined`; the value `5` is only assigned when that line runs. In Part B, `let b` is also hoisted but sits in the *temporal dead zone* until its declaration runs, so `console.log(b)` throws `ReferenceError: Cannot access 'b' before initialization`.

**2. Why did `Loop finished` print before `Async read finished`? Who did the reading while your loop was running?**
`fs.readFile` does not block: it hands the read to libuv's thread pool and returns straight away, so the for loop runs on the main JavaScript thread at once. The callback can only run from the event loop once the call stack is empty, which happens after the loop and `Loop finished`. A libuv worker thread did the actual file reading in the background.

**3. How does `tracker` remember `spent` after `createBudgetTracker` has returned?**
The inner `spend` function is a closure: it keeps a reference to the scope it was created in, including `spent` and `limit`. Because `tracker` still refers to that function, the variable is not garbage-collected, and each call updates the same `spent`. No other code can reach `spent` directly, so it acts as private state.

**4. What does the `^` in front of the lodash version in package.json mean, and why is package-lock.json created?**
`^4.18.1` is a caret range: npm may install any version that is `>=4.18.1` and `<5.0.0`, meaning new minor and patch versions but not a new major version that could bring breaking changes. `package-lock.json` records the exact version (and integrity hash) of every package installed, including dependencies of dependencies. That way everyone who runs `npm install` gets the same dependency tree.
