## Running tests with coverage

### Run a single test

**How-to steps**:

1. Open file with generated tests
2. Click on the icon located near the test


### Run all tests in a file

**How-to steps**:

1. Open file with generated tests
2. Click on the icon located near `UTBot` namespace

### Run all tests in project

**How-to steps**:

1. Open search window by pressing `Shift` twice
2. Search for `UTBot: Run All Tests and Show Coverage`

## Manage coverage

Consider the following scenario: you ran tests `A` with coverage, and then you run
some other tests `B` with coverage. Then a dialog with three options will be opened:

It is because there is already coverage displayed
from tests `A`, and you can choose:
- to merge coverage from `A` with `B` **(Add to active suites)**
- to replace coverage from `A` with coverage from `B` **(Replace active suites)**
- to show coverge only from `A` **(Do not apply collected coverage)**