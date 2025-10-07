
# Week 1

My first concept for the map is a control map with a huge ravine split in the middle. The surface around, above and even in the ravine contains various routes - jump pads, bridges and even undeground mineshafts - to access control points further from their spawn.

Potential issues with this idea could be the map being too open and discouraging close quarters combat. I may have to get creative with natural terrain or structures to break up the open field around the ravine.

I started off with the basic elements of a control point map - team spawn points and 3 control points. To try and make the layout fair in terms of distance from spawn to capture points, i did research on existing maps for similar game modes and games to Lyra. Badlands from TF2 stuck out to me with three of its capture points roughly following a diagonal line severing the map in two. [TODO: Reference Badlands TF2 as inspriation for diagonal layout]

<img width="1236" height="695" alt="image" src="https://github.com/user-attachments/assets/be2ce7c7-3177-4a0a-9758-5354859a1b4e" />

Noticing how far each team has to walk to get to the opposite point, I also included two jump pads right next to spawn to get them towards the further two points. My idea is for these to reduce the long walks for players who want to get back into the action, whilst also giving the enemy team a visual warning (players flying in a giant arc across the map) to suggest enemy players are pushing closer to their spawn.


This worked with my ravine idea, as having it cut perpendicular to the capture points would create a capture point on each teams side of the ravine, and a central B point directly centered between the spawns, perhaps on a bridge or even underground. I realised this would create two hotspots for combat at the north and south of the maps.

<img width="1235" height="697" alt="image" src="https://github.com/user-attachments/assets/93660109-ebfd-44dd-a246-fde1554655a4" />

After adding in these two spots, i realised the map was looking very plain and symmetrical. I added more routes to the closer control points, as well as letting jump pad users rush straight towards the middle point

<img width="1238" height="701" alt="image" src="https://github.com/user-attachments/assets/26e20537-aee3-46b4-a032-cc2f683d5582" />

I decided to modifiy the outer shape of the map to reduce the length of some edges. This had the unintended consequence of making the new 'flank' routes in dotted lines actually be more direct and therefore more popular.

<img width="1234" height="694" alt="4_oopsflankisnewmain" src="https://github.com/user-attachments/assets/87ea8189-15e7-4ff2-a2dc-27bc28e936ee" />

 I chose the simplest fix for now and simply switched these round! I also added alternative routes into point B, but to stop it becoming too hard to defend I decided to make them jump pads to make them one way routes.

<img width="1453" height="916" alt="image" src="https://github.com/user-attachments/assets/fbe2282d-1954-4d95-bf67-b1c673aff85a" />

As labeled above I also realised a new issue: the white nodes outside of a teams spawn could lead to spawncamping. The enemy team is too incentivised to capture and defend this room as it leads to several routes out of spawn and a capture point.

<img width="1453" height="813" alt="image" src="https://github.com/user-attachments/assets/cc3a5a99-6da6-4965-af9e-d0375dcdea4f" />

I changed the area near spawn to give more routes to the respawning team to avoid having a chokepoint from the spawn room. I also added new sniper towers I added in brown help players defend by providing visibility into the point and parts of the combat hotspot behind it, whilst being hard to capture as the path into them is behind the capture point.

The last new nodes i want to add for now are an alternative path into the main point and sniper towers.

<img width="1363" height="813" alt="image" src="https://github.com/user-attachments/assets/1b34430a-400a-4293-b144-350a99dba009" />
 

I was now happy with the flow of the map. Capture points A and C are mirrored. Defenders have a sniper tower that cover parts of the point and the longer flank route on the outside, whilst attackers have the flank route and the main hotspot route to push from.

The jump pads are now centralised on one point allowing for last second changes in players plans without annoying backtracking. They are also hard to abuse by the enemy team as their only access points are from spawn or through the main combat zones outside of points. Point B is the hardest to capture and defend, with the direct routes pushing through the enemy sniper towers vision cone or the north/south entries going through a central combat zone.

<img width="1932" height="1083" alt="8_1_RavineExtraDetail" src="https://github.com/user-attachments/assets/39ef2375-0d2f-493c-91ba-9dccdbbebd5f" />
<img width="1920" height="1080" alt="8_2_RavineMinimal" src="https://github.com/user-attachments/assets/1a141109-511d-456c-bed8-0b9541f1ec42" />


***
# Week 2

##Melan Diagram

When getting feedback on the design, I was met with lots of positive feedback. The map was easy for players to imagine playing, making it heuristically accessible. The sniper towers having vision cones also helped with this, showing which routes were safe and which ones were more risky.

One last step before hand is making a Melan diagram to show the decisions in the layout. This is an even more stripped down representation and can reveal any areas where the map seems more complicated than it is.

<img width="1378" height="811" alt="MelanDiagram" src="https://github.com/user-attachments/assets/f2f97438-fa01-4288-8132-a1b705cdd94e" />

I am mostly happy with this layout, even if it seems a little hexagonal in the centre. The whole map is circular and has no dead ends except nearby sniper areas. I did have one idea after reading an article about game design that cited figure 8s as 'a very interesting shape for major flow' and are even superior to simple circuits due to having an 'additional major flow path that cuts through half the circumference of the circle.'. I modified the area around B to link the jump pad landings and combat zones to create this.

<img width="1920" height="1080" alt="NodeBasedLayout" src="https://github.com/user-attachments/assets/d194fe72-c1e0-471b-9e18-1bd65044552d" />
<img width="1378" height="811" alt="MelanDiagram" src="https://github.com/user-attachments/assets/39cc40e7-c52d-4489-8bdb-a6869ebc03e4" />

This resulted in a much less busy layout when leaving spawn, making it more accessible for new players.

After learning more about the important heuristics to focus on, as well as seeing other map designs, I wanted to give the areas memorable names for a few reasons:

* Accessibility: easier to learn map layout
* Helps make the map feel more real / immersive
* Helps with decor and designing cover later on - minecarts in mineshafts, cranes and shacks overground etc.


##Node Naming

<img width="1920" height="1080" alt="NodeBasedLayout" src="https://github.com/user-attachments/assets/206f1d31-304a-424e-b9c5-30fa3fd6ce92" />

I started with the 3 capture points and 2 combat arenas between them, labeled in blue. My first idea was to have the biggest mine (motherlode) be the central capture point, and then i realised I could have other collections of crystals be the other capture points. This is what inspired the northern mountain theme and mine, with some already mined crystals stored at the south point in refinery. This splits the map into 3 main segments - the mountain area in the northwest, a central ravine mine, and a small factory/storage area for the miners in the southeast. I also started imagining the flank routes being an adandonded deposit for the factory and a spacewalk, or a dark corridor with lots of starry crystals for spacewalk in the factory.

# Bibliography

Stout, M. (2008). Designing FPS Multiplayer Maps – Part 1 – ‘On Game Design’. [online] Available at: https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/.
