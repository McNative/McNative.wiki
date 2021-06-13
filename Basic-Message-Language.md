### Introduction

Basic Message Language (BML) is an advanced way for designing messages in Minecraft and provides server administrators 
the opportunity to customize every part of a message. With BML you are able to create different language packs and 
offer your players multiple languages. With BML Functions you can create extended messages like loops and conditions.

It's easy to integrate BML in every McNative plugin, fore more information see the developer documentation.

### Index
* [Message Pack](#message-pack)
* [Variables](#variables)
* [Action Text](#action-text)
* [Functions](#functions)
* [Available default functions](#available-default-functions)

***


### Message Pack
A message pack contains a key value map of different messages for a specified plugin and language. McNative is able to load 
message packs in different language. The `meta` section above contains information about the pack such as module and language.
All messages must be configured with a `key` and the message as `value`.

```yaml
meta:
  name: 'DKCoins English'
  module: 'DKCoins'
  language:
    name: 'English'
    localizedName: 'English'
    code: 'en'
messages:
  dkcoins.prefix: '&8» &6DKCoins &8|&f'
  dkcoins.error.notFromConsole: '${dkcoins.prefix} &cThis command can only be executed as player'
  dkcoins.error.notBoolean: '${dkcoins.prefix} &e{value} &cis not a boolean'
```

***

### Variables
BML has different types of variables. Variables can be provided by the plugin or a placeholder source.

| Type | Example | Description |
| ------------- | ------------- | ------------- |
| Plugin | {player.name}  | Plugin based variables are always provided by the system to witch this message belongs |
| Include | ${dkcoins.prefix} | Included variables point to another message in the pack |
| Placeholder | %{server.name}  | Placeholder variables are replaced with data from a placeholder source, usually PlaceHolderAPI |

### Action Text
Action texts can be used for creating interactive messages with a click or hover action. 

```yaml
messages:
  mcnative.info: 'Hi {player}, ![&7Checkout &6McNative;&aMcNative is very cool](https://pretronic.net)'
  mcnative.help: 'Hi {player}, ![&7Click for help](run://help)'
```

***

### Functions
Functions offer you the ability to customize every message completely. 
Currently, are not many functions available, suggest as your functions.

```yaml
messages:
  mcnative.function: 'All players:
  @for("player" in {players},${mcnative.function.loop},"\n")'
  mcnative.function.loop: 'Hi {player}'
```

### Available default functions

* [@for / @foreach](#for--foreach)
* [@random](#random)
* [@randomText](#randomtext)
* [@sum](#sum)

***

#### @for / @foreach
This functions loops through a list of different objects.

**Operator**
* `in` This operator loops through a list of objects
* `to` This operator counts from a number to another number

**Parameters**
* `*0` The text which is displayed for each object
* `1` The separator between the messages.
* `2` The first separator 

**Examples**
* `@for("player" in {players},"Hi {player}")`
* `@for("player" in {players},"Hi {player}","\n")`
* `@for("10" to 20,"#{position} XXX","\n")`

***

#### @random
This function generates a random number between two numbers.

**Parameters**
* `0` The minimum number, included 
* `1` The maximum number, excluded

**Examples**
* `@random()`
* `@random("10")`
* `@random("10",100)`

***

#### @randomText
This function generates a random text.

**Parameters**
* `0` The length of the text

**Examples**
* `@randomText()`
* `@randomText("25")`

***

#### @sum
This function adds up to numbers

**Parameters**
* `*0` First number
* `*1` Second number

**Examples**
* `@sum("10","100")`
* `@sum("10",{player.age})`

