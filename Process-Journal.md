This journal takes an in-depth look at the design and iterative process creating my Quake level "Fate".

# 10-1-2020

## Why Quake? 

As a young designer/developer, I think it is critical that I understand I am standing on the shoulders of giants. We wouldn't have the games we have today with the legends at ID who developed Quake. To further that point, if I am to create gameplay for increasingly complex games that involve narrative, new technology, and most recently hundreds of players; I had better first understand the basics. Quake boils down to two things, running and shooting. If I can't master these core elements, what kind of developer would I be?

## Research

Like every good project, I started with some research. I have never made a competitive FPS level (or let alone fps level) and my experience with the genre has been mostly limited to my middle school years of playing Halo 3 and Call of Duty: Modern Warfare. I wasn't really processing level design at the time so I decided to take a step back and figure out what it was about Halo 3 that had me consistently playing until the witching hours on school nights.

With the core gameplay of running and shooting already created, I simply need to understand what map layout promotes enjoyable and healthy gameplay. I chose to analyze a map of Halo 3 called "Guardian". I remembered it vividly because it was so distinct from the rest of the game. 

(Further research indicated that it was part of a campaign level that was cut to reduce scope) 

I booted up Halo 3 on the Master Chief Collection and played a couple of rounds until I got into a 4v4 deathmatch on Guardian. Once I had finished playing through the game, I gathered some footage and after referencing some incredible articles (linked at the bottom of this entry), I was able to pick up on some crucial elements of competitive fps level design.

The biggest features that stuck out to me were concepts of Flow, Focal points, Verticality, Line of Sight, and item locations. These elements are going to be the basis of how I inform my design decision from here on.

You can find my analysis on Halo 3's guardian [here](https://www.youtube.com/watch?v=mkgiy3su7OI)

## Sources that imparted the key elements of competitive fps level design
Mike Stout - [Designing FPS Maps Part 1](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-1/)

Mike Stout - [Designing FPS Maps Part 2](https://www.ongamedesign.net/designing-fps-multiplayer-maps-part-2/)

Emil Glans - [Level Design Key Terms](https://learnleveldesign.com/design-theory/theory-and-concepts/)

# 10-3-2020

## A closer look at Quake

Now that I feel better about my understanding of competitive FPS levels in general, I think its time to look more precisely at Quake. It is, after all, the game I'm going to be making the level for. I took some time to watch some multiplayer videos and I noticed two important things.

## It is fast... like really fast
Compared to games like Halo and Call of Duty, moving throughout the game space feels unnatural. You're moving at a speed that seems inhuman, you accelerate so quickly that I can't imagine beginner players going more than 10 seconds without crashing into a wall (I booted the game up myself and affirmed my hypothesis).

But no matter! It was a gameplay decision from my predecessors that feels fresh and, once you master it, empowering. This was an important piece of information to learn however because now I'll know I need to adjust the scale of my level to match the gameplay design. While bigger isn't always better, I'll make sure that the player isn't staring at walls with each input.

## Weapons and pickups seem to resemble Halo 3!
In Halo 3, weapons and other pickups are scattered throughout maps at set locations. These weapons are powerful and completely shift your gameplay. To my delighted surprise, Quake does the same thing. I feel as if this gives me as a developer far more control over the gameplay pacing and balance. In the videos I watched, I noticed how powerful splash weapons such as the grenade launcher was. I've made note that I can use the pickups to create artificial tension or ease later. As I mentioned in my analysis of the Guardian level, these pickups can act as focal points themselves.

## The first iteration of a top-down map

After all my research I think its time I make a quick mock-up on what I want Fate to look like. I'll post the images and describe my thought process below.

![Bottom Floor](https://github.com/Kobakat/Quake-Level/blob/main/images/bot.png)

![Top Floor](https://github.com/Kobakat/Quake-Level/blob/main/images/top.png)

I'll try to sum up some of my decisions briefly.

I liked the idea of keeping the map at 2 floors for now and separate the map into two sections. The bottom floor is meant to be dangerous and offers high risk and high reward. The large central room is open from all sides and from the platforms above. I plan on having a key pickup in the center to encourage players to brave the treacherous lava-filled abyss to obtain substantial power. Using this power, they can either head up above and take out opponents on a more open arena, or move into a close-quarters area that aims to be a point of high action.

My goal is to move players dynamically, by placing pickups around the map, I can adequately suit them for rushing into battle and obliterating their foes. That is what Quake is about at the end of the day, right?



