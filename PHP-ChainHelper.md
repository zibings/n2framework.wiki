[[Home|PHP-Home]] &raquo; [[Helpers|PHP-Helpers]]

## Contents

* [Purpose](#purpose)
* [Code Docs](#code-docs)
* [Basic Usage](#basic-usage)
* [Events](#events)

### Purpose
The `ChainHelper` class is one of the core pieces of N2f, providing a simple platform by which multiple nodes (classes extending `\N2f\NodeBase`) can be linked together and dispatches (classes extending `\N2f\DispatchBase`) can be sent along the linked nodes for processing.

### Code Docs
Automatically generated documentation for `ChainHelper` is available here:

http://n2framework.com/phpDoc/v2.0.1/classes/N2f.ChainHelper.html

### Basic Usage
Creating chains is simple, provided you've already created a dispatch and nodes to process them:

```php
// Create chain
$Chain = new \N2f\ChainHelper();

// Add a pair of nodes for this chain
$Chain->LinkNode(new MyFirstNode());
$Chain->LinkNode(new MySecondNode());

// Create an initialize dispatch
$Dispatch = new MyDispatch();
$Dispatch->Initialize(null);

// Send the dispatch down the chain
$Chain->Traverse($Dispatch);

// Now the dispatch has been processed by both
// the MyFirstNode and MySecondNode nodes
```

### Events
A `ChainHelper` can be used as an event by supplying `true` to the first parameter of the constructor.  The effect this has on the `ChainHelper` is that it only allows one node to process dispatches at a time:

```php
// Create chain
$Chain = new \N2f\ChainHelper(true);

// Add a pair of nodes for this chain
$Chain->LinkNode(new MyFirstNode());
$Chain->LinkNode(new MySecondNode());

// Create an initialize dispatch
$Dispatch = new MyDispatch();
$Dispatch->Initialize(null);

// Send the dispatch down the chain
$Chain->Traverse($Dispatch);

// Now the dispatch has been processed by only
// the MySecondNode node
```