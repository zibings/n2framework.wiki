## Contents

* [Execution Modes](#execution-modes)
  * [CLI Request](#cli-request)
    * [Creating a Config File](#creating-a-config-file)
    * [Changing Config Values](#changing-config-values)

## Execution Modes
PHP N2f has different two major ways of being used:

* CLI (Command Line Interface) Request
* Web Request

We have provided a file to get you started with using N2f without having to learn the intricacies the system provides for configuration and execution.  That file, `N2f.php`, is called automatically by the `n2f-cli` files for CLI requests, and can be easily configured for use within a web request.

### CLI Request
When initiating execution of N2f through the command line, you will need to be sure you have PHP installed on your Operating System (which is outside of the scope of this document).  Provided you have setup PHP to run, starting execution of N2f from the command line is simple:

```
> n2f-cli
```

A fresh installation of N2f won't do much if you enter this command, but you can add new functionality by following our [[extension tutorial|PHP---Your-First-Extension]].

#### Creating a Config File

The first thing you'll need to do with your installation is create your config file:

```
> n2f-cli config
    
You are requesting to configure your installation.  Bully on you!

Answer the following prompts to create/update your instance configuration.

System Timezone [America/New_York]:
System Locale [en-US]:
System Charset [utf-8]: utf-16
Logging Level [N2F_LOG_ERROR]: N2F_LOG_DEBUG
Dump Logs [Y/n]:

Configuration file has been successfully saved.
```

Now you will see a new file called `N2f\Includes\N2f.cfg` which will look similar to this:

```json
{
    "version": "2.0.0",
    "timezone": "America/New_York",
    "locale": "en-US",
    "charset": "utf-16",
    "hash": "26cef0927a01eecef8fb5dc04e1261cddb94dad1",
    "logger": {
        "log_level": "N2F_LOG_DEBUG",
        "dump_logs": true
    },
    "extensions": [
        "SampleExtension"
    ]
}
```

#### Changing Config Values
To change the value(s) of the core config file, simply call `n2f-cli config` with the parameters you need to change from within the `N2f.cfg` file.  For example, changing the charset above to be 'utf-8' is as simple as the following command:

```
> n2f-cli config -charset utf-8

You are requesting to configure your installation.  Bully on you!

System charset successfuly set.

Configuration file has been successfully saved.
```

This results in the `N2f.cfg` file being updated accordingly:

```json
{
    ...
    "charset": "utf-8",
    ...
}
```