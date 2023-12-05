## **<p align="right"> View all the available pages -> </p>**

# Welcome to the ArcLib wiki!

In this wiki, you find information on what Arc Lib is and how you can use it in your project. Whether you're a mod developer, modpack creator or a modded Minecraft enthusiast.

# What is Arc Lib?

Arc Lib is a Minecraft mod library that uses Minecraft datapacks to convert JSON Actions, Rewards and Conditions to code.

---
# What is an Action?

**TLDR**: An action is equivalent to an event.

Actions are fired every time something happens. Take the `arc:on_break_block` for example. The action name says if already. Every time a block gets broken, this action will be fired for the player who breaks the block.

Actions can have multiple Conditions and Rewards.

The full list of Actions can be found here: [All Actions](https://github.com/DAQEM/ArcLib/wiki/Actions#all-actions)

---
# What is a Condition?

**TLDR**: A way to filter whether a reward should be given.

Conditions are checked when the action has been fired. If the all the conditions of an action are met, the rewards for that action will be given. If one of the conditions is not met, the reward will not be given to the player. But there is a way around this.

By default, if you have multiple conditions for one actions, the AND operator will be used. This means all the conditions have to be met. But Arc Lib also has a OR condition (`arc:or`) built in. This means that if one of the conditions inside of the OR conditions is met, the reward will be given to the player.

The full list of Conditions can be found here: [All Conditions](https://github.com/DAQEM/ArcLib/wiki/Conditions#all-conditions)

---
# What is a Reward?

**TLDR**: A reward (like item, effect or exp) for executing the action and passing the conditions.

Rewards are given to a player when a player fires an actions and all of the conditions of the action are met.

Examples of rewards are: items, potions effects, the removal of potion effects, or experience points.

Rewards can have a positive or negative effect on the player depending on the reward.

The full list of Rewards can be found here: [All Rewards](https://github.com/DAQEM/ArcLib/wiki/Rewards#all-rewards)

---