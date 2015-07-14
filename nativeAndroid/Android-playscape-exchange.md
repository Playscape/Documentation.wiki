Now that your game builds and runs place a button (or a menu item) that activates the catalog of Playscape Exchange. We recommend adding the button in the main menu, where it gets enough exposure, but doesn't break the flow of the game.

At the top of your source file add the following
```java
import com.playscape.exchange.ExchangeManager;
```

Then, where the your code handles the click operation add the following call to display the catalog
```java
ExchangeManager.getInstance().showCatalog();
```
