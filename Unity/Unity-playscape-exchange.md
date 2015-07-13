Now that your game builds and runs place a button (or a menu item) that activates the catalog of Playscape Exchange. We recommend adding the button in the main menu, where it gets enough exposure, but doesn't break the flow of the game.

At the top of your source file add the following
```C#
using Playscape.Catalog;
```

Then, where the your code handles the click operation add the following call to display the catalog
```C#
Catalog.get_Instance.showCatalog();
```
> **IMPORTANT NOTE:**
> - the ability to show Playscape Exchange catalog is supported on android only at time of writing, if used in iOS nothing will happen, the calls are NOOP.
