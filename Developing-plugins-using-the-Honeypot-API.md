To develop with the Honeypot API, you first need to add the Honeypot plugin as a dependency. To do this:
* You must have a basic knowledge of Maven
* You must have a Maven project

First, add the following Maven repository, if not already added:
```xml
<repositories>
  <repository>
    <id>sonatype</id>
    <url>https://s01.oss.sonatype.org/content/groups/public/</url>
  </repository>
</repositories>
```

Next, add the Honeypot API as a dependency for your plugin
```xml
<dependencies>
  <dependency>
    <groupId>org.reprogle</groupId>
    <artifactId>honeypot-api</artifactId>
    <version>2.0.2</version>
  </dependency>
</dependencies>
```

Shading is not necessary as the Honeypot Core is required for use with this API. You will need to either [depend or softdepend](https://www.spigotmc.org/wiki/plugin-yml/#optional-attributes) Honeypot in your plugin.yml.

For now, the API only includes 7 events. However, it's as easy to use as this!

```java
package me.terrorbyte.test;

import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

import me.terrorbyte.honeypot.api.events.HoneypotPrePlayerBreakEvent;

public class Test extends JavaPlugin implements Listener {
    
    public Test plugin;

    @Override
    public void onEnable(){
        plugin = this;
        this.getLogger().info("Enabling!");
        this.getServer().getPluginManager().registerEvents(this, this);
    }

    @Override
    public void onDisable(){
        this.getLogger().info("Disabling!");
    }

    @EventHandler
    public static void HoneypotPrePlayerBreakEvent(HoneypotPrePlayerBreakEvent event) {
        event.getPlayer().sendMessage("You threw the event!");
    }
}
```