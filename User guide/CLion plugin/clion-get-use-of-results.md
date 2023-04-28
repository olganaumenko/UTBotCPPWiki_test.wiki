# Get use of test results

You can read the resulting tests, run them, and view coverage. The SARIF reports are also available.

## Read the generated tests

You can find the resulting tests in the default `tests` directory unless you have changed it manually.

Test names look like `test_%filename%.cpp`.

Test are grouped into _regression_ or _error_ regions with the passing or failing tests correspondingly.

Test structure follows the [Google Test format](http://google.github.io/googletest/gmock_for_dummies.html).

According to settings, they may have short or verbose descriptions:
* Short descriptions are concise checks suitable for utility functions with many branches to cover.
* Verbose descriptions include parameter declarations, expected and actual values, and the function call.

## Run tests with coverage

To run _the given test_ right from the **Editor**, use the **UTBot: Run with coverage** gutter icon near the test 
method name.

To run _all the tests in the file_, use the **Run all tests with coverage** gutter icon near `namespace UTBot`.
You can also go to **Navigate** > **Search Everywhere** and enter _UTBot: Run All Tests and Show Coverage_.

After the test run, the line coverage information appears in the CLion gutter near the source code:
* green — covered
* yellow — partially covered
* red — uncovered

Each time you run tests with coverage, the coverage data is created, and you get a dialog: "Do you want to display 
coverage data for "UTBot coverage suite"?" Choose the required scenario:
* to display the merged coverage data from multiple runs — select **Add to active suites**
* to replace the initial coverage data with the current one — select **Replace active suites**
* to display the initial coverage data — select **Do not apply collected coverage**

## Get SARIF reports

You can find the SARIF reports in the `utbot_report` directory.

SARIF is the Static Analysis Results Interchange Format — a standard, JSON-based format for the output of static
analysis tools. For more information, please refer to [SARIF Tutorials](https://github.com/microsoft/sarif-tutorials/blob/main/README.md).

You can view the `.sarif` files right in CLion **Editor**.
