[[Home|PHP-Home]] &raquo; [[Helpers|PHP-Helpers]]

## Contents

* [Purpose](#purpose)
* [Code Docs](#code-docs)
* [CLI Modes](#cli-modes)
  * [Forced CLI](#forced-cli)
  * [Natural CLI](#natural-cli)
* [Input](#input)
  * [Input Existence and Comparison](#input-existence-and-comparison)
  * [Input Retrieval](#input-retrieval)
* [Output](#output)

### Purpose
The `ConsoleHelper` class tries to ease interaction with CLI (command line interface) invocations of N2f.  It offers a way to confirm if a request was done through CLI as well as methods for dealing with input and output.

### Code Docs
Automatically generated documentation for `ConsoleHelper` is available here:

http://n2framework.com/phpDoc/v2.0.1/classes/N2f.ConsoleHelper.html

### CLI Modes
`ConsoleHelper` provides two methods for verifying if a request has been made via CLI.  The `IsCLI()` and `IsNaturalCLI()` methods will both return whether or not the current request originated from a CLI environment.  The difference between the two lies in the ability to also 'force' CLI invocation be simulated.

#### Forced CLI
Force CLI is a way of telling the `ConsoleHelper` to pretend that the request originated from a CLI environment, no matter the request's true origin.  This is helpful for situations such as automation where a system might call itself to perform an action.  To force CLI, the optional third parameter is provided as `true`:

```php
$Ch = new \N2f\ConsoleHelper(2, array('update', 'my-module'), true);

if ($Ch->IsCLI()) {
	// this will execute no matter where the system is loaded
}
```

#### Natural CLI
Should your application require knowing when a request originated from CLI without being able to be forced, the `IsNaturalCLI()` method will ignore the forced CLI even if it is present.

```php
$Ch = new \N2f\ConsoleHelper(2, array('update', 'my-module'), true);

if ($Ch->IsNaturalCLI()) {
	// this will execute only if the system was truly loaded via CLI
}
```

### Input
Dealing with input from a CLI environment can be frustrating.  The `ConsoleHelper` attempts to simplify this with a few methods.

#### Input Existence and Comparison
When input comes in the form of arguments to a CLI invocation, `ConsoleHelper` will sort the arguments so they are easier to digest.  Let's assume we're calling N2f as such from the terminal:

`n2f-cli -debug -enable MyModule -comment "Enabling MyModule."`

Furthermore we will assume we're initializing our `ConsoleHelper` like so:

```php
$Ch = new \N2f\ConsoleHelper($argc, $argv);
```

Using the `Parameters()` method, we can get a quick dump of an associative version of what the `ConsoleHelper` sees based off of the supplied arguments:

```php
print_r($Ch->Parameters(true));

// Outputs:
// Array
// (
//     [n2f-cli] => 1
//     [debug] => 1
//     [enable] => MyModule
//     [comment] => Enabling MyModule.
// )
```

Obviously, we already have a useful way of determining what arguments were provided by using the array returned from the `Parameters(true)` call, but we can use `ConsoleHelper` to do a bit more work for us.

The `CompareArg()` method allows us to compare the value of arguments based on their key name (and can optionally ignore case sensitivity).

```php
if ($Ch->CompareArg('enable', 'MyModule')) {
	// executed because the 'enable' argument had a value of 'MyModule' in our example
}
```

The `CompareArgAt()` method allows us to not only compare values but confirm their order in the list of arguments.  This method compares the arguments in their raw form, not parsed to remove things such as equal signs or dashes.

```php
if ($Ch->CompareArgAt(3, '-enable')) {
	// executed because the 4th argument provided is in fact '-enable'
}
```

We can use the `HasArg()` method will check against the parsed parameter list (as returned from the `Parameters(true)` call) to see if an argument was supplied.

```php
if ($Ch->HasArg('disable')) {
	// not executed because we didn't include the 'disable' argument
}
```

Finally, we can use the `NumArgs()` method to determine the number of raw arguments supplied to the invocation.

#### Input Retrieval
Retrieving input during execution can help create interactive CLI applications for use by end-users.  `ConsoleHelper` provides two methods to aid input retrieval.

The `GetLine()` method allows retrieval of an entire line of input from a user.  The `Get()` method, on the other hand, allows retrieval of a specific number of characters of user input.  It is important to note that, unlike some languages, PHP does not immediately return execution back to the application when no newline has been entered, so any extra characters will need to be retrieved.

```php
$UserResponse = $Ch->GetLine();
```

### Output
Finally, `ConsoleHelper` provides two methods to help with console output, similar to the methods it provides for reading console input.

The `PutLine()` method adds a newline character (\n) to the end of the desired output, while the `Put()` method simply outputs what it is given and nothing more.

```php
$Ch->PutLine();
$Ch->Put("Your name was: ");
$Ch->Put($UserResponse);
$Ch->PutLine();

// Will output "Your name was: Name", assuming 'Name' was entered in the previous example
```