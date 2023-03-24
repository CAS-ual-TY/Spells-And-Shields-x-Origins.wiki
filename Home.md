# Spells & Shields: The Power of Origins

Short guide on how to use this mod until I make a proper wiki for Spells & Shields. Open the config and generate the spell trees and load from them from files (dont just add the default ones). Open one and go to the requirements of learning a spell. Here you can now add the following new types:

## Requirement Types

### Origin

**Require a player to have a specific origin (on any origin layer):**

**Format:**
```jsonc
{
  "type": "spells_and_shields_x_origins:origin",
  "origin": "<Origin ID>"
}
```

**Elements:**
- `type`: `spells_and_shields_x_origins:origin` (do not change).
- `origin`: The origin the player must have to be able to learn this spell.

**Example:**
```jsonc
{
  "type": "spells_and_shields_x_origins:origin",
  "origin": "origins:feline"
}
```

### Origin Layer

**Require a player to have a specific origin on a specific origin layer:**

**Format:**
```jsonc
{
  "type": "spells_and_shields_x_origins:origin_layer",
  "layer": "<Layer ID>",
  "origin": "<Origin ID>"
}
```

**Elements:**
- `type`: `spells_and_shields_x_origins:origin_layer` (do not change).
- `layer`: The origin layer to check.
- `origin`: The origin that must be on said layer.

**Example:**
```jsonc
{
  "type": "spells_and_shields_x_origins:origin_layer",
  "layer": "elemental_origins:element",
  "origin": "elemental_origins:fire"
}
```

## Change Maximum Mana

You can change the maximum mana attribute using powers. Here is an example to take it away completely (adjust the `value` and `operation` - see the Origins wiki):
```jsonc
{
  "type": "origins:attribute",
  "modifier": {
    "name": "No Mana",
    "attribute": "spells_and_shields:generic.max_mana",
    "operation": "multiply_total",
    "value": -1
  }
}
```