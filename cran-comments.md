# CRAN submission GGMncv 2.1.3

This is a minor update with one bug fix.

* `ggmncv()` now computes the log determinant of the precision matrix with
  `determinant(logarithm = TRUE)` instead of `log(det())`. Before, the
  determinant could overflow to `Inf` for large or ill-conditioned matrices,
  which gave such models an information criterion of `-Inf`.
* Added a testthat test suite with regression tests for this fix.

## Test environments

* local Manjaro Linux, R 4.6.2
* win-builder: R-devel
* GitHub Actions: Ubuntu R-devel, macOS and Windows latest, R-release

## R CMD check results

0 errors | 0 warnings | 0 notes

## Reverse dependencies

none
