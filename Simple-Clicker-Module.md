## Concepts
### Points
The game has a single primary resource, generically called Points and which can be renamed as desired. Getting as many points as quickly as possible is the name of the game.
### Producers
Producers are things which generate points. 
### Upgrades
Upgrades enhance various things, especially producer output.

## Properties
This module sets-up the following properties:
"PRODUCER_COST_SCALE_FACTOR" - The compounding multiplier by which producer purchase cost grows per one already bought. Defaults to 1.15.
"points.quantity" - The current quantity of points.
"points.income" - Points gained per second. Calculated by adding up the total output of all configured producers.
"points.click_income" - Points gained per call of the DoClick method.
---
"producers.{id}.cost" - Points required to buy one producer with the specified id.
"producers.{id}.quantity" - The number of producers with the specified id the player has.
"producers.{id}.output_per_unit_per_second" - The base amount of points the producer with the specified id generates per second.
"producers.{id}.total_output" - The total amount of points the producer with the specified id generates per second, equal to output per unit times quantity.
"producers.{id}.enabled" - If the producer with the specified id is enabled. Enabled producers can be purchased if the player has sufficient points.
"producers.{id}.unlocked" - If the producer with the specified id is unlocked. This should be used for displaying to the player that the producer exists.
"producers.{id}.buyable" - If the producer with the specified id can be bought. True when the producer is unlocked and the player has sufficient points.
---
"upgrades.{id}.cost" - Points required to buy the upgrade with the specified id.
"upgrades.{id}.enabled" - If the upgrade with the specified id is enabled. Enabled upgrade can be purchased if the player has sufficient points.
"upgrades.{id}.unlocked" - If the upgrade with the specified id is unlocked. This should be used for displaying to the player that the upgrade exists.
"upgrades.{id}.buyable" - If the upgrade with the specified id can be bought. True when the upgrade is unlocked and the player has sufficient points.

## Methods
The Module adds the following methods to the engine:
SpendPoints
