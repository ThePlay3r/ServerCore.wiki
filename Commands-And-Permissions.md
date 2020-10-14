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
  - [`/setspawn`](#setspawn)
  - [`/setwarp <name>`](#setwarp-name)
  - [`/skull [name]`](#skull-name)
  - [`/sun`](#sun)
  - [`/thunder`](#thunder)
  - [`/topblock`](#topblock)
  - [`/tp <player> [player]`](#tp-player-player)
  - [`/tphere <player>`](#tphere-player)
  - [`/wspeed <speed>`](#wspeed-speed)
  - [`/wspeed <player> <speed>`](#wspeed-player-speed)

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

**Example**: <br>
`/delhome house`

----
#### `/home <name>`
**Permission**: <br>
servercore.home.use

**Description**: <br>
Command for teleporting to homes.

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

**Example**: <br>
`/tpignore 9hx`

----
#### `/warp <name>`
**Permission**: <br>
servercore.warp.use <br>
servercore.warp.use.[warp] `You can use "*" for all warps.`

**Description**: <br>
Command for teleporting to warps.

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
