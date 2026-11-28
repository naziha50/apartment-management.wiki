# 9. Code Review Tools and Findings

## 9.1 Tools used

| Tool | What it reviews | How we run it |
|---|---|---|
| **ESLint 9** | JavaScript: real bugs (unused variables, unreachable code, irregular whitespace) and our style rules (`no-var`, `prefer-const`, `eqeqeq`) | `npm run lint`, settings in `eslint.config.js` |
| **Stylelint 17** | CSS: duplicate selectors, invalid or deprecated properties | `npm run lint`, settings in `.stylelintrc.json` |
| **Prettier 3** | Layout of the code: indentation, quotes, line length | `npm run format` |
| **GitHub pull requests** | Every change reaches `main` through a pull request, where the diff is reviewed before merging | GitHub, see [Evidence of Usage of Git](Evidence-of-Usage-of-Git) |

ESLint can also check code smells. We ran it with three extra rules (`complexity`, `max-params`, `no-shadow`) to find code that is hard to read or test.

## 9.2 Findings

### Lint run on the code before the tools were set up

![Lint before](images/cr-01-lint-before.png)

### Code smell scan

![Code smells](images/cr-03-lint-smells.png)

### Lint run now

![Lint now](images/cr-02-lint-now.png)

| # | Tool and rule | Where | What it found | Action taken |
|---|---|---|---|---|
| 1 | Stylelint `no-duplicate-selectors` | `public/css/main.css` lines 399 to 401 | `.details`, `.details dt` and `.details dd` were defined twice: once for the maintenance pages and again for the billing pages. The second set silently overrode the first, which changed the look of the maintenance pages. | **Fixed.** Scoped the billing rules to `.billing-page .details`, so each module keeps its own style. |
| 2 | ESLint `no-irregular-whitespace` | `server/lib/csv.js` line 22 | An invisible character in the code. It is the byte-order mark that Excel needs to open CSV exports with Bangla text correctly, so it is intentional, inside a template string. | **Kept, rule adjusted.** Set `skipTemplates: true` so ESLint still catches stray invisible characters elsewhere, and documented why in `eslint.config.js`. |
| 3 | Stylelint `property-no-deprecated` | `public/css/main.css` line 363 | The `clip` property in the visually-hidden helper class is deprecated. | **Logged as a warning.** It still works in every browser. The modern replacement is `clip-path: inset(50%)`. |
| 4 | ESLint `complexity` | `public/js/pages/request-detail.js` line 256, function `render` (complexity 30, limit 12); `server/modules/maintenance/maintenance.repository.js` line 83, `listRequests` (21) | Functions with many branches are hard to read and test. | **Logged for refactoring.** Split `render` into one function per section (details, history, actions), and build the `listRequests` filters with a small helper per filter. |
| 5 | ESLint `max-params` | `public/js/pages/request-detail.js` line 193, `onSubmit` (7 parameters, limit 4) | Seven positional parameters are easy to pass in the wrong order. | **Logged for refactoring.** Pass one options object instead: `onSubmit({ form, button, user, path, ... })`. |
| 6 | ESLint `no-shadow` | `public/js/pages/manage-requests.js` line 31 | A variable `options` is declared inside a function that already has a parameter called `options`, so the inner one hides the outer one. | **Logged.** Rename the inner variable (for example `choices`). |

## 9.3 Issues found in pull request review and testing

These were found while reviewing and testing the billing pull requests:

| # | Issue | Fix |
|---|---|---|
| 7 | Monthly bills were generated only for occupied units, but FR-09 says all apartments. | Replaced `listOccupiedUnits` with `listAllUnits`. |
| 8 | A charge could be edited down so the bill total fell below what was already paid. | The edit route now locks the bill and refuses the change with a clear error. |
| 9 | After switching the "Viewing as" user, the bill page kept the previous bill's title. | The page resets the title on every load. |

## 9.4 Result

After the fixes, `npm run lint` reports **0 errors** and 1 warning (finding 3).
