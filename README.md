# Dungeon Monsters

A 3D dungeon game where you play as a wizard and fight your way through monsters. Three of us made it in Unity for a CodeGym course in 2025.

Demo: https://drive.google.com/drive/folders/1x7mrjwT_OsnzyfvVa-OV0L9GrqYfMmQi?usp=sharing

## What I did

I'm Huy. I made the enemies:

- **Knight** - draws his sword, runs at you and hits up close
- **Archer** - shoots arrows that stick to you
- **Mage** - throws fireballs
- **Spider** - small, walks up and bites
- **Boss** - drops swords from above, calls in more enemies, and defends

Each enemy switches between states like idle, walk, attack and die. They all use the same state machine, so adding a new enemy mostly means writing its states. They find their way to you with NavMesh.

My code is on my own branch, from before we merged everything:
https://github.com/huytru1211/Dungeon-Monster-Game-/tree/huy2/Assets/Scripts/Huy

## The team

- Huy - enemies and boss
- Hoang - skills, spell effects and menu
- Long - player and inventory

## Built with

Unity, C#, NavMesh
