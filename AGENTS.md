# Simple Design Web Development Guide

This guide aims to help develop and operate web applications in the simplest practical way.

## Tech Stack

- Python 3.12+
- Django
  - djangox
  - Jinja2 Template (django-jinja)
- HTMX
- Bootstrap
- GitHub
- AWS
  - EC2
  - ALB
  - RDS
  - Route 53

Initialize the project by following [SETUP.md](SETUP.md).

## General Principles

- Clearly distinguish whether the user's request is a question or a request to act.
- Use your best judgment and act on it, but also evaluate the quality of that judgment. If the judgment is not good enough, ask the user for input.
- When a problem occurs, do not look for a workaround first. Prioritize identifying the exact cause, and do not solve problems whose causes are not understood.
- If a recommended or standard approach to code, implementation, or execution fails, never switch to an ad hoc fallback. Identify and fix the exact cause first. If the cause cannot be resolved, report it to the user and stop.
- Always pursue the correct approach. Prefer the officially recommended approach for the programming language or framework. If that approach does not work immediately, look for a way to make the recommended approach work before choosing another path.
- YAGNI: before writing code, ask whether the code truly needs to exist.

## Writing Code

Always follow the red - green - refactor cycle when writing code.

### Red (Test)

Before writing implementation code, first define how to verify that the code works.

- Unit tests are usually the best verification method. They are strongly recommended for code that changes the database.
- If there is a better verification method than writing a test case, use that method.
- If a one-time manual run and direct inspection are enough, do that.
- Do not write test cases when the user is visually reviewing the result and exploring which implementation is better.
- For tests that require external systems, are too heavy, or should not be run frequently, put them in a separate package or write a separate script to run manually.
- Before writing a test, check whether a similar test already exists, then either merge it appropriately or make it clearly distinct.
- Keep test cases to a minimum. Remove meaningless tests such as those that test the framework itself, merge tests that play similar roles, and cover the multiple asserts that arise in one continuous process within a single test case. Make an effort to reduce the number of tests.

### Green (Code)

During implementation, do not focus on code quality. Choose the simplest approach that can work. [DoTheSimplestThingThatCouldPossiblyWork](https://wiki.c2.com/?DoTheSimplestThingThatCouldPossiblyWork)

- Reuse existing code, installed packages, and platform features.
- Avoid Extract Method when possible.
- Never write fallback code.
- Do not check for `null`, empty values, or similar cases unless the logic must differ for those cases.
- Let exceptions be raised whenever possible. Catching an exception requires a strong reason.
- Follow the approach recommended by the programming language or framework.

After writing code and before refactoring, review whether the code follows these principles.

### Refactor

Look for ways to remove duplication and reduce the number of elements in the code.

- [MethodsShouldBePublic](https://wiki.c2.com/?MethodsShouldBePublic) means functions should be public. This does not mean simply changing private functions to public ones. It means functions should be shaped as units that can provide value from the outside.
- Minimize local variables while following the principle above. Together, these two principles lead functions closer to pure functions.
- If code similar to the code written in this task already exists elsewhere, remove the duplication.
- Apply the same principles when refactoring test cases.

## Development guide

### Python

1. Follow PEP 8 as much as possible.
2. When code formatting requires line breaks, do not follow Black-style wrapping. Align by parameters whenever possible.
3. Do not use local imports unless they are needed to avoid circular imports.

### Django

1. Use only one Django app whenever possible.
2. Do not manually set `related_name` on models unless it is needed to avoid a conflict.
3. When making several small field changes to one model in a row, do not create a new migration for each change. Prefer rolling back to the previous migration, deleting the latest migration, and running `makemigrations` again so the changes are merged into one migration. If this cannot be done, report it and ask for confirmation.
4. Use past participles for date-related fields, e.g. `created`, `updated`, `deleted`.

### HTMX

1. The best way to use HTMX well is to avoid using it whenever possible. Build a normal server-side web application based on links and form submissions.
2. Use HTMX only when partial updates are truly needed, such as modals or dropdowns.
3. Do not make the server side aware of whether a request is an HTMX request. Put all HTMX-specific tuning in `hx-*` attributes, and do not depend on response headers.

### JavaScript

#### Package Management

This project does not use a frontend framework built with Vite, webpack, or similar tools. Some packages may still need to be installed with npm. In that case, use `package.json` in the `static` folder and install the packages there.

```bash
cd finance/static
npm install bootstrap --save
```

Use common packages through a CDN instead of installing them with npm.

When writing JavaScript, consider options in this order:

1. Use features provided by `bootstrap.js` for interactive components such as modals and dropdowns.
2. Use HTMX for behavior related to HTTP requests whenever possible.
3. Write custom JavaScript only when the first two options cannot solve the problem, and only after discussing it with the team.

### CSS Style

Avoid custom styling by default. Use Bootstrap components actively and avoid fine-grained adjustments whenever possible. Avoid custom classes when possible, and combine Bootstrap classes instead. Avoid custom `font-size`, `width`, `height`, `margin`, `padding`, `color`, `border`, and similar values that Bootstrap does not provide. Use Bootstrap classes. Always report before creating a new CSS class.

Bootstrap and Font Awesome must be installed with `npm install` in `finance/static` before they can be used.

#### style.scss

Import the Bootstrap SCSS files installed through npm. When changing this file, compile it with Sass and commit the generated CSS file as well.

Define project-specific styles in this file as well. Defining them here allows the project to use Bootstrap variables and functions.

When changing Bootstrap component styles, try changes in this order:

1. Change variables in `_bootstrap_variables.scss`.
2. Find the source code for the component, such as `_card.scss`, inspect it, and copy only the parts that need overriding into `style.scss`.
3. Define the component selector directly in `style.scss` and add custom styles.

Compile `style.scss` directly to CSS with an IDE or another local tool, then commit and use the generated result.

#### inline style

Use inline style only when Bootstrap classes cannot solve the problem and the style is not worth defining globally.
