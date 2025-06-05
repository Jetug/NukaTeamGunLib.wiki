# Default animations
Default weapon animator has a list of animations that it supports.
If you are making an addon, you can create your own weapon animator and animate your weapon however you like.

hold - Idle animation, plays when no other animation is playing.

equip -  Plays while equipping a weapon.

shot - Plays while firing a weapon.

reload - Plays while reloading a weapon.

hide - Plays while putting away a weapon.

charge - Plays during the delay before the shot.

inspect - Weapon inspection animation.

chamber1 - Revolver drum rotation animation, you need to add animation for each rotation of the drum: chamber1, chamber2, ..., chamber[max ammo]; 

If your weapon can be held in both hands or in one hand, you can add one handed variant for each animation, just add the suffix _one_hand to its name. Like this: hold_one_hand, shot_one_hand, etc.

# Creating animations
Go to the **Animate** tab in Blockbench, press the **Add Animation** button and create the animation named "**hold**"

![animation](https://github.com/user-attachments/assets/40b4fdfd-213e-4fd8-ab00-bf53f47a152e)
![animation2](https://github.com/user-attachments/assets/1f29454c-7ec0-4dc3-954b-24aa9f31ca77)

Set the hands in the right position.

![animation3](https://github.com/user-attachments/assets/fa604915-0050-480d-8f13-bd9f6c464723)

Now now you can duplicate this animation (ctrl+D) and make on its base all other animations.

# Sounds
To make your weapon play sounds, you need to add a sound effects to your animation.
1) Click the **Animate Effects** button
2) Click the **+** button next to the **Sound** field in the **Effects** block
3) Specify the sound name
4) You can click the **Select Sound File** button and load your sound file so you can hear in in Blockbench

![sounds](https://github.com/user-attachments/assets/70274f0d-2941-4d2c-9e28-1d64b31094df)

# Export
Once you have finished all the animations, you can save them to a file. Just click the save button at the top of the animation list.
![animation4](https://github.com/user-attachments/assets/8ba0eb8e-f7bd-4264-b97c-552f75471b33)
