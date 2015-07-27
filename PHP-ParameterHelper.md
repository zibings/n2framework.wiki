[[Home|PHP-Home]] &raquo; [[Helpers|PHP-Helpers]]

## Contents

* [Purpose](#purpose)
* [Code Docs](#code-docs)
* [Scalar Types](#scalar-types)
* [Complex Types](#complex-types)

### Purpose
The `ParameterHelper` class attempts to provide basic sanitization for an array of inputs, such as those provided by a web request.

### Code Docs
Automatically generated documentation for `ParameterHelper` is available here:

http://n2framework.com/phpDoc/v2.0.1/classes/N2f.ParameterHelper.html

### Scalar Types
`ParameterHelper` provides methods for the scalar types available in PHP: Integers, floats, doubles, booleans, and strings.

```php
$Ph = new \N2f\ParameterHelper($_REQUEST);

// Retrieve a parameter as an integer
$AnInt = $Ph->GetInt('AnInt');

// Retrieve the parameter again, but with a default value
// in case it isn't present
$AnInt = $Ph->GetInt('AnInt', -1);
```

### Complex Types
Additionally, `ParameterHelper` has the `GetJson()` and `GetRaw()` methods to allow retrieval of more complex types from the parameters.  `GetJson()` will attempt to decode the parameter's value using `json_decode()`, and `GetRaw()` will not do any parsing.

```php
$MyParams = array('complexJson' => '{ "test": "value" }');
$Ph = new \N2f\ParameterHelper($MyParams);

// Returns an array from the JSON
$ArrVal = $Ph->GetJson('complexJson', true);

// Returns the JSON formatted string
$RawVal = $Ph->GetRaw('complexJson');
```