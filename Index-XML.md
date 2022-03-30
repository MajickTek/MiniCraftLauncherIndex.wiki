The main format you will see in this repo is `.xml`.

Right now, the format appears as:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<index><!--Root-->
	<game name="MiniCraft+"><!--there can be multiple games in one file, right now the launcher doesn't separate these well-->
		<version number="0.0.3">https://example.com/game.jar</version>
		<version number="0.0.2">https://example.com/game.jar</version>
		<version number="0.0.1">https://example.com/game.jar</version>
    <!--The number attribute is the display name and can be anything: letters, numbers or both.-->
    <!--The URL must start with http:// or https:// but does not have to end with ".jar" as long as the link directly downloads the jar (so no url shorteners)-->
	</game>
</index>
```

And is subject to change. Right now changes to the format break earlier versions, and the [README](https://github.com/MajickTek/MiniCraftLauncher/blob/main/README.md) of the launcher will tell you the earliest version that works with the current format.

An example of this file format is [release.xml](https://github.com/MajickTek/MiniCraftLauncherIndex/blob/main/release.xml).

## Format TODO
Instead of having the entire text content of `<version>` be the download URL, there should be a structure allowing for download of other files.

Maybe like this:
```XML
<version number="0.0.1">
	<jar>https://example.com/game.jar</jar>
	<download>https://example.com/options.txt</download>
	<download>https://example.com/textures.zip</download
</version>
```