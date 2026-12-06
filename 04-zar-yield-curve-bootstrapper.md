# ZAR Yield Curve Bootstrapper

Your task is to build a library that constructs a South African rand (ZAR) zero-coupon yield curve from market instruments, then uses the curve to price bonds and interest rate swaps and to measure their interest rate risk. The core is a C# library with a test suite. A small command-line tool or API exposes it. Python may be used for charts and analysis, but not for the core calculations.

The purpose of this project is to show that you understand fixed income: discounting, day counts, curve construction and rate sensitivities. It should also show that you can turn that into precise, well-tested code. Every bank and asset manager depends on curves like this.

The project is scoped to be completed alongside normal work commitments. We are not looking for a full multi-curve framework. We are looking for a curve that reprices its own inputs exactly, with clear conventions and thorough tests.

## Key Features

### 1. Market Instruments

Support at least these input instruments:

| Instrument | Typical tenors | Quoted as |
|---|---|---|
| Deposits | 1M, 3M | Simple rate |
| Forward rate agreements | 3x6, 6x9, 9x12 | Simple forward rate |
| Interest rate swaps | 2Y to 30Y | Par fixed rate |

- Each instrument type implements a common interface that the bootstrapper calls without knowing the concrete type.
- Load market quotes from a JSON or CSV file with a valuation date. Document where the sample quotes came from, or label them clearly as illustrative.

### 2. Conventions

- Use ACT/365 Fixed as the default day count, which is standard for ZAR. Keep day counts behind an interface, so ACT/360 or 30/360 can be added.
- Apply a business-day calendar with South African public holidays and the modified following roll convention. Document how holidays are sourced.
- SA is moving its floating reference rate from JIBAR to ZARONIA. Make the floating index configurable rather than hard-coded, and document which convention the sample data uses.

### 3. Bootstrapping

- Solve for discount factors one instrument at a time, in order of maturity, so that each instrument prices back to its market quote.
- Use a root finder (Newton-Raphson or Brent) where a closed form isn't available, with a tolerance and an iteration limit.
- The finished curve must reprice every input instrument to within 1e-10 of its quote. This is the most important test in the project.

### 4. Interpolation

Implement at least two methods behind one interface:

- Linear interpolation on zero rates
- Log-linear interpolation on discount factors (piecewise-constant forward rates)
- Optional: monotone convex interpolation (Hagan and West, 2006). Its authors are South African, and it's widely used locally.

Explain in the README how the choice of interpolation affects the forward curve.

### 5. Curve Outputs

The curve must return:

- Discount factors for any date
- Continuously compounded zero rates for any date
- Simple forward rates between any two dates
- A table and a chart of zero and forward rates (the chart may be produced in Python)

### 6. Bond Pricing

- Price a fixed-coupon government bond (for example R186 or R2030) off the curve, with semi-annual coupons.
- Calculate the clean price, dirty price, accrued interest and yield to maturity.
- Calculate modified duration, Macaulay duration and convexity.
- SA government bonds have a books-closed period before each coupon date, during which a buyer does not receive the next coupon. Implement it, or state clearly that the simplification has been made.

### 7. Swap Pricing

- Price a vanilla ZAR interest rate swap (fixed against floating, quarterly payments) off the curve.
- Calculate the present value of each leg, the par swap rate and the mark-to-market.
- Check that a swap at its par rate has a present value of zero.

### 8. Risk Measures

- **DV01:** the change in value for a 1 basis point parallel shift of the curve.
- **Key-rate durations:** the change in value when each input instrument is bumped by 1 basis point.
- Bumps rebuild the curve from shifted inputs. They never edit the stored discount factors directly.

### 9. Interface

Expose the library through a command-line tool or a small .NET API that can:

- Build a curve from a quotes file
- Return discount factors and zero and forward rates
- Price a bond or swap and return its risk measures

### 10. Input Validation

At a minimum:

- Quotes are finite numbers within a sensible range.
- Instrument maturities are after the valuation date, and unique.
- Instruments are ordered or can be sorted by maturity, with no gaps that make bootstrapping impossible.
- Requests for dates before the valuation date are rejected.
- The bootstrapper reports which instrument failed to solve, rather than returning a partial curve.

## Scope Assumptions

- A single curve is used for both discounting and forecasting. Multi-curve (OIS discounting) is an optional extension.
- No authentication is required.
- No live market data feed. Quotes are loaded from files.
- Inflation-linked bonds are not required.

## Review Criteria

### GitHub Submission

- One repository, with `.gitignore` present.
- Commits follow the Git standards at the end of this file.
- `main` builds and runs.
- An informative README is present.
- Bonus: tags per milestone and automated builds.

### Documentation

- A methodology document covers conventions, the bootstrapping algorithm and interpolation, with formulas.
- The README states clearly which market conventions were simplified.
- Public types and methods have XML documentation comments.

### Solution Structure

    zar-yield-curve/
    ├── src/
    │   ├── YieldCurve.Core/        dates, calendars, day counts, instruments, curve, interpolation
    │   ├── YieldCurve.Pricing/     bonds, swaps, risk measures
    │   └── YieldCurve.Cli/         command-line tool (or YieldCurve.Api)
    ├── tests/                      unit tests
    ├── data/                       sample quote files
    ├── python/                     optional charts and analysis notebooks
    └── docs/                       methodology

### SOLID and Design

- Instruments, day counts, calendars and interpolators are each behind focused interfaces, so a new one can be added without changing the bootstrapper.
- The curve is immutable once built. Bumping creates a new curve.
- No static mutable state, so curves can be built in parallel safely.

### Unit Tests

At a minimum, test:

- Day count fractions on hand-calculated date pairs, including leap years
- Business-day adjustment around SA public holidays and month ends
- That the curve reprices every input instrument to within 1e-10
- Discount factors are positive, and decreasing for positive rates
- Each interpolation method on a hand-calculated example
- Bond price against a hand-calculated example, and the price/yield round trip
- That a swap at its par rate has a present value of zero
- That DV01 matches a manual bump and rebuild
- Invalid quotes, duplicate maturities and requests before the valuation date

### Error Handling

- Failures name the instrument and the reason, for example "Bootstrapping failed at the 10Y swap: no solution within 100 iterations".
- The CLI or API returns clear messages and non-zero exit codes, or `ProblemDetails`.

## Technical Expectations

- .NET 10 library with xUnit tests
- A command-line tool or a .NET API with OpenAPI documentation
- Sample quote files in `data/`
- GitHub Actions CI
- A README with setup, run and test instructions

## Optional Enhancements

- Monotone convex interpolation (Hagan and West)
- Multi-curve: an OIS discounting curve plus a separate forecasting curve
- A fitted government bond curve (Nelson-Siegel-Svensson) compared with the swap curve
- Charts of curve shapes from Python notebooks
- Expose the curve through the Pricing Service API project
- Benchmarks of curve build time

## README Must Cover

- The conventions used and any simplifications
- How to build a curve from the sample data
- How to price a bond and a swap
- How to run the tests
- Limitations

## Suggested Build Order

Each step is one branch and one pull request.

1. `chore/solution-setup`: solution, CI, README skeleton
2. `feat/day-counts-calendars`: day counts, SA holidays, roll conventions
3. `feat/instruments`: deposits, FRAs and swaps behind one interface
4. `feat/bootstrapper`: sequential bootstrapping with a root finder
5. `feat/interpolation`: linear zero and log-linear discount factor methods
6. `feat/bond-pricing`: clean and dirty price, yield, duration, convexity
7. `feat/swap-pricing`: leg PVs, par rate, mark-to-market
8. `feat/curve-risk`: DV01 and key-rate durations
9. `feat/cli`: command-line tool or API
10. `chore/readme-docs`: methodology write-up

## Summary

A successful project produces a curve that reprices its inputs exactly, uses clearly documented conventions, and prices bonds and swaps consistently. Precision, tests and clear conventions matter more than the number of instruments supported.

---

# Git history and commit standards

Follow these when drafting commit messages, branch names and PR descriptions.

## Who commits

Claude never commits, stages, pushes or opens PRs. The user does that. When asked, Claude drafts the commit message and PR description, and the user uses them.

## Branching

- Every change gets its own branch cut from `development`. Never work directly on `development`, `staging` or `main`.
- Branch names are `<type>/<kebab-case-summary>`, using the same types as commits: `feat/bootstrapper`, `fix/leap-year-day-count`, `chore/readme-ci`.
- Python notebook and chart work is prefixed `py-` (`feat/py-forward-curve-charts`). C# work has no prefix.
- Check `git branch --show-current` and `git status` before starting work.
- One feature or fix per branch, merged by pull request into `development`.

## Commit messages

Conventional Commits, with one commit per branch for most work.

    <type>[(scope)]: <summary>

- **Types in use:** `feat`, `fix`, `chore`, `test`, `docs`.
- **Scope** is optional. The only scope in use is `py`, for Python-only changes: `feat(py): chart zero and forward curves`. Leave it off for C# changes.
- **Summary:** imperative mood, lowercase after the colon, no trailing full stop. Describe the outcome, not the files touched. Aim for 72 characters or fewer, and don't let it get truncated.
  - Good: `feat: bootstrap a ZAR curve that reprices every input exactly`
  - Good: `fix: roll payment dates forward past SA public holidays`
  - Avoid: a leading space, or an ellipsis from a cut-off subject.
- **Body:** usually omitted. Add one when a convention changes, and state the old and new behaviour.

## Pull requests

- Merge with a merge commit (`Merge pull request #N from <owner>/<branch>`), so history stays one commit per branch plus its merge. Don't squash or rebase merged branches.
- The PR title is the commit summary.
- For anything larger than a small fix, the description has these sections:
  - **Summary:** what and why, in a few sentences.
  - **Changes:** grouped bullets.
  - **Tests:** what was added, and the pass count.
  - **How to verify:** runnable steps, for example the CLI command and its expected output.
  - **Notes:** caveats, conventions simplified, what wasn't tested, and decisions the reviewer should know about.
- Be honest in Notes. Say what was not tested, for example dates beyond the last holiday in the calendar.

## Tags

- Tag each milestone with semantic versioning on `main`: `v0.1.0` (curve build), `v0.2.0` (bond and swap pricing), `v1.0.0` (risk measures and CLI or API).

## History hygiene

- Don't commit secrets, `.env` files, licensed market data or build output. `.gitignore` must stay in place.
- Don't rewrite history on shared branches.
- `main` must always build and run. CI (`.github/workflows/ci.yml`) builds and tests the whole solution on every push and PR.
