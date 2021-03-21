# Overview

----
- [Player Commands](#player-commands)
  - [`/back`](#back)
  - [`/delhome <name>`](#delhome-name)
  - [`/home <name>`](#home-name)
  - [`/homes`](#homes)
  - [`/sethome <home>`](#sethome)
  - [`/spawn`](#spawn)
  - [`/tpaccept`](#tpaccept)
  - [`/tpa <player>`](#tpa-player)
  - [`/tpdeny`](#tpdeny)
  - [`/tpignore <player>`](#tpignore-player)
  - [`/warp <name>`](#warp-name)
  - [`/warps`](#warps)

- [Admin Commands](#admin-commands)
  - [`/adelhome <player> <home>`](#adelhome-player-home)
  - [`/ahome <player> <home>`](#ahome-player-home)
  - [`/ahomes <player>`](#ahomes-player)
  - [`/asethome <player> <home>`](#asethome-player-home)
  - [`/aspawn <player>`](#aspawn-player)
  - [`/ci [player]`](#ci-player)
  - [`/day`](#day)
  - [`/fly [player]`](#fly-player)
  - [`/fspeed <speed>`](#fspeed-speed)
  - [`/fspeed <player> <speed>`](#fspeed-player-speed)
  - [`/gamemode <type> [player]`](#gamemode-type-player)
  - [`/gma [player]`](#gma-player)
  - [`/gmc [player]`](#gmc-player)
  - [`/gms [player]`](#gms-player)
  - [`/gmsp [player]`](#gmsp-player)
  - [`/i <material>`](#i-material)
  - [`/night`](#night)
  - [`/rain`](#rain)
  - [`/relore <line> <text>`](#relore-line-text)
  - [`/rename <name>`](#rename-name)
  - [`/servercore spy`](#servercore-spy)
  - [`/servercore reload`](#servercore-reload)
  - [`/setspawn`](#setspawn)
  - [`/setwarp <name>`](#setwarp-name)
  - [`/delwarp <name>`](#delwarp-name)
  - [`/skull [name]`](#skull-name)
  - [`/sun`](#sun)
  - [`/thunder`](#thunder)
  - [`/topblock`](#topblock)
  - [`/tp <player> [player]`](#tp-player-player)
  - [`/tphere <player>`](#tphere-player)
  - [`/wspeed <speed>`](#wspeed-speed)
  - [`/wspeed <player> <speed>`](#wspeed-player-speed)
  - [`/tpall`](#tpall)

----
# Player Commands
These command are intended to be used by players. <br>

----
#### `/back`
**Permission**: <br>
servercore.back.use

**Description**: <br>
Command for teleportation to last and death location.

**Example**: <br>
`/back`

----
#### `/delhome <name>`
**Permission**: <br>
servercore.delhome.use

**Description**: <br>
Command for deleting homes.

**Arguments**: <br>
`<name>` - Name of the home that will be deleted.

**Example**: <br>
`/delhome house`

----
#### `/home <name>`
**Permission**: <br>
servercore.home.use

**Description**: <br>
Command for teleporting to homes.

**Arguments**: <br>
`<name>` - Name of the home for teleportation.

**Example**: <br>
`/home myHome`

----
#### `/homes`
**Permission**: <br>
servercore.homes.use

**Description**: <br>
Command for showing home list.

**Example**: <br>
`/homes`

----
#### `/sethome <home>`
**Permission**: <br>
servercore.sethome.use <br>
servercore.sethome.max.[number] `Sets maximum number of homes for player.`

**Description**: <br>
Command for setting a home.

**Arguments**: <br>
`<home>` - Name of the new home.

**Example**: <br>
`/sethome home2`

----
#### `/spawn`
**Permission**: <br>
servercore.spawn.use

**Description**: <br>
Command for teleporting to spawn.

**Example**: <br>
`/spawn`

----
#### `/tpaccept`
**Permission**: <br>
servercore.tpaccept.use

**Description**: <br>
Command for accepting teleportation requests.

**Example**: <br>
`/tpaccept`

----
#### `/tpa <player>`
**Permission**: <br>
servercore.tpa.use

**Description**: <br>
Command for requesting teleportations.

**Arguments**: <br>
`<player>` - Player which will receive the teleportation request.

**Example**: <br>
`/tpa 9hx`

----
#### `/tpdeny`
**Permission**: <br>
servercore.tpdeny.use

**Description**: <br>
Command for declining teleportation requests.

**Example**: <br>
`/tpdeny`

----
#### `/tpignore <player>`
**Permission**: <br>
servercore.tpignore.use

**Description**: <br>
Command for adding or removing players from teleportation blocked list.

**Arguments**: <br>
`<player>` - Name of the player to add/remove to/from blocked list.

**Example**: <br>
`/tpignore 9hx`

----
#### `/warp <name>`
**Permission**: <br>
servercore.warp.use <br>
servercore.warp.use.[warp] `You can use "*" for all warps.`

**Description**: <br>
Command for teleporting to warps.

**Arguments**: <br>
`<name>` - Name of the warp to teleport.

**Example**: <br>
`/warp pvp`

----
#### `/warps`
**Permission**: <br>
servercore.warps.use

**Description**: <br>
Command for showing list of warps available to player.

**Example**: <br>
`/warps`

----
# Admin Commands
These commands are intended to be used by admins. <br>

----
#### `/adelhome <player> <home>`
**Permission**: <br>
servercore.adelhome.use

**Description**: <br>
Forcefully deletes a home of player.

**Arguments**: <br>
`<player>` - Player that is the owner of the home. <br>
`<home>` - Name of the home, that should be deleted.

**Example**: <br>
`/delhome 9hx home`

----
#### `/ahome <player> <home>`
**Permission**: <br>
aservercore.ahome.use

**Description**: <br>
Teleports to the home of player.

**Arguments**: <br>
`<player>` - Player that is the owner of the home. <br>
`<home>` - Name of the home for teleportation.

**Example**: <br>
`/ahome 9hx farm`

----
#### `/ahomes <player>`
**Permission**: <br>
servercore.ahomes.use

**Description**: <br>
Shows the list of player's homes.

**Arguments**: <br>
`<player>` - Player that is the owner of the homes.

**Example**: <br>
`/ahomes 9hx`

----
#### `/asethome <player> <home>`
**Permission**: <br>
servercore.asethome.use

**Description**: <br>
Set's your location as the new home for player. (Ignores maximum homes)

**Arguments**: <br>
`<player>` - Player, that will be the owner of the new home. <br>
`<home>` - Name of the new home.

**Example**: <br>
`/asethome 9hx newHome`

----
#### `/aspawn <player>`
**Permission**: <br>
servercore.aspawn.use

**Description**: <br>
Teleports player to spawn.

**Arguments**: <br>
`<player>` - Player that will be teleported to spawn.

**Example**: <br>
`/aspawn 9hx`

----
#### `/ci [player]`
**Permission**: <br>
servercore.ci.use <br>
servercore.ci.use.others

**Description**: <br>
Clears the whole inventory of player.

**Arguments**: <br>
`[player]` - Player whos inventory will be wiped.

**Example**: <br>
`/ci` <br>
`/ci 9hx`

----
#### `/day`
**Permission**: <br>
servercore.day.use

**Description**: <br>
Set's time to day in player's current world.

**Example**: <br>
`/day`

----
#### `/fly [player]`
**Permission**: <br>
servercore.fly.use <br>
servercore.fly.use.others

**Description**: <br>
Toggles flight mode of player.

**Arguments**: <br>
`[player]` - Player which flight will be toggled.

**Example**: <br>
`/fly` <br>
`/fly 9hx`

----
#### `/fspeed <speed>`
**Permission**: <br>
servercore.fspeed.use

**Description**: <br>
Set's your flight speed.

**Arguments**: <br>
`<speed>` - New flight speed

**Example**: <br>
`/fspeed 10`

----
#### `/fspeed <player> <speed>`
**Permission**: <br>
servercore.fspeed.use.others

**Description**: <br>
Set's flight speed of player.

**Arguments**: <br>
`<player>` - Player, which flight speed will be set. <br>
`<speed>` - New flight speed of player

**Example**: <br>
`/fspeed 9hx 10`

----
#### `/gamemode <type> [player]`
**Permission**: <br>
servercore.gamemode.use <br>
servercore.gamemode.use.survival <br>
servercore.gamemode.use.survival.others <br>
servercore.gamemode.use.creative <br>
servercore.gamemode.use.creative.others <br>
servercore.gamemode.use.adventure <br>
servercore.gamemode.use.adventure.others <br>
servercore.gamemode.use.spectator <br>
servercore.gamemode.use.spectator.others

**Description**: <br>
Set's gamemode of player.

**Arguments**: <br>
- `<type>` - Type of the gamemode. <br>
  - **Survival**: `0`|`s`|`survival` <br>
  - **Creative**: `1`|`c`|`creative` <br>
  - **Adventure**: `2`|`a`|`adventure` <br>
  - **Spectator**: `3`|`sp`|`spectator`

`[player]` - Player whos gamemode will be changed.

**Example**: <br>
`/gamemode survival` <br>
`/gamemode survival 9hx` <br>
`/gamemode creative` <br>
`/gamemode creative 9hx`<br>
`/gamemode adventure` <br>
`/gamemode adventure 9hx` <br>
`/gamemode spectator` <br>
`/gamemode spectator 9hx`

----
#### `/gma [player]`
**Permission**: <br>
servercore.gamemode.use.adventure <br>
servercore.gamemode.use.adventure.others

**Description**: <br>
Set's players gamemode to adventure.

**Arguments**: <br>
`[player]` - Player whos gamemode will be changed.

**Example**: <br>
`/gma` <br>
`/gma 9hx`

----
#### `/gmc [player]`
**Permission**: <br>
servercore.gamemode.use.creative <br>
servercore.gamemode.use.creative.others

**Description**: <br>
Set's players gamemode to creative.

**Arguments**: <br>
`[player]` - Player whos gamemode will be changed.

**Example**: <br>
`/gmc` <br>
`/gmc 9hx`

----
#### `/gms [player]`
**Permission**: <br>
servercore.gamemode.use.survival <br>
servercore.gamemode.use.survival.others

**Description**: <br>
Set's players gamemode to survival.

**Arguments**: <br>
`[player]` - Player whos gamemode will be changed.

**Example**: <br>
`/gms` <br>
`/gms 9hx`

----
#### `/gmsp [player]`
**Permission**:
servercore.gamemode.use.spectator <br>
servercore.gamemode.use.spectator.others

**Description**: <br>
Set's players gamemode to spectator.

**Arguments**: <br>
`[player]` - Player whos gamemode will be changed.

**Example**: <br>
`/gmsp` <br>
`/gmsp 9hx`

----
#### `/i <material>`
**Permission**: <br>
servercore.i.use

**Description**: <br>
Gives selected material to your inventory.

**Arguments**: <br>
`<material>` - [XMaterial](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XMaterial.java) or [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html), can be easily found by pressing `F3 + H` in-game and hovering over items.

**Example**: <br>
`/i stone`

----
#### `/night`
**Permission**: <br>
servercore.night.use

**Description**: <br>
Sets time in player's current world to night.

**Example**: <br>
`/night`

----
#### `/rain`
**Permission**: <br>
servercore.rain.use

**Description**: <br>
Sets weather in player's current world to raining.

**Example**: <br>
`/rain`

----
#### `/relore <line> <text>`
**Permission**: <br>
servercore.relore.use

**Description**: <br>
Sets line of current held item to desired text.

**Arguments**: <br>
`<line>` - Line that will be changed. <br>
`<text>` - Text that the line will be set to.

**Example**: <br>
`/relore 1 §aThe mighty sword.`

----
#### `/rename <name>`
**Permission**: <br>
servercore.rename.use

**Description**: <br>
Sets the name of current held item to desired value.

**Arguments**: <br>
`<name>` - Name that will be set to item.

**Example**: <br>
`/rename §a§lEMERALD SWORD`

----
#### `/servercore spy`
**Permission**: <br>
servercore.servercore.use <br>
servercore.servercore.use.spy

**Description**: <br>
Allows you to see all commands of players.

**Example**: <br>
`/servercore spy`

----
#### `/servercore reload`
**Permission**: <br>
servercore.servercore.use <br>
servercore.servercore.use.reload

**Description**: <br>
Reloads the configuration.

**Example**: <br>
`/servercore reload`

----
#### `/setspawn`
**Permission**: <br>
servercore.setspawn.use

**Description**: <br>
Sets the server's spawn point.

**Example**: <br>
`/setspawn`

----
#### `/setwarp <name>`
**Permission**: <br>
servercore.setwarp.use

**Description**: <br>
Sets new server warp.

**Arguments**: <br>
`<name>` - The name of the new warp.

**Example**: <br>
`/setwarp pvp`

----
#### `/delwarp <name>`
**Permission**: <br>
servercore.delwarp.use

**Description**: <br>
Deletes a server warp.

**Arguments**: <br>
`<name>` - The name of the warp to be deleted.

**Example**: <br>
`/delwarp pvp`

----
#### `/skull [name]`
**Permission**: <br>
servercore.skull.use

**Description**: <br>
Gives a custom player head.

**Arguments**: <br>
`[name]` - Name of the head, you can use same values as in [configuration](https://github.com/ThePlay3r/PLJRApi/wiki/Configuration-Usage#Head).

**Example**: <br>
`/skull` <br>
`/skull 9hx` <br>
`/skull ef9e4f79-a04a-4b85-8472-94ada476e629` <br>
`/skull ed1e9979289f03099a7c587d52d488e26e7bb17ab594b69f92438d77eabc` <br>
`/skull eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZWQxZTk5NzkyODlmMDMwOTlhN2M1ODdkNTJkNDg4ZTI2ZTdiYjE3YWI1OTRiNjlmOTI0MzhkNzdlYWJjIn19fQ==`

----
#### `/sun`
**Permission**: <br>
servercore.sun.use

**Description**: <br>
Set's the weather of player's current world to sunny.

**Example**: <br>
`/sun`

----
#### `/thunder`
**Permission**: <br>
servercore.thunder.use

**Description**: <br>
Set's the weather of player's current world to storm.

**Example**: <br>
`/thunder`

----
#### `/topblock`
**Permission**: <br>
servercore.topblock.use

**Description**: <br>
Teleports to the highest block above.

**Example**: <br>
`/topblock`

----
#### `/tp <player> [player]`
**Permission**: <br>
servercore.tp.use <br>
servercore.tp.use.others

**Description**: <br>
Command for teleporting players.

**Arguments**: <br>
`<player>` - Player to teleport to / player that will be teleported to `[player]`. <br>
`[player]` - Player that the `<player>` will be teleported to.

**Example**: <br>
`/tp 9hx` <br>
`/tp 9hx 9hx` Yes, I have no friends.

----
#### `/tphere <player>`
**Permission**: <br>
servercore.tphere.use

**Description**: <br>
Teleports player to you.

**Arguments**: <br>
`<player>` - Player that will be teleported to you.

**Example**: <br>
`/tphere 9hx`

----
#### `/wspeed <speed>`
**Permission**: <br>
servercore.wspeed.use

**Description**: <br>
Set's your walking speed.

**Arguments**: <br>
`<speed>` - Your new walking speed.

**Example**: <br>
`/wspeed 10`

----
#### `/wspeed <player> <speed>`
**Permission**: <br>
servercore.wspeed.use.others

**Description**: <br>
Set's walking speed of player.

**Arguments**: <br>
`<player>` - Player that will have the walk speed changed. <br>
`<speed>` - New walking speed of player.

**Example**: <br>
`/wspeed 9hx 10`

----
#### `/tpall`
**Permission**: <br>
servercore.tpall.use

**Description**: <br>
Teleport's all players to sender of this command.

**Example**: <br>
`/tpall`
