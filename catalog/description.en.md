Health by body parts: head, torso, both arms and both legs, each with its own health from 0 to 100. Damage piles up in the
part that was hit, and the hurt parts get in your way.

- **Legs.** A hurt leg slows the run and the sprint and weakens the jump; a leg that is out means no jump at all.
- **Arms.** Hurt arms shake the camera while you aim.
- **Head.** A hurt head blurs the screen from time to time.
- **Torso.** A hurt torso lowers the weight you can carry before you get overloaded.
- **Treatment.** A bandage treats the most hurt part, medkits treat all parts at once (the table of items is
  `gwd_body_health_items.ltx`). Parts recover slowly by themselves with the game time while you do not bleed.
- **A part does not kill.** Penalties only. The hard mode "death by head or torso" is an option, off by default.
- **Indicator.** Six colored blocks on the screen: green, yellow, red, dark red. Show always, only while hurt, or not at all.
- **Settings** (the tab "Body health"): enable the addon, the indicator, the threshold and the strength of the penalties,
  shaking arms, blur, torso weight, recovery, the share of damage that goes to the parts, the hard mode.
- **Saves.** The health of the parts is kept in the save. Turning the addon off takes all penalties back.

For testing: the console commands `gwd_body_health_hurt <part> <points>` and `gwd_body_health_reset`. The addon depends on
no other addon; it changes the actor parameters (speed, jump, weight) only by additions and does not overwrite the values of
others.