## About
PixelGenocide is a [Sponge](https://www.spongepowered.org/) plugin that helps your [Reforged](https://reforged.gg/) server run a bit faster by unloading some useless pokémon around the world.
<br>This wiki was created to help server owners with the setup, but most of them won't need any special guide as the plugin is pretty much "install and go". You can however modify it pretty heavily to do exactly what you need.
<br>The plugin was created by [happyz](https://github.com/happyzleaf) and is still maintained today.

## Releases
Find the releases in the [<img src="https://ore.spongepowered.org/assets/images/ec590068732fb011ccf710416f2c7c0a-ore-nav.svg" width="16" height="16"> Sponge Ore](https://ore.spongepowered.org/happyzlife/PixelGenocide/versions) thread.

<br>

## Permissions
Command | Permission | Usage
--- | --- | ---
`/pixelgenocide wipe` | `pixelgenocide.command.wipepokemon` | Removes any excessive pokémon from all the worlds.
`/pixelgenocide wipe <worldName>` | `pixelgenocide.command.wipepokemon.<worldName>` | Removes any excessive pokémon from the selected world.
`NONE` | `pixelgenocide.specialplayer` | Prevents removing pokémon nearby some players.<br>See `withinSpecialPlayer` in [Conditions](https://github.com/happyzleaf/PixelGenocide/wiki/Configuration#conditions).

## Placeholders
If [PlaceholderAPI](https://github.com/randombyte-developer/PlaceholderAPI/releases) is downloaded and enabled, PixelGenocide registers a few placeholders to be used by other plugins.
<br>The support is totally optional.
Syntax | Value
--- | ---
`%pixelgenocide_timer_seconds%` | The remaining seconds till the next wipe. In seconds.
`%pixelgenocide_timer_human%` | The remaining seconds till the next wipe. In a human-readable form. (Ex: `9m43s`)
`%pixelgenocide_wiped%` | The amout of wiped pokémon in the previous wipe.
`%pixelgenocide_wiped_<worldName>` | The amount of wiped pokémon in the previous wipe, in the selected world.

## Configuration
You can use this wiki to help you configure PixelGenocide however you like.
Please, head to the [Configuration](https://github.com/happyzleaf/PixelGenocide/wiki/Configuration) page.