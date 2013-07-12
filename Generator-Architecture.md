### Status

The current state of this document is the result of a 07/11/2013 meeting between Tim Riot, Dennis Kehrig, and Joel Brandt.

### Overview

The Generator core is a Node.js library that communicates with Photoshop over KVLR and exposes an event-based API to Generator plug-ins. Photoshop will ship with a built-in Generator core and one (or more) plug-ins, as well as with the necessary Node runtime and dependencies to launch Generator.

The built-in Generator will be disabled by default. There are a number of ways that it can become enabled, detailed below.

The built-in Generator core will run in a Node process that is exec'ed by Photoshop, and that communicates over pipes (anonymous pipes on Mac, named pipes on Windows). The FDs/names for these pipes will be passed on the command line.

### Multiple generators

Besides the built-in, pipe-based Generator, multiple other Generators can connect via TCP/IP at the same time without stopping other existing Generator processes from running. This is is intended to support two workflows: 1.) third-party development of new plug-ins, and 2.) running of plug-ins from the command line as part of "build processes" for Web designers and developers.

Allowing multiple Generators is necessary because some plug-ins may require a newer version of Generator (or the Node runtime) to run. At the same time, built-in plug-ins may be incompatible with the new version of Generator. It would be confusing to the user if built-in features went away because of an external event, and it would be frustrating to the user if they could not use both built-in and third-party features at the same time. Moreover, we cannot _prevent_ users from creating multiple _external_ Generator processes (because KVLR supports multiple connections). So, it is beneficial to support it explicitly.

### Plug-Ins

Each Generator plug-in will be in its own folder, and that folder must be a valid node module (i.e. the folder must have a package.json file that defines a "main" javascript file). Optionally, the package.json file can define what versions of Generator it is compatible with using the "engines" property with the "generator-core" sub-property:

```json
{
  "name" : "generator-my-awesome-plugin",
  "main" : "main.js",
  "engines" : {
    "generator-core" : ">=0.1.0"
  }
}
```

#### Plug-in locations

For Photoshop to automatically discover plug-ins, they must be placed in one of two locations:

1. Plug-ins that _ship with_ photoshop will be placed inside a "Generator" folder inside the built-in Plug-ins directory (i.e. "Required/Plug-ins/Generator" inside the App bundle on mac).

2. Third-party Plug-ins that are intended to be run in the built-in Generator will be placed (by the user) inside a "Generator" folder inside the third-party plugins folder (i.e. "Plug-ins/Generator" inside the "Applications/Adobe Photoshop CC" folder on mac). When Photoshop ships, it will ship with an empty "Generator" subfolder inside the third-party Plug-ins folder (just as we currently ship with an empty "Panels" subfolder).

Plug-ins that _ship with_ photoshop will contain a generator.jsx file that is read by PS at PS startup. This will be used to build the "Generate" menu for built-in features when Generator has not yet been enabled (and isn't running). This is described in more detail in the "menu" section below.

### Generator connection, initialization, and shutdown

The built-in generator will communicate over pipes (where the FDs/names of those pipes are passed on the command line). All other generator processes will communicate over TCP sockets (so the user must enable remote connections). Thus, all Generator processes will be in 1:1 correspondence with a KVLR connection (either pipe-based or socket-based).

After a Generator process starts up, it will send a command to Photoshop to say that it is a generator process. This command is sent after ALL initialization (including menu setup) is done, so that Photoshop knows Generator is fully ready to handle events. (**Open Question:** Is this "nodeConnection" or something new? Shouldn't "networkSubscribeEvent" indicate readiness to receive events? )

When Photoshop quits, all registered Generator KVLR connections should be sent a "Photoshop is closing soon" event. (**Open Question:** What is this event? And how do you sign up for it, if needed? )

### Enabling/disabling built-in Generator

The state of Generator after shipping Photoshop is considered "undefined" (meaning that the user has not _explicitly_ enabled or disabled Generator). In the "undefined" state, Generator is not running. Other possible states are "disabled" and "enabled". Photoshop will only start Generator automatically in the "enabled" state. The state is persistent across Photoshop restarts.

There are three ways to enable Generator:

1. When Generator is in the "undefined" state, if the user puts anything into the folder for third-party Generator plugins and (re)starts Photoshop, Generator will be automatically enabled. 

2. Checking one of the menu items provided by built-in Generator plugins (if Generator is in state "undefined" or "disabled")

3. Checking "Enable Generator" in the Plug-Ins preferences panel and clicking OK

(**Open Question:** What about launching upon open of a document with generator meta data? )

When Generator gets enabled, Photoshop launches the built-in Generator. When Photoshop launches and Generator is enabled, the built-in Generator is launched as well.

When shutting down Photoshop, all Generator instances (KVLR connections) should be sent an event to inform them.

When disabling the built-in Generator or shutting down Photoshop, the built-in Generator needs to be terminated. Photoshop should first send an event to Generator (either about it being disabled, or the shutdown event mentioned above), and wait at least one second before killing the process if Generator fails to exit on its own.

### Menus

Every Generator process that is connected to Photoshop will get its own section in the "Generate" menu (with the sections separated by a menu separator bar). In the typical case, there will only be one section (for the built-in Generator) and possibly one section for a Generator that was launched from the command line.

Menu sections will have a 1:1 mapping with KVLR connections (and Generator processes). Whenever a request to add a menu item comes over a KVLR connection, that menu item will be added to the appropriate section. Whenever a menu is picked by the user, that event will ONLY be sent to the matchking KVLR connetion. Finally, when a KVLR connection closes, the menu section for that connection should go away.

The menu section for the built-in generator will be special in a number of ways:

1. It will always be the first menu section.

2. When the built-in generator is disabled, the menu will _still_ be populated with a "dummy" menu. In this case, Photoshop will use generate.jsx files (which will ONLY exist in the plugins we ship by default) to create menu entries for the built-in features. When one of these menu items is chosen (while the built-in generator is disabled) then the built-in generator will be enabled (and the checkbox checked in preferences), Generator will be started, and the built-in generator process will send the necessary commands to re-create (replace) the "dummy" menu. If the user later disables Generator, then the first menu section will be reset to the "dummy" menus.

3. When a "dummy" menu item is chosen Photoshop will cache the menu events until the built-in Generator launched, initialized, and has replaced its menu items. After all of this, the menu events will be sent to that Generator process (KVLR connection)

**Open question:** How do we know when PS can stop caching menu events if the menu event subscription never happens? Can we flush them at some point?  (e.g. the "generator-is-ready" command from above in the init section).  Will there be a timeout?

When the built-in Generator is enabled, then Generator will handle the creation of all menus (for both built-in and third-party-installed plugins). Scanning of the generate.jsx files will not be done.

**Note:** Menus for third-party plugins will NOT be displayed if the user has _explicitly_ disabled Generator in the preferences. This is by design.

Photoshop does not check or uncheck any menu items by itself. If the user selects an item in the File > Generate menu, an event is sent to the Generator instance that created the menu item, and the corresponding Generator plugin is responsible for checking/unchecking it. (Along similar lines, plugins may disable or enable menu items in their section at any time.)

### Potentially bad interaction with other PS features

Since Photoshop has no way of knowing when Generator plug-ins are done handling any event or state change, they should not perform any actions during batch processes (and possibly in other situations). For this to work, Photoshop needs to send an event to running Generator instances before and after such times. For example, we could have a "GeneratorUnsafe" and "GeneratorSafe" KVLR event.

**Open question:** What are all of the situations where we need to send GeneratorUnsafe/GeneratorSafe events? Batch processing is one.

During such times, the Generator core will (by default) 1. stop forwarding events from the core to any plug-ins and 2. will return errors to any plug-ins that request to send commands to Photoshop. Plug-ins will be notified about the suspension, allowing them to stop ongoing operations. Afterwards, they will be told to again reset their state. This is necessary since batch operations may have modified the document in the mean time. It will be possible for plugins to explicitly request that they receive events and are able to send commands during "GeneratorUnsafe" times. (For example, this might be useful to create a generator plugin that simply logs everything that happens in Photoshop.)

Photoshop stores up events until the current PS event/command is done processing.  That currently includes batch actions (actions are a single command). This is (partly) a performance issue, we don't want to be building/diffing for the event messages at every transient change to the document.  We could modify this somewhat (for example, sending events after each action step), but we need to limit the time PS processes event somehow.

### Localization

The Generator core will provide an API for accessing Photoshop's locale. It will be up to plug-in developers to decide if/how they handle localization for both menus they create and any other UI.

**Open question:** Will the generator.jsx file for "dummy" menus also be used for localization? If so, how does this work?

Any plugin we ship will have its generator.jsx checked into perforce and have localizable strings in $$$/ZString format. They are then picked up by an automated scan of the perforce source tree, and placed in a list for our translators and they build dictionary files we ship with Photoshop. From the above, third party plugins don't use generator.jsx. Their menus will be built by the plugin, and localization happens in whatever fashion the plugin chooses.

### Location of Node executable, convert executable and core generator code

The node executable should be renamed to Generator-node on Mac and Generator-node.exe on Windows, and placed in the same folder as the Photoshop executable. The convert executable should also be in this folder. Generator contains a KVLR command that retrieves the path of the Photoshop executable, so it will use this to find the location of the convert executable.

The generator-core code can go any reasonable place. It might make sense for it NOT to be in the Plug-ins folder. (Maybe just in the "Required" folder in the mac bundle?). It is probably a good idea to *not* put the built-in plugins INSIDE the generator-core folder. This will provide a cleaner separation for node dependencies.

**Open Question:** Where should the generator-core code live in the PS tree?