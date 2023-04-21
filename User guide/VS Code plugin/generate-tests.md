# Generate tests with default configuration

Try UnitTestBot C/C++ on a simple example project (e.g.,
[c-example](https://github.com/UnitTestBot/UTBotCpp/tree/main/integration-tests/c-example)) or go ahead and apply
the tool to your real-life code.

<!-- TOC -->
  * [Open the project](#open-the-project)
  * [Build and configure your project](#build-and-configure-your-project)
  * [Generate tests](#generate-tests)
<!-- TOC -->

## Open the project

Go to **File** > **Open Folder** and select the one containing the project to generate tests for.

## Build and configure your project

When you open the project for the first time, the _UTBot: Quickstart_ wizard opens automatically. As soon as you 
perform the initial setup, two messages appear in the notification area (lower right):

1. _"Build folder "build" specified in Preferences, does not exist."_ — press **Create build folder**.

2. _"Project is not configured properly: 'compile_commands.json' is missing in the build folder. Please, 
follow the guide to fix it, or UTBot can try to configure it automatically."_ — press **Configure**.<br> 
You can also configure the project later: go to **View** > **Command Palette...** and enter _UTBot: Configure 
   project_ or _UTBot: Reset cache and configure project_.</br>

## Generate tests

With UnitTestBot C/C++ you can generate tests for a project, a folder, a file, a function, or a line; tests 
with the prompted result, and tests that fail an assertion.

In Visual Studio Code **Explorer**, select the folder or a file, right-click and choose the required command:
* **UTBot: Generate Tests For Folder**
* **UTBot: Generate Tests For Project**

In the **Editor**, place the caret at the function body. Right-click, scroll down the menu, select 
**UTBot: Generate Tests...** and choose the required option:

- **for Current File**
> You can generate tests for `'*.c'` files.

- **for Current Function**
> Only public functions (declared in a corresponding header file) are considered as targets for tests.

- **for Current Line**
> You can generate tests that cover a specific line.

- **that Fail Current Assertion**
> We do not recommend to include tests that fail an assertion to a common test suite with regular checks as a failure
triggers the engine to terminate test execution.

- **with Prompted Result**
> When you want to generate tests with the prompted result, remember that UnitTestBot C/C++ cannot solve NP-hard
problems, so it is meaningless to use this feature on hash functions, for example. Set up a condition (an equation
or inequation) the target output should satisfy: choose a proper operator (in C syntax) and insert a value (constants
supported only).

You can also find all these commands using **Command Palette...**: go to **View** > **Command Palette...** and 
enter _UTBot: Generate Tests_.

_Note:_ it may take time to analyze a big project. If the message in the notification area (lower right) stays active, 
analysis is still in progress. Once it is completed, the `tests` folder appears in your project folder in 
**Explorer**: the test names look like `test_%filename%.cpp`.
