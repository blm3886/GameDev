<div align="center">

# 🐻 Roaring Bears — Escape-Room Platformer

<img src="Screen%20Shot%202023-10-08%20at%206.36.33%20PM.png" width="70%" alt="Roaring Bears title" />

![Unity](https://img.shields.io/badge/Unity-2021.3-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-playable-990000?style=for-the-badge&logo=webgl&logoColor=white)
![Course](https://img.shields.io/badge/USC-CSCI_526-990000?style=for-the-badge)

**A 2D escape-room puzzle-platformer built in Unity.** Each level is a locked room — think your way out using the room's own mechanics.

[![▶ Play on itch.io](https://img.shields.io/badge/%E2%96%B6%20PLAY-on%20itch.io-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://benfica1718.itch.io/roaringbears)

</div>

---

## 🎬 Gameplay

https://github.com/blm3886/GameDev/assets/97884167/fa58519e-edec-47c9-b581-927016596088

## 🧩 The concept

Each level is a **room the player has to escape**. There's no hand-holding — you have to _think out of the box_ and combine the room's elements to unlock keys, trigger gates, and reach the exit. New mechanics are introduced as levels get harder, and you're expected to carry what you learned from earlier rooms forward.

- 🎯 **Genre:** 2D · Escape-room · Puzzle-platformer
- 👥 **For:** players who enjoy puzzles and escape-room games
- 💡 **Hook:** the environment *is* the puzzle — blocks fall and become moving platforms, portals teleport you across the room, and keys unlock the way out

## ✨ Game mechanics

Built from **128 C# scripts across 73 scenes**, including:

| Category | Elements |
|----------|----------|
| 🟫 **Platforms & blocks** | moving platforms, sticky platforms, falling/movable blocks, lower platforms |
| 🧱 **Reactive tiles** | disappearing, fading, blinking, and flipping tiles |
| 🌀 **Traversal** | portals, teleporters, jumping pads |
| 🔑 **Puzzle logic** | collectible keys, super-keys, gates that unlock on triggers |
| 👾 **Enemies** | multiple enemy types with different movement & attack behaviors |
| 🔫 **Combat** | shooting, bullets, and beam mechanics |
| 🖥️ **UX** | main menu, level/room selection, controls screen, pause menu, modal windows |

## 📊 Data-driven design

The game ships with an **`AnalyticsManager`** that records player behavior during playtests, feeding dashboards used to tune difficulty and level design:

<p align="center">
<img src="Screen%20Shot%202023-10-08%20at%209.22.39%20PM.png" width="45%" alt="analytics dashboard" />
<img src="Screen%20Shot%202023-10-08%20at%209.23.16%20PM.png" width="45%" alt="analytics dashboard" />
</p>

## 🎮 Play it

- **In your browser (itch.io):** **[benfica1718.itch.io/roaringbears](https://benfica1718.itch.io/roaringbears)**
- **WebGL build:** a compiled build is included in [`webgl-build/`](webgl-build) (serve the folder over HTTP and open `index.html`)

## 🛠️ Build from source

```bash
# 1. Install Unity 2021.3.16f1 (via Unity Hub)
# 2. Open this folder as a project in Unity Hub
# 3. Open Assets/Scenes/Menu.unity and press Play
```

## 🗂️ Project layout

```
Assets/
  Scenes/     # 73 scenes — menu, level select, tutorial, levels & transitions
  Scripts/    # 128 C# scripts — player, enemies, tiles, puzzles, UI, analytics
Packages/         ProjectSettings/        webgl-build/
```

## 🛠️ Tech

`Unity 2021.3` · `C#` · `WebGL` · in-game analytics · 2D physics

## 📚 Context

Built for **CSCI 526 — Advanced Game Development** at the University of Southern California, from prototype through a polished, analytics-instrumented multi-level game.

---

<div align="center"><sub>Part of <a href="https://github.com/blm3886">@blm3886</a>'s project portfolio.</sub></div>
