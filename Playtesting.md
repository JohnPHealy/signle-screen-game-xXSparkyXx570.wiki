My first step was whiteboxing the level together. I used the whitebox platforms to sample possible level ideas, i quickly came to like the idea of a left and right exploration type composition. I used the camera ratio to help me outline the maximum boarder. I then started to divide the outline into floors, i felt like 4 levels was enough. it didn't feel too cramped and it gave me enough options to have different obstacles.


![](https://cdn.discordapp.com/attachments/776154103058268160/822237915085275146/unknown.png)

After I was happy enough with the shape, I then planned for my first obstacle, I knew I wanted it to let the player get comfortable with the phyics. so I made a simple platforming section. I also used the elevator effector as a way to send the player back to the start if they fell, by tilting it on its side. This also gave me opportunity to calibrate the players movement speed and jump height.

 
![](https://cdn.discordapp.com/attachments/776154103058268160/822240653256818708/unknown.png)

I also began importing custom made assets for my background and tile pallete to decorate the level and have it make more sense for building. I also coded the dwarf to look either way depend on what direction he was moving

![](https://cdn.discordapp.com/attachments/776154103058268160/822241725572579328/unknown.png)

For the second floor, I wanted to introduce the enemies. so I custom made an fire goblin asset and implemented an enemy that would patrol between two points. I then coded so that if you player land on the goblins head, the goblin would die, but if you walked into the side of the goblin, the player would die

![](https://cdn.discordapp.com/attachments/776154103058268160/822242521354076160/unknown.png)

I then moved onto the third floor. I wanted to use the enemies again but slightly increase the obstacle, so I used the elevator effector and let the enemy walk through it, this sent him into the air and look as tho he was able to jump around. I calibrated the feature so that it was gauranteed to keep the enemy in the patrol points. 

I also used a custom smoke animation to represent the elevator and it looks as though its a geyser of steam that lifts anything that walks over it.

![](https://cdn.discordapp.com/attachments/776154103058268160/822243919475245086/unknown.png)

for the forth level, I wanted to combine the enemies and the platforming. I made a long platforming path and put the enemies underneath, so if the player fell, they would have to avoid the goblins and try again. The last jump represents the end of the level.

![](https://cdn.discordapp.com/attachments/776154103058268160/822245859982180383/unknown.png)

Once I knew that the level structure was done, I then set up the cameras to help the player look at the obstacles and help focus on the sections they were at. I left my main camera as the full view of the map and then I put camera triggers that the player to walk into and would zoom into the scene.

![](https://cdn.discordapp.com/attachments/776154103058268160/822247445047279616/unknown.png)

Once I finished these tasks, I then snagged any issues I was havning like player combat and patrol issues.

I then began attempting to implement a respawn mechanic that was tricky to work out. I tried to have mulitple spawn points that would turn on as the player walked through them but I couldn't figure it out and settled for the original spawn point.

I made a custom coin asset as a means of task for the player throughout the level and coded it in so that it would count each coin that the player picked up and would display the number on the screen.

I received three pieces of feedback after our day of playtesting. 
The playtesting session happened before I implemented my respawn mechanic.

* They all had issues with connection and led to the platforming to be alot harder, but that was due to parsec.
* They thought that the assets I used to decorate the level was nice.
* The lack of respawns was an issue.

I made sure to prioritise implementing the respawn mechanic and also fixed the player combat issues.

![](https://cdn.discordapp.com/attachments/776154103058268160/822253369706938419/unknown.png)