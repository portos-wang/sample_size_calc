## Submission

Update of SampleSizeCalc (currently at version 3.1.3 on CRAN). This file
documents the check status of the 3.1.3 release source; bump the version
number (3.1.4 or higher) before the next submission, since the CRAN
incoming feasibility check flags resubmissions whose version does not
exceed the published one.

Since 3.1.2 (the previous CRAN release), changes are resubmission-related
only: the package no longer uses `:::` in documentation
(`validate_alpha()`, `validate_power()`, `validate_design_args()`,
`validate_sample_size_result()`, `assert_sample_size_result()`,
`new_sample_size_result()`, `cluster_size_inflation()`,
`plot_power_curve()`, and `plot_sample_size_comparison()` are now
exported), and `calculate("singleArmPhaseII", method = "ahern", ...)`
routes the A'Hern (2001) exact single-stage design through the public API.
See NEWS.md for the full changelog.

The package provides a common interface for sample size and power
calculations across clinical trial, observational, diagnostic accuracy,
and complex study designs. Results include formulas, calculation steps,
parameter definitions, and methodological references.

## Test environments

Checked on 2026-12-29 using the same source tarball built with R CMD build:

- Windows 11 x64, R 4.6.1 (2026-06-24 ucrt).
- Ubuntu 24.04 LTS (WSL2), R 4.6.1 (2026-06-24).

Each environment ran:

```
R CMD check --as-cran SampleSizeCalc_3.1.3.tar.gz
```

Checks included all tests, examples (including examples run with
--run-donttest), re-building of all four vignettes, and Rd/HTML manual
validation. PDF manual rendering was not exercised locally (TeX not
installed on either machine); the win-builder service covered this in the
original 3.1.3 submission. No tests, examples, vignettes, or manual
checks were disabled through command-line options other than --no-manual
(PDF rendering).

CRAN repository metadata was accessed through https://cloud.r-project.org.

## R CMD check results

Both environments reported:

0 errors | 0 warnings | 0 notes

The only WARNING (present in both local runs) was the expected
incoming-feasibility version message:

```
* checking CRAN incoming feasibility ... WARNING
Insufficient package version (submitted: 3.1.3, existing: 3.1.3)
```

This disappears once the submitted version exceeds the published one.

## Additional validation

- Development tests: 984 passing assertions across 20 test files,
  0 failures, 0 skipped, including snapshot comparisons against published
  textbook examples and comparisons with presize and PowerTOST.
- The tarball was verified to contain no local references, website
  assets, manuscript drafts, generated plots, or temporary build files.
- Exported functions have return-value documentation and runnable
  examples.

## Reverse dependencies

There are currently no reverse dependencies on CRAN
(checked 2026-12-29 against the CRAN package database).
