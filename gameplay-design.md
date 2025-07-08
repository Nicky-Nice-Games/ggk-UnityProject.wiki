# Gameplay Design Contents

- [Mechanics](#mechanics)
- [Game Flow](#game-flow)
- [Game Modes](#game-modes)
- [Level and Track Design](#level-and-track-design)
  - [Track Guidelines](#track-guidelines) 
  - [Track Designs](#track-designs)
  - [Track Roster](#track-roster)
- [Items and Power-Ups](#items-and-power-ups)
  - [Item Overview](#item-overview)
  - [Item Categories](#item-categories)
  - [Item Design](#item-design)
  - [Item Roster](#item-roster)
- [Secrets](#secrets)

# Gameplay Design

## Mechanics

In this game, the player will be driving a kart around the course as fast as possible in a race.
The kart can drift around corners, which is intended for more competitive players.
Also, players can throw and use items, which can be upgraded as well. These are intended to help level the playing field so anyone could hypothetically win.

## Game Flow

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut dictum dolor risus, ut posuere nisl mollis sit amet. Interdum et malesuada fames ac ante ipsum primis in faucibus. Nulla rutrum malesuada odio, eu eleifend lectus porta non. Vestibulum aliquet turpis urna, in volutpat dui facilisis eu. Praesent ut auctor lacus. Proin sed facilisis ex. Curabitur sed molestie ex. Vivamus hendrerit mattis orci, sit amet dictum orci. Nam lectus orci, auctor sed felis ac, pretium pellentesque metus.

## Game Modes

- Quick race
  - The MVP
- Grand prix
- Time trial

## Level and Track Design

### Track Guidelines

Requirements

Each track needs the following:
- 1 shortcut only accessible via a tier one boost item
- 1 shortcut only accessible via a tier one offensive item
- 1 very minor and short alternative path
   - path A is X seconds long (simpliest form is 1 second base) 
   - path B is 2X seconds long (simpliest form is 2 seconds base) but includes an item pickup
     - If you have no other place for your "golden brick" this is a good starting default spot.

### Track Designs

4 tracks
- Quarter Mile Corridor
- Outer Campus Loop
- Golisano 2nd Floor
- Mobius Brick Strip
- SAU
- Gracie’s woods (squirrels)
- The SHED
- Global Village
- Red Barn
- Dorms Dining and other dormside spaces
- "Tiger Tunnels"
  - Inspired by the tunnels under the dorms

Have the level design team pitch ideas
- Polisini center upper loop
- Tunnels under the dorms

Names of the cups?
- Undergrad cup
- grad cup
- student cup
- teacher cup
- IGM cup
- college cup

### Track Roster

Cup 1
- Outer Loop
- Inner Loop
- Golisano
- Rainbow Road

Cup 2
- ??? (Polisini Center Upper Loop)
- ??? (Gracie's Woods - Winter Theme)
- Dorm Room
- ??? 

## Items and Power-Ups

### Item Overview

4 categories leveled up by bricks

*Golden brick* instant level 4 

### Item Categories

Items have 4 categories:
1. Offense
2. Defense
3. Trap
4. Speed

#### Item Category Color Guide

| Item Category | Color Name | Color Code | Color |
| :------------ | :--------- | :----------| :-----|
| Offense       | Red        |            | ![red](media/images/red_16x16.png) |
| Defense       | Blue       |            | ![blue](media/images/blue_16x16.png)|
| Trap          | Yellow     |            | ![yellow](media/images/yellow_16x16.png)|
| Speed         | Green      |            | ![green](media/images/green_16x16.png)|

#### Design Thinking behind Color Choices:

- Overall template follows the standard game template of red, blue, yellow, green for 1,2,3,4 ordering.
- Offense: Red
  - Red is aggressive
- Defense: Blue
  - Blue is calming
- Trap: Yellow
  - Yellow is often associated with caution and hazard
  - yield signs
- Speed: Green
  - green means go
  - green has life and energy. things with energy go fast? 

### Item Design

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque sed placerat dui. Integer ornare feugiat porta. Pellentesque congue sem vel tortor congue, ut dignissim lacus dapibus. Donec pharetra enim sit amet nulla sollicitudin, in blandit ex sollicitudin. Nulla laoreet, odio vel mattis dictum, leo leo imperdiet magna, quis suscipit tellus risus in ligula. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Donec sed est pharetra, tincidunt tortor sit amet, fringilla lacus. Sed pellentesque felis lacus, vel fermentum metus luctus porta. Aenean tempus lorem non nibh volutpat, vitae elementum leo rutrum. Duis a justo nisl. Aenean faucibus iaculis cursus. Nulla sit amet efficitur neque, id facilisis enim. Sed porttitor molestie lectus nec scelerisque. Aenean bibendum urna sed cursus dapibus.

Why the categories?
- learnability
- clear design spaces to occupy and cover

Why the tier system?
- We hope to give the illusion of interesting player choice within our guided gameplay balance.

### Item Roster

Again items are organized into four categories:

| |Category|Tier 1||Tier 2||Tier 3||Tier 4||
| :--------|-|-:|:-|-----:|:-|------:|:-|------:|:-|
| ![red](media/images/red_16x16.png)|[Offense](#offense-items)|<img src="media/images/gameplay-design/item_offense_tier_01_puck.png" width="64">|[Straight Puck](#straight-puck)|<img src="media/images/gameplay-design/item_red_shell.png" width="64">|[Homing Spikey Puck](#homing-spikey-puck)|<img src="media/images/gameplay-design/item_triple_red_shell.png" width="64">|[Triple Homing Spikey Puck](#triple-homing-spikey-puck)|<img src="media/images/gameplay-design/item_blue_shell.png" width="64">|[Flying First Place Homing Spikey Puck](#flying-first-place-homing-spikey-puck)|
| ![blue](media/images/blue_16x16.png)|[Defense](#defense-items) ||[4 Second Shield](#4-second-shield)||[6 Second Shield](#6-second-shield)||[8 Second Reflecting Shield](#8-second-reflecting-shield)||[10 Second Reflecting and Bumping Shield](#10-second-reflecting-and-bumping-shield)|
| ![yellow](media/images/yellow_16x16.png)|[Trap](#trap-items)||[Oil Slick](#oil-slick)||[Cracked Brick Wall](#cracked-brick-wall)||[Confused Ritchie](#confused-ritchie)||[Fake Power Up Block](#fake-power-up-block)|
| ![green](media/images/green_16x16.png)|[Speed](#boost-items)||[Rocket Boost](#rocket-boost)||[Double Rocket Boost](#double-rocket-boost)||[Flying Rocket Boost](#flying-rocket-boost)||[Warp Boost](#warp-boost)|

#### Offense Items
1. [Straight Puck](#straight-puck)
2. [Homing Spikey Puck](#homing-spikey-puck)
3. [Triple Homing Spikey Puck](#triple-homing-spikey-puck)
4. [Flying First Place Homing Spikey Puck](#flying-first-place-homing-spikey-puck)

##### Straight Puck

<img src="media/images/gameplay-design/item_offense_tier_01_puck.png" width="250">
<img src="media/images/gameplay-design/item_green_shell.png" width="250">

A tier one (base) level offensive projective. Here we hope to copy the design space of the "Green Shell" from the Mario Kart franchise. 

**Design Space:** 
- Quick, easy, simple.
- Fast
- Low cost
- Easy to use, hard to master

**Why would I upgrade**
- N/A

**Theming:** We hope to play with the theme of RIT hockey for this item.

**Color**
- maybe keep it black?
- standard hockey puck color

**Silhouette:**
- Brainstorm with content concept design.
- suggestion: 
  - simple. 
  - follow a hockey puck almost exactly

***

##### Homing Spikey Puck

<img src="media/images/gameplay-design/item_offense_tier_01_puck.png" width="250">
<img src="media/images/gameplay-design/item_red_shell.png" width="250">

A tier two level offensive projective. Here we hope to copy the design space of the "Red Shell" from the Mario Kart franchise. 

**Design Space:** 
- Helps with "rubber banding", but focuses on the short term goal.
- focuses on the kart 1 place in front of user. 
- easier to use than level one because of the homing feature

**Why would I upgrade**
- trade the instant time to use with waiting to gain the affordance not to aim, fire and forget, more helpful for less skilled players

**Theming:** We hope to play with the theme of RIT hockey for this item.

**Color**
- maybe switch it to red?
- red is aggressive
- shows that this item is slightly more aggressive than the tier one version

**Silhouette:**
Here, we should probably change the silhouette.
- Brainstorm with content concept design.
- we shouldn't rely on a color swap alone.
- Failure of Mario Kart
  - does not account for red/green color blind in their item design
  - multiple accessability points
  - change color and silhouette
- suggestion: Add spikes to the base puck?
  - spike are triangular and pointy, which suggests aggression
  - shows that this item is slightly more aggressive than the tier one version
  - this addition in size/volume to the silhouette also suggests that this item is "more" than the tier one version, which it is because we added "homing"

**Other Notes**
- Maybe it spins as it travels towards its target
- from a content space, we gain return on investment with this item time wise.
   - if we make the previous tier item, we don't have much work to do on this item, we only slightly change its silhouette by adding a few spikes, and we do a color swap on our previous texture

**Concept Images:**

<img src="media/images/gameplay-design/item_offense_tier_02_homing_puck_concept_01.png" width="250">

***

##### Triple Homing Spikey Puck

<img src="media/images/gameplay-design/item_offense_tier_03_triple_homing_puck.png" width="250">
<img src="media/images/gameplay-design/item_triple_red_shell.png" width="250">

A tier three level offensive projective. Here we hope to copy the design space of the "Triple Red Shell" from the Mario Kart franchise. 

**Design Space:** 
- Helps with "rubber banding", but focuses on the short/medium term goal.
- focuses on the kart 1 place in front of user.
- but more uses
   - so you can hit a slightly further target a few times to catch up
   - or hit multiple different targets  

**Why would I upgrade**
- More options for playe choice

**Theming:** We hope to play with the theme of RIT hockey for this item.

**Color**
- should keep the same color as tier 2 this item functions the same

**Silhouette:**
- should keep the same silhouette as tier 2 this item functions the same

**Other Notes**
- from a content space, we gain return on investment with this item time wise.
   - if we make the previous tier item, we instantly get this item complete as well

***

##### Flying First Place Homing Spikey Puck

<img src="media/images/gameplay-design/item_offense_tier_01_puck.png" width="250">
<img src="media/images/gameplay-design/item_blue_shell.png" width="250">

A level four (Final/Max) offensive projective. Here we hope to copy the design space of the "Spikey Shell", aka blue shell, from the Mario Kart franchise. 

**Design Space:** 
- Helps with "rubber banding".

**Why would I upgrade**
- I need to target the player in first, but there are other racers in between me and 1st.

**Theming:** We hope to play with the theme of RIT hockey for this item.

**Silhouette:**
Here again, we should probably change the silhouette.
- Brainstorm with content concept design.
- suggestion: Add wings to the spikey homing puck?
  - follows the template from before, but now adds "flying"

**Other Notes**
- from a content space, we gain return on investment with this item time wise.
   - if we make the previous tier item, we don't have much work to do on this item, we only slightly change its silhouette by adding a two wings (should we animate flapping on those wings? - maybe not needed on the first pass), and we do a color swap on our previous texture

***

#### Defense Items
1. [4 Second Shield](#4-second-shield)
2. [6 Second Shield](#6-second-shield)
3. [8 Second Reflecting Shield](#8-second-reflecting-shield)
4. [10 Second Reflecting and Bumping Shield](#10-second-reflecting-and-bumping-shield)

##### 4 Second Shield

- Become invulnerable for 4 seconds
- have projectiles that hit you (like a green shell) pop and be destroyed

***

##### 6 Second Shield

- Become invulnerable for 6 seconds
- have projectiles that hit you (like a green shell) pop and be destroyed

***

##### 8 Second Reflecting Shield

- Become invulnerable for 8 seconds
  - also have projectiles that hit you (like a green shell) bounce off you as if you were a wall


***

##### 10 Second Reflecting and Bumping Shield

- Become invulnerable for 10 seconds
- also have projectiles that hit you (like a green shell) bounce off you as if you were a wall
- if you bump someone or hit someone with this shield, then they spin out as if they were hit by a green shell, banana, etc, etc

***

#### Trap Items
1. [Oil Slick](#oil-slick)
2. [Cracked Brick Wall](#cracked-brick-wall)
3. [Confused Ritchie](#confused-ritchie)
4. [Fake Power Up Block](#fake-power-up-block)

##### Oil Slick

- acts like a mario kart banana

***

##### Cracked Brick Wall

- for now for this item, 
  - stub it out as a new level 2 item
  - new temp function allows it to block a puck while maintaining oil slick behavior

***

##### Confused Ritchie

- spawn a temp grey cylinder
  - if the player drives through this object
    - reverse controls for 10 seconds
      - accellerate becomes backwards
      - left becomes right


***

##### Fake Power Up Block

- acts like a mario kart fake item block

***

#### Boost Items
1. [Rocket Boost](#rocket-boost)
2. [Double Rocket Boost](#double-rocket-boost)
3. [Flying Rocket Boost](#flying-rocket-boost)
4. [Warp Boost](#warp-boost)

![Energy Drink Explosion!](media/images/gameplay-design/items/item_speed_tier_00_energy_drink.png)

##### Rocket Boost

- acts like a mario kart mushroom
- spawn a "rocket" on your kart (center back)
- increase your speed by 100% for 3 seconds

***

##### Double Rocket Boost

- spawn two "rockets" on your kart (left back and left right)
- increase your speed by 200% for 3 seconds

***

##### Flying Rocket Boost

- lift your kart up in the air (above other karts on the road)
  - helps you avoid hitting other karts and items
- spawn two "rockets" on your kart (left back and left right)
  - rockets are 2 times the size as the two rockets from previous tier
  - white and blue flames on these rockets? give a sense of even hotter
- increase your speed by 300% for 3 seconds

***

##### Warp Boost

- jump through a warp portal and move your kart up 3 map checkpoints

***

## Secrets

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut dictum dolor risus, ut posuere nisl mollis sit amet. Interdum et malesuada fames ac ante ipsum primis in faucibus. Nulla rutrum malesuada odio, eu eleifend lectus porta non. Vestibulum aliquet turpis urna, in volutpat dui facilisis eu. Praesent ut auctor lacus. Proin sed facilisis ex. Curabitur sed molestie ex. Vivamus hendrerit mattis orci, sit amet dictum orci. Nam lectus orci, auctor sed felis ac, pretium pellentesque metus.
