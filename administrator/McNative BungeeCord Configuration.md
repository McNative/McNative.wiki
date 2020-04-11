### Introduction
This page describes all configuration options of the default McNative BungeeCord configuration in the McNative folder.

### Index
* [Update settings](#update-settings)
* [Debug settings](#debug-settings)
* [Player settings](#player-settings)
* [Network settings](#network-settings)

***

### Update settings
If you want receive automatically updates (Highly recommended), set the `enabled` boolean to true. The `qualifier`
describes the state of the latest version to download. Available qualifiers are SNAPSHOT, BETA and RELEASE. 
The newest update will be installed after the server restarts.

**Available qualifiers:**

| Name | Description |
| ------------- | ------------- |
| RELEASE | Used for all stable and productive ready versions  |
| BETA | Pre release versions which are in testing phase and not fully stable, use this qualifier only on test servers  |
| SNAPSHOT | Unstable development version, use this only if you are a developer  |

**Example:**
```
autoUpdate: 
  enabled: true
  qualifier: 'RELEASE'
```

***

### Debug settings
The Debug mode is important for as developer to find issues on your server. If the debug mode is enabled, 
plugins will print additional information which can be very important for finding issues. 

**Example:**
```
debug: true
```

***

### Player settings
In the player section you are able to define the displayName format and additional colors with permissions for players in messages.

**Supported Variables in displayName:**
* {color} : The color of the player
* {name} : The name of the player


**Example:**
```
player: 
  displayName: 
    format: '{color}{name}'
  colors: 
    colors: 
      mcnative.player.color.administrator: '&4'
      mcnative.player.color.moderator: '&c'
      mcnative.player.color.premium: '&6'
    default: '&7'
```

### Network settings
In the network part you are able to enable packet manipulation, for some plugins this option is required. 
If this option is enabled McNative plugins can modify incoming and outgoing packets.

**Example:**
```
network: 
  messaging: 
    packetManipulation: 
      upstream: true
      downstream: false
```
