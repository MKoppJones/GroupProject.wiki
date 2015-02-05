# **Concept**
The game will be based in a labyrinth to simulate the inner data movement within a computer. There will be a central core which the player needs to defend from oncoming waves on enemies, whilst also ensuring data transmissions (effectively entities granting income) safely get to the core.  
For the simulation of adaptable lanes, the labyrinth can be created using cuboid blocks. This allows us to destroy them individually for instances where we need to open up more paths to the core.  
The core will possess an overall health. When a virus enters it, it will lose a fraction at a time - dependant on the attacker.

##Enemy Types
###Worms
Worms, upon entering the labyrinth, slowly move through walls to simulate the way they infect their way through many files to reach their ultimate goal, appearing safe initially. If a Worm reaches the core, multiple hostile copies of itself are born across the map. These copies start attacking the player and the incoming data transmissions, whilst also heading to the core to cause further damage to the computer.  
###Trojan Horses
These viruses disguise themselves as an incoming transmission entity. It requires a virus scan to detect them. They are relatively weak to destroy once detected. If a Trojan reaches the core, additional paths for viruses to get to the core open.  
###Adware
Relatively weak, but moving near one of these viruses causes the screen to slowly be obstructed. Upon reaching the core, parts of the player's screen become permanently obstructed (about 5-10% depending on difficulty).  
###Malware
Generally malicious software. One of the more common viruses, they rush straight to the core to solely do damage. Negative effects have yet to be decided.  

_More enemy types are to be determined upon reading the statistics_

##Mechanics
###Camera
The camera can be either first-person or top-down, to be determined by the team.  

_First-Person Camera:_ The walls in the labyrinth are quite small, about 1/4 the size of the player. All objects still have to navigate around them, and the player can climb on top of them to quickly move around the map. The player, at will, will have access to a map which covers the full-screen, showing their own location as well as any detecting viruses from recent scans.
  
_Top-Down Camera:_ The walls in the labyrinth are full size. The player can see the distance of the equivalent of 3 lanes in all directions. The player cannot climb, but can move through over entities at a greater speed than them. The player loses access to a full-screen map, but instead has a mini-map constantly displayed in one of the corners of their screen.  

###Player
The player has access to a standard hand blasting device (of which the arsenal can be fleshed out later in development) as well as the power to create firewalls in a lane; of which has a max limit of the amount on the current field, with a set amount of charges with a cool-down before another charge being available. He has a set amount of health, as some viruses have combat abilities. 
###Additional Support
The player has access to a virus scanner. The power of which will be determined by the amount of income the player spends on it. It allows the detection of most virus types (such as those which disguise). They come in 3 varieties:  

_Freeware:_ The scanner slows the player movement whilst active.  

_Paid:_ The scanner has a 75% chance of detecting incoming viruses with no penalty, but a 25% chance to detect nothing and temporarily deactivate the player's weapons.  

_Commercial:_ The scanner works flawlessly each time it is used, but only acts as a 'sonar' rather than a constant scan.  

Other buildings, such as an upgrade centre for the player, can be determined later in development.