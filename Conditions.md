# What are Conditions?

**TLDR**: A way to filter whether a reward should be given.

Conditions are checked when the action has been fired. If the all the conditions of an action are met, the rewards for that action will be given. If one of the conditions is not met, the reward will not be given to the player. But there is a way around this.

By default, if you have multiple conditions for one actions, the AND operator will be used. This means all the conditions have to be met. But Arc Lib also has a OR condition (`arc:or`) built in. This means that if one of the conditions inside of the OR conditions is met, the reward will be given to the player.

# All Conditions