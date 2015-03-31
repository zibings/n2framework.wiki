[[Back|PHP-Home]]

## Folders
The entire core and extensions for N2f live within a single folder called `N2f`.  Inside of this folder, you will see the following folders:

* `~N2f\Core` - Contains all class files for the N2f system, as well as a template folder to help with generation of extensions.
* `~N2f\Core\BaseClasses` - All of the abstract base classes used for polymorphism within the system.
* `~N2f\Core\Dispatches` - All of the dispatch classes provided by default within the system.
* `~N2f\Core\Helpers` - Helper classes that are used by the system (`ChainHelper`, `ConsoleHelper`, `JsonHelper`, etc).
* `~N2f\Core\Nodes` - All of the node classes provided by default within the system.
* `~N2f\Core\Templates` - All templates used by the default system.
* `~N2f\Extensions` - Contains all extensions to the system.
* `~N2f\Includes` - Contains various utility files (constants, functions, etc) and the core config file once generated.
* `~N2f\ThirdParty` - Destination for any libraries included through Composer.