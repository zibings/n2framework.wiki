[[Back|PHP-Home]]

## Contents

* [Chains And Nodes](#chains-and-nodes)
* [The Pieces](#the-pieces)
  * [Dispatches](#dispatches)
  * [Nodes](#nodes)
  * [Chains](#chains)
* [A Brief Example](#a-brief-example)
* [Conclusion](#conclusion)

### Chains And Nodes
N2f utilizes the concept of chains and nodes for its event system.  We believe the terminology makes it easier to visualize the way we see systems being built across layers (and even languages).

### The Pieces
The three pieces that we utilize for events within N2f are as follows:

* Chain - A chain is nothing more than a collection of one or more nodes that have been linked together.
* Dispatches - Dispatches are collections of information that nodes receive from a chain and are able to process.
* Nodes - Nodes are processors, able to link into a chain alongside other nodes and process Dispatches.

When chains are created with one or more nodes, the act of sending a dispatch along that chain is called 'traversal' within N2f.  Dispatches can be marked as 'consumable' in order to allow a node to stop traversal of a chain, also known as 'consuming' the Dispatch.  Finally, dispatches can receive result information from nodes and can even be marked as 'stateful' to retain a collection of multiple results.

#### Dispatches
One way to imagine a Dispatch is to think of a medical chart.  A patient may go through multiple doctors and nurses, but their medical charts travel with them gaining new information along the way to add to their history.

Dispatches in N2f are classes that implement the `\N2f\DispatchBase` abstract class.  They must provide an `Initialize()` method which marks themself as 'valid' before they can be used in a chain traversal.

```php
class MyDispatch extends \N2f\DispatchBase {
	public $MyName;

	public function Initialize($Input) {
		$this->MyName = "Andrew";

		$this->MakeValid();

		return;
	}
}
```

#### Nodes
Following along with our medical chart example above, nodes would be the equivalent of the nurses and doctors who look at the charts and help the patient stay healthy.

Nodes in N2f are classes that implement the `\N2f\NodeBase` abstract class.  They must provide a `Process()` method that receives `$Sender` and `$Dispatch` arguments.  Additionally, before a node can be used in a chain, it must set its own key and version settings.  This ensures that proper logging is possible from within the chain.

```php
class MyNode extends \N2f\NodeBase {
	public function __construct() {
		$this->SetKey('MyNode')->SetVersion('1.0');

		return;
	}

	public function Process($Sender, \N2f\DispatchBase &$Dispatch) {
		echo($Dispatch->MyName . "\n");

		return;
	}
}
```

#### Chains
The final piece in the puzzle is the one where we've done the most work for you.  For the purpose of our medical example, consider a chain to be little more than the clipboard that the patient's medical records are carried on between each nurse and doctor.

We have created a `ChainHelper` class that offers a simple way of building chains and sending dispatches along them.

```php
// A normal chain that takes multiple nodes and doesn't produce debug info
$Chain = new \N2f\ChainHelper();

// A chain that takes only one node, also called an 'event' chain
$Chain = new \N2f\ChainHelper(true);

// A chain that takes multiple nodes and produces debug info
$Chain = new \N2f\ChainHelper(false, true);
```

### A Brief Example
Using the simple pieces we've made above, you can create a basic chain and send it information by doing the following:

```php
// Create our chain and add our node to it
$Chain = new \N2f\ChainHelper();
$Chain->LinkNode(new MyNode());

// Create and initialize our dispatch
$Dispatch = new MyDispatch();
$Dispatch->Initialize(null);

// Traverse the chain
$Chain->Traverse($Dispatch);

// Output: "Andrew\n"
```

### Conclusion
That's it!  Chains and nodes can be much more interesting than what we've shown here, but for now we'll keep the sample short and sweet.  In the meantime, feel free to check out the rest of our documentation for more in-depth explanations and tutorials.