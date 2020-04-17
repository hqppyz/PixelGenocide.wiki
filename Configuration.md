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
Name | Values | Description
--- | --- | ---
`whitelist.enabled` | **`true`**, `false` | If enabled, lets you **keep** any pokémon regardless of anything else.
`whitelist.species` | Pokémon names array | Specifies which pokémon are in the whitelist.
`blacklist.enabled` | `true`, **`false`** | If enabled, lets you **wipe out** any pokémon regardless of anything else.
`blacklist.species` | Pokémon names array | Specifies which pokémon are in the blacklist.
`specs.{}.enabled` | **`true`**, `false` | If enabled, lets you keep or wipe out (see `anti`) any pokémon matching the `spec`.
`specs.{}.anti` | `true`, **`false`** | `true`: Wipes the pokémon. `false`: Keeps it.<br>See `enabled`.<br>_You can pretty much ignore this._
`specs.{}.spec` | [PokémonSpec](https://pixelmonmod.com/wiki/index.php?title=Pokemon_spec) string | The spec to match the pokémon against.
`ultraBeasts` | **`true`**, `false` | If enabled, prevents [ultra beasts](https://pixelmonmod.com/wiki/index.php?title=Ultra_Beast) pokémon from despawning.
`bosses` | **`true`**, `false` | If enabled, prevents [bosses](https://pixelmonmod.com/wiki/index.php?title=Boss_Pok%C3%A9mon) pokémon from despawning.
`withPokerus` | **`true`**, `false` | If enabled, prevents pokémon with [pokérus](https://pixelmonmod.com/wiki/index.php?title=Pok%C3%A9rus) from despawning.
`withParticles` | `true`, **`false`** | If enabled, prevents pokémon with special auras from despawning.<br>Supports [entity-particles](https://ore.spongepowered.org/RandomByte/EntityParticles) only.
`withinSpecialPlayer.enabled` | `true`, **`false`** | If enabled, prevents removing pokémon near any player with a special permission.<br>See [`pixelgenocide.specialplayer`](https://github.com/happyzleaf/PixelGenocide/wiki#permissions).
`withinSpecialPlayer.maxBlocksDistance` | Positive integer | The maximum radius of distance between the pokémon and a special player.<br>See `enabled`.

_Defaults are written in **bold**._
<br>_Most of the times, if anything is set to the default value, it is not needed in the config and can be left empty._

## Timer
### Duration
<br>WIP

### Rate
<br>WIP