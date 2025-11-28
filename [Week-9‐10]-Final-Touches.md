# Week 9
## Playtest 2 Results



The playtest was very fun! The data collected will help me make some final tweaks for Ravine.

### Questions 1 to 3

For the first three questions, I made a bar and whisker charts to show the results based on team as the fairness of launchpads / capture point locations could depend a lot on what team players where on.

<img width="1273" height="523" alt="image" src="https://github.com/user-attachments/assets/1963556a-ceba-43f2-b31a-4a47dd4d41a9" />

The results are very balanced. Firstly, neither team had anyone rate lower than a 3 (Less than half of the time). Both teams had a median of 4 (More often than not), but red had a slightly higher range between the lower and upper quartile. This could mean red launchpads were less easy to understand, not as useful in game or could just be due to the small sample size of 25 responses.

I decided that I wouldnt worry too much about this - more often than not is an ideal thing to players to agree upon as it means the launchpads are useful but do not leave the corridors to nearby points completely abandoned.


<img width="970" height="383" alt="image" src="https://github.com/user-attachments/assets/065cfe94-ccbf-45e3-a70d-2999d2ba5e9f" />

Question 3 had a little more cause for concern. Blue team seems to be at a disadvantage, having the lowest score (Only 1 point found during playtest) and also having a lower median and lower quartile. This means that, unless its due to the sample size or team selection, blue players had a noticable disadvantage finding some of the points. This could be for a few reasons, two suggestions being:
* Blue having fighters closer to spawn could be a distraction / blockade from reaching further into map
* Certain points (B especially) could be easier to get too or more highly contest so players don't bother exploring further.

I decided not to look into this as there were other more prevelant issues, but the two suggestions above would be a potential improvement if the level was still being worked on in the future.

### Question 4 to 5
These questions were about how long it takes to rejoin combat after dying.

<img width="926" height="326" alt="image" src="https://github.com/user-attachments/assets/e8a2055f-a68f-4395-8828-03d30c638d91" />

Most agree that long corridors with no fighting isnt an issue, meaining the scale of the map and positions of the spawns are likely ok!

<img width="122" height="447" alt="image" src="https://github.com/user-attachments/assets/dc2182a7-4fc7-4526-9fe1-6f07c3d07c3c" />

While its hard to get an exact number of seconds based on memory, this question gave good insight into the perception of how long it takes. It shows players didnt find it boring, with only a few seconds in most answers and some even just saying 'not many'

### Question 6 

Question 6 collects some qualitative feedback.

<img alt="image" src="https://github.com/user-attachments/assets/cf6f9c9c-9156-478a-b5b7-ca119a3d7509" />

I agreed with the bloom comment - the exposure is very high with the bright sunlight already so the emission from the crystals overwhelms the view as you look out from the jumppad towers

<img alt="too_high_bloom" src="https://github.com/user-attachments/assets/8c3e3055-adeb-49f6-8554-dacd587135d8" />


### Questions 7-10

I didnt use these results as much as they are consistent with other results - most capture points are considered fair. These questions may also be biased as some may be inclined to pick the 'reasonable' option to be nice.

<img alt="image" src="https://github.com/user-attachments/assets/5e40f350-d314-4efc-8cc8-f6b089cdd771" />
<img alt="image" src="https://github.com/user-attachments/assets/ec0e67d3-c16c-4153-b293-1bace677a466" />


A mean of 4.42 stars was reassuring enough to make me feel most players liked the capture points regardless of team.

<img  alt="image" src="https://github.com/user-attachments/assets/3285f5ff-e06b-4623-8cda-cc274e74f243" />

### Question 11-12

Question 11 didn't recieve many responses, which is understandable as it collected the same information as the questions before.

Getting into the thematic questions, these results are more promising then last playtest.

<img alt="image" src="https://github.com/user-attachments/assets/90babe45-4ae8-4309-88ef-bc53cc7affab" />

Factory is less prevelant, and 'mineshaft' and 'fantasy' are mostly agree or somewhat agree

### Question 13-15

<img alt="image" src="https://github.com/user-attachments/assets/b31e3f04-974a-4599-b43f-4c784d7a0301" />

Players found the level fun, visually appealing and memorable - but sometimes it was easy to get lost.

<img alt="image" src="https://github.com/user-attachments/assets/d98ba1b2-95bf-414c-957f-b23b4c22f446" />

This was nice to see, even if not very constructive :)


### Question 16-17

<img alt="image" src="https://github.com/user-attachments/assets/968293b1-8623-47ba-8f99-1f664dc9993f" />

Question 16 shows that people really did pick up on the mine theme now, with some suggesting fantasy style uses ("mage tower") etc. which is good!

Question 17 shows that this aethstetic is enjoyed too, so 

## What to focus on

With all of this feedback, I came up with a few final changes I would like to make.


* Fix lighting and emission
* More spawnpoints to stop overlapping player spawns 


## Lighting

My first attempt focused on the environment settings.

<img  alt="image" src="https://github.com/user-attachments/assets/992755e0-1e0f-4b62-a973-80511bd81e16" />

To achieve the less exposed 'nightime' look above , I made a few changes. The direction light is now a paler, moonlight tone and the atmosphere is darker. I also turned down the bloom settings for the camera and lowered the emission colour for the crystals.

I realised I would have to do more work. I changed the crystals so they had a white colour and only slightly emitted their crystal colour but they were still weirdly blown out

<img alt="image" src="https://github.com/user-attachments/assets/e363789e-f1c0-4256-94b3-47c94db73043" />

I realised that this may be due to the auto-exposure Unreal was doing. As the interiors are not lit well, the outside is much brighter and the contrast is too high. I started lighting the spawn rooms to see if it would make a noticable difference.

<img alt="ScreenShot00014" src="https://github.com/user-attachments/assets/fe41106a-066f-47d7-8842-b51e207e3998" />
<img alt="ScreenShot00015" src="https://github.com/user-attachments/assets/afbfbb76-ce83-4fc9-943a-95f6c72cfcec" />

It didn't, unfortunately - the emissive colours are too bright still. I had to adjust the exposure manually to get good results in the end, changing the sun to make a sunset sky/lighting conditions

<img width="1526" height="827" alt="ScreenShot00016" src="https://github.com/user-attachments/assets/ed719c93-7c0d-445c-89b8-35b52512f279" />

I am happy with this global lighting. An even better decision added a prefab with a small direction light attached to create detail lighting in places that could use it. This was great for highlighting entrances to points

<img width="1526" height="827" alt="ScreenShot00026" src="https://github.com/user-attachments/assets/397991fa-39b4-44d8-a666-1eb2f5174cdf" />
<img width="1526" height="827" alt="BlueLaunchpads" src="https://github.com/user-attachments/assets/8f910057-cec8-429a-94cb-b49fc7662748" />

# Week 10

## Better Spawnpoints

The spawnpoints themselves were a bit too limited, so I made sure both teams had atleast 8 unique locations to pick from. I also made sure they were rotated to give a good view of the exits, as spawning in just to turn 180 degrees each time is frustrating.
