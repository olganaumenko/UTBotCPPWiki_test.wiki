# GitHub Action

WIth [UnitTestBot GitHub Action](https://github.com/UnitTestBot/UTBotCpp-action) you can generate and run unit tests 
for your project directly on GitHub — and get the SARIF report.

UnitTestBot GitHub Action creates a new project branch named like `utbot-code-analysis-[short-commit-hash]` and a
pull request to a branch where you ran the workflow.

## How to generate tests and a SARIF report with UnitTestBot GitHub Action:

1. On GitHub.com, navigate to the main page of the repository. Under your repository name, select **Settings**. In the 
left sidebar, select **Actions** > **General**.
Scroll down and select **Allow GitHub Actions to create and approve pull requests**.

2. Create a `.github/workflows` directory in your GitHub repository with a `.yml` file in it:

``` yml
name: "UnitTestBot code analysis"

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions: write-all
    steps:
      - name: UTBot code analysis
        uses: UnitTestBot/UTBotCpp-action@test-1.0.26
        with:
          add_tests: 'true'
          refresh_tests: 'false'
          utbot_version: '2022.12.0'
          scope: 'project'
```

3. To run the workflow, under your repository name, select **Actions**, then choose the UnitTestBot workflow. In the 
**Run workflow** dropdown section, select the branch to use the workflow from. Press **Run workflow**.

## How to use the generated tests and the SARIF report

///////
* As a result, the [UTBot-Action](https://github.com/UnitTestBot/UTBotCpp-action) action creates  a pull request from new ``utbot-code-analysis-[short-commit-hash]`` branch to a branch from which you run. In action-created branch there are two new folders. The first folder contains generated tests, the second - analysis results. The structure of the folder with analysis information  repeats the structure of project source folder and contains SARIF file report for each source file in corresponded sub folder. Additionally an aggregated SARIF report is created for a whole project (`project_code_analysis.sarif`)  . This aggregated report contains information about all project files and can be used for highlighting errors in the project scope.

* To view the result of code analysis you have to go to the ``Security > Code scanning alerts`` tab.  By selection of security report item, you see the trace of detected problem, which starts from a test case.
///////