[[Home|PHP-Home]] &raquo; [[Helpers|PHP-Helpers]]

## Contents

* [Purpose](#purpose)
* [Code Docs](#code-docs)
* [Status Indication](#status-indication)
* [Messages & Results](#messages--results)

### Purpose
The `ReturnHelper` class is a way of providing more detailed return information from function or method calls.  This is used throughout various parts of the framework.

### Code Docs
Automatically generated documentation for `ReturnHelper` is available here:

http://n2framework.com/phpDoc/v2.0.1/classes/N2f.ReturnHelper.html

### Status Indication
When using a `ReturnHelper`, the status of the operation is determined by setting the helper to be either 'Good' or 'Bad':

```php
// A very basic function to check a number
function IsOdd($Number) {
	$Ret = new N2f\ReturnHelper();

	if ($Number % 2 != 0) {
		$Ret->SetGood();
	} else {
		$Ret->SetBad();
	}

	return $Ret;
}

$OddCheck = IsOdd(5);

if ($OddCheck->IsGood()) {
	// we've got an odd number
}
```

### Messages & Results
The real power of a `ReturnHelper` is in the ability to provide extra data (or results) and a description of what has happened within the function/method:

```php
// A less basic function to check a number
function IsOdd($Number) {
	$Ret = new N2f\ReturnHelper();

	if ($Number < 0) {
		$Ret->SetBad();
		$Ret->SetMessage("We do not allow computation against negative integers.");
	} else if ($Number % 2 != 0) {
		$Ret->SetGood();
		$Ret->SetResult($Number % 2);
	} else {
		$Ret->SetBad();
	}

	return $Ret;
}

$OddCheck = IsOdd(5);

if ($OddCheck->IsGood()) {
	// we've got an odd number

	// pull out the remainder of $Number % 2
	$Remainder = $OddCheck->GetResults();
} else {
	if ($OddCheck->HasMessages()) {
		// loop through messages from $OddCheck->GetMessages()
	}
}
```