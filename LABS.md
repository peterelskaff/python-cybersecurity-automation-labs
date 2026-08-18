# Detailed Lab Descriptions

## Lab 01 - Practice Writing Python Code

**Purpose:** Build familiarity with a notebook environment and the basic structure of Python code.

**Work completed:**

- Used Markdown and code cells in a notebook.
- Added code comments to document intent.
- Used `print()` to display security-focused messages.
- Combined multiple statements into a single executable workflow.

**Skills demonstrated:** Python syntax, notebook navigation, comments, strings, and console output.

[Open the completed lab](labs/01-python-notebook-basics.pdf)

## Lab 02 - Assign Python Variables

**Purpose:** Represent information used in a login-monitoring workflow with appropriate Python data types.

**Work completed:**

- Stored a device ID, approved usernames, login thresholds, attempt counts, and login status in variables.
- Used `type()` to inspect strings, lists, integers, and Boolean values.
- Compared current login attempts with an allowed maximum.
- Observed how reassignment changes program state and Boolean results.

**Skills demonstrated:** Variables, assignment, strings, lists, integers, Booleans, type inspection, and comparison operators.

[Open the completed lab](labs/02-python-variables-and-data-types.pdf)

## Lab 03 - Create a Conditional Statement

**Purpose:** Automate security decisions using conditional logic.

**Work completed:**

- Evaluated whether an operating system required an update.
- Checked whether a username appeared in an approved-user list.
- Evaluated whether a login occurred during organization hours.
- Combined multiple requirements with logical operators to produce a single access decision.

**Skills demonstrated:** `if`, `elif`, `else`, equality and membership checks, Boolean conditions, and logical `and`.

[Open the completed lab](labs/03-conditional-statements.pdf)

## Lab 04 - Create Loops

**Purpose:** Automate repetitive security and administrative tasks.

**Work completed:**

- Repeated connection-status messages with `for` and `while` loops.
- Iterated through collections of IP addresses and evaluated allow-list membership.
- Practiced loop-control logic for activity requiring further investigation.
- Generated a sequence of employee IDs and displayed a threshold alert.

**Skills demonstrated:** `for`, `while`, `range()`, list iteration, membership tests, counters, and nested conditionals.

[Open the completed lab](labs/04-loops-and-iteration.pdf)

## Lab 05 - Define and Call a Function

**Purpose:** Turn repeated analyst tasks into reusable Python functions.

**Work completed:**

- Defined and called a reusable security-alert function.
- Combined functions with loops.
- Iterated through a list of approved usernames.
- Built a formatted string from list elements for clearer output.

**Skills demonstrated:** Function definition and invocation, reusable logic, local variables, list traversal, string concatenation, and output formatting.

[Open the completed lab](labs/05-functions.pdf)

## Lab 06 - Create More Functions

**Purpose:** Analyze failed-login patterns and encapsulate the analysis in reusable functions.

**Work completed:**

- Sorted monthly failed-login totals and identified high values.
- Used built-in functions to locate the maximum number of failed attempts.
- Defined a parameterized function to compare current login activity with a daily average.
- Returned a login ratio and used it to trigger an investigation alert.

**Skills demonstrated:** Built-in functions, parameters, arguments, arithmetic, return values, ratios, and alert conditions.

[Open the completed lab](labs/06-login-analysis-functions.pdf)

## Lab 07 - Work with Strings in Python

**Purpose:** Manipulate identifiers and URLs commonly encountered in security work.

**Work completed:**

- Converted numeric employee IDs into strings.
- Used string length and conditional logic to support ID standardization.
- Extracted individual characters and slices from device IDs.
- Located and extracted a domain extension and website name from a URL.

**Skills demonstrated:** Type conversion, `len()`, indexing, slicing, `.index()`, string concatenation, and conditional formatting.

[Open the completed lab](labs/07-string-processing.pdf)

## Lab 08 - Develop an Algorithm

**Purpose:** Build an access-control algorithm that verifies both a user and the device assigned to that user.

**Work completed:**

- Worked with synchronized username and device-ID lists.
- Added and removed user-device pairs as access requirements changed.
- Located a user's index and used it to retrieve the corresponding device.
- Packaged nested approval and device-matching logic inside a `login()` function.

**Skills demonstrated:** List methods, synchronized data, indexing, nested conditionals, functions, and multi-stage validation.

[Open the completed lab](labs/08-access-control-algorithm.pdf)

## Lab 09 - Use Regular Expressions to Find Patterns

**Purpose:** Extract security-relevant indicators from device and login logs.

**Work completed:**

- Imported Python's `re` module.
- Built patterns to identify device IDs associated with systems requiring updates.
- Used `re.findall()` to extract IP-address-like values from log data.
- Refined patterns to accommodate variable-length address segments while excluding oversized segments.
- Compared extracted addresses with a list of previously flagged addresses and produced investigation messages.

**Skills demonstrated:** Regular expressions, raw pattern construction, `re.findall()`, log parsing, list comparison, iteration, and indicator triage.

[Open the PDF version](labs/09-regular-expressions.pdf) · [Open the original HTML export](labs/09-regular-expressions-original.html)

## Lab 10 - Import and Parse a Text File

**Purpose:** Use Python file-handling techniques to prepare security logs and access-control data for analysis.

**Work completed:**

- Opened and read a login log with a `with` statement and `open()`.
- Stored file contents in a string and converted them into a list with `.split()`.
- Appended a new log entry to support further analysis.
- Created, wrote, reopened, and verified a text file containing approved IP addresses.

**Skills demonstrated:** File modes, context managers, `open()`, `.read()`, `.write()`, `.split()`, file append mode, and security-log parsing.

[Open the completed lab](labs/10-text-file-import-and-parsing.pdf)

## Lab 11 - Create Another Algorithm

**Purpose:** Automate maintenance of an IP allow list used to control access to restricted information.

**Work completed:**

- Read IP addresses from an allow-list text file.
- Converted the imported data from a string into a list.
- Removed addresses whose access had been revoked.
- Converted the updated list back into a string and rewrote the original file.
- Combined the full workflow into a reusable `update_file()` function.

**Skills demonstrated:** File parsing, list mutation, membership checks, iteration, `.split()`, `.join()`, file rewriting, functions, and access-control automation.

[Open the completed lab](labs/11-allow-list-update-algorithm.pdf)

## Lab 12 - Debug Python Code

**Purpose:** Diagnose and correct errors that could prevent security automation from running reliably.

**Work completed:**

- Corrected missing punctuation, delimiters, and parentheses that caused syntax errors.
- Fixed variable usage, indentation, and comparison logic in an approved-user check.
- Resolved an out-of-range list index exception.
- Repaired file-handling and string-method errors in an IP allow-list workflow.
- Corrected index-based logic that mapped operating systems to patch dates.

**Skills demonstrated:** Systematic debugging, syntax errors, exceptions, logic errors, indexing, indentation, method calls, and validation through repeated execution.

[Open the completed lab](labs/12-debugging-python-code.pdf)
