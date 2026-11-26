# NexaMC: In-Game 3D Kinetic Music Player

![The Banner for this Mod](https://raw.githubusercontent.com/RoopMajumder/NexaMC/refs/heads/main/nexamc-banner.png)

**NexaMC** is a client-side Minecraft mod for Fabric that lets you search for songs, stream music directly inside your game, and watch real-time synchronized lyrics float in 3D space around your world. Because everything runs strictly on your client, you can use NexaMC in single-player worlds or on any multiplayer server without the server needing to install anything.

---

## What NexaMC Does

### 1. Real 3D Floating Lyrics
Instead of flat text stuck to your screen, NexaMC spawns double-sided 3D extruded lyric phrases right inside your Minecraft world as your music plays:
* **First-Person Perspective:** Every new lyric line spawns in front of where you are looking at that moment, tilted slightly for a dynamic kinetic look. It stays anchored at that spot in the world as you walk or look around, smoothly fading out as new lines appear.
* **Third-Person Perspective (`F5`):** When you switch to third-person view, your lyrics automatically arrange themselves into a uniform circle around your character and revolve around you in 360 degrees.
* **Double-Sided 3D Depth:** Each phrase is built with layered 3D thickness and mirrored front and back faces, so you can walk around your lyrics and read them from any angle without them disappearing.
* **Smart Visual Styling:** Key words in the active lyric line glow in bright violet, while older lines dim and fade away cleanly with zero dark background boxes.

### 2. Built-In Music Player & Mini HUD
* **Search and Stream:** Open the in-game player menu to search for any track, browse results, and play, pause, seek, or adjust volume without leaving Minecraft.
* **On-Screen Mini-Player:** A lightweight HUD overlay keeps your current track title and playback status visible while you build, explore, or fight.
* **Automatic Vanilla Music Mute:** Prevents Minecraft's default background music from overlapping with your songs while NexaMC is active.
* **Clean Disconnect Handling:** Leaving a world or disconnecting from a server automatically stops the music and clears all floating lyrics.

---

## Controls & Shortcuts

* **Open Music Player:** Press your assigned NexaMC player keybind (usually `N` key) to open the search and playback menu.
* **Toggle 3D Lyrics (`L` key):** Quickly turn the floating 3D world lyrics on or off at any time during gameplay.
* **Open Settings (`[S]` button):** Click the `[S]` button in the top corner of the music player menu to open the scrollable settings window.

---

## Settings Guide

All preferences are saved automatically and update in real time while your music is playing. You can scroll vertically through the settings panel using your mouse wheel and click any option to cycle its value:

| Setting | What It Does | Available Options |
| :--- | :--- | :--- |
| **3D World Lyrics** | Turns the floating 3D world lyrics on or off. | `ON` / `OFF` |
| **3D Lyrics Mode** | Choose between spawning lyrics in front of your view as you move (`Follow Player`) or locking them to a single spot in the world (`Pinned in World`). | `Follow Player` / `Pinned in World` |
| **3D Distance** | Sets how far in front of you lyrics appear in first person, and controls the size of the revolving circle in third person. | `2.0 m` to `6.5 m` |
| **3D Height Offset** | Moves the floating lyrics higher or lower relative to your eye level. | `-0.25 m` to `+1.50 m` |
| **3D Text Scale** | Makes the 3D lyric text smaller or larger in the world. | `0.75x` to `2.00x` |
| **3D Orbit Speed** | Controls how fast the lyric circle revolves around you in third-person view. | `0.50x` to `3.00x` |
| **HUD Mini-Player** | Shows or hides the compact music info overlay on your screen. | `ON` / `OFF` |
| **Mute Vanilla Music** | Automatically mutes default Minecraft background music so it does not clash with your tracks. | `ON` / `OFF` |

---

## Installation

1. Make sure you have **Minecraft 26.3** and **Fabric Loader** installed.
2. Download **Fabric API** and place it into your `.minecraft/mods` folder.
3. Place the **NexaMC** `.jar` file into the same `.minecraft/mods` folder.
4. Launch the game. No server-side setup is needed.

---

## Third-Party Sources Disclaimer

NexaMC does not host, store, or distribute any music files or lyric databases. All audio streams, song information, and time-synchronized lyrics are fetched live from external third-party sources. Song availability and lyric timing depend on those third-party providers.
