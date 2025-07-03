# Aesthetic Design Contents

- [Theming](#theming)
- [Look and Feel](#look-and-feel)
  - [Color Palette](#color-palette)
- [Narrative](#narrative)
- [Characters](#characters)
  - [Character Moodboards](#character-moodboards)
  - [Character Process](#character-process)
  - [Character Designs and Profiles](#character-designs-and-profiles)
  - [Character Roster](#character-roster)
  - [Design Thinking Behind Number of Characters](#design-thinking-behind-number-of-characters)
- [Audio](#audio)
  - [Inspiration](#inspirations)
  - [Theming](#theming-1)
  - [References](#references)
- [Promotonial](#promotional)
  - [Game Title](#game-title)
    - [Title Moodboards](#title-moodboards)
- [Content Assets](#content-assets)

# Aesthetic Design

## Theming

Our game is a whimsical, RIT-themed racing experience focused on the IGM department. Drawing visual inspiration from Mario Kart 64, the game leans into a nostalgic, low-poly aesthetic with exaggerated, cartoonish characters environments. Each racer represents a quirky archetype of an IGM student- nerdy tech wizards, tired artists, wired academic weapons– brought to life with bold colors and playful tracks. Tracks are set across imaginative renditions of RIT landmarks like the Global Village, the SHED, the Quarter Mile, and even a freshman dorm, all stylized in a low poly 3D look. The tone is light-hearted and chaotic, celebrating the creativity, diversity, and caffeine-fueled chaos surrounding IGM student life.

## Look and Feel

The game captures a playful, nostalgic atmosphere through a low-poly visual style. Environments and characters are rendered in chunky, low-poly 3D models reminiscent of earlier Mario Kart titles with vibrant textures and angular proportions. The color palette is bold and saturated, with strong contrasts to emphasize gameplay elements and track hazards. The UI is clean and similarly inspired by retro racing games; and draws the player to the center, where their racer is located.

**Moodboard for a direction of generic look and feel**

![gameplay moodboard](media/images/moodboard_gameplay_01.png)

### Color Palette

1. [Color Palette Reference](#color-palette-reference)
2. [Color Palette Design Thinking](#color-palette-design-thinking)
3. [Color Palette Usage Guidelines](#color-palette-usage-guidelines)
4. [UI Palette Guidelines](#ui-palette-guidelines)
4. [Hex Codes](#hex-codes)

#### Color Palette Reference

![color palette](media/images/color_palette.png)

| Row | Description |
| - | ------- |
| 1 | Condensed Palette                    |
| 2 | Skin Tone Palette                    |
| 3 | Greyscale Palette                    |
| 4 | Neutral Palette and Jamster Skintone |
| 5 and 6 | Full Palette                   |

#### Color Palette Design Thinking

The primary (or “condensed”) color palette consists mostly of warm colors to match RIT’s overall branding and to contrast with many other kart racing games that rely on blue or cyan. Yellow and green are used as secondary or accent colors to be used sparingly. The full color palette is vibrant and saturated with most colors having a skewed hue (e.g. the base “green” leans a bit toward cyan, “blue” leans toward purple). All colors within the condensed palette are also in the full palette; the full palette is meant to give a wider selection of colors, although used sparingly. Brightness variations of the full color palette for highlights and shading are allowed as long as the hue is kept consistent with the base color; this is up to the artist’s discretion. Skin tone colors are allowed to be used beyond skin tones as long as they do not blend into a character’s skin tone (i.e. coloring a character’s hair a similar color to their skin).

#### Color Palette Usage Guidelines

If you have no idea where to start, then this is a good guideline to start with:

- When creating a new "thing" 
  - start with the "Condensed Palette"
  - pick one of the first 3 colors. (Maroon, Red, or Orange)
    - this is your things main "theme"
    - this should be 60% of your thing
  - pick a secondary (Yellow or Green)
    - this is your "highlight"
    - this should be 30% of your thing
  - pick a tertiary from either the Greyscale Palette or the Full Palette 
    - this is your "panel line"
    - this should be 10% of your thing

#### UI Palette Guidelines

The UI is clean and similarly inspired by retro racing games and draws the eye toward the center (where the racer is located). Most UI elements and menus should use the condensed palette with red and orange being the main colors. UI should also use the greyscale palette as opposed to the neutral palette, which is reserved for the characters.

> Question for Josh later: 
> - right now its 7x6 ... 8x8 ? better memory in ram
> - store this file in the engine
>   - engineering can grab it when they need to programatically shade and color things in the game. IE a font, menu item, highlight shader, etc etc

#### Hex Codes

If you need, here we list out the hex code values for the palette.

> Question for Josh later: 
> - maybe we should also link to coloors for the supporting features for non content teams

##### Condensed Palette

* Maroon: 881A2E
* Red: DC3F2B
* Orange: F77128
* Yellow: EAF03A
* Green: 1FDB6A

##### Skin Tone Palette

* Skin Tone 1: F9DAC9 (Lightest)
* Skin Tone 2: F8C3A6
* Skin Tone 3: E59E6F
* Skin Tone 4: AF6533
* Skin Tone 5: 844C29
* Skin Tone 6: 5D3421
* Skin Tone 7: 3C1E14 (Darkest)

##### Greyscale Palette

* White: FFFFFF (Lightest)
* Light Grey 1: E6E6E6
* Light Grey 2: CCCCCC
* Grey: A3A3A3
* Dark Grey 1: 737373
* Dark Grey 2: 474747
* Black: 000000 (Darkest)

##### Neutral Palette

* Off-white: FFFBEE
* Off-grey: 93959D
* Off-black: 19121F
* Beige: DDAE6D
* Brown: 926C46

##### Full Palette

* Maroon: 881A2E
* Red: DC3F2B
* Orange: F77128
* Gold: FFBA2F
* Yellow: EAF03A
* Yellow-green: B2F300
* Green: 1FDB6A
* Cyan: 21E7E7
* Light blue: 17A6D5
* Blue: 0077D1
* Indigo: 393492
* Purple: 8338B1
* Magenta: E23686

## Narrative 

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut dictum dolor risus, ut posuere nisl mollis sit amet. Interdum et malesuada fames ac ante ipsum primis in faucibus. Nulla rutrum malesuada odio, eu eleifend lectus porta non. Vestibulum aliquet turpis urna, in volutpat dui facilisis eu. Praesent ut auctor lacus. Proin sed facilisis ex. Curabitur sed molestie ex. Vivamus hendrerit mattis orci, sit amet dictum orci. Nam lectus orci, auctor sed felis ac, pretium pellentesque metus.

## Characters

We chose our cast of characters with a few factors in mind: scalability, originality, and level of approval they’d need. As far as scalability goes, we are aiming to give all characters a generic Mii-like body, with their heads being individualized to the given character. This makes it easy to pump out a full cast of characters, with a focus on the heads pulling the weight of a silhouette since the back of a character’s head is most of what the player will see. Originality was very important as well, and this ties into needing approval, as planning for mascots was our immediate thought– but these were not safe bets like general student characters. Plus, there is a freedom and originality in representing different parts of the student body that mascots don’t afford. 

### Character Moodboards

Vibe
- Soft, rounded, marketable
- Cartoony, exaggerated proportions

![character moodboard](media/images/moodboard_character_01.png)

### Character Process

This is where we have developer documentation on the pipeline of making a character.

I'd ask that you read backyard baseball character design article before brainstorming characters. 

[temp link](https://www.theringer.com/2017/10/10/features/backyard-baseball-20-year-anniversary)

grab the other stuff for preserve later

[generic kids?](https://backyardsportsleagues.miraheze.org/wiki/Generic_Kids)

[nat portfolio](https://nataliemurrow.com/backyard-sports)

[descriptions ref](https://backyardsports.fandom.com/wiki/List_of_Backyard_Sports_Characters)

grab some for process

### Character Guidelines

We take inspiration from Backyard Sports, their key aspects when considering characters were:

***Diversity:*** The game boasts a diverse cast, with 15 boys and 15 girls, representing a wide range of backgrounds and appearances. 

***Fixed Abilities:*** Each character has specific strengths and weaknesses in batting, running, pitching, and fielding, represented by their "stats". 

***Pro Kids:*** The game features child versions of real-life professional baseball players, adding a layer of familiarity and appeal. 

***Iconic Characters:*** Pablo Sanchez is a standout character known for his exceptional skills and memorable design. 

***Unique Traits:*** Some characters possess unique traits, like Billy Jean Blackwood's height and southern accent. 

***Custom Characters:*** Players can even create their own characters with their own stats and appearances. 

Key Aspects of GGK Character Design:

We "steal" and "twist" by interpreting these key aspects through our game's lense.

***Diversity:*** RIT boasts a diverse cast, representing a wide range of backgrounds and appearances. We hope to make characters that we would find on our fictional RIT campus. We should make sure we cover design spaces of representation before "doubling down" and making a character that is represented already.

Examples:
- don't make a second "white" character if we don't have an Asian character in our game
- don't make a second "hearing abled" character if we don't have a "hard of hearing" character
- don't make a second "he/him" character if we don't have a "she/her", "they/them", or a "she/they" yet
- don't make a second "walking abled" character if we don't have a character in a "wheel chair" yet
- don't make a second "Italian" character if we don't have a "Greek" character
- don't make a second "rochester native" character if we don't have a "out of state" character
- don't make a second character with black hair if we don't have a character with red hair yet
- don't make a second character with hair if we don't have a bald character yet
- don't make a second character with pants if we don't have a character with shorts yet
- etc etc (I think we get the point. Don't let Nick call you out on this. Diversity and representation is important to him and he will make this a hill he or this project dies on)

***Fixed Abilities:*** Our characters don't have game stats, but we can still think about "strengths" and "weaknesses" to help build out their chracter personalities. 

***Pro Kids:*** Just like Backyard Sports features child versions of real-life professional baseball players, adding a layer of familiarity and appeal. We can have "Direct Inspired Characters" such as "President Sanders" and "Ritchie the Tiger". 

***Iconic Characters:*** Each character should be stand out and special in their own way. We can insure this by being aware of the "design space" that each new character occupies. 

***Unique Traits:*** We plan to inspire, steal, and twist this bullet point with "character accessories". Each character should have a unique accessory that ties into their character personality. We hope to also model and program these in a way where they can be swapped in a character customization. This feature can also be used to subvert expectations by letting our players decide to give the "girly pink bow" head accessory to the "big buff male jock" character. 

***Custom Characters:*** We plan to use a web cam accessory to have users take a face photo and slap it onto a custom character model/texture in the game. 

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut dictum dolor risus, ut posuere nisl mollis sit amet. Interdum et malesuada fames ac ante ipsum primis in faucibus. Nulla rutrum malesuada odio, eu eleifend lectus porta non. Vestibulum aliquet turpis urna, in volutpat dui facilisis eu. Praesent ut auctor lacus. Proin sed facilisis ex. Curabitur sed molestie ex. Vivamus hendrerit mattis orci, sit amet dictum orci. Nam lectus orci, auctor sed felis ac, pretium pellentesque metus.

### Character Designs and Profiles

These are potential characters for GGK. 
- Organised by alphabetical.
- Status
  - ![green](media/images/green_16x16.png) Green Light - Currently move forward and continue development. Probability of being in game: HIGH.
  - ![yellow](media/images/yellow_16x16.png) Yellow Light - Currently on pause. Probability of being in game: MEDIUM.
  - ![red](media/images/red_16x16.png) Red Light - Do not move forward forward nor continue development at this time. Probability of being in game: LOW.

| Character                                                 | Status |
| --------------------------------------------------------- | -------|
| [SPECIAL - Testing Default Racer](#testing-default-racer) | ![green](media/images/green_16x16.png) Green    |
| Academic Weapon                                           | ![red](media/images/red_16x16.png) Red          |
| Baby Freshman                                             | ![red](media/images/red_16x16.png) Red          |
| Bandy                                                     | ![red](media/images/red_16x16.png) Red          |
| Biker                                                     | ![red](media/images/red_16x16.png) Red          |
| Bricky                                                    | ![yellow](media/images/yellow_16x16.png) Yellow |
| Business                                                  | ![red](media/images/red_16x16.png) Red          |
| Chad the Rad Grad Student                                 | ![red](media/images/red_16x16.png) Red          |
| Climber                                                   | ![yellow](media/images/yellow_16x16.png) Yellow |
| Comp Sci                                                  | ![red](media/images/red_16x16.png) Red          |
| Custom Webcam                                             | ![yellow](media/images/yellow_16x16.png) Yellow |
| Dean Matt                                                 | ![yellow](media/images/yellow_16x16.png) Yellow |
| Director Dave                                             | ![yellow](media/images/yellow_16x16.png) Yellow |
| Engineer                                                  | ![red](media/images/red_16x16.png) Red          |
| Forgotten Cut Freshie                                     | ![red](media/images/red_16x16.png) Red          |
| Freddie Freshman                                          | ![red](media/images/red_16x16.png) Red          |
| [Freshman Skater](#freshman-skater)                                           | ![green](media/images/green_16x16.png) Green    |
| Freshie Jones                                             | ![red](media/images/red_16x16.png) Red          |
| Frozen Freshman                                           | ![red](media/images/red_16x16.png) Red          |
| Glitchie                                                  | ![green](media/images/green_16x16.png) Green    |
| Graduation Gary                                           | ![yellow](media/images/yellow_16x16.png) Yellow |
| Hockey Senior                                             | ![green](media/images/green_16x16.png) Green    |
| H.W.                                                      | ![yellow](media/images/yellow_16x16.png) Yellow |
| IGM Ambassador                                            | ![yellow](media/images/yellow_16x16.png) Yellow |
| IGM Friend                                                | ![green](media/images/green_16x16.png) Green    |
| Jamster (RGDC Mascot)                                     | ![green](media/images/green_16x16.png) Green    |
| Jumbled Junior                                            | ![red](media/images/red_16x16.png) Red          |
| Junior Orientaion Leader                                  | ![green](media/images/green_16x16.png) Green    |
| Nick                                                      | ![yellow](media/images/yellow_16x16.png) Yellow |
| Physics                                                   | ![red](media/images/red_16x16.png) Red          |
| President Sanders                                         | ![yellow](media/images/yellow_16x16.png) Yellow |
| Ritchie                                                   | ![yellow](media/images/yellow_16x16.png) Yellow |
| Retron                                                    | ![red](media/images/red_16x16.png) Red          |
| Shorts Dude                                               | ![red](media/images/red_16x16.png) Red          |
| Senior Senior                                             | ![red](media/images/red_16x16.png) Red          |
| Sleepy Senior                                             | ![red](media/images/red_16x16.png) Red          |
| [Sophomore Dining Worker (Reuben Sanvichio)](#sophomore-dining-worker-reuben-sanvichio)         | ![green](media/images/green_16x16.png) Green    |
| Sten                                                      | ![yellow](media/images/yellow_16x16.png) Yellow |
| Studio Art                                                | ![red](media/images/red_16x16.png) Red          |
| Stylish Sophie                                            | ![red](media/images/red_16x16.png) Red          |
| Super Senior                                              | ![yellow](media/images/yellow_16x16.png) Yellow |
| Weez                                                      | ![yellow](media/images/yellow_16x16.png) Yellow |
| WiC Member                                                | ![yellow](media/images/yellow_16x16.png) Yellow |

Secret Roster

| Character            | Status |
| -------------------- | -------|
| Hidden Dev Character | ![green](media/images/green_16x16.png) Green |



***

#### Testing Default Racer

![sassy green man](media/images/team/characters/dev/sassy_green_man.png)

**Design Thinking/Racer Reasoning/Why they have a place in our game:**

This character is for development purposes. It helps programmers with sense of scale or templating and protyping features. This is a typical placeholder model in most game engines and projects. We take inspiration from the source engine's "Green Man" aka "Player Start".

**Racer Status:** Green Light - Currently move forward and continue development. Probability of being in game: HIGH. - BUT AS A DEV TEST - NOT FOR FINAL ROSTER

**Racer Category:** Developer

***

#### Freshman Skater

![Freshman Skater](media/images/aesthetic-design/characters/freshman-skater/character_icon_skater.png)

**Design Thinking/Racer Reasoning/Why they have a place in our game:** 

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum vulputate ultricies tellus, pulvinar tincidunt lectus dignissim vitae. Nunc eu augue a dolor pretium faucibus vitae nec magna. Etiam id arcu tortor. Pellentesque sodales justo blandit diam porttitor, at posuere elit blandit. Proin diam lectus, porttitor sollicitudin ante at, condimentum sagittis felis. Nam venenatis ex non dolor fermentum varius. Maecenas vel sodales eros.

Given the birth name "Olivia", she likes to go by "Ollie", as she feels more comfortable as her true self with this callsign. 

**Racer Status:** 
- ![green](media/images/green_16x16.png) Green Light - Currently move forward and continue development. Probability of being in game: HIGH.

**Racer Category:** Average Student

**Racer Name:** Ollie "Pop Pop" Suvit

**Racer Pronouns:** She/They

**Racer Size:** Medium

**Racer Accessory:** Catergory: Headpiece - Beanie

**Racer Highlights:**
- Knows a spot
- Speed Demon
- Has never broken a bone
- Baggy clothes
- Eats hot food to "prove a point"
- "C's get degrees" (Mantra)

**Racer Bio:** N/A

**Level 1 Concepts:**

Files lost to time? In the discord? 

**Level 2 Concepts:**

![skater level 2](media/images/aesthetic-design/characters/freshman-skater/skater_concept_level_02.png)

**Level 3 Concepts:**

![skater level 3](media/images/aesthetic-design/characters/freshman-skater/skater_concept_level_03.png)

***

#### Sophomore Dining Worker (Reuben Sanvichio)

![dining](media/images/aesthetic-design/characters/sophomore-dining-worker/character_icon_dining.png)

**Design Thinking/Racer Reasoning/Why they have a place in our game:** 

This character helps us with our first category of characters, which is the "average student", yet going even further into a sub category of "average student" called "the core four". In this category, we try to cover our bases by having a diversified cast that can represent all of our friends in the RIT community before accidentally doubling down on multiple characters with overlapping representation. Reuben Sanvichio, the Sophomore Dining Worker, is in our "core four", which includes: [Freshman Skater](#freshman-skater), [Reuben Sanvichio (the Sophomore Dining Worker)](#freshman-skater), [Freshman Skater](#freshman-skater), and [Freshman Skater](#freshman-skater).

With Reuben Sanvichio, the Sophomore Dining Worker, we try to cover our friends who are not quite directly on the equator, but close to it. These RIT students have tan complexion and may come from cultural descendants such as Israel, Italy, Spain, Mexico, Puerto Rico, South America, the Philippines, and other Pacific Islands.

If gender is a spectrum, with 0 being extreme female and 10 being extreme male from our character guidelines, then we place Reuben on the extreme male side. We give him a rating of 10. He is exploding with testosterone. The extreme male stereotype. He fills the balance of diversity in our core four by being on the far right 25% of our diversity representation, owning the space from 7-10 if the core four were are only characters in our game. This is balanced nicely with the other three in the core four. As Emma, the OL, has a value of 0 extreme female. [Ollie, the Freshman Skater](#freshman-skater), has a value of 3.5 with She/Them pronouns, and Kai the Hockey Senior has a value of 6.5 using They/Them pronouns. So overall, we have a good balanced representation of our student populations covering two extremes and two middle areas slightly off from the direct midpoint by 1.5 in both directions with our other two characters.

As can be seen below in our balanced scale of the core four:

**Core Four Gender Spectrum Diversity Chart**

|||||||
|-|:-:|:-:|:-:|:-:|-|
||Emma|Ollie|Kai|Reuben||
||0|3.5|6.5|10||

Rueben's name has also been taken into consideration.

The name Reuben finds its roots in Hebrew and holds a significant meaning of Behold, a Son. This name has historical origins dating back to ancient times and has found relevance throughout various cultures and regions. In biblical context, Reuben is characterized as the firstborn son of Jacob and Leah, appearing in the Book of Genesis. The name portrays a sense of pride and hope, as it signifies the joy that comes with the birth of a son.

Throughout history, the name Reuben has been embraced by diverse cultures and has continued to maintain its significance. In various societies, it represents a symbol of masculinity and strength, honoring the tradition of the firstborn son. The name Reuben has transitioned through generations and geographical locations, captivating individuals with its deep-rooted meaning.

In modern-day usage, the name Reuben continues to be popular, albeit not as commonly as some other names. It is often chosen by parents who appreciate the rich cultural heritage and biblical association of the name. Although not as ubiquitous as names like John or Michael, Reuben enjoys a loyal following among those seeking a unique and meaningful name for their child. The name Reuben stands as a testament to the enduring power of ancient Hebrew origins and continues to evoke a sense of pride and honor for those who bear it.

Because of its Hebrew origins, we also hope that Rueben could have some cultural background from Israel or with Jewish traditions. 

With Rueben's last name, we hope to add in lots of vowels as are common in many latino esq names. 

Finally we considered puns and comedy. With a name like "Rueben Sanvichio", with relation to the classic [Reuben sandwich](https://en.wikipedia.org/wiki/Reuben_sandwich), how can they not end up working as an RIT dining worker? 

It also helps tie into RIT deep knowledge as a variation of the classic [Reuben sandwich](https://en.wikipedia.org/wiki/Reuben_sandwich) is former RIT [President Munson](https://en.wikipedia.org/wiki/David_C._Munson)'s favorite sandwhich, [The Munson](https://www.rit.edu/news/move-over-reuben-here-comes-munson), is his personal take on the Rueben, which was often featured as a special of the day at the [RITz Sports Cafe](https://www.rit.edu/dining/location/ritz), which is where Reuben Sanvichio, the Sophomore Dining Worker, works tirelessly every Tuesday and Thursday night. 

![The Munson](media/images/aesthetic-design/characters/sophomore-dining-worker/the-munson.jpg)

> RITZ is the ultimate fan hub for celebrating your Tiger spirit—no game needed, just bring your Tiger pride! Grab a hold of our famous specials like The Munson sandwich, named after our president, or the pasta bake. Our in-house tiger sauce is perfect on a panini. We also serve grill sandwiches, subs, pizza, and grab-and-go items.  

A quick summary of the design thinking behind the name:
- Rueben
  - Hebrew meaning of "behold a son"
    - plays into our "he/him", mega male vibes
  - like the sandwich
    - he works in dining
    - food
    - RIT
      - former President Munson loves the Rueben and has a personal variation on it called "The Munson" which is often featured at the RITz (where we like to think our character works)
- Sanvichio
  - lots of vowels
    - San
    - vi
    - chi
    - o
  - sounds Latin, Mediterranean, etc, etc
    - where we hope to believe our character might have cultural descent via our representation
  - sounds like a sandwich
    - again, food and puns


> **Side Note:** *This information above (along side a character art study) should be used to build the "level 02 concept of this character.*

**Racer Status:** ![green](media/images/green_16x16.png) Green Light - Currently move forward and continue development. Probability of being in game: HIGH.

**Racer Category:** Average Student - Sub Category: Core Four

**Racer Name:** Reuben Sanvichio

**Racer Pronouns:** He/Him

**Racer Size:** Medium

**Racer Accessory:** Catergory: Headpiece - RIT Visor

**Racer Highlights:**
- Mans the playlist
- Gives a lil extra scoop if you are cool
- Always on time for work
- Has anime pins all over
- Has 3 other jobs
- Hanging on with "Monster Energy"

**Racer Relationships:**
- [Ollie, the Freshman Skater](#freshman-skater): Rueben is good friends with Ollie, the freshman skater. Rueben will often take "smoke" breaks in that tiny parking lot right outside the RITz. This is where he would often see Ollie "Poppin'" some sweet tricks on the board, or at least attempting to. After a while, Rueben introduced himself with a simple "sup" and instantly bonded with Ollie over their mutual feelings about how this little corner, this little space, where time stopped, where they both felt like gods, was truely theirs; it was truely "the spot".

**Racer Bio:**

Rueben Sanvichio is the epitome of the male "Adonis". He is suave. He is sexy. And just like the food he serves at his RITz dining job, he is muy caliente! (Watch out ladies.) Yet, Rueben is also the best bro you have ever had the pleasure of calling a true friend, as he will always help you with your homework and will always give you that lil extra scoop of food if you are cool, which we all know you are. ;) Rueben is always on time for all 3 of his jobs, after all, how else is he going to pay for his intense anime collection? He is always rocking out to the most vibin' music, so everyone always lets him "man" the playlist because he is truely "the man", "the myth", and "the legend". Most believe he is just naturally amazing, but we all know he is barely hanging on via ~~"Monster Energy"~~ I mean [**Ritchie's Eye-Of-The-Tiger** *ENERGY IN A CAN!* (Patent Pending) - IT MAKES YOU GO FAST! - Like OMG, this shit is fucking toxic. How did it get past the FDA? It makes you foam at the mouth. Seriously don't drink it! It has to be race car fuel or something. I swear to GIZMO](https://github.com/Nicky-Nice-Games/UnityProject/wiki/gameplay-design#boost-items).

**Level 1 Concepts:**

Files lost to time? In the discord? 

![dining level 1](media/images/aesthetic-design/characters/sophomore-dining-worker/dining_concept_level_01_a.png)

**Level 2 Concepts:**

![dining level 2](media/images/aesthetic-design/characters/sophomore-dining-worker/dining_concept_level_02.png)

**Level 3 Concepts:**

![dining level 3](media/images/aesthetic-design/characters/sophomore-dining-worker/dining_concept_level_03.png)

***

**Character Template**

![sassy green man](media/images/team/characters/dev/sassy_green_man.png)

**Design Thinking/Racer Reasoning/Why they have a place in our game:** 

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vestibulum vulputate ultricies tellus, pulvinar tincidunt lectus dignissim vitae. Nunc eu augue a dolor pretium faucibus vitae nec magna. Etiam id arcu tortor. Pellentesque sodales justo blandit diam porttitor, at posuere elit blandit. Proin diam lectus, porttitor sollicitudin ante at, condimentum sagittis felis. Nam venenatis ex non dolor fermentum varius. Maecenas vel sodales eros.

**Racer Status:** 
- Green Light - Currently move forward and continue development. Probability of being in game: HIGH.
- Yellow Light - Currently on pause. Probability of being in game: MEDIUM.
- Red Light - Do not move forward forward and nor continue development at this time. Probability of being in game: LOW.

**Racer Category:** 
- Developer
- Average Student
- Mascot
- Direct Inspired Character

**Racer Name:** Lorem

**Racer Pronouns:** N/A

**Racer Size:** 
- Small
- Medium
- Large

**Racer Accessory:** N/A

**Racer Highlights:** N/A

**Racer Relationships:**
- character 1: Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
- character 2: Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
- character 3: Lorem ipsum dolor sit amet, consectetur adipiscing elit. 

**Racer Bio:** N/A

**Level 1 Concepts:**

**Level 2 Concepts:**

**Level 3 Concepts:**

***

### Character Roster

This is the roster of characters for GGK.

***

Current Characters in the game right now:

- Testing Default Racer

Selectable Player Roster:

1. Dining Worker
2. Skater
3. Orientation Leader
4. Hockey Player
5. Jamster (RGDC Mascot)

***

12 characters
1. Dining Worker
2. Skater
3. Orientation Leader
4. Hockey Player
5. Ritchie the Tiger
6. President Sanders
7. Dean Matt
8. Director Dave
9. Sten
10. Weez
11. Nick
12. Custom Webcam

12 characters total? in the inital game roster

### Design Thinking behind number of characters

- If we are shooting for a race with 8 racers on the track at once, then we need to support at least 8 unique characters. (Unless we want duplicate racers on the track at once. - But that seems weird)
  - By multiplying that number by .25, we get 4. So by adding another 4 racers, we have a race roster with about a 25% chance of variety. 
  - Giving us a typical race with about 75% of the same characters each race. 
    - While, that isn't a huge level of variety, 25% is probably enough to tip into the psychological point of ("it's not the same characters every time I race.)


## Audio

### Inspirations

As most kart games do, a lot of the inspiration comes from the Mario Kart series, as well as the general low poly vibe (early 3D, N64, PS2, etc.). With this, the sound is *meant* to sound a little crunchy, not quite at that crisp quality we have nowadays.

### Theming

As previously mentioned, there’s a general idea for things to be a little crunchy, with a bit of a lo-fi filter. The music will be a bit more on the synth/techy vibe, seeing as we are a tech school, but will still have some natural sounds to ground things a bit. It will generally follow the environment in which it is being played, at least in terms of general vibe and drive. 

### References

Mario Kart 64 - Sound collection
https://www.youtube.com/playlist?list=PLp_DT6KaWkXJxpV4EPvYpjTnro--kKjJq 

**Content List**

Completed Sounds:

* SFX:
    * Menu Clicks:
        * Directions (up/down/left/right)
        * Scroll/Clicks
        * Select/Back
    * Kart:
        * Bumping into obstacles (7 variations)
        * Accelerating/Engine
        * Drifting
        * Item Pickup
        * Boost
        * Hit/Spin-Out

* Music Tracks:
    * Main Menu Theme
    * Map Themes (Dorm, Finals Brick Road)
    * Race results (Win and Lose)

* Stingers:
    * Map Intro
    * Race Start Countdown
    * Final Lap


In Development:

* SFX:
    * Item Thrown/Used

* Music:
    * Map Themes (Outer Loop, Quarter Mile)

* Stingers:
    * Race complete

* Voice Lines:
    * For each character (6 characters min):
        * Item used
        * Lap made
        * Racer passed
        * Get hit

## Promotional 

### Game Title

Guidelines for cover art and game title art work.

#### Title Moodboards

![title moodboard](media/images/moodboard_title_01.png)

## Content Assets
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut dictum dolor risus, ut posuere nisl mollis sit amet. Interdum et malesuada fames ac ante ipsum primis in faucibus. Nulla rutrum malesuada odio, eu eleifend lectus porta non. Vestibulum aliquet turpis urna, in volutpat dui facilisis eu. Praesent ut auctor lacus. Proin sed facilisis ex. Curabitur sed molestie ex. Vivamus hendrerit mattis orci, sit amet dictum orci. Nam lectus orci, auctor sed felis ac, pretium pellentesque metus.