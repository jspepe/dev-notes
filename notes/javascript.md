# JavaScript notes

JavaScript adds behavior to web pages and also runs on servers and other platforms. Use modern syntax, keep data flow explicit, and handle asynchronous work and errors deliberately.

## Variables and values

```js
const siteName = "Dev Notes";
let visitCount = 0;
visitCount += 1;
```

- Use `const` by default and `let` when a binding must be reassigned. Avoid `var` in modern code.
- Primitive values include strings, numbers, booleans, `null`, `undefined`, `bigint`, and symbols. Arrays and objects are reference values.
- Prefer strict equality (`===`, `!==`) to avoid implicit type conversion.
- Use `??` to provide a default only for `null` or `undefined`; `||` also replaces values such as `0` and `""`.

## Functions and collections

```js
const formatName = (first, last) => `${first} ${last}`;

const activeUsers = users
  .filter((user) => user.active)
  .map((user) => user.name);

const settings = { theme: "dark", ...userSettings };
```

- Functions can be declared with `function`, written as arrow functions, or assigned to variables. Arrow functions capture `this` from their surrounding scope.
- Use `map` to transform, `filter` to select, and `find` to retrieve the first matching item.
- Destructuring and spread syntax can make object and array operations concise. Spread creates a shallow copy, not a deep clone.
- Prefer small functions with clear inputs and return values.

## DOM and events

```js
const button = document.querySelector("#save");

button?.addEventListener("click", () => {
  document.querySelector("#status").textContent = "Saved";
});
```

- Load browser code with `<script type="module" src="/app.js"></script>` or defer a classic script with `defer`.
- Use `textContent` for plain text. Avoid putting untrusted strings into `innerHTML`, which can create cross-site scripting vulnerabilities.
- Use `addEventListener` for events; remove listeners when their lifecycle requires cleanup.
- Event delegation can handle many similar elements by listening on a shared ancestor and checking `event.target`.

## Asynchronous JavaScript

```js
async function loadProfile(url) {
  const response = await fetch(url);
  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }
  return response.json();
}

loadProfile("/api/profile")
  .then((profile) => console.log(profile))
  .catch((error) => console.error("Could not load profile", error));
```

- A Promise represents work that may complete later. `async` functions always return a Promise; `await` pauses that function until the Promise settles.
- `fetch()` rejects on network errors, but not just because the server returns an HTTP error status. Check `response.ok`.
- Handle expected failures and show users a useful state. Avoid silently swallowing errors.
- Use `Promise.all()` when independent asynchronous operations can run together; use `Promise.allSettled()` when each result should be inspected even if another fails.

## Modules

```js
// greeting.js
export function greet(name) {
  return `Hello, ${name}`;
}

// app.js
import { greet } from "./greeting.js";
console.log(greet("Ada"));
```

Use ES modules to split code into files with explicit imports and exports. Keep module responsibilities focused and avoid accidental global variables.

## Errors and debugging

```js
try {
  const data = await loadProfile("/api/profile");
} catch (error) {
  console.error("Profile loading failed", error);
}
```

- Throw an `Error` with useful context when an operation cannot complete.
- Use browser developer tools to inspect the console, network requests, DOM, and breakpoints.
- Validate assumptions at boundaries (user input, network responses, and persisted data).
- Never place secrets, private API keys, or credentials in browser-delivered JavaScript.

## Quick checklist

- Use `const`/`let`, strict equality, and clear names.
- Handle missing DOM elements and asynchronous errors where appropriate.
- Check HTTP response status and validate external data.
- Treat user-provided data as untrusted; avoid unsafe HTML insertion.
- Test behavior in the browsers and environments you support.
