# HEADS UP!
GitHub Packages is currently not working. For whatever reason, the Action I was using broke and now it won't run. I don't know why, I don't know how. The error is very vague, and I cannot for the life of me get it working. One day it did, the next it didn't (Quite literally, it was working as of March 2nd, 2023 and as of today, March 5th, 2023, it's not). Please use JitPack or download the actual API files from the releases page. The GitHub instructions will remain here in case I get it working again.

To develop with the Honeypot API, you first need to add the Honeypot plugin as a dependency. There are two methods to do this: Jitpack and GitHub Packages. Jitpack compiles on the fly, while GitHub Packages are precompiled. GitHub Packages are also only updated each release, while Jitpack can compile the latest commits.

# Setting up your project

## Using Maven and Jitpack

Add the repo and the dependency to your `pom.xml`
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>
```

```xml
<dependencies>
  <dependency>
    <groupId>org.reprogle</groupId>
    <artifactId>honeypot</artifactId>
    <version>API_VERSION</version>
  </dependency>
</dependencies>
```

Replace the `API_VERSION` with the version of the API you want. You can also enter something like `[2.0.2.1,)` to use, at minimum, version 2.0.2.1 but try to use the latest available. If the version hasn't been built by Jitpack yet, then it may look like Maven will "freeze" on downloading. Don't worry! It's just building the API, and this may take a while (3-5 minutes).

## Using Maven with GitHub Packages

Add the repo and the dependency to your `pom.xml`

```xml
<repositories>
  <repository>
      <id>github</id>
      <name>GitHub TerrorByteTW Apache Maven Packages</name>
      <url>https://maven.pkg.github.com/TerrorByteTW/Honeypot</url>
      <releases><enabled>true</enabled></releases>
      <snapshots><enabled>true</enabled></snapshots>
  </repository>
</repositories>
```

```xml
<dependencies>
  <dependency>
    <groupId>org.reprogle</groupId>
    <artifactId>honeypot-api</artifactId>
    <version>API_VERSION</version>
  </dependency>
</dependencies
```

Replace the `API_VERSION` with the version of the API you want. You can also enter something like `[2.0.2.1,)` to use, at minimum, version 2.0.2.1 but try to use the latest available.

Add the authentication to the Package Registry in your global `settings.xml`:
`USER_HOME\.m2\settings.xml`
```xml
<servers>
  <server>
      <id>github</id>
      <username>YOUR_USERNAME</username>
      <password>YOUR_AUTH_TOKEN</password>
  </server>
</servers>
```

For more info on creating an auth token, see this article: [Creating a personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

Replace the `YOUR_AUTH_TOKEN` with a generated GitHub personal access token:
_GitHub > Settings > Developer Settings > Personal access tokens > Generate new token_.
The token needs at least the read:packages scope.

Shading is not necessary as the Honeypot Core is required for use with this API. You will need to either [depend or softdepend](https://www.spigotmc.org/wiki/plugin-yml/#optional-attributes) Honeypot in your plugin.yml.

# Demo Plugin
The API currently includes 7 custom event listeners, the storage managers and objects, and WorldGuard/GriefPrevention utilities. It's designed to hopefully be as easy to use as possible. This code is all you need to build a 100% functional plugin using the Honeypot API

```java
package me.terrorbyte.test;

import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

import org.reprogle.honeypot.api.events.HoneypotPrePlayerBreakEvent;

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

A [demo plugin is here](https://github.com/TerrorByteTW/HoneypotAPI-Test-Plugin) if you would like to check it out.

# JavaDocs
JavaDocs are available over at Jitpack: [View Honeypot JavaDocs](https://jitpack.io/com/github/TerrorByteTW/Honeypot/honeypot-api/latest/javadoc/)