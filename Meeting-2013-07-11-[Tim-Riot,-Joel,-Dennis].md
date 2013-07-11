### Multiple generators

Besides the built-in, pipe-based Generator, multiple other Generators can connect via TCP/IP at the same time without stopping other existing Generator processes from running. This allows plugins that require a newer version of Generator to run at the same time as plugins that would not work with the newer version. This is not possible if only one Generator can be active at any given time.

### Enabling/disabling built-in

The state of Generator after shipping Photoshop is considered "undefined". Other possible states are "disabled" and "enabled". Photoshop will only start Generator automatically in the "enabled" state. The state is persistent across Photoshop restarts.

There are three ways to enable Generator:

1. Putting anything into the folder for third-party Generator plugins and (re)starting Photoshop (only with Generator state "undefined", i.e., after shipping)
2. Checking one of the menu items provided by built-in Generator plugins (Generator state "undefined" or "disabled")
3. Checking "Enable Generator" in the Plug-Ins preferences panel and clicking OK

When Generator gets enabled/disabled, Photoshop launches/terminates the built-in Generator. When Photoshop launches and Generator is enabled, the built-in Generator is launched as well.

### Menus

All items in the File > Generate menu will always be enabled (i.e., they are clickable). Generator plug-ins that we ship with Photoshop will contain a generate.jsx that Photoshop uses to populate the File > Generate menu when the built-in Generator isn't running. Otherwise they will be provided by the built-in Generator, which will also create entries for any Generator plug-ins in the third-party Plug-Ins folder.

Groups of menu items provided by different Generator instances are separated from each other by a horizontal line. If a Generator instance terminates, the respective menu items and separator line (if any) are removed by Photoshop. For the built-in Generator (when disabling it or in case of a crash), Photoshop then uses the generate.jsx files again to restore the entries for the Generator plugins shipped with Photoshop.

Photoshop does not check or uncheck any menu items by itself. If the user selects an item in the File > Generate menu, an event is sent to the Generator instance that created the menu item, and the corresponding Generator plugin is responsible for checking/unchecking it. For items that belong to the the built-in Generator, Photoshop will cache the menu events until the built-in Generator is running and has set its menu items, and then send the events.

### Plug-Ins

### Persistence

### Conflicts
