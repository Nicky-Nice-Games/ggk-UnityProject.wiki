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

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Track Standards"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Track Standards]


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's your content converted into clean, structured <strong>Markdown format</strong> suitable for a <strong>GitHub Wiki</strong>:</p>
<hr>
<h1>🏁 Track Standards</h1>
<h2>Blender Measurements</h2>
<ul>
<li>
<p><strong>Standard track width</strong>: 40m (unless intended otherwise)</p>
</li>
<li>
<p><strong>Starting stretch</strong>: 45–60m to fit all karts and starting line</p>
</li>
<li>
<p><strong>Buffer zone</strong>: 5–10m of rough terrain on either side</p>
</li>
</ul>
<hr>
<h2>⏱️ Completion Times</h2>

Condition | Full Track | Per Lap
-- | -- | --
Without items | 3–4 min | 60–80 sec
With items | 2–3 min | 40–60 sec


<hr>
<h2>📏 General Rules</h2>
<ul>
<li>
<p>Gravity always faces <strong>down</strong> — no vertical loops or extreme elevation shifts</p>
</li>
<li>
<p>Turns must be completable <strong>without drifting</strong></p>
</li>
<li>
<p><strong>Skips</strong> must be intentional to prevent missing checkpoints</p>
</li>
<li>
<p>For <strong>branching paths</strong>, ensure player direction is clearly maintained after rejoining</p>
</li>
</ul>
<p>Each track must include:</p>
<ul>
<li>
<p>✅ 1 shortcut (tier 1 <strong>boost item</strong> required)</p>
</li>
<li>
<p>✅ 1 shortcut (tier 1 <strong>offensive item</strong> required)</p>
</li>
<li>
<p>✅ 1 alternative path (slightly slower, with a <strong>bonus incentive</strong>)</p>
</li>
<li>
<p>❓ Optional: <strong>Golden brick spot</strong></p>
</li>
</ul>
<hr>
<h2>🧩 Difficulty Levels</h2>
<h3>Beginner</h3>
<ul>
<li>
<p>No prior experience required</p>
</li>
<li>
<p>Minimize falls and sharp turns</p>
</li>
<li>
<p>Smooth onboarding experience</p>
</li>
</ul>
<h3>Intermediate</h3>
<ul>
<li>
<p>Sharper turns and some falling hazards</p>
</li>
<li>
<p>At least one obstacle</p>
</li>
</ul>
<h3>Unique</h3>
<ul>
<li>
<p>Not harder than intermediate</p>
</li>
<li>
<p>Features <strong>distinct flow or structure</strong>, e.g. verticality or winding paths</p>
</li>
</ul>
<h3>Difficult</h3>
<ul>
<li>
<p>Challenging, sharp turns and regular obstacles</p>
</li>
<li>
<p>Tests advanced player skill</p>
</li>
</ul>
<hr>
<h1>✅ Steps to Completion</h1>
<h2>1. High Concept and Inspiration</h2>
<p>Start by defining at least one of:</p>
<ul>
<li>
<p>A <strong>general shape</strong> (e.g., a simple loop)</p>
</li>
<li>
<p>A <strong>mechanic to highlight</strong> (e.g., spirals, speed bumps)</p>
</li>
<li>
<p>A <strong>real-world location</strong> to adapt</p>
</li>
<li>
<p>A <strong>theme</strong> (e.g., final exams)</p>
</li>
</ul>
<p>Plan a <strong>difficulty level</strong>, knowing it can change later during testing.</p>
<blockquote>
<p>💡 A full cup should ideally contain <strong>one track of each difficulty</strong>.</p>
</blockquote>
<hr>
<h2>2. Research</h2>
<ul>
<li>
<p>Use real-world <strong>maps</strong> for real locations — find start/finish and route</p>
</li>
<li>
<p>Analyze kart games:</p>
<ul>
<li>
<p>Mario Kart</p>
</li>
<li>
<p>LEGO Racers</p>
</li>
<li>
<p>Crash Team Racing</p>
</li>
<li>
<p>Sonic Racing series</p>
</li>
<li>
<p>Nightmare Kart</p>
</li>
</ul>
</li>
<li>
<p>Look for layout inspiration, shortcut placement, and flow patterns</p>
</li>
</ul>
<hr>
<h2>3. Level Sketching</h2>
<ul>
<li>
<p>Use <strong>graph paper</strong> or a consistent measurement system</p>
</li>
<li>
<p>Include <strong>top view</strong> (layout) and <strong>side view</strong> (verticality)</p>
</li>
<li>
<p>Label:</p>
<ul>
<li>
<p>Track direction</p>
</li>
<li>
<p>Start/finish lines</p>
</li>
<li>
<p>Features (with a <strong>legend</strong>)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>4. One-Pager</h2>
<ul>
<li>
<p>Include:</p>
<ul>
<li>
<p>Concept sketches</p>
</li>
<li>
<p>Reference/mood images</p>
</li>
<li>
<p>Track feel/theme/mechanics</p>
</li>
<li>
<p>Intended difficulty level</p>
</li>
</ul>
</li>
</ul>
<p>Examples:</p>
<ul>
<li>
<p>Dorm Room: classic one-pager</p>
</li>
<li>
<p>Golisano College: multi-slide layout for multi-level design</p>
</li>
<li>
<p>RIT Outer Loop: moodboard with map</p>
</li>
</ul>
<hr>
<h2>5. Building in Blender</h2>
<h3>Helpful Tutorials</h3>
<ul>
<li>
<p><a href="https://chatgpt.com/?utm_source=google&amp;utm_medium=paidsearch_brand&amp;utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&amp;utm_term=chatgpt&amp;gad_source=1&amp;gad_campaignid=21714513245&amp;gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&amp;gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE">Extruding along splines in Unity</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/?utm_source=google&amp;utm_medium=paidsearch_brand&amp;utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&amp;utm_term=chatgpt&amp;gad_source=1&amp;gad_campaignid=21714513245&amp;gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&amp;gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE">Blender UV Unwrapping</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/?utm_source=google&amp;utm_medium=paidsearch_brand&amp;utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&amp;utm_term=chatgpt&amp;gad_source=1&amp;gad_campaignid=21714513245&amp;gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&amp;gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE">Guard Rails Tutorial</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/?utm_source=google&amp;utm_medium=paidsearch_brand&amp;utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&amp;utm_term=chatgpt&amp;gad_source=1&amp;gad_campaignid=21714513245&amp;gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&amp;gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE">Track Creation Tutorial</a></p>
</li>
</ul>
<h3>Setup</h3>
<ol>
<li>
<p>Create a <strong>Plane</strong> mesh</p>
<ul>
<li>
<p>Resize to <strong>40m x 5m</strong> (Scale X = 20, Y = 2.5 if default size is 2m)</p>
</li>
</ul>
</li>
<li>
<p>Enter Edit Mode → <strong>Loop Cut</strong> → Add 8 subdivisions</p>
<ul>
<li>
<p>Prevents bumpy transitions during track elevation</p>
</li>
</ul>
</li>
<li>
<p>Add a <strong>Path</strong> from the Curve menu</p>
<ul>
<li>
<p>Set <strong>Twist Method</strong>: <code inline="">Z-UP</code> to avoid twisting</p>
</li>
</ul>
</li>
<li>
<p>Add <strong>Modifiers</strong> to the plane:</p>
<ul>
<li>
<p><code inline="">Array Modifier</code> → <strong>Enable Merge</strong></p>
</li>
<li>
<p><code inline="">Curve Modifier</code> → Select your curve path</p>
</li>
</ul>
</li>
<li>
<p>Extrude the path:</p>
<ul>
<li>
<p>Edit the path with <code inline="">E</code> (extrude)</p>
</li>
<li>
<p>Use <code inline="">G</code> to move path points</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3>🔁 Best Practices for Curves</h3>
<ul>
<li>
<p>Avoid hard transitions from straight to curve — add a control point</p>
</li>
<li>
<p>Bank turns using <code inline="">Ctrl + T</code> (<strong>≤15°</strong>) toward the <strong>inside</strong> of the curve</p>
</li>
<li>
<p>After tilting, <strong>raise</strong> points by ~1m if needed</p>
</li>
<li>
<p>Fix intersecting geometry:</p>
<ul>
<li>
<p>Enter Edit Mode → Select vertices → <code inline="">M</code> → Merge to Center</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>6. Exporting to Unity</h2>
<ul>
<li>
<p>Export as <code inline="">.FBX</code></p>
</li>
<li>
<p>Import to Unity <strong>models folder</strong></p>
</li>
<li>
<p>Delete extra <strong>camera/light</strong> objects from FBX (or remove in Blender)</p>
</li>
<li>
<p>Avoid <strong>Blender Collections</strong> (Unity won't recognize them)</p>
</li>
<li>
<p>Use <strong>Empty Objects</strong> as parents for organization</p>
</li>
</ul>
<hr>
<h2>7. Greyboxing</h2>
<ul>
<li>
<p>Add key structures using basic geometry</p>
</li>
<li>
<p>Ensure <strong>correct scale</strong> in Unity</p>
</li>
<li>
<p>Apply <strong>dev textures</strong> (see below)</p>
</li>
</ul>
<hr>
<h2>8. Texturing</h2>
<ul>
<li>
<p>Only apply final textures once the layout is finalized</p>
</li>
<li>
<p>Use <strong>dev textures</strong> until then:</p>
<ul>
<li>
<p>64x64px</p>
</li>
<li>
<p>Descriptive text (e.g., “Road”, “Grass”)</p>
</li>
<li>
<p>Simple design (solid background + centered label)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🔁 Testing &amp; Iteration Loop</h2>
<p>No level is ever <em>truly</em> finished — always iterate.</p>
<ul>
<li>
<p>Test <strong>internally and externally</strong></p>
</li>
<li>
<p>Track when changes no longer yield meaningful improvements</p>
</li>
</ul>
<hr>
<p>Let me know if you’d like this exported as a <code inline="">.md</code> file or organized into multiple GitHub wiki pages.</p></body></html><!--EndFragment-->
</body>
</html>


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
  - but temp func have it play as the oil slick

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
Here's your content converted into clean, structured **Markdown format** suitable for a **GitHub Wiki**:

---

# 🏁 Track Standards

## Blender Measurements

* **Standard track width**: 40m (unless intended otherwise)
* **Starting stretch**: 45–60m to fit all karts and starting line
* **Buffer zone**: 5–10m of rough terrain on either side

---

## ⏱️ Completion Times

| Condition     | Full Track | Per Lap   |
| ------------- | ---------- | --------- |
| Without items | 3–4 min    | 60–80 sec |
| With items    | 2–3 min    | 40–60 sec |

---

## 📏 General Rules

* Gravity always faces **down** — no vertical loops or extreme elevation shifts
* Turns must be completable **without drifting**
* **Skips** must be intentional to prevent missing checkpoints
* For **branching paths**, ensure player direction is clearly maintained after rejoining

Each track must include:

* ✅ 1 shortcut (tier 1 **boost item** required)
* ✅ 1 shortcut (tier 1 **offensive item** required)
* ✅ 1 alternative path (slightly slower, with a **bonus incentive**)
* ❓ Optional: **Golden brick spot**

---

## 🧩 Difficulty Levels

### Beginner

* No prior experience required
* Minimize falls and sharp turns
* Smooth onboarding experience

### Intermediate

* Sharper turns and some falling hazards
* At least one obstacle

### Unique

* Not harder than intermediate
* Features **distinct flow or structure**, e.g. verticality or winding paths

### Difficult

* Challenging, sharp turns and regular obstacles
* Tests advanced player skill

---

# ✅ Steps to Completion

## 1. High Concept and Inspiration

Start by defining at least one of:

* A **general shape** (e.g., a simple loop)
* A **mechanic to highlight** (e.g., spirals, speed bumps)
* A **real-world location** to adapt
* A **theme** (e.g., final exams)

Plan a **difficulty level**, knowing it can change later during testing.

> 💡 A full cup should ideally contain **one track of each difficulty**.

---

## 2. Research

* Use real-world **maps** for real locations — find start/finish and route
* Analyze kart games:

  * Mario Kart
  * LEGO Racers
  * Crash Team Racing
  * Sonic Racing series
  * Nightmare Kart
* Look for layout inspiration, shortcut placement, and flow patterns

---

## 3. Level Sketching

* Use **graph paper** or a consistent measurement system
* Include **top view** (layout) and **side view** (verticality)
* Label:

  * Track direction
  * Start/finish lines
  * Features (with a **legend**)

---

## 4. One-Pager

* Include:

  * Concept sketches
  * Reference/mood images
  * Track feel/theme/mechanics
  * Intended difficulty level

Examples:

* Dorm Room: classic one-pager
* Golisano College: multi-slide layout for multi-level design
* RIT Outer Loop: moodboard with map

---

## 5. Building in Blender

### Helpful Tutorials

* [[Extruding along splines in Unity](https://chatgpt.com/?utm_source=google&utm_medium=paidsearch_brand&utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&utm_term=chatgpt&gad_source=1&gad_campaignid=21714513245&gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE)]()
* [[Blender UV Unwrapping](https://chatgpt.com/?utm_source=google&utm_medium=paidsearch_brand&utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&utm_term=chatgpt&gad_source=1&gad_campaignid=21714513245&gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE)]()
* [[Guard Rails Tutorial](https://chatgpt.com/?utm_source=google&utm_medium=paidsearch_brand&utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&utm_term=chatgpt&gad_source=1&gad_campaignid=21714513245&gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE)]()
* [[Track Creation Tutorial](https://chatgpt.com/?utm_source=google&utm_medium=paidsearch_brand&utm_campaign=DEPT_SEM_Google_Brand_Acquisition_NAMER_US_Consumer_CPA_BAU_Mix&utm_term=chatgpt&gad_source=1&gad_campaignid=21714513245&gbraid=0AAAAA-IW-UVAw6TIwXXcWV_pgI4VfiwS9&gclid=CjwKCAjwvO7CBhAqEiwA9q2YJcioY1dcPZikCrJXZCmtTTzc7G_ClfEZkaFwZ2cgaOoU62ZvHBy30hoComIQAvD_BwE)]()

### Setup

1. Create a **Plane** mesh

   * Resize to **40m x 5m** (Scale X = 20, Y = 2.5 if default size is 2m)

2. Enter Edit Mode → **Loop Cut** → Add 8 subdivisions

   * Prevents bumpy transitions during track elevation

3. Add a **Path** from the Curve menu

   * Set **Twist Method**: `Z-UP` to avoid twisting

4. Add **Modifiers** to the plane:

   * `Array Modifier` → **Enable Merge**
   * `Curve Modifier` → Select your curve path

5. Extrude the path:

   * Edit the path with `E` (extrude)
   * Use `G` to move path points

---

### 🔁 Best Practices for Curves

* Avoid hard transitions from straight to curve — add a control point
* Bank turns using `Ctrl + T` (**≤15°**) toward the **inside** of the curve
* After tilting, **raise** points by \~1m if needed
* Fix intersecting geometry:

  * Enter Edit Mode → Select vertices → `M` → Merge to Center

---

## 6. Exporting to Unity

* Export as `.FBX`
* Import to Unity **models folder**
* Delete extra **camera/light** objects from FBX (or remove in Blender)
* Avoid **Blender Collections** (Unity won't recognize them)
* Use **Empty Objects** as parents for organization

---

## 7. Greyboxing

* Add key structures using basic geometry
* Ensure **correct scale** in Unity
* Apply **dev textures** (see below)

---

## 8. Texturing

* Only apply final textures once the layout is finalized
* Use **dev textures** until then:

  * 64x64px
  * Descriptive text (e.g., “Road”, “Grass”)
  * Simple design (solid background + centered label)

---

## 🔁 Testing & Iteration Loop

No level is ever *truly* finished — always iterate.

* Test **internally and externally**
* Track when changes no longer yield meaningful improvements

---

Let me know if you’d like this exported as a `.md` file or organized into multiple GitHub wiki pages.