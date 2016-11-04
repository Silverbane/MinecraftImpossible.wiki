Minecraft Impossible has a unique system for fighting other teams. It is built off a system the promotes online PVP and allows for the use of NPC guards which results in many new unique strategies. The idea is to replicate what sieges use to be like and create that feeling in Minecraft as much as possible.

## Example Seige (Attacking another teams base).
### Attacking Team:
* Hire soldiers at your barracks and tell them all to follow you.
* Collect the materials to build a few catapults and bring them with you.
* Place the catapults in strategic locations around the enemy base and put a few soldiers set to patrol around each one.
* Launch projectiles from the catapults at the enemy base.
* Once you knock down enough walls all the way to a building or flag commandblock you intiate the gound assault.
* Tell your soliders to follow you again and run straight in at a commandblock.
* Once near the command block type /mi (then select the Attack Building ability)
* An attack will initiate and a timer based on the building health will begin.
* You must stay around that command block untill all the health of the building has been drained then the building will be destroyed OR if it is a flag you will capture their flag.
* If you capture the flag you have to run the flag back to your base. (Note your location will be broadcasted during this time and you will be little slower)
* Once you get back to your flags command block you type /mi (then select deposit enemy flag.)

### Defending Team: (not written yet)

## Each teams territory will have the following protection:
### Always Active:
* Enemy Team use deny
* Enemy Team sleep deny
* Enemy Team building deny
* deny-spawn CAVE_SPIDER,CREEPER,ENDER_DRAGON,ENDERMAN,GHAST,GIANT,MAGMA_CUBE,SKELETON,SLIME,SPIDER,WITCH,ZOMBIE
* creeper-explosion deny
* other-explosion deny

### Point Thresholds will determine your protection levels:
### At > 25 points: (You can now be attacked by other teams and creepers now do damage.)
* creeper-explosion allow
* other-explosion allow
* pvp allow

### At > 50 points: (Monsters can now spawn inside your territory.) *Note FUTURE DEV that the Walls technology will soon allow you to prevent mobs spawning again.
* deny-spawn turned off.

### Only Active When Entire Team is Offline (activates after 5 minutes):
* creeper-explosion deny
* other-explosion deny
* tnt deny
* damage-animals deny
* lighter deny
* fire-spread deny
* mob-spawning deny

## The Particulars
### Attacking a Flag Distance Check:
* This is the distance you must be from a command block before activating the attack feature to capture. From your location it checks starting 5 blocks above you it spirals out in a +2x +2z block spiral. It then will move down and do a spiral check again all the way down until it hits 5 blocks below you.