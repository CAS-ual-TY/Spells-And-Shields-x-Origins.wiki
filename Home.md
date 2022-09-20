**Spells & Shields: The Power of Origins**

Short guide on how to use this mod until I make a proper wiki for Spells & Shields. Open the config and generate the spell trees and load from them from files (dont just add the default ones). Open one and go to the requirements of learning a spell. Here you can now add the following new types:

## Requirement Types

### Origin

**Require a player to have a specific origin (on any origin layer):**

```json
{
  "type": "spells_and_shields_x_origins:origin",
  "origin": "origins:feline"
}
```

- `type`: "spells_and_shields_x_origins:origin" is required (do not change)
- `origin`: The desired origin the player must have to learn this spell

### Origin Layer

**Require a player to have a specific origin on a specific origin layer:**

```json
{
  "type": "spells_and_shields_x_origins:origin_layer",
  "layer": "elemental_origins:element",
  "origin": "elemental_origins:fire"
}
```

- `type`: "spells_and_shields_x_origins:origin_layer" is required (do not change)
- `layer`: The origin layer to check
- `origin`: The origin that must be on said layer