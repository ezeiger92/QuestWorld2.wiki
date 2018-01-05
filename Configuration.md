## Config.yml
`options.auto-update: true`
> **Deprecated in 2.6.9**<br/>
> Previously controlled the plugin update check added by CS-CoreLib.

`options.quest-check-delay: 60`
> Time in ticks between automatic (ticking) mission checks.

`options.autosave-interval: 5`
> Time in minutes between incremental saves. Only data that has changed is written to files.

`options.text-wrap: 32`
> **New in 2.6.9**<br/>
> The number of characters allowed on a line of lore (displayed on an item) before the line is split. Text wrap always tries to split at a space, but if a single word is longer than this value, the word will be hyphenated.

`party.max-members: 4`
> Maximum party size. Attempting to add players beyond this will send the “Party full” message.

`party.enabled: true`
> Allows parties to exist. If false, players will not be able to join or create parties, and the entire party menu will be absent.

`party.auto-kick: 5`
> **New in 2.6.10**<br/>
> Time in minutes until a player is kicked from the party for being offline. If the player was the party leader, the party is disbanded.<br/>
> Using the value `0` causes the party kick to happen immediately after the player disconnects.<br/>
> Using the value `-1` disables timed party kicks.

`book.on-first-join: true`
> If a player has not joined the server since QuestWorld was added, they will recieve a Quest Book on login.<br/>
> This may be split into `on-first-join` and `before-plugin` for clarity.

`dialogue.prefix: '&f'`
> **2.6.9 and later:**<br/>
> The prefix applied to text elements of dialogue before they are displayed to the player. Commands will not be prefixed. This is not stored in the dialogue file, but is prepended before the text is sent.<br/><br/>
> **2.6.8 and earlier:**<br/>
> The dialogue prefix, applied to all dialogue and stored in the dialogue file.

`data.player: ../../data-storage/Quest World/`
> The folder used to store player progress, each player getting a `*uuid*.yml` file.<br/>
> This default is a mess and only exists to match legacy versions. I **highly** recommend changing this to something like `playerdata/`.

`data.questing: quests/`
> Shared location for all Category and Quest files (Missions are currently contained in Quest files).

`data.dialogue: dialogues/`
> Storage for dialog files.

`data.presets: presets/`
> Directory used to create and load presets.

`data.extensions: extensions/`
> Directory searched when loading extensions. This is not recursive and will not search sub-directories.

## Sounds.yml
Individual sound settings exist as `sounds.<group>.<label>`. Inside that key, you have:<br/>
`sound:`
> A sound name from Bukkit. If not found, QuestWorld will print a warning on startup and this sound will not play.

`pitch:` (Optional, defaults to `1.0`)
> The pitch to play at.

`volume:` (Optional, defaults to `1.0`)
> The volume to play at.

### Available sounds:
* quest.click
* quest.mission-submit
* quest.mission-reject
* quest.reward
* editor.click
* editor.dialog-add
* editor.destructive-action-warning
* editor.destructive-action-click
* party.click