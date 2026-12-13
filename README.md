# The Last Piece

> **Status: Active Development (Final Polish)**  
> This repository contains the current playable build. Final UI polish, visual assets, and gameplay refinements are in progress and will be updated upon project completion.

## Overview
**The Last Piece** is a turn-based tactical chess game built in Unreal Engine 5. Players strategically position units on a dynamic grid, manage Action Points, and battle against an AI opponent within a time-limited turn structure.

## My Role & Key Contributions
**Role:** UI & Gameplay Programmer

* **Game Phase Management:** Structured the core match flow into distinct phases (**Deployment**, **Combat**, and **Game Over**) to control valid player actions, turn transitions, and win/loss states.
* **Dynamic Grid System (`BP_GridManager`):** Built a 5x5 dynamic grid architecture to manage tile states, unit occupancy, and coordinate mapping.
* **Drag-and-Drop UI & Validation:** Implemented responsive drag-and-drop piece placement during the Deployment phase with fail-safe snap-back logic when a player attempts an invalid move.
* **Right-Click Attack System:** Created a right-click targeting and attack mechanic allowing players to intuitively select and attack enemy units within range during the Combat phase.
* **Player Camera Setup (`Camera Pawn`):** Configured a custom Camera Pawn to establish a clear tactical viewpoint for reading the board and interacting smoothly with grid tiles.
* **Turn Timer & HUD Feedback:** Built a 30-second turn countdown timer and visual attack-range indicators to give players clear, immediate tactical feedback.
* **Turn Logic & AI Opponent:** Developed Action Point (AP) turn-management rules and implemented a Behavior Tree AI opponent for single-player matches.

## Built With
* **Engine:** Unreal Engine 5
* **Scripting:** Blueprints
* **UI Framework:** Unreal Motion Graphics (UMG)
* **AI:** UE5 Behavior Trees
* **Version Control:** Git / GitHub (with Git LFS)

## How to Run
1. Clone this repository (make sure **Git LFS** is installed so all `.uasset` files download properly).
2. Open `UntitledChessGame.uproject` using **Unreal Engine 5**.
3. Click **Play** in the Unreal Editor to start a match.

## Credits
Developed as a team project at Humber College.

* **Kuan-Yu Chuang (Stephen)** – UI & Gameplay Programmer
* **Daniel Danchie** – Teammate / Game Developer
* **Ojai Wharton** – Teammate / Game Developer
