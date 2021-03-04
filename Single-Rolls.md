![Single Rolls](https://i.imgur.com/2S1WH5W.png)

Every roll made as a single roll will be executed in 3 possible ways:
1. If you are a GM or player and did select any token you are allowed to control the roll will be executed this token and the attributs of this token will be used for advanced dice rolls as attribute modifiers.
2. If you are a player and did not select any token your character will execute your rolls and also attribute values will be taken from your character´s sheet.
3. If you are a GM and did not select any token but you tried to use an attribute as modifier an error message will remind you to select a token first.


# Basic Rolls

The basic rolls will simple roll one of the named dice. The rolls will be affected by the [Advantage](#Advantage) setting.

# Advanced rolls

The advanced rolls give possibilities to create more complex dice rolls.

![Advanced](https://i.imgur.com/4bjoCSz.png)

1. Dice count
2. Dice type
3. Ability modifier
4. Other modifier

# Optional settings

## None
No modification will be applied to your dice roll.

## Explode
If for example used for `4d4` the roll command would be like `/r 4d4x`. Any roll of 4 will trigger a new die to be rolled.

## Advantage
As usual in dnd5e two dice are used for a throw with advantage and the higher result is retained.

To roll a d20 like this, the command would look like ´/r 2d20kh´.

## Elven Accurancy
This dnd5e trait allows to roll an additional die on advantage as described under the option.

To roll a d20 like this with advantage, the command would look like ´/r 3d20kh´.

## Disadvantage
Similar to advantage in dnd5e two dice are used for a throw with disadvantage and the lower result is retained.

To roll a d20 like this, the command would look like ´/r 2d20kl´.

## Count success
Will count rolled dice that meet a given condition like:
* greater than
* greater than or equal
* lower than
* lower than or equal

![Count successs](https://i.imgur.com/C2tVeJV.png)

A condition can be selected in the dropdown (1) and a border can be specified in the input (2).

## Mode
Mode specifies if the roll will be made as
* Public Roll, so that everybody can see it.
* GM Roll, so that only you and your GM can see it.
* Blind Roll, so that only your GM can see it.
* Private Roll, so that only you can see it.

Please be aware that Mode only works if your roll mode in chat is set to public roll.

![Public Roll](https://i.imgur.com/qiVPgM3.png)

# Roll
Will roll your dice in chat.