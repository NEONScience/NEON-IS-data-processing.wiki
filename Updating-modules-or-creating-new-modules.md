# UNDER CONSTRUCTION #

## Updating a NEONprocIS package ##
As part of creating new products, you may need to add to or modify the functions in the NEONprocIS family of packages (NEONprocIS.base, NEONprocIS.cal, etc.), or create your own package! If so, to test your work you'll need to (re)package and (re)install them in Rstudio. There's a handy script to do just this.

## Unit Testing ##
Any time you create or edit a function, unit tests for that function need to be created or run to ensure the output conforms to expectations. CI (Mija or Visala) will help you create unit tests, or make updates to unit tests if the new output is expected to differ from previous output. A tutorial for creating and running unit tests in R is in the [CI Wiki](https://wiki.eco.neoninternal.org/display/ci/Unit+Testing+in+R%3A+testthat+Library).