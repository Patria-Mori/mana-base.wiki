# Active Effects

[Active Effects](https://foundryvtt.com/article/active-effects/) is Foundry VTT's system used to apply changes to an actors without directly changing the underlying value. It's a very useful system that is somewhat poorly named, as Active Effects come in four distinct styles (Temporary, Passive, Inactive, and Unavailable). When to use it for normal play is up to the player and depends on the system, campaign, etc. However, it is the suggested and only proper way to change Mana Attributes. 

This page contains three parts, explaining how the Active Effects system works, explaining what Dynamic Active Effects is and how it relates to this, and finally explaining how this all is related to the mana module.

## Active Effects 101

TODO: Write a guide on how Active Effects works.

## [Dynamic Active Effects (DAE)](https://foundryvtt.com/packages/dae)

DAE has some cool features that are worth checking out, but for the sake of the mana module it provides a nicer UI to set active effects, and makes it much easier to use Active Effects with the mana module.

## Active Effects and the Mana Module

Lastly, this section explains how to use Active Effects to change your mana attributes and why you would want to do that.

To modify a mana attribute with the active effects system you need to input the specific path to the target attribute from the actor's data model. What exactly does that mean? *You don't need to know*. There's no way around this, and it's a bit of a hassle, but that's where DAE comes in. DAE allows modules to register "labels" which make it a lot easier for a user to find the right path.

To get the right path using DAE you have two options, you can either directly input it in the input field at the top, or you can find it in the drop-down menu below the input field. In either case you want to input "flags.mana-base.attributes" + the label of the attribute you're targeting. If you for example want to increase your Mana Capacity, you would use "flags.mana-base.attributes.manaCap" as your label. If you type it out using the input field, DAE should suggest valid values, so if you see it suggest a path that seems right you can click on it and it'll select the right one for you.

As we all know, Lori loves to give out boons, items, etc. that change the basic rules of how the Mana System works. This means that we need a way to represent these effects, and Foundry's Active Effects system is the best and easiest way to manage this. It allows you to make changes to all of the mana attributes in several ways (overriding, multiplication, addition, etc), which should capture most of the complexity these changes require without making the code even more complex.