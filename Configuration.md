## About
The configuration helps you customize the plugin however you like it.
<br>If you're coming from `1.1.x`, any old config should automatically update to the new one. If you're still using any version prior to `1.1.0`, you will need to regen your file by deleting it or renaming it to something else.
<br>
<br>As of the release `1.1.1`, you can find the default `config/pixelgenocide.conf` [here](https://gist.github.com/happyzleaf/5c556a2eaf456c6d1e85607b7c894012#file-pixelgenocide-conf).

## Broadcast
Pretty much straight-forward.
<br>Modify `cleaned` to anything you like. This message is sent when the wipe has just happened and you can write `%wiped%` as a placeholder for the actual number of wiped. The plugin will do the rest.
<br>`timer` is broadcasted each second according to the [timer rate](#rate) for all the [duration](#duration) of the countdown. In this case, you can use `%timer_seconds%` to display the remaining seconds, and `%timer_human%` for the same value but more human-readable.
<br>The plugin also tries to parse any placeholder through [PlaceholderAPI](https://github.com/randombyte-developer/PlaceholderAPI/releases), if available.

## Conditions
The conditions are some special filters used to prevent certain pokémon from being wiped away.
<br>WIP

## Timer
### Duration
<br>WIP

### Rate
<br>WIP