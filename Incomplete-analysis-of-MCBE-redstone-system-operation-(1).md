# Open words:
Bedrock Redstone has been here for over five years. Along with the trait of its story, it also come many excellent players and excellent works. With the efforts of many players, a very perfect theoretical system module based on practice and experience has also been produced. But unfortunately, the source-level analysis of pure theory is still almost blank. In this column (series), I (hhhxiao) try to fill in the gaps, get the job done as much as possible, and leave the hole at any time.

> One thing to say, I don’t even know how to do 33, so this column can almost be said to be from the hands of cloud players, please watch carefully. (wut)



# Target state:
- Understand the basic functions of the most basic Redstone logic
# Classification of redstone originals
Inside the game, the classification of redstone originals is such a tree structure, which is also the basis for the operation of the entire redstone system. See the table for details.
- BaseCircuitComponent CSSC <br>
- BaseRailTransporter MCPR <br>
- ProducerComponent <br>
    - CapacitorComponent CSCA <br>
        - ComparatorCapacitor <br>
        - PulseCapacitor <br>
        - RedstoneTorchCapacitor <br>
- ConsumerComponent CSCC
    - PistonConsumer
- PoweredBlockComponent CSPB
- ProducerComponent CSPC
- TransporterComponent CSTR

_**Don't worry if you don't understand the name, just read the following:**_
- The producer is the one that sends out signals (such as redstone blocks, levers, etc.), hereinafter referred to as the producer
- Capacitor is the comparator, the repeater, the torch, and the observer
- The transporter is the redstone wire (transmitting the signal)
- Consumer is to receive signals, such as pistons, transmitters, etc..., hereinafter collectively referred to as consumers
- Rails? What are rails?

# Redstone original signal source (Source)
## Signal source
Here, we must first give a concept called signal source, which, to put it bluntly, is the original that provides redstone energy to the original. Let's look at an example:
<p align="center">
   <img src="https://user-images.githubusercontent.com/54394881/153756154-190ff61d-7de7-45d6-861e-7840be005583.png"> </img>
</p>

- The redstone blocks and torches power the comparator, so it has two signal sources, the torch on the right and the redstone wire.
- The energy supplied to the repeater is the comparator, so its source is the middle comparator.
- Similarly, the signal source of the redstone lamp and the redstone wire to the right of the redstone lamp is the repeater.

Notice
- Redstone wire will not be used as a signal source, because it can only transmit energy and does not generate redstone power.
- The producer itself can provide redstone power, so it has no signal source.

## Distance
Each element in the game maintains all of its own sources and distances from that source. When the redstone original is added or deleted, the original will re-search the entire circuit to find its own signal source, and in the process calculate the distance between itself and the signal source. In the simplest case, this distance is the Manhattan distance minus 1, of course, It will also be adjusted with the various connection details of the original redstone. These are not the main points, so I will describe them too much (and I have not read them carefully). For example, if we knock out the redstone block in the lower right corner, then the repeater has only one signal source - the torch.
# Redstone Signal Strength Calculation