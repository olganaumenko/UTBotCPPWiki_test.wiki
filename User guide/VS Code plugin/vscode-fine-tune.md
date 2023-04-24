# Fine-tune test generation

Go to **File** > **Preferences** > **Settings** and navigate to **Extensions** > **UnitTestBot**.

All the settings are organized into groups:

You have already configured some of them with the _UTBot: Quickstart_ wizard, and you may change them via 
**Settings**.

## Deployment

### UTBot Host

Specify the string that represents the host name or IP address.

Default value: `127.0.0.1`

### UTBot Port

Expected value format: `number, that represents a port`

Default value: `2121`

The port used by the client to connect to UTBot Server via a gRPC channel. This field should be filled accordingly to
the UTBot Server Port parameter specified during the UTBot Server installation.

### Remote Path

**Expected value format**: `UNIX path`;

**Default value**: `<empty string>`;

Remote path configuration specifies the path to the project on a remote host.

When VSCode Remote Scenario is used, Remote Path matches the workspace path and it can be automatically determined by
UnitTestBot extension. In case you work via SFTP scenario (or any equivalent) Remote Path should be set manually and
correspond to the location of the project on a remote host.

## Paths

### Build Directory

**Expected value format**: `UNIX path`;

**Default value**: `build`;

Relative path to the build directory. File `compile_commands.json` (as well as link_commands.json) should be located in
the build folder.

### CMake options

**Expected value format**: `string, that represents valid CMake flags`;

**Default value**: `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_EXPORT_LINK_COMMANDS=ON`;

Options passed to CMake command when auto build your project first time you open it.

### Source Directories

**Expected value format**: `UNIX paths, separated by commas`;

**Default value**: `<empty>`;

Relative paths to the directories, that are marked as source directories. UTBot looks for source file in specified
directories.

### Tests Directory

**Expected value format**: `UNIX path`;

**Default value**: `tests`;

Relative path to the directory where generated tests will be placed.

## Tests Generation

### Generate for Static Functions

**Expected value format**: `boolean (checkbox)`;

**Default value**: `True`;

When set to `True`, UnitTestBot generates tests for C static functions, otherwise such functions won't be proceeded.

> In C, a static function is not visible outside of its translation unit, which is the object file it is compiled into. In other words, making a function static limits its scope. Due to this, you can think of a static function as of  "private" function in other programming languages. It's commonly believed, that such functions shouldn't be tested, as they are not visible outside and can't be called elsewhere. However, as some projects (e.g. GNU Coreutils) tend to implement the main functionality inside static functions, UnitTestBot gives an opportunity to test them as well.

### Verbose formatting

**Expected value format**: `boolean (checkbox)`;

**Default value**:  `False`;

When set to `True` UnitTestBot generates tests in accordance verbose formatting,
otherwise the tests are generated in a simpler form and take less space (lines of code).

### Error Mode

**Expected value format**: `string (dropdownlist)`;

**Default value**:  `Failing`;

Values are selected from the DropDownList and affect the generation of error tests:
* `Failing` error tests fail then run.
* `Passing` error tests pass checks, by wrapping function calls with `EXPECT_ANY_THROW` and `ASSERT_DEATH`


## Stubs

### Use Stubs

**Expected value format**: `boolean (checkbox)`;

**Default value**: `False`;

When set to `True`, UTBot will use generated stubs from `<testsDir>/stubs` folder instead of real files.

## Visual

### Show Test Results

**Expected value format**: `boolean (checkbox)`;

**Default value**: `True`;

When set to `True`, the results of the run tests are displayed on the left side of the test headers.

> It's recommended to set given preference to `False` in case you use a separate test runner extension for Visual Studio Code.

## Advanced

### Enable Developer Mode

**Expected value format**: `boolean (checkbox)`;

**Default value**:  `False`;

Enables hidden developer commands useful for debug.

### Use Deterministic Searcher

**Expected value format**: `boolean (checkbox)`;

**Default value**:  `False`;

Use deterministic searcher to traverse bitcode in the same way every time. It may significantly slow down tests
generation.

### Timeout Per Function

**Expected value format**: `number, that represents seconds`;

**Default value**: `30`;

Maximum time (in seconds) is allowed for generation tests per function. Set to `0` to disable it.

### Timeout Per Test

**Expected value format**: `number, that represents seconds`;

**Default value**: `0`;

Maximum time (in seconds) allowed for a single test being run. After that, the test is automatically cancelled. The
option can be used if some of the generated tests force the user code to hang; in such a
case, [Run All Tests and Show Coverage](run-generated-tests) option will also hang. However, if the timeout for test is
specified, hanging tests will be cancelled silently and the coverage will be shown. Set to `0` to disable it.

# Formatting Tests

UnitTestBot supports two formatting styles for generated tests:

* **Short form**: so-called "one-liners", concise checks that are suitable for utility functions with many branches to
  cover;
* **Verbose form**: parameters declarations, expected and actual values, the function call are placed on separated
  lines (aka "Five Rules Standard"). Tests are easy to read and understand, but they occupy much more space in the code
  editor.

> ✔️ **Statusbar**
>
>    You can **switch** between modes using the corresponding control in the VS Code Statusbar.

> ✔️ **Independent formatting**
>
>    You can use different formatting for different files, it's not necessary to use the same style for all the source files in your project.

Below we attach the screenshots that show how the same tests look when they are generated with (and without) verbose
mode.


