# JSON support has been removed as of v1.6.5, and will likely not be re-added. If you are still using legacy versions of the plugin, the below information is still useful.

Hi everyone! With version 1.4 comes a new JSON format for HoneypotBlocks, and it's crucial you update that file manually in order to support this. I unfortunately cannot do this within the plugin due to me not being able to guess where you blocks are. Luckily, it's very simple :)

# From 1.3 to 1.4.1
Here is an example JSON entry from Honeypot version 1.3:

`[{"coordinates":"-208, 64, -594","action":"notify"}]`

And here is an example from Honeypot version 1.4.1:

`[{"coordinates":"world -208, 64, -594","action":"notify"}]`

Can you spot the difference? If you said the coordinates are different, you'd be correct! You simply need to manually add your world name to the beginning of each block coordinates. You can do this with any text editor. I recommend [this site](https://jsoneditoronline.org/) for ease of use, however. Just add the world name (If you're unsure, it's usually the name of the folder in your server's root directory) in front of your coordinates with a space after it. This is case sensitive! Once you do that, save the file and run /honeypot reload in game or in console. Your honeypot blocks will be functioning again!

# From 1.4 to 1.4.1
This update comes 1 day after the release of 1.4 so hopefully no one has updated yet. I didn't catch this bug until yesterday, and for that I'm very sorry. If you need help updating your database, let me know via a discussion and I'll be glad to take care of that for you.

Here is an example from 1.4

`[{"coordinates":"-208, 64, -594","action":"notify","worldName":"world"}]`

And here is an example from Honeypot version 1.4.1:

`[{"coordinates":"world -208, 64, -594","action":"notify"}]`

SQLite uses a composite key, so it can have the worldName and coordinates separate. However, GSON was never meant to be used as a database, it is simply a serializer/deserializer. The way I have this plugin written, it uses `for` loops to do data lookups within an array that is populated during plugin load with the data contained within the JSON file. This is pretty inefficient and why I don't like my implementation of JSON, and why SQLite is now the default. The best way I figured to handle having one key for use with the `for` loop is to have the composite key combined into one field when using JSON, hence why the world name is now being prepended to the coordinates, and why you need to manually adjust your database. 