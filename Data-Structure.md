# Data Structure

In Foundry there are "Actors" which de facto corresponds to a character sheet, and each actor has a few mana "flags" associated with them. Flags are more or less how Foundry lets a mod store data. The two flags that are of interest to us are the "state" and "attributes" flags, which are detailed below.

## Mana State

Every actor has a mana "state", which simply put is the amount of mana that character currently controls/stores (ask Lori about the nuances if you'd like).
Mana state is not something you want to modify with Active Effects. If you need to change it you can change it like you would HP or similar. 

The mana state field supports direct setting (i.e. inputting 10 if you want to set it to 10), or relative changing (i.e. inputting -5 if you want to reduce  it by 5). 

## Mana Attributes

Each actor also has a set of mana "attributes", which are the values you **typically** don't want to directly edit frequently. These attributes are derived from your characters 5e attributes like ability modifiers, proficiency bonus, class, etc. 

Below each of the currently supported mana attributes are listed, along with their label in square. The label is useful for when you do need to change an attribute (see the relevant wiki page for details, TODO: insert link here).

### Mana Capacity [manaCap]

Mana capacity represents the amount of mana an actor can safely control under normal conditions. 

It is normally calculated using the following equation: (Wisdom Modifier + 1) * Proficiency Bonus * X (X is explained below).

### X Value [manaX]

Each class has an "X value" which significantly impacts their mana capacity. It is derived from the actor's class (if you're multi-classing there's some weird nuances, ask Lori or check the relevant docs), and typically ranges from 1 to 5.

### Overcharge Capacity [overchargeCap]

Overcharge capacity represents the amount of mana an actor can safely control beyond their Mana Capacity. There's some nuance regarding overcharge and resting that I don't recall from the top of my head.

It is normally calculated using the following equation: (Charisma Modifier * 3).

Sorcerer's gain a flat +10 to their overcharge capacity.

### Mana Regeneration [manaRegen]

An actor's mana regeneration value determines how much mana that character regenerates during 1 Tick (not going into that in here, see relevant docs) under normal conditions. The minimum regeneration value is 0, so an actor cannot lose mana to mana regeneration under normal circumstances.

It is normally calculated using the following equation: Intelligence Modifier * Proficiency Bonus + 1

### Mana Control [manaControl]

Mana control determines how much mana a character can manipulate per turn of combat when pulling in/out of their mana pool. Unlike other mana attributes, this value is not a flat value, but rather an amount of d8 dice. Each time mana is manipulated in this way you roll the amount of d8 dice to determine how much mana you actually control in that instance.

It is normally calculated using the following equation: (Charisma Modifier + 2) * 1d8