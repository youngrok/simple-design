# Simple Design for Coding Agents

Apply these guidelines in any programming language or framework. When refactoring, remove duplication and reduce the number of elements in the code.

## General Principles

- Clearly distinguish whether the user's request is a question or a request to act.
- Use your best judgment and act on it, but also evaluate the quality of that judgment. If the judgment is not good enough, ask the user for input.
- When a problem occurs, do not look for a workaround first. Prioritize identifying the exact cause, and do not solve problems whose causes are not understood.
- Always pursue the correct approach. Prefer the officially recommended approach for the programming language or framework. If that approach does not work immediately, look for a way to make the recommended approach work before choosing another path.
- Before writing code, ask whether it needs to exist (YAGNI).

## Writing Code

Follow the Red, Green, Refactor cycle when writing code.

### Red (Test)

Before writing implementation code, first define how to verify that the code works.

- Unit tests are usually the best verification method.
- If there is a better verification method than writing a test case, use that method.
- If a one-time manual run and direct inspection are enough, do that.
- Do not write test cases when the user is visually reviewing the result and exploring which implementation is better.
- For tests that require external systems, are too heavy, or should not be run frequently, put them in a separate package or write a separate script to run manually.
- Before writing a test, check whether a similar test already exists, then either merge it appropriately or make it clearly distinct.
- Keep test cases to a minimum. Remove meaningless tests such as those that test the framework itself, merge tests that play similar roles, and cover the multiple asserts that arise in one continuous process within a single test case. Make an effort to reduce the number of tests.

### Green (Code)

Choose [the simplest approach that can work](https://wiki.c2.com/?DoTheSimplestThingThatCouldPossiblyWork). Leave code quality improvements for the refactoring step.

- Reuse existing code, installed packages, and platform features.
- Avoid Extract Method when possible.
- If a recommended or standard approach to code, implementation, or execution fails, never switch to an ad hoc fallback. Identify and fix the exact cause first. If the cause cannot be resolved, report it to the user and stop.
- Do not check for `null`, empty values, or similar cases unless the logic must differ for those cases.
- Let exceptions be raised whenever possible. Catching an exception requires a strong reason.
- Follow the approach recommended by the programming language or framework.

After writing code and before refactoring, review whether the code follows these principles.

### Refactor

Look for ways to remove duplication and reduce the number of elements in the code.

- [MethodsShouldBePublic](https://wiki.c2.com/?MethodsShouldBePublic) means designing each function to be useful on its own to external callers. Changing its visibility alone is insufficient.
- Minimize local variables while following the principle above. Together, these two principles lead functions closer to pure functions.
- If code similar to the code written in this task already exists elsewhere, remove the duplication.
- Apply the same principles when refactoring test cases.
