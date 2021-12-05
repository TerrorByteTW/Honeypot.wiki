Hi everyone! With version 1.4 comes a new JSON format for HoneypotBlocks, and it's crucial you update that file manually in order to support this. I unfortunately cannot do this within the plugin due to me not being able to guess where you blocks are. Luckily, it's very simple :)

Here is an example JSON entry from Honeypot version 1.3:

`[{"coordinates":"-208, 64, -594","action":"notify"}]`

And here is an example from Honeypot version 1.4:

`[{"coordinates":"world -208, 64, -594","action":"notify"}]`

Can you spot the difference? If you said the coordinates are different, you'd be correct! You simply need to manually add your world name to the beginning of each block coordinates. You can do this with any text editor. I recommend [this site](https://jsoneditoronline.org/) for ease of use, however. Just add the world name (If you're unsure, it's usually the name of the folder in your server's root directory) in front of your coordinates with a space after it. This is case sensitive! Once you do that, save the file and run /honeypot reload in game or in console. Your honeypot blocks will be functioning again!