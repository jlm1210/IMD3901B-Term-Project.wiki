# Ellena Blog Post #5
March 6th, 2024 

***

Project Backlog: https://trello.com/b/OLdvjsnW/design-studio-3-term-project-backlog

## Overview:
This past week was fairly productive. A lot of things are moving forward well such as room models being finalized, textures being created, game logic being implemented and UIs being designed. This coming week, we will be focusing on placing the final room models in the project, implementing basic UIs, getting some collision detection to work and continuing to work on modeling and texturing.

## Challenges:
I had a few challenges this week implementing some game logic. The first was trying to restrict users in a group to 4. I was not able to figure this one out as it hit the limitations of the CirclesXR framework and so I created an issue for it. The other challenge was getting a collision to trigger for when an avatar enters a certain room. I used an empty box as the trigger zone but getting a physics body on the avatar that both allowed it to not be weighed down by gravity and trigger the collision was difficult. This is an ongoing problem that hopefully I will solve this coming week.

## Successes:
I implemented some startup screens for when a user logs into the world. The first asks for a selection of singleplayer or multiplayer, the latter connecting to the socket and creating a group. Then the next screen displays accessibility settings including language, colourblindness choices and audio or text preferences. The only setting that does anything currently is the language which I hooked up to two JSON files (one English and one French) that both contain all the translated text for the project.

## Time Spent:
About 6 hours of total work.

## Media:
![Capture](https://github.com/jlm1210/IMD3901B-Term-Project/assets/22648056/fd3aa8f8-4a6d-4507-ac1f-07bc4dfe3860)
