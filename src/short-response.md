# Short Response Questions

## Question 1: Promise States

What are the three states of a Promise? For each state, explain what it represents and which Promise method (`.then()` or `.catch()`) is used to handle it.

**Your Answer:**
A Promise has three states: pending, fulfilled, and rejected. Pending means the operation is still running and hasn’t finished yet. Fulfilled means the operation completed successfully and returns a result, which is handled using `.then()`. Rejected means the operation failed or an error occurred, which is handled using `.catch()`.

---

## Question 2: Callback Hell vs. Promise Chaining

Explain why deeply nested callbacks (callback hell) are problematic, and describe how Promise chaining with `.then()` solves this problem.

**Your Answer:**
Callback hell is problematic because it creates deeply nested code that is difficult to read, maintain, and debug, especially when handling errors. Promise chaining with `.then()` solves this by allowing asynchronous steps to run in a clean, linear sequence instead of nesting functions, making the code easier to understand and manage.

---

## Question 3: Error Handling with `.catch()`

If you have a chain of three `.then()` calls followed by a single `.catch()`, and the second `.then()` throws an error, what happens? Why is this behavior useful?

**Your Answer:**
If the second `.then()` throws an error, the Promise chain stops executing the remaining `.then()` calls and immediately moves to the `.catch()` block. This is useful because it allows errors from any step in the chain to be handled in one central location, reducing repetitive error handling and keeping the code cleaner.
