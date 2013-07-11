## Purpose

The goal of this document is to describe the desired end-user experience for Generator. We want to cover both the "I installed PS and just want to use the built-in features that happen to use Generator" and "I want to run Generator from the command line and install plugins via npm" use cases.

The document should cover both the user experience of these things and high-level technical issues associated with implementing those user experiences.

## Status

This is a very early draft. Right now, it contains unreviewed notes that Joel jotted down, which were subsequently butchered by Tim.

## Use case 1 - Using "default" Generator

1. Users enable Generator either by selection of any of the submenus under File -> Generate or by clicking on the "Enable Generator" checkbox in the Preferences panel. After they enable it, Generator will always be started by PS at PS launch. Generator will communicate with PS over pipes. (Having KVLR Remote connections enabled will *not* be necessary.)
2. On first launch of PS, the "Generate" menus are populated by PS, from the Generator default plug-in and third party plug-in folders. Selection of any of the submenu items under File -> Generate will enable Generator and whatever plug-in was selected. 
3. While the Generator process is running it will populate the contents of the "Generate" menu. Generator can change the contents of the menu at any time, as well as set enabled/disabled and checked/unchecked states of menu items.
4. When PS launches Generator, it will give Generator a list of paths to scan for plugins. Generator will load any Generator plugins it finds at those paths. This way, users can install Generator plugins simply by placing a folder in a specific location.
5. If the Generator process launched by PS crashes, then PS will show an error message and state that the user should save his or her work and restart Photoshop. If we can determine what plugin crashed Generator, we should write a log somewhere and / or disable the plugin. A log would be useful.

## Use case 2 - Launching Generator from command line

1. To use generator from the command line, the user must enable remote KVLR connections via the "Enable Remote Connections" preference.
2. User installs "generator-cli" globally on their system with ```npm install -g generator-cli``` or by cloning the generator-core github repo and running ```npm install```. This installs all necessary dependencies. Then, they can install any plugins in any folder they want (either using npm or simply downloading them).
3. User launches generator with the command line ```generator -f [folder with plugin]```. Multiple folders can be specified with multiple ```-f``` options.
4. If a launched-by-PS Generator process exists, then PS shuts down this process when a new Generator connects. The old "Generate" menu is cleared when the launched-by-PS process is shut down.
5. The new Generator process is responsible for the contents of the "Generate" menu. If this process dies/crashes (detectible on the PS side when the KVLR connection closes), then PS should clear the menu.
6. PS does *not* launch a new Generator process if the user has ever (during this PS session) started a Generator process from the command line.

## Use case 3 - My friend gave me a plug-in and I want to use it

1. To use a plug-in drop it into the Generator folder located in the third party plug-ins folder.


## Other things to consider

1. Do we want a way for the user to install a new Generator core into photoshop (that is then launched by PS)? One possibility would be to have the user put a Generator directory in the third-party plugins folder. If PS sees this, it launches that Generator. If not, it launches the Generator in the "Required" plugins folder.

