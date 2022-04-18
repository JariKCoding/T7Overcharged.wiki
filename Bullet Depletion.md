# Bullet Depletion

## What is bullet depletion?

In Call of Duty games after Black Ops 3 you can see that on the viewmodel of the weapon the amount of bullets that are visible are actually the right amount. In older games you can see that all bullets are visible, no matter how many bullets you have left. This modification will also make this possible for Black Ops 3.

![happyamusedalbatross.gif](https://gfycat.com/happyamusedalbatross)

<div style='position:relative; padding-bottom:calc(56.25% + 44px)'><iframe src='https://gfycat.com/ifr/HappyAmusedAlbatross' frameborder='0' scrolling='no' width='100%' height='100%' style='position:absolute;top:0;left:0;' allowfullscreen></iframe></div>

## Setup

Firstly you need to have T7Overcharged installed in your mod/map, if that is done correctly bullet depletion will automatically be applied.

## Model

We are using the bones of the viewmodel to show different amount of bullets. You can set this up in 2 different ways.

### Sequential

Using this mode the bone is visible when there is atleast x amount in the clip. This can be used for example for a string of bullets.

For this you have to name your joints as follows: tag_bullet_deplete_sqtl_{AMMO COUNT}_animate

For example: tag_bullet_deplete_sqtl_00_animate, tag_bullet_deplete_sqtl_06_animate, tag_bullet_deplete_sqtl_11_animate

### Swap

Using this mode the bone is only visible when there is exactly x amount in the clip. This can be used for example for springs that hold the bullets in place.

For this you have to name your joints as follows: tag_bullet_deplete_swap_{AMMO COUNT}_animate

For example: tag_bullet_deplete_swap_00_animate, tag_bullet_deplete_swap_06_animate, tag_bullet_deplete_swap_11_animate

### Dual Wield

If you wish to add this to a dualwield gun aswell, all you have to do for the left weapon is add "_le" as suffix to the joint name.

## Animations

During some animation you don't want this active however. An example of this is while reloading it puts the magazine back and the bullets will be invisible untill the _reload add_ statetimer has passed. To get around this I've added a new notetrack type. With this notetrack you can disable the depletion when the old magazine is dropped and enable it again when the _reload add_ statetimer has passed.

To add this new notetrack type open the file root/deffiles/xanim.awi. On line 339 you need to add the following:

      ,
      "Disable Bullet Depletion",
      "Enable Bullet Depletion"

When you reopen APE you can apply the notes on the animations like this:
![Image of APE notetracks](/img/bd_ape_notetrack.png)

You also need add the Enable Bullet Depletion notetrack to the pullout, putaway and idle animation on frame 1. This is for when the player switches weapons after the Disable Bullet Depletion notetrack has fired.
