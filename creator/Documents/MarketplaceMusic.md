---
author: JimSeaman42
ms.author: MCCreatorDocsAdmins
title: Introduction to Marketplace Music
description: "A guide detailing the aspects of marketplace music and how to begin utilizing said aspects in custom creations."
ms.service: minecraft-bedrock-edition
---

# Marketplace Music 

Marketplace music delivers new blocks and items that players can use to control the way they listen to music in Minecraft. The blank disc, track disc, disc press, and pocket jukebox provide players with a sense of ownership and independence in their musical experience. Players purchase their favorite music from the Marketplace, put said music onto discs, and use a variety of music players to experience their favorite songs in different ways. 

Meanwhile, new Sound APIs extend playback with handles that let you control individual sounds after they start.  The ability to pause, skip, and seek specific points in a musical track unlocks a wealth of creative opportunities: Create a game of musical chairs, or a soundtrack that changes based on locale! These are just a few examples of how Marketplace music can help you build new creative experiences.  

## Prerequisites

We recommend completing the following before beginning this guide:

- [Introduction to Resource Packs](ResourcePack.md)
- [Introduction to Behavior Packs](BehaviorPack.md)
- [Introduction to Scripting](scripting/introduction.md)
- [Introduction to Sound](IntroductionToSound.md)

In addition, ensure you are working with Minecraft Bedrock version 1.26.70 or above. 

## Sound Blocks and Items

The following blocks and items are available to help players utilize their music tracks.  

- **Blank Disc:** The blank disc is an item that players can craft. Once crafted, players can put the disc into a disc press (discussed below) to add music that has been purchased from the Marketplace to the disc. 

- **Disc Press Block:** The disc press block allows players to press a music track to a blank disc in order to listen to music purchased from the Marketplace.  

- **Pocket Jukebox:** The pocket jukebox is a portable music player containing up to 20 spots for players to add music discs. Tracks playing via the pocket jukebox will be audible only to the owner of the pocket jukebox. Players can pause and skip tracks.  

- **Track Disc:** A track disc is what results when a blank disc is placed into a disc press block and has a track pressed onto it. The resulting disc can be used with jukeboxes and pocket jukeboxes or exchanged with other players.

## Sound APIs

The following sound APIs are the keys to creating your custom, Marketplace music experiences. Click the links below to learn more. 

- [SoundDefinition](../ScriptAPI/minecraft/server/SoundDefinition.md)
- [SoundDefinitionRegistry](../ScriptAPI/minecraft/server/SoundDefinitionRegistry.md)
- [SoundInstance](../ScriptAPI/minecraft/server/SoundInstance.md)
- [SoundDefinitionMusicInfo](../ScriptAPI/minecraft/server/SoundDefinitionMusicInfo.md)
- [SoundDefinitionFilter](../ScriptAPI/minecraft/server/SoundDefinitionFilter.md)

## Disovering and Selecting Tracks

**Note: We recommend using the Music Library instead of adding new songs to packs.** 

To discover tracks, browse the Marketplace! After purchasing tracks, they can be found in the Sound Definition Registry to be used by the items and blocks or added into your custom creations.

## Genre and Moods

Music tracks can be filtered by genre and mood. While any keyword can be used, the following tags will be most commonly applied to music for easy searching by creators:

| Genre | 
|:--------:|
| Acoustic |
| Ambient |
| Bitpop |
| Chillwave |
| EDM |
| Electronica |
| Folk | 
| Indietronica |
| Jazz |
| Lo-fi | 
| Metal | 
| Orchestral |
| Pop |
| Synthwave |
|Trance |

| Mood |
|:----:|
| Adventurous |
| Aggressive |
| Dark |
| Dreamy |
| Epic |
| Happy |
| Meloncholic |
| Mysterious |
| Playful |
| Relaxing |
| Romantic |
| Tense |
| Uplifting |
| Warm |


## Example Project - Musical Chairs

Now that you've had the opportunity to view the components that make up Marketplace Music, let's look at some of them in action. In this example, we will be working on a game of musical chairs!  

In this game of musical chairs, we want to ensure that the rounds alternate between fast and slow songs; while we want the music to match the intensity of the round, we also want to use the songs that are in the players' music libraries.  

To accomplish this, we're going to utilize the following code snippet, which filters songs in the registry based on mood and duration, and then selects a track based on said filtering: 

```javascript
/** Finds songs for fast round */ 
function chooseFastRoundSong() { 
  const fastFilter = { moods: ["running", "chasing", "restless"], minDuration: 20}; 
  const matches = world.soundDefinitionRegistry.getDefinitions(fastFilter); 
  if (matches.length === 0) { 
     throw new Error("No fast round songs found"); 
  } 
  return matches[Math.floor(Math.random() * matches.length)]; 
} 
```



Next, we will create a function that defines the behavior of the music for a given round.  

 It chooses a random song using our earlier function and determines the duration of the song in seconds. Then, it calculates a random stopping time within the limits of the song. It plays the song, fading in over 3 seconds, and ends the song after the specified amount of time (in ticks). 

```javascript
 /** Defining sound for each round */ 
function playRoundMusic() { 
  const song = chooseFastRoundSong(); 
  const duration = song.durationInfo.duration; 
  // Calculates a random stop time within 5% and 90% of the song's duration 
  const stopAfterSeconds = durationSeconds * (0.05 + Math.random() * 0.85); 
  const location = {x: 0, y: 65, z: 0} 
  let roundMusicInstance = DIMENSION.playSound(song, location, { isBroadcast: true }); 
  roundMusicInstance.setVolume(0); 
  roundMusicInstance.fade(3, 5); 
  // Convert seconds to ticks and make sure the delay is at least 1 tick 
  const stopAfterTicks = Math.max(1, Math.floor(stopAfterSeconds * 20)); 
  system.runTimeout(() => { 
    roundMusicInstance.stop(); 
  }, stopAfterTicks); 
} 
```
Now that you've seen a small sampling of what can be done with these tools, it's time to go out and create something on your own!