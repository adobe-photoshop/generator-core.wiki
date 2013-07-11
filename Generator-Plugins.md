* Plug-ins should have an ID, like "com.adobe.web-assets"
* If there is a plug-in with ID A in the built-in Plug-Ins folder, and another one with the same ID in the third-party Plug-Ins folder, the latter should be executed, not the former
* If there are two or more plug-ins with the same ID in the same Plug-Ins folder, the first one (alphabetically) should be executed, not the other ones
* The plug-in ID is independent of the menu name, as a plug-in may not have any menu item, or multiple menu items
* Meta data for plug-ins should be stored using their respective IDs