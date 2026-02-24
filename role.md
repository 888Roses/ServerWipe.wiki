# Role
Manages role interaction of the target player.

## `set`
Sets the role of the target player to the specified role.

#### `player`
The player to change the role of. The entity should always be a player.

#### `name`
The identifier of the role to use.

#### Returns:
`1` if the role could be set. `0` if the role identifier wasn't recognized, or if an error happened when setting the role.

#### Example:
```mcfunction
# Sets the role of the player executing the command to "server_swipe:steve".
server_swipe role set @s server_swipe:steve
```

## `remove`
Removes the current role of the target player. If the player doesn't have a role, sends an error.

#### `player`
The player to remove the role of. The entity should always be a player.

#### Returns:
`1` if the role could be removed. `0` if the player didn't have a role.

#### Example:
```mcfunction
# Removes the role of the player executing the command.
server_swipe role remove @s
```

## `get`
Throws information about the current role of the target player in the chat.

#### `player`
The player to get the role of.

#### Returns:
`0` if the player did not have a role. `1` if the player did have a role.

#### Example:
```mcfunction
# Gets information about the role of the player executing the command.
server_swipe role get @s
```