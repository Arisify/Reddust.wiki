# 1. Introduction
The piston is an extremely important original in the Redstone circuit system of Minecraft. Its basic function is to push a block (or entity) in a specific direction when activated by a Redstone signal. This column provides a simple summary of the piston features of the Bedrock Edition by gt testing, decompiling code, viewing memory data through special means, and communicating with experienced Redstone players (line).

In this column, you can see answers to the following questions:
- What is the launch and withdrawal time of the BE piston

- Why BE's piston is slower

- Does CD even exist? (what is CD?)

- ...
# 1. Basic knowledge
Please read the second one before reading this following one
- [Incomplete analysis of MCBE redstone system operation (1)](https://github.com/NTT1906/Reddust/wiki/Incomplete-analysis-of-MCBE-redstone-system-operation-(1))
- [Incomplete analysis of MCBE redstone system operation (2)](https://github.com/NTT1906/Reddust/wiki/Incomplete-analysis-of-MCBE-redstone-system-operation-(2))
- [Incomplete analysis of MCBE redstone system operation (3)](https://github.com/NTT1906/Reddust/wiki/Incomplete-analysis-of-MCBE-redstone-system-operation-(3))

and be sure to know a few things like
1. Although all the content in this article is based on the two official versions 1.14.6 and 1.16.4, it has been established since the last time (a few years ago) the piston characteristics were changed, so it is also applicable to the new version.
2. The time unit of timing analysis is gt instead of rt.

# 2. Piston and its state
## 2.1 Players’ intuitive perspective
In the eyes of the player, the three stages of the piston are **not extended, half extended, and fully extended** are as follows:
<p align="center"><img src="https://i0.hdslb.com/bfs/article/18d636b86b066191bfae6514451f1943d4175f8b.png"></img></p>
The player’s intuitive feeling of the piston is this: the piston that has not received the Redstone signal is in the first state, and the piston that receives the Redstone signal will start from the first state and pass through the second state, and finally stay in the third state. In this state, the square in the direction of the piston arm is pushed out by one square. When it's stopped from being powered, the piston will go through the opposite process. If it is a sticky piston, it will pull the block back to its original position.
## 2.2 The actual four states
In the game, the piston has only four states: retracted, partially extended, extended, and partially retracted. In the following, the four numbers 0, 1, 2, and 3 are used to represent these four states. As shown below:
<p align="center"><img src="https://i0.hdslb.com/bfs/article/774bfbdd41709c027f8cdcc1eeba3a1361a95a23.png"></img></p>
The lower-left corner is the retracted state (state 0), the upper-left is the partially extended state (state 1), the upper-right is the extended state (state 2), and the lower-right is the partially retracted state (state 3). The transition of these numbers makes up the behavior of the BE piston.

# 3. Piston update
## 3.1 The two parts operate separately
Before talking about this issue, the first thing to be clear is that the **internal part of the piston involved in the update has two parts: the consumer (Piston consumer) and the block entity (Piston block actor). The former is responsible for the update of the Redstone signal inside the piston, and the latter is responsible for the movement state of the piston (that is, the interaction with the world)**, which only occurs within the simulated distance.

And **in the same 1gt, the block entity is always updated before the consumer**. The following cpp pseudocode describes this update sequence:
```cpp
bool isRedstoneTick = false;
void BlockActorTick(){} //Update Block Entity (Tile)

void RedstoneTick(){} //Information about consumer block

void LevelTick(){ //Game Update / World Schedule Update
    isRedstoneTick = !isRedstoneTick;
    BlockActorTick();
    if(isRedstoneTick){
        RedstoneTick();
    }
}
int main() {
    while(true){ //Main loop
        LevelTick();
    }
}
```
Piston consumers are a type of consumer, and its update is explained in detail in the [second part](https://github.com/NTT1906/Reddust/wiki/Incomplete-analysis-of-MCBE-redstone-system-operation-(2)), so I won't repeat it here. The following focuses on the update of the piston block entity.