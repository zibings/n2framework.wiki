[[Home|PHP-Home]]

## Contents

* [What Is An Extension](#what-is-an-extension)
* [The Basic Extension](#the-basic-extension)
* [Creating An Extension](#creating-an-extension)
* [Creating A Node](#creating-a-node)
* [Conclusion](#conclusion)

### What Is An Extension
Extensions are the way to add functionality to an installation of N2f.  Using extensions you can create vastly different applications that all make use of N2f's core functionality.

### The Basic Extension
Every extension exists as a folder within the `N2f\Extensions` directory.  The basic extension has two files within its folder, both with the same name (but different extensions) as the name of the folder.  The first file is a .cfg file, which holds the JSON configuration values of the extension, and the second file is a .ext.php file which holds a receiver class.  An example extension named 'TheExtension' would have the following folder structure, as an example:

```
N2f\Extensions\TheExtension
N2f\Extensions\TheExtension\TheExtension.cfg
N2f\Extensions\TheExtension\TheExtension.ext.php
```

`TheExtension.cfg` might look like this:

```json
{
	"name": "TheExtension",
	"author": "John Doe",
	"version": "1.0.0"
}
```

And the receiver class inside `TheExtension.ext.php` might start off looking like this:

```php
	class TheExtension extends N2f\ExtensionBase {
		public function Initialize(N2f\N2f &$N2f) {
			// Add initialization code here

			return;
		}
	}
```

### Creating An Extension
This may seem like a lot, so instead of making you remember all of this right out of the gate we've built a utility to help you get started.  As such, the shortest way to get started is to load up your root directory in your CLI program of choice, and enter the following command and answer the questions provided:

```
> n2f-cli extension -create MyExtension -enable

Answer the following questions to configure your new extension.

Extension Name [MyExtension]:
Extension Author: Andrew Male
Extension Version: 1.0

Successfully generated base files for MyExtension extension.
Successfully created and configured the MyExtension extension for use with the system.
```

The extension files will be created, and thanks to the `-enable` toggle that we added, it will also add the extension to the list of extensions automatically included by the core system during normal execution.

### Creating A Node
Now that we have our extension created, let's add something to actually handle execution.  N2f is built off of the concept of chains, nodes, and dispatches.  For the moment, just know that chains are a series of nodes that have been linked together, and nodes receive dispatches with information that are passed down the chain.  For more information, please see the section on [[chains and nodes|PHP-Chains-And-Nodes]].

In order to create a node, we will add the following class to our `MyExtension.ext.php` file:

```php
	class MyExtensionNode extends N2f\NodeBase {
		public function __construct() {
			$this->SetKey('MyExtensionNode')->SetVersion('1.0');

			return;
		}

		public function Process($Sender, N2f\DispatchBase &$Dispatch) {
			echo("Hello, World.\n");

			return;
		}
	}
```

This node doesn't do a whole heck of a lot, but it gets us to something that speaks when called.  The last piece we need to place in order to get this all to come together, is to tell N2f that the node should be included.  In order to do this, we will add another line to the receiver class that was generated for us:

```php
	class MyExtension extends N2f\ExtensionBase {
		public function Initialize(N2f\N2f &$N2f) {
			$N2f->LinkExecuteNode(new MyExtensionNode);

			return;
		}
	}
```

The new line is of course `$N2f->LinkExecuteNode(new MyExtensionNode);`, which makes our new `MyExtensionNode` available to N2f.  Now, when you execute `n2f-cli` from your CLI (or access the index.php page through HTTP), you will see "Hello, World." somewhere in the output (if you have other output appear it is because you still have the sample extension loaded via the `N2f.cfg` file).

### Conclusion
This may not seem like the most useful piece of code, but we have covered a large portion of the way the N2f system works.  For more information, please go read the other more in-depth tutorials from the [[main|PHP-Home]] page.