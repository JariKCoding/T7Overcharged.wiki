## What is bullet depletion?

In Call of Duty games after Black Ops 3 you can see that on the viewmodel of the weapon the amount of bullets that are visible are actually the right amount. In older games you can see that all bullets are visible, no matter how many bullets you have left. This modification will also make this possible for Black Ops 3.

![Original link: https://gfycat.com/happyamusedalbatross](https://thumbs.gfycat.com/HappyAmusedAlbatross-size_restricted.gif)

High res: https://gfycat.com/happyamusedalbatross

## Setup

Firstly you need to have T7Overcharged installed in your mod/map, if that is done correctly bullet depletion will automatically be applied.

## Model

We are using the bones of the viewmodel to show different amount of bullets. You can set this up in 2 different ways.

### Sequential

Using this mode the bone is visible when there is atleast x amount in the clip. This can be used for example for a string of bullets. In this case you want to have the last bullet in the clip binded to the 00 bone.

For this you have to name your joints as follows: tag_bullet_deplete_sqtl_{AMMO COUNT}_animate

For example: tag_bullet_deplete_sqtl_00_animate, tag_bullet_deplete_sqtl_06_animate, tag_bullet_deplete_sqtl_11_animate

### Swap

Using this mode the bone is only visible when there is exactly x amount in the clip. This can be used for example for springs that hold the bullets in place.

For this you have to name your joints as follows: tag_bullet_deplete_swap_{AMMO COUNT}_animate

For example: tag_bullet_deplete_swap_00_animate, tag_bullet_deplete_swap_06_animate, tag_bullet_deplete_swap_11_animate

### Dual Wield

If you wish to add this to a dualwield gun aswell, all you have to do for the left weapon is add "_le" as suffix to the joint name.

## Animations

During some animation you don't want this active however. An example of this is while reloading it puts the magazine back and the bullets will be invisible untill the _reload add_ statetimer has passed. To get around this I've added new notetrack types. With this notetrack you can disable the depletion when the old magazine is dropped and enable it again when the _reload add_ statetimer has passed. This is specifically called Reload Mode as event, this is because during this the bullet depletion will still work but there will still be looked at the amount of stock ammo the player has.

There is also an event for disableing bullet depletion completely and you also need to specify the hand in which the weapon is.

![Image of APE bullet depletion events](img/bd_events.png)

To add this new notetrack type open the file root/deffiles/xanim.awi. On line 434 you need to replace the following:

      else if( actionType == "Rumble" )
	{
		Asset.AddEntry_AssetCombo( id + "actionparam1", "rumble" ).SetTitle( "Rumble" ).Show( show ).SetSave( show );
		Asset.AddEntry_String( id + "actionparam2", "" ).SetTitle( "Param2" ).Show( false ).SetSave( show );
	}

with:

      else if( actionType == "Rumble" )
	{
		Asset.AddEntry_CheckBox( id + "actionparam2", false ).SetTitle( "Bullet Depletion" ).Show( show ).SetSave( show ).UpdateOnChange( true );
		if (Asset.GetEntryValue( id + "actionparam2" ) == "1") {
			array<string> bullet_depletion_events = {
				"Disable Bullet Depletion Right",	"Disable Bullet Depletion Left", "Enable Bullet Depletion Right",	"Enable Bullet Depletion Left",
				"Disable Reload Mode Bullet Depletion Right",	"Disable Reload Mode Bullet Depletion Left", "Enable Reload Mode Bullet Depletion Right",	"Enable Reload Mode Bullet Depletion Left"
			};
			Asset.AddEntry_Combo( id + "actionparam1", BuildEntryCombo( "", bullet_depletion_events )).SetTitle( "Bullet Depletion Event" ).Show( show ).SetSave( show );
		} else {
			Asset.AddEntry_AssetCombo( id + "actionparam1", "rumble" ).SetTitle( "Rumble" ).Show( show ).SetSave( show );
		}
	}

When you reopen APE you can apply the notes on the animations by choosing as action Rumble and then checking the Bullet Depletion checkbox. You can then choose what event you want to do:

![Image of APE notetracks](img/bd_ape_notetrack.png)

You also need add the Disable Reload Mode Bullet Depletion events to the pullout, putaway and idle animation on frame 1. This is for when the player switches weapons after the Enable Reload Mode Bullet Depletion event has fired.
