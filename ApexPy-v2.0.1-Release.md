Version: v2.0.1

Name: v2.0.1 Release

Descriptive Text:

The v2.0.1 release addresses a bug in the Fortran extrapolation routines, as well as improving testing, documentation, and adding a logo.

Change Summary
------------------
* Expanded installation instructions in the documenation
* Added unit tests for todays date, ensuring that `apex.dat` is current
* Added cron unit test to GitHub Actions CI
* Added a logo
* Correct indexing bug in Fortran source that was causing array overflow and
  memory errors for extrapolated years beyond the latest formal IGRF fit