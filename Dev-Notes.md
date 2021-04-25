
### 2/12/21

**Map Development** – For the initial sprint of map development I have achieved a lot. I began with the production of the two different home bases for each team. There will be team winter and team desert (tentative) to match the themes of the map.  

**Home Base Themes** – Each side has its own color scheme in order to match the theme of each side. The winter side I went with a white and gold color scheme with icy blue water in order to match the winter theme. On the other side I featured a black and silver color scheme with orange glowing accents. This feels like a darker/evil side which is opposite of the light and bright winter side and naturally gives a feel of the two being opposite and pose threats to one another. 


**Home Base Features** - Each side features a unique feel to it. One side has 5 starter pads for the 5 characters that the players start on (each one will be chosen at random). There are 3 inhibitor turrets to defend the king. These inhibitors have a smooth transition from the lane to the home base area. 
- Added 5 starter pads to each starting area
- Added a statue as a temporary king
- Added several waterfalls to the winter side base
- Added orange hues to walls in the desert side base
- Each side got 3 turrets to defend the king
- Added stairs to both sides to add a feel of a more dramatic entrance 
- Created 3 different lane entrances and 2 different jungle entrances


**Laning** - One of the first things I did when designing the map was to properly disperse the lane towers in order to make sure the timing and length of towers was the same for each side. I did this by finding out how long it takes to go to towers in other MOBAS and I found there was a consensus that lanes are shorter than I expected. The big reasoning in my opinion is that keeping players in the action is super important. Most games that are popular today are ones that are quick, constant action for about 20minutes. Which is what we want to shoot for, so distance between towers/objectives is a crutial part in achieving a goal of play time. To break it down here are some numbers.  

**Timing** 

start to t2 tower 

10, 20, 32sec 

  

mid 

10, 18, 25sec 

  

t2 tower to mid (through the river/middle jungle) 

20sec 

  

time between enemy t2 towers 

15sec 

 **Lane Design**
- Added a snowy/rocky path for the winter side
- Added a variety of trees, bushes and logs to the side of the lane
- Added purple grass to add some color variety to the scene
- Added elevated platforms for the lane turrets
- Added icy cliffs to give a more environmental feel
- Added ice sickles with a blue hue
- Added fortress walls to blend with the path and statue design
- Added snow particle system


**Side Lane Objectives** – Each side lane (duo and solo) will feature a side objective that will spawn periodically. One side will feature a winter themed objective and the other an evil/desert themed objective.  
- Added vertical rock path 
- Added rocks to the wall to give a more nature feel
- Added 6 stone and brass structures
- Added fire embrasures above the structures
- Added a spawn area for a winter themed creature that will provide bonus gold.

 

**Jungle** – Began a general layout for the jungle and what theme I want to go with. It is going to be a very dense rocky jungle. Specifically, for the river area I want it to feel like a cave system. For the outer areas I want it to feel more like a jungle and then they will meet in a smooth, interesting fashion.
- Added a water plane across the map 
- Added an area for the 2 major objectives 
- Added 3 entrances to the side lane
- Added exotic glowing flowers
- Added green gem deposits
- Added stalacite cave rocks


***

### 2/19/21

- Made significant changes to dev notes

**Lane Design**
- Added rocky/desert path
- Added walls to seperate path from scenery
- Added stairs for the turret platform
- Added castle walls and towers
- Added wooden door to frame
- Added desert/castle debris
- Added metal fire cage
- Added stone archway
- Added dead trees

***

### 2/26/21

**Lane Design**
- Mirrored side lanes
- Created lanes for midlane
- Added towers to midlane

**Jungle**
- Added cave system following the river
- Added walls to the jungle on winter side
- Added moss covered rocks to the jungle
- Added arch ways
- Added spawn platforms for the camps
- Added entrances from cave to jungle
- Added traingular statue 


***

### 3/5/21
**Jungle**
- Added all jungle assets to the other 3 sections
- Added mossy floor tiling
- Added tropical trees
- Added mossy rocks and soil where the tiles meet the rocks
- Added ferns and grass to the soil

**Camps**
- Adjusted purple buff camps positions to flow with the lane better
- Added orange buff creature (movement speed)
- Added blue buff creature (mana regen)
- Added red buff creature (power)
- Added purple buff creature (attack speed)


***

### 3/12/21
**Characters**
- Added Kwang as a playable character
- Added Camera zoom change
- Added death animation to Kwang
- Added Wolf as first camp enemy
- Added hit animation to Wolf
- Added death animation to Wolf

**Combat BP**
- Added Melee overlap box
- Added tag system (Enemy)
- Added apply damage (set at 20)
- Added AnyDamage event
- Added health subtraction system to Kwang
- Added print string for health
- Added health subtraction system to Wolf

**Collision Notify**
- Created a beginning notifier function
- Created ending notifier function
- Created notifier name (MeleeAttack)
- Added notifier to each of kwangs 4 different attack animations


***

### 3/19/21
**Combat System**
- Created new character template for basic enemy AI
- Increased capsule size on enemies for better hit detection
- Added and removed several animation blueprints and delays
- Added collision combat system (AttackRange) to red buff
- Added collision combat system for both hands
- Created several different boolean variables to set when red buff can attack
- Created a custom event to set AIController focus
- Created a custom die event to destroy actor

**Animations**
- Removed animation sequence blueprints
- Added new state machines in animation graph
- Added animation update blueprint for speed and attack check (IsAlive)
- Added notifyer of start/end swing
- Created custom montage of right hit

***

### 3/26/21

**UI**
- Added level/experience bar to player
- Created blueprints for experience gain on kill
- Created blueprints for max experience until level up
- Added gold system to player
- Created blueprints for starting gold
- Created blueprints for gaining gold on kill
- Added UI for health and mana for player
- Added base health and mana regen for player
- Added health bar to red buff
- Added ability cards to player
- Added health potion
- Added health potion use animation

### 4/2/21

**Small Fixes**
- Created custom layout in photoshop for load screen
- Created blueprints for play and quit buttons
- Added hover function to play and quit buttons
- Fixed health potion resolution to fit box
- Added level up emitter for player
- Added spawn emitter to red buff
- Added death emitter to red buff
- Adjusted damage values for both player and red buff
- Added fire to the red buff camp
- Added vegetation to red buff camp
- Changed camp platform to lava 

***

### 4/9/21

**Turret**
- Applied idle animation for deactivate state
- Applied attack animaiton for active state
- Created sphere overlap detection system
- Created if boolean for activation
- Created blueprint system for rotations
- Created blueprint loop system for firing projectile

**Projectile**
- Created event overlap to apply damage to player
- Added an explosion emitter when it contacts the player

**Player Abilities**
- Added Q ability
- Added lightning particle effect to ability
- Added cooldown system to ability
- Added mana potion
- Added cooldown system for mana potion

***

### 4/16/21

**Sounds**
- Added announcer asset pack
- Added begin play sound
- Added sound for when player dies
- Added sound for players sword swing
- Added punch sound for red buff
- Added sound for when towers get destroyed
- Added sound for when red buff spawns
- Added sound for when red buff dies
- Added sound for when player levels up
- Added sound for when player uses ability
- Added sound for when player uses potion

**Fixes**
- Added dark desert side tower and functionality (same blueprints as light/winter turret)
- Added a blueprint so that when the player dies they return to the play/quit screen
- Changed velocity of turret projectile in order to hit the player more often
- Changed animation blueprint for players ability to run more smoothly
- Added blueprint/overlap so that player could damage enemies with ability

***

### 4/23/21

**Gitpage**
- In order to present my project to my peers I decided to make a showcase website using GitHub pages! In order to present everything in a timely manor, I decided to choose the biggest objectives achieved each month to highlight. I also provided information in the beginning on the thorough documentation of the project and why it is important in this industry. 
- I believed the best way to convey information for this style of project is explaining a visual image.

**Lane Minions**
- Created blueprint system for both Dawn and Dusk Minion.
- Added target point, waypoint system.
- Added ability to move to opponent minion when in specific range.
- Added health variable to both minions
- Added damage blueprint to each minion
- Added animation blueprint for each minion