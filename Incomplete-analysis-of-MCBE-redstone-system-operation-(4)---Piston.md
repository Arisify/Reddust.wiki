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
https://i0.hdslb.com/bfs/article/18d636b86b066191bfae6514451f1943d4175f8b.png