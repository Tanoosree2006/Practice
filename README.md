# 📘 JavaScript Concepts Practice – README

This file explains the purpose of each code snippet included in this repo.
It covers **arrays, iteration methods, callbacks, currying, IIFE, and more** — useful for interview preparation and JavaScript fundamentals.

---

## ✅ 1. Finding Pair Whose Sum is 30

```js
const arr = [10, 12, 18, 6, 4];

function fun() {
    let out = [];

    for (let i = 0; i < arr.length - 1; i++) {
        if (arr[i] + arr[i + 1] === 30) {
            out = [i, i + 1];
        }
    }

    return out;
}

console.log(fun());
```

### 🔍 What This Does:

* Iterates through the array.
* Checks if **two consecutive elements sum to 30**.
* Returns their **indices**.

### ⚠️ Important Fix:

We used `arr.length - 1` to avoid accessing `undefined` at `arr[i+1]`.

---

## ✅ 2. `forEach()` – Iteration (No Return Value)

```js
const users = ["Tanoo", "Ram", "Sita"];

users.forEach(user => {
    console.log("Hello " + user);
});
```

### ✔ Used For:

* Looping over arrays
* Side effects (logging, API calls)

### ❌ Does NOT return a new array.

---

## ✅ 3. `map()` – Transform Data

```js
const prices = [100, 200, 300];
const withGST = prices.map(p => p + 18);
console.log(withGST);
```

### ✔ Used For:

* Creating a **new modified array**
* Functional programming

---

## ✅ 4. `filter()` – Get Multiple Matches

```js
const numss = [10, 20, 30, 40, 50];
const result = numss.filter(n => n > 20);
console.log(result);
```

### ✔ Returns:

All values satisfying the condition.

---

## ✅ 5. `find()`, `every()`, `some()` Differences

```js
const nums = [10, 20, 30, 40, 50];

const res = nums.filter(n => n > 20);
const tes = nums.find(n => n > 20);
const ever = nums.every(n => n > 20);
const som = nums.some(n => n > 20);
```

| Method | Purpose          | Returns |
| ------ | ---------------- | ------- |
| filter | All matches      | Array   |
| find   | First match      | Value   |
| every  | All must satisfy | Boolean |
| some   | At least one     | Boolean |

---

## ✅ 6. `typeof NaN`

```js
console.log(typeof NaN);
```

### Output:

```
"number"
```

👉 Weird JavaScript behavior — `NaN` is still a number type.

---

## ✅ 7. IIFE (Immediately Invoked Function Expression)

```js
(function () {})();
```

### ✔ Runs immediately after definition.

Used to create **private scope**.

---

## ✅ 8. Anonymous Function

```js
const reet = function () {
    console.log("Hello Tanoo");
};

reet();
```

Function without a name → stored in a variable.

---

## ✅ 9. `setTimeout()` – Asynchronous Callback

```js
setTimeout(function () {
    console.log("Runs after 2 seconds");
}, 2000);
```

Used to execute code later (async behavior).

---

## ✅ 10. Currying Function

```js
function add(a) {
    return function (b) {
        return function (c) {
            return a + b + c;
        };
    };
}

console.log(add(2)(3)(4));
```

### ✔ Currying:

Breaking a function into multiple functions taking **one argument at a time**.

---

## ✅ 11. Callback Function Example

```js
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

function done() {
    console.log("Task completed");
}

greet("Tanoo", done);
greet("Nani", done);
```

### ✔ A callback is:

A function passed into another function to run later.

---

## ✅ 12. Simple Function with Parameter

```js
function greet(msg) {
    console.log(msg);
}

greet("hell");
```

### Difference:

* `msg` → Parameter
* `"hell"` → Argument

---

# 📚 Concepts Covered

* Array Traversal
* forEach vs map vs filter
* find / some / every
* NaN behavior
* IIFE
* Anonymous Functions
* Callbacks
* Async JavaScript
* Currying
* Parameters vs Arguments

---

# 🎯 Purpose of This Repo

This repository is for:

* Practicing JavaScript fundamentals
* Preparing for frontend interviews
* Understanding functional programming concepts
* Revising commonly asked questions

---

# 🚀 How to Run

```
node filename.js
```

---

# ✨ Author

**Tanoo Sree** – Practicing JavaScript for Full-Stack Development 🚀

---
