# Dungeon Runner

A LAN multiplayer dungeon game built from scratch in Java with custom self-made graphics.

## Overview

Dungeon Runner is a real-time multiplayer dungeon crawler built entirely from scratch in Java,
with no game engine or external frameworks — just raw Java Sockets and Swing. Players connect
over a local network, pick a session from the lobby, and drop into a procedurally generated maze
filled with enemies to battle and hazards to survive.

Every run generates a new dungeon layout, so no two games play out the same. Players navigate
the maze, hunt down enemies, and leverage a handcrafted ability system to outfight and outmanoeuvre
opponents. The game runs on a dedicated server that manages lobby sessions, player state, and
real-time synchronisation — keeping every client in lockstep over the local network.
## Demo

[Watch Gameplay](https://drive.google.com/file/d/1KNkc3MwBF9yvZjTlP8yYKQRCVOd120bK/view?usp=sharing)

## Features

- **LAN Networking** — Custom Java socket protocol handles real-time game state synchronisation between the dedicated server and all connected clients over a local network.
- **Ability System** — Seven handcrafted abilities split into instant and duration types, including Heal, Flaming Rage, Time Stop, and Fortify, each with unique combat effects.
- **Lobby System** — Server-side lobby manager supports multiple concurrent sessions, allowing players to browse open games and join or host their own dungeon runs.
- **Procedural Generation** — Mazes are procedurally generated each run, keeping gameplay fresh.
- **Custom Graphics** — All artwork created from scratch using Java Swing.

## Tech Stack

- Java
- Java Sockets
- Java Swing

## Getting Started

### Prerequisites

- Java 11+

### Running the Server

```bash
cd server
javac Server.java
java Server
```

### Running the Client

```bash
cd client
javac Client.java
java Client
```
