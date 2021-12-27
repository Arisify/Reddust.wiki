<p align="center">
  <img src="https://i0.hdslb.com/bfs/article/6a99b4a8e638683c4ffe0f58fd5146ccad7f95f2.jpg">
</p>

# Redstone circuit and directed graph
<img alt="Directed graph" width="300" height="300" align="left" src="https://i0.hdslb.com/bfs/article/605540a6b220d5a53ca56a1f542a1da00d212aca.png">

In principle, **the signal calculation and update of a stable Redstone system that does not increase or decrease the original has nothing to do with the Redstone line**. In order to figure out what the Redstone circuit looks like and to facilitate subsequent analysis, the concept of a directed graph must be introduced first.

A directed graph is to connect some nodes with arrows. These arrows can be bidirectional or unidirectional. The following figure is a simple directed graph. The circles in the figure are called **nodes**, and the arrows indicate **directed edges**.

<br><br><br><br><sub>Directed graph</sub></br></br></br></br>

Specifically for the Redstone circuit, we use nodes to represent the original Redstone, such as Redstone blocks, comparators, pistons, etc... and use node A to point to B to indicate that A is a signal source of B (see box 1 for what is a signal source). of course, we can define a directed edge that represents the distance between the signal source a and B numbers on the original Red Rock (figure above is 8) .A->Bdistance.

<img alt="Example circuit" width="640" height="270" align="right" src="https://i0.hdslb.com/bfs/article/0561bac782b7dbed863ee19448c0f6ff137bfb37.png">

<img alt="Example circuit" width="640" height="320" align="right" src="https://i0.hdslb.com/bfs/article/e107266bb4a6bcc8f47f38bb2ec8ada9864615c8.png">

> Note that the directed edges are only logical connections and have nothing to do with the Redstone line.

Look at the circuit as shown in the example:
<p align="right"><br><br><br><sub>Example circuit</sub></br></br></br></p>
It can be converted into such a directed graph:
<p align="right"><br><br><br><br><sub>Directed graph</sub></br></br></br></br></p>

Then the circuit is very clear, the piston has two signal sources: Redstone block and pulls rod, and the distance is 2. The Redstone lamp does not have any signal source, so its signal is 0. This pile of Redstone wires has the same signal source, that is, the rod and the Redstone block. The Redstone line is useless in the directed graph, so I won’t draw it below.