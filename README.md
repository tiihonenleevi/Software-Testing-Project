# Software Testing Project

[![Coverage Status](https://coveralls.io/repos/github/tiihonenleevi/Software-Testing-Project/badge.svg?branch=main)](https://coveralls.io/github/tiihonenleevi/Software-Testing-Project?branch=main)
![Node.js 18 | 20 | 22](https://img.shields.io/badge/node-18%20%7C%2020%20%7C%2022-339933?logo=node.js&logoColor=white)
![Mocha + Chai](https://img.shields.io/badge/tests-Mocha%20%2B%20Chai-8D6748?logo=mocha&logoColor=white)

A pair project for the *Software Testing* course at Tampere University. We were given a
lodash-style JavaScript utility library with **defects planted on purpose** and had to plan and
write unit tests that find them, measure the coverage, and run everything in a CI pipeline.

## Results

| | |
| --- | --- |
| Test cases | **296** across 10 functions |
| Statement coverage | **95 %** |
| Branch coverage | **79 %** |
| Defects found | **13 failing tests** in `camelCase`, `clamp` and `words` |

The failing tests are on purpose: each one documents a case where the library does not do what its
specification says, for example `clamp` returning the wrong value for numbers inside the range or `words`
splitting `"test123"` into separate words. Because of this, the CI pipeline still collects coverage
when tests fail.

## Functions under test

| Function | What it does |
| --- | --- |
| `add`, `ceil` | Arithmetic and rounding to a given precision |
| `clamp` | Limits a number to a range |
| `toNumber` | Converts any value to a number (branch coverage brought to 100 %) |
| `isEmpty` | Checks whether a value, collection or object is empty |
| `filter`, `map` | Array iteration |
| `camelCase`, `capitalize`, `words` | String handling |

The tests cover normal use, boundary values, wrong input types, `NaN` / `Infinity` and empty
input. As part of the assignment we also tried AI-generated test suites for two of
the functions (`add` and `ceil`), then reviewed and fixed them by hand.

## CI pipeline

Every push and pull request to `main` runs [GitHub Actions](.github/workflows/node.js.yml):

1. Installs dependencies with `npm ci` on **Node.js 18, 20 and 22**
2. Runs the test suite with **c8** coverage
3. Uploads the `lcov` report to **Coveralls**, which drives the badge above

## Running the tests

```bash
npm install
npm test            # Mocha with the Mochawesome HTML report (mochawesome-report/)
npm run coverage    # Tests + c8 coverage (text summary and coverage/lcov-report/)
```

## Project structure

```
src/        # Library under test (provided by the course, with planted defects)
test/       # Our test suites, one file per function
.github/    # CI workflow
```

## My part

I set up the test environment and CI pipeline (Mocha, Chai, c8, Mochawesome, GitHub Actions,
Coveralls) and wrote the tests for `add`, `ceil`, `clamp` and part of `toNumber` and `words`. My
teammate wrote the tests for `capitalize`, `camelCase`, `filter`, `isEmpty`, `map` and most of
`toNumber` and `words`.

## Tech

JavaScript (ES modules) · Mocha · Chai · c8 · Mochawesome · GitHub Actions · Coveralls
