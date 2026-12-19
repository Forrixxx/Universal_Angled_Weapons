Check the video description, it contains a lot of useful information and links!

Turns your arsenal into angled fake-3D weapons with realistic behavior. Fine-tune everything in the options menu. Works with ANY IWADs and mods.

Finally, the "third arm growing out of the center of your chest" problem is solved! I spent a long time testing all kinds of weapon packs, including angled ones, yet they were all just flat images drawn on the screen, and an abundance of voxel or 3D weapon packs practically doesn't exist, even in 2026. Many weapon packs look great, sure, but they end up breaking the game balance or ruining the atmosphere, and almost none of them offer flexible customization. I really wanted to come up with a universal solution to this problem...

Then an unexpected and simple idea hit me: what if, instead of putting flat HUD drawings on the screen, we give the player the actual world pickup sprites of the weapons as they lie on the map? Those sprites look awesome, yet you only see them for a split second a couple of times per playthrough. By turning them into physical cutouts in the game world, you can easily adjust them in mid-air — move them around, scale them up or down, tilt them, and more!

Before this, I spent several months studying tons of mods and building my own. In my Serious Effects mod, I figured out how to turn flat ground sprites into spinning physical cutouts, and I later used that same cutout mechanic in my first-person legs mod (Immersive First Person). Around that time, my still-rough first-person weapon mod, the finished version of which you are looking at right now, suddenly came to life in a whole new way!

The illusion of 3D depth is built by stacking 20 layers of these exact cutouts with a customizable spacing step between them. After testing this with plenty of weapon packs, I realized that this setup is more than enough for a convincing, realistic effect. Of course, true voxel models might look better, but someone has to craft them by hand for every single weapon pack, which takes a ton of time and effort. Stacking the existing pickup sprites, on the other hand, is a truly universal, vanilla-friendly solution that works right out of the box!

Here is what the mod does: it dynamically aligns the weapon with your current view pitch, supports movement bobbing, and renders weapon switch and reload animations (if the weapon has one); projectiles and bullets actually fire straight from the weapon's muzzle toward your crosshair rather than spawning from the bottom center of the screen; and the weapon dynamically reacts to changes in the lighting and color of the sectors you stand on.

This minimod comes in handy for two main things:

- Giving all classic Doom engine games and any custom weapon mod an angled, pseudo-3D perspective without manually redrawing every HUD sprite.

- Fine-tuning the look of your guns and every detail of their behavior on the fly through a comprehensive options menu.

The default settings are tuned strictly for vanilla Doom, so don't be afraid to experiment — use it with any Total Conversions and weapon packs (especially centered ones), and simply tweak the sliders to fit your setup!

ATTENTION! Known issues & solutions!

- If a custom weapon lacks a valid weapon spawn sprite, it automatically falls back to its standard HUD sprite.
  
- If a mod actually includes a ground pickup sprite, but it's so broken or misaligned that none of my mod's settings can save it, that's on the author of that mod, so either ask them to fix it, or grab SLADE and tweak the sprite yourself.

- If you prefer to keep the original weapon view due to compatibility issues or personal preference (for example, if a weapon in that slot is already angled), you can disable the mod for individual slots.

- If some custom weapons happen to have their sprite facing backward, just toggle the flip setting for that specific slot.

- If a single slot holds multiple weapons that require vastly different thickness, scale, or positioning, you can either reassign those weapons to different slots inside the mod's KEYCONF using SLADE, or... just live with this limitation. I have no idea how to create individual menu options for a million different weapon class names.

- If a map has a massive number of actors, the weapon sprites might jitter or disappear — unfortunately, this is a limitation of the engine itself.

Special thanks to Jarewill for the inspiration and implementation example and a huge thank you to every modder in our community — everyone's hard work matters, and together we can achieve great things!

The mini mod was tested on UZDoom 5.0.3, but it should also be supported on GZDoom 4.10+. Please note that it uses ZScript.

MODDERS:

Feel free to include Universal Angled Weapons mini mod in your projects, as long as I am given credit for it. You must include all files in your mod.

You don't need to ask for my permission to embed Universal Angled Weapons into your projects! Happy modding!
