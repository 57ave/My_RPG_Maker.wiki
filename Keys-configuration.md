How to configure keys and their associated actions from TOML.

The configuration must be made in the `./config/keys.toml` file.

There can be a maximum of **12 gamemodes**. There may therefore be a key mapping for each of them.

## Define key mapping object for gamemode.
- GAMEMODE_NUMBER from 0 to 12.

```toml
[KEYS-<GAMEMODE_NUMBER>]
```

## Associate a key with an action
- Key word : `KEY`
- Key word : `ACTION`

Add to your toml : `KEY-<KEY> = "ACTION-<ACTION>"`

Add to your toml : `POSITION-<CIRCLE/RECTANGLE> = <radius/width/height>`

## Example of a gamemode keys configuration

```toml
[KEYS-1]
KEY-UP = "ACTION-DOWN"
KEY-DOWN = "ACTION-UP"
KEY-LEFT = "ACTION-LEFT"
KEY-RIGHT = "ACTION-RIGHT"
KEY-A = "ACTION-ATTACK"
```

## List of possible keys to associate with an action
* KEY-UP
* KEY-DOWN
* KEY-LEFT
* KEY-RIGHT
* KEY-A
* KEY-B
* KEY-C
* KEY-D
* KEY-E
* KEY-F
* KEY-G
* KEY-H
* KEY-I
* KEY-J
* KEY-K
* KEY-L
* KEY-M
* KEY-N
* KEY-O
* KEY-P
* KEY-Q
* KEY-R
* KEY-S
* KEY-T
* KEY-U
* KEY-V
* KEY-W
* KEY-X
* KEY-Y
* KEY-Z
* KEY-0
* KEY-1
* KEY-2
* KEY-3
* KEY-4
* KEY-5
* KEY-6
* KEY-7
* KEY-8
* KEY-9
* KEY-ESCAPE
* KEY-LCONTROL
* KEY-LSHIFT
* KEY-LALT
* KEY-LSYSTEM
* KEY-RCONTROL
* KEY-RSHIFT
* KEY-RALT
* KEY-RSYSTEM
* KEY-MENU
* KEY-LBRACKET

## List of possible actions to associate with an key
* "ACTION-UP"
* "ACTION-DOWN"
* "ACTION-LEFT"
* "ACTION-RIGHT"
* "ACTION-ATTACK"