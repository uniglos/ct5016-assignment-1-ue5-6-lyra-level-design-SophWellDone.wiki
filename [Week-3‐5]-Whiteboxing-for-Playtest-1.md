# Week 3
## Mood board

After giving the nodes (rooms) names, I was happy to start the next steps of making the level. To start, I made a mood board to make the setting and aesthetic of the level. I wanted to make a fantasy style crystal mine in and around the ravine for a few reasons:
* More vibrant colour palette than a grey and beige mine
* Personal preference over realistic, grounded settings
* More options for memorable landmarks, such as different coloured crystals or interesting 'magitech' style mining equipment.

![Artboard #1](https://github.com/user-attachments/assets/5c85a59d-a836-451c-bc32-9c5848e9ca26)


Credits (Top to bottom, left to right):
* Picture of EDZ Cave in Destiny 2 - https://www.reddit.com/r/destiny2/comments/14rz7pk/just_found_this_pretty_cave_on_the_edz/
* Naica Mine - https://en.wikipedia.org/wiki/Naica_Mine
* Picture of Fjaðrárgljúfur Canyon By Bradley Robert Muir - Own work, CC BY-SA 4.0, https://commons.wikimedia.org/w/index.php?curid=138360006
* Outer Wilds - Mobius Digital https://www.mobiusdigitalgames.com/news/assembling-the-hourglass-twins
* Color Palette - https://coolors.co/f9b9f2-bca0bc-2b3d41-4c5f6b-83a0a0
* StylizedFantasyPickaxe - https://sketchfab.com/3d-models/stylized-fantasy-pickaxe-1caef075e6a54d0f8ee3550d9aab4785


I decided to create a colour palette for if I get a chance to customise flat colour for the environment in the level, with deep purple rock, green grass and neon pink crystals. While finding real life ravines to base the map on, I found out about the Fjaðrárgljúfur Canyon in Iceland which is similar to my vision, making it a useful example to check my levels central ravine/canyon against after each iteration!

## Map Layout

Turning all these concepts into a full map layout was quite a daunting task, so I decided to start by just using recreating my node layour with boxes and focusing on a small section at a time.

<img alt="Map Layout_15_36" src="https://github.com/user-attachments/assets/0bd9bcb6-f317-4ce1-b4f7-8a71eb451143" />


### Capture Point A
<img alt="A_Site_2025_10_12" src="https://github.com/user-attachments/assets/0b1dd03a-7792-4565-b027-eb559fd1fbc5" />

The first part I focused on is the red/mountain team spawn, capture point A and the closest combat zone to them.

One tool i used alot when designing the cover in my map was half-cover sized boxes. This was inspired by Valorant, a very popular competitive FPS game. Haven (pictured below) use these frequently to create half or 3/4 cover, whilst letting players climb ontop of them to hold more vertical positions. 

<img alt="HavenScreenshot" src="https://github.com/user-attachments/assets/56a28d95-c184-4d52-8af4-228d97fbb43d" />

I enjoyed playing with inclines and stairs, creating arenas that are more exciting than just flat ground without completely seperate floors like in a building. It gives the team on the higher area a slight height advantage as they can shoot from a more comfortable angle without revealing as much of their body.

My final big change was splitting some routes into two. My first example of this is between Cavern and the Point A. This is to help keep movement flowing. If A was heavily defended, the only other option would be to go all the way back round and go through spacewalk. This takes a long time, so i decided to give the attackers from cavern a new route so they can push through two different corridors, giving them a chance to take the defenders by surprise without such a long reroute.

# Week 4
## Whiteboxing
With a playtest coming up the week after, I needed to get started on my Unreal project as soon as possible. My first step was to import a texture version of my map to get the scale right before building rooms and trying to modify them later.
<img alt="image" src="https://github.com/user-attachments/assets/f8258846-d4ed-4500-a95d-2e187fdd78aa" />

My room designs ended up being a little clasutraphobic, but as the map has alot of empty unused space i could easily expand rooms whilst keeping the layout and scale i wanted to make the map feel easy to navigate.

###A site 

<img width="1521" height="854" alt="image" src="https://github.com/user-attachments/assets/b2449654-ba97-42ab-acda-d77d514ce7df" />


Making A site was much more challenging than anticipated. The irregular angles and detailed but poorly scaled rooms in my current floor plan were too hard to whitebox in a reasonable amount of time, so i will focus mainly on using my node based layout and make a detailed 2D map afterwards using it and feedback. However, I was still very happy with the white box. I managed to get the general shape I wanted, my only worry is that there may be too much cover as higlighted in red below


<img alt="A cover" src="https://github.com/user-attachments/assets/f21cb62a-2f51-4dbf-9027-1ada76fbc68e" />

### Cavern (A <-> B)
The room between A and B is called cavern. I wanted this to be a big skylit cavern, using a central crystal to provide cover. The red-highlighted route between A and where blue teams jump pad lands is riskier to avoid constant attacks on A, whilst also stopping red team from camping the jump pad landing as easily.


<img alt="CavernRoutes" src="https://github.com/user-attachments/assets/fe2b1f12-ac42-4d2e-a23e-cb277e148bac" />

### B site

As B site is suspended over the ravine, now felt like a good time to quickly get the ravine working. I quickly modified one of Lyras damage pads to instantly kill over a large box collider and placed it in the ravine

<img  alt="image" src="https://github.com/user-attachments/assets/2beee958-d477-4c85-ae4e-d7dd8ca98fe3" />

I then had the idea for a dual bridge system, with minecarts full of crystals along tracks being the main cover. I got started on making a symmetrical point with this in mind

<img alt="image" src="https://github.com/user-attachments/assets/ff35d11f-0005-471c-abb9-773812fd1ca4" />

I was very happy with this design, so all i wanted to do for the time being is add some jump pads next to the stairs and the minecarts. I realised the tracks would go nowhere, so ended up creating small gaps where players could hide at the end of each track.

<img alt="image" src="https://github.com/user-attachments/assets/e9ea9dd4-7c9d-487d-94e3-bf63dcd4584d" />


### 'Break room' B<->C
<img width="1134" height="682" alt="image" src="https://github.com/user-attachments/assets/e1cdadbc-6fe7-41e8-b8b7-fb5df336d1e4" />


This room, despite being called 'break room' in my plans quickly turned into more of a garage like area. I did this because the Cavern opposite is quite open and has lots of points to peak from, so having big garage doors made it easier to replicate this for the 'building' side of the ravine. By using a open truck-like vehicle, I managed to split this area to match the other side

<img alt="image" src="https://github.com/user-attachments/assets/dcfedb98-c9e3-4490-8077-7aad9bf9a0da" />

I went back to give the Cavern more cover since it felt too exposed in comparison to the building. More routes into each are still to be added once the last point and spawn is done, however, so i will clean this up later.

### C

To start C, I cloned the general layout of A. To connect it to the depot building from before, I used a walkway / catwalk style connector. One accidental but useful feature is, due to the slope being quite steep, people cant stand in C and snipe from the high ground all the way into B.

<img alt="image" src="https://github.com/user-attachments/assets/f268a236-56a2-4ed8-84b2-5995c1fc15c7" />

The interior is meant to be similar to A but with a more 'storage' theme - boxes are haphazardly scattered acaross the area, along with some walls to provide more solid cover.

### C -> Deposit launch pad

<img width="1121" height="499" alt="image" src="https://github.com/user-attachments/assets/db76c824-d6a1-44b4-bc94-21f67c69ebca" />

last thing i got done for the playtest :(



(when getting onto jumpads, talk about risk assesment and the risk/reward of rushing in being quicker but potentially riskier as it gives away position and its hard to see where your going! reference: Gamedevs.org. (2000).

### Final playtest state
<img alt="image" src="https://github.com/user-attachments/assets/f6ed252a-1f1b-4621-ad7a-9bec817a340a" />


Both happy and unhappy - the bits with detail are great, but key elements such as team based spawning and the second jump pad are absent


## Changes to blueprints / gameplay mechanics

I made a few changes to player movement early on. I wanted the game and map to feel faster and more 'run-n-gun' rather than a traditional competitive fps. I made the following alterations to the dash and movement blueprints:

* Changed dash to allow jumps midway through
* Changed air control and friction, big bursts of speed!
* Lowered dash velocity since it would be crazy without

Dashes now give a burst of speed that is a bit easier to maintain, speeding up the movement overall and making dashing between sparce cover safer. I also changed air control to be much easier, both to help stop after a dash and also when landing from a jump pad to make it less predictable for enemies at the landing.

## Playtest Questionnaire

The questionnaire I made splits the question into 3 categories - layout, objectives and themes. This helps me categorise feedback easily to know what parts of the map do and don't match my vision and what players enjoy. One of the theme question has intentionally wrong themes to test if its obvious the map is not too industrial or sci-fi.

### Layout Questions

These questions were about exploration and understanding of the map: Did players travel to the further reaches from their spawn? Did they use jump pads to get their quickly?

<img src="https://github.com/user-attachments/assets/4bb054f3-8cc2-470c-91bb-0564c1c6b12e" />

The layout questions purpose was to warn me about players getting stuck, lost or otherwise bored whilst traversing the level.

### Objective Questions

I made sure to ask for both their team and opinion on attacking/defending seperately. This ensures the results match their expected difficulty based on proximity to the control point, as well as seeing if the points are too hard to attack/defend for any team in general.

<img width="1193" height="1141" alt="image" src="https://github.com/user-attachments/assets/6e0dabd3-0e63-44b0-8032-dc49367b21cb" />



### Thematic Questions

<img alt="image" src="https://github.com/user-attachments/assets/4f0d21bb-9740-4898-b347-3eb1c52ce78f" />

I also asked players to describe the map in a few words to get the theme in their own words.
<img width="1127" height="144" alt="image" src="https://github.com/user-attachments/assets/e38d5033-e5d2-4c99-8d4e-d2266382aa8a" />



# Bibliography
Gamedevs.org. (2000). The Art and Science of Level Design. [online] Available at: https://www.gamedevs.org/uploads/the-art-science-of-level-design.doc [Accessed 8 Oct. 2025].

Spike.GG (2022). Valorant Haven In-depth Map Guide. [online] Thespike.gg. Available at: https://www.thespike.gg/valorant/news/valorant-haven-in-depth-map-guide/2061 [Accessed 12 Oct. 2025].