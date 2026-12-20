Deep Down (Alpha)
-
A first-person survival horror stealth game built in Unreal Engine 5. Inspired by Alien: Isolation. Project is in Alpha, so some elements may be incomplete or subject to change.

Gameplay showcase: 
-
[Watch the gameplay showcase on Youtube](https://youtu.be/JJe5SkYPWBA)

Images:
-
<img width="1916" height="1080" alt="image (13)" src="https://github.com/user-attachments/assets/fd417c04-a5c8-4f51-be83-d58ea5687338" />
<img width="1910" height="1080" alt="image (14)" src="https://github.com/user-attachments/assets/d7c4d23b-0b81-4d8d-8367-ad5c17465827" />
<img width="1918" height="1080" alt="image (15)" src="https://github.com/user-attachments/assets/2b21cf96-0465-45ea-b38c-f4a6c2362304" />

Key features:
- 
- **Enemy AI and detection:** Features a prominent stalker enemy in **Biotrap** who uses sight and sound detection mechanics, with AI patrol behaviours managed through Unreal Engine's Behaviour Tree and Blackboard systems.
- **Stealth mechanics:** Player can use the environment to their advantage: sound lures to distract Biotrap, and use the walls of the facility and lockers to break line of sight.
- **Level and encounter design:** Objective-based levels visually inspired by underground facilities. Mix of scripted chases and open stealth sections.
- **Architecture:** Event-driven gameplay systems and reusable Blueprint components, including Biotrap's AI and environmental objects.

Controls:
-
(Note: these controls are remappable in the game's main menu except for looking around. Listed below are the defaults)
- W/A/S/D = Movement (creates soft noise)
- Mouse = Look around
- Q/E = Lean left / right
- Shift = Crouch (sound reduced while moving in crouch, but movement speed is lower)
- Spacebar (held) = Sprint (consumes stamina + creates loud noise)
- LMB (Left mouse button) = Interact / Grab item
- RMB (Right mouse button) = Throw item (if holding one)
- F = Toggles Flashlight On/Off
- Escape = Pause

To run locally on your machine:
-
- Ensure **Unreal Engine 5.7.4** and **Git LFS** are installed on your machine.
- Clone this repository: git clone https://github.com/GriseousM2/DeepDown.git
- (if using C++) Right click "DeepDown.uproject" and select Generate Visual Studio project files
- Double click "DeepDown.uproject" to open.

Credits:
-
- Gameplay programming and Blueprint development, character art/animation, level/environment design, narrative = GriseousM2
- Audio files = sourced from Pixabay (except for creature sounds, voiced by GriseousM2)
- Texturing = GriseousM2, with selected patterns are sourced from Textures.com
