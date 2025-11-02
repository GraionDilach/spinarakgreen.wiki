# The following commits implement a dynamic level scaling for a project based on pokeemerald-expansion.

https://github.com/rh-hideout/pokeemerald-expansion/compare/master...GraionDilach:spinarakgreen:dynamic-scaling-on-113

**Note that due to an extreme tailoring towards my own usecase, this might not fit you entirely as-is and probably you want to see this as a proof-of-concept which you should implement on a commit-by-commit basis.**

***

## General concept

The goal of this feature was to provide an alternative option to the level caps the scene implicitly recommends to prevent the modern `Exp. All` setting overleveling the player against most encounters when that is used (I find level caps too arbitrary to be immersive myself). 

I also wanted to push the player towards using a full team in favor of a solo run which means when this logic looks at the player's party, it'll use the player's ace Pokémon as the point of reference instead of a party's average. (Scaling against the player's ace should also help to catch up underleveled Pokémon if the project uses the Gen5/Gen7+ experience methodology.)

This feature basically consists of 4 commits.

### Wild Pokémon scaling

The wild Pokémon scaling is sorta simple - I look up the ace Pokémon and set wild encounters levels to be between 80% of the ace's own level or the map default (whichever's higher) and the ace's own level. Everything else is just skewering to throw the player off somewhat.
 - There's a 25% chance that my scaling code is ignored so that I still allow the player occasionally to encounter underleveled Pokémon.
 - If my scaling code is triggered, I skewer another 75% of the times to decrease the chance the player directly encounters a Pokémon matching the level of their ace.

These are only used for my own immersion, and can be simplified out, afterall.

### DexNav Pokémon scaling

The DexNav Pokémon scaling is the exactly the same logic as the wild mon scaling, just without the supposed-to-be-immersive skewering. I mean, from the point of the DexNav, any skewering towards decreasing the wild mon's level are nerfing the DexNav's rewarding capabilities afterall.

### Trainer scaling

The trainer scaling is set up within two commits. Depending on your design, you might not want the latter.

#### The actual scaling

In the trainer definitions I add a `Dynamic Level Ratio` (in party syntax)/ `.dynamicLevelRatio` (in .h syntax). When this is set up, the code goes through the trainer's own pool to find the trainer's ace Pokémon and also looks through the player's own Pokémon and first sets the level of the trainer's ace Pokémon to whatever level the DLR calculation would set if it'd end up underleveled. After this is done, all other Pokémon within the trainer's pool gains the exact same relative level difference. This means that level differences within the trainer's own party are kept around consistently. Additionally, the level generation is applied early so if the Pokémon lacks a full moveset the level-up moves will be sourced from the resulting level. 

This means that for example, a party composited of a moveless level 5 Butterfree and a moveless level 1 Caterpie using 90% ratio would end up as using the level 20/level 15-appropriate movesets against a player having a level 22 ace mon, but only having a level 9/level 4-appropriate moveset against a player using a level 10 ace Pokémon (and will not modify the levels at all if the player triggers the encounter using a level 6 or below ace). Note that if this above trainer would have a pool setup which selects an ace between the above level 5 Butterfree and a level 4 Beedrill, the scaling code will still match the trainer's party based on the Butterfree's level even if it wasn't chosen for the encounter.

_A limitation of this approach is that this code does not handle evolutions, because there's so many split evo trees and specific evo requirements that handling them all here would overcomplicate the concept._

_**WARNING: In this commit, `trainerproc` also has a custom setup that if `Dynamic Level Ratio` isn't explicitly defined, it'll auto-generate a DLR line of 80% plus every 5% bonus for every AI flag defined! If you don't want that, delete the `LINE AUTO-GENERATED` else block at the end of the diff. (Explicitly defined values, like 0 for disabling this feature would also work afterall, I implemented this fallback for my own convenience.)**_

#### Scaling the money reward along

Note that the above does not touch the trainer's rewarding money. You see, trainers award money based on their ace Pokémon's level, but it might not be advisable to scale that along - scaling would mean that overlevelling Pokémon can also be used to farm money more effectively, while refusing to scale the money alongside the levels would make rewards very inconsistent on a significant overlevel. This fourth commit just caches the player's ace level before the encounter and recalculates the scaling after the battle, to prevent in-battle levelups affecting the award calculation and implementing the former outcome, while dropping this commit would lead to the latter outcome.