# GameLookups Reference

`gameLookups` is a global object available in every plugin via `this.gameLookups`. It contains only the following lookup tables and mappings:

## Provided Lookup Tables

### GameWorldActions
Bidirectional mapping of world actions (ID <-> name):

```json
{
  "0": "attack",
  "1": "talk_to",
  "2": "shop",
  "3": "grab",
  "4": "pickpocket",
  "5": "bank_at",
  "6": "open",
  "7": "close",
  "8": "fish",
  "9": "mine",
  "10": "chop",
  "11": "shake",
  "12": "comb",
  "13": "climb",
  "14": "climb_same_map_level",
  "15": "enter",
  "16": "exit",
  "17": "harvest",
  "18": "smelt",
  "19": "smith",
  "20": "search",
  "21": "picklock",
  "22": "unlock",
  "23": "brew",
  "24": "cast",
  "25": "auto_cast",
  "26": "stop_auto_casting",
  "27": "mine_through",
  "28": "go_through",
  "29": "craft",
  "30": "sleep_in",
  "31": "touch",
  "32": "craft_at",
  "33": "use_item_with",
  "34": "walk_here",
  "35": "trade_with",
  "36": "follow",
  "37": "inspect",
  "38": "cancel",
  "39": "add_entity",
  "40": "edit_entity",
  "41": "Lookup",
  "attack": 0,
  "talk_to": 1,
  "shop": 2,
  "grab": 3,
  "pickpocket": 4,
  "bank_at": 5,
  "open": 6,
  "close": 7,
  "fish": 8,
  "mine": 9,
  "chop": 10,
  "shake": 11,
  "comb": 12,
  "climb": 13,
  "climb_same_map_level": 14,
  "enter": 15,
  "exit": 16,
  "harvest": 17,
  "smelt": 18,
  "smith": 19,
  "search": 20,
  "picklock": 21,
  "unlock": 22,
  "brew": 23,
  "cast": 24,
  "auto_cast": 25,
  "stop_auto_casting": 26,
  "mine_through": 27,
  "go_through": 28,
  "craft": 29,
  "sleep_in": 30,
  "touch": 31,
  "craft_at": 32,
  "use_item_with": 33,
  "walk_here": 34,
  "trade_with": 35,
  "follow": 36,
  "inspect": 37,
  "cancel": 38,
  "add_entity": 39,
  "edit_entity": 40,
  "Lookup": 41
}
```


### InventoryActions
Bidirectional mapping of inventory actions (ID <-> name):

```json
{
  "0": "use",
  "1": "inspect",
  "2": "drop",
  "3": "eat",
  "4": "drink",
  "5": "equip",
  "6": "unequip",
  "7": "withdraw",
  "8": "withdrawiou",
  "9": "deposit",
  "10": "offer",
  "11": "revoke",
  "12": "buy",
  "13": "sell",
  "14": "open",
  "15": "check_price",
  "16": "create",
  "17": "rub",
  "18": "dropx",
  "19": "look_at",
  "20": "dig",
  "21": "discard",
  "22": "Lookup",
  "use": 0,
  "inspect": 1,
  "drop": 2,
  "eat": 3,
  "drink": 4,
  "equip": 5,
  "unequip": 6,
  "withdraw": 7,
  "withdrawiou": 8,
  "deposit": 9,
  "offer": 10,
  "revoke": 11,
  "buy": 12,
  "sell": 13,
  "open": 14,
  "check_price": 15,
  "create": 16,
  "rub": 17,
  "dropx": 18,
  "look_at": 19,
  "dig": 20,
  "discard": 21,
  "Lookup": 22
}
```


### Skills
Bidirectional mapping of skills (ID <-> name):

```json
{
  "0": "hitpoints",
  "1": "accuracy",
  "2": "strength",
  "3": "defense",
  "4": "magic",
  "5": "fishing",
  "6": "cooking",
  "7": "forestry",
  "8": "mining",
  "9": "crafting",
  "10": "crime",
  "11": "potionmaking",
  "12": "smithing",
  "13": "harvesting",
  "14": "enchanting",
  "15": "range",
  "hitpoints": 0,
  "accuracy": 1,
  "strength": 2,
  "defense": 3,
  "magic": 4,
  "fishing": 5,
  "cooking": 6,
  "forestry": 7,
  "mining": 8,
  "crafting": 9,
  "crime": 10,
  "potionmaking": 11,
  "smithing": 12,
  "harvesting": 13,
  "enchanting": 14,
  "range": 15
}
```


### EquipmentTypes
Bidirectional mapping of equipment types (ID <-> name):

```json
{
  "0": "helmet",
  "1": "chest",
  "2": "legs",
  "3": "shield",
  "4": "weapon",
  "5": "back",
  "6": "neck",
  "7": "gloves",
  "8": "boots",
  "9": "projectile",
  "helmet": 0,
  "chest": 1,
  "legs": 2,
  "shield": 3,
  "weapon": 4,
  "back": 5,
  "neck": 6,
  "gloves": 7,
  "boots": 8,
  "projectile": 9
}
```


### EntityTypes
Bidirectional mapping of entity types (ID <-> name):

```json
{
  "0": "Environment",
  "1": "Item",
  "2": "NPC",
  "3": "Player",
  "Environment": 0,
  "Item": 1,
  "NPC": 2,
  "Player": 3
}
```


### AppearanceTypes
Bidirectional mapping of appearance types (ID <-> name):

```json
{
  "0": "Hair",
  "1": "Beard",
  "2": "Shirt",
  "3": "Body",
  "4": "Pants",
  "Hair": 0,
  "Beard": 1,
  "Shirt": 2,
  "Body": 3,
  "Pants": 4
}
```

## Example Usage

```typescript
// Get world action name from ID
const actionName = this.gameLookups["GameWorldActions"][0]; // "attack"
// Get world action ID from name
const actionId = this.gameLookups["GameWorldActions"]["attack"];

// Get inventory action name from ID
const invAction = this.gameLookups["InventoryActions"][3]; // "eat"
// Get inventory action ID from name
const invActionId = this.gameLookups["InventoryActions"]["eat"];

// Get skill name from ID
const skillName = this.gameLookups["Skills"][2]; // "strength"
// Get skill ID from name
const skillId = this.gameLookups["Skills"]["strength"];

// Get equipment type name from ID
const equipType = this.gameLookups["EquipmentTypes"][4]; // "weapon"

// Get entity type name from ID
const entityType = this.gameLookups["EntityTypes"][2]; // "NPC"

// Get appearance type name from ID
const appearanceType = this.gameLookups["AppearanceTypes"][1]; // "Beard"
```

## Tips for Plugin Authors

- Use `this.gameLookups` for all provided lookup tables and mappings
- Always check for existence before accessing a property (e.g., `if (this.gameLookups.GameWorldActions[action]) { ... }`)
- Use these tables for tooltips, context menus, equipment logic, and more
- Use these tables to link between definitions and objects
