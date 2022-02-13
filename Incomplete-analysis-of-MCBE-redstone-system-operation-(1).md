# Open words:
Bedrock Redstone has been here for over five years. Along with the trait of its story, it also come many excellent players and excellent works. With the efforts of many players, a very perfect theoretical system module based on practice and experience has also been produced. But unfortunately, the source-level analysis of pure theory is still almost blank. In this column (series), I (hhhxiao) try to fill in the gaps, get the job done as much as possible, and leave the hole at any time.

    One thing to say, I don’t even know how to do 33, so this column can almost be said to be from the hands of cloud players, please watch carefully. (wut)

# Target state:
- Understand the basic functions of the most basic Redstone logic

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

__**Don't worry if you don't understand the name, just read the following:**__
- The producer is the one that sends out signals (such as redstone blocks, levers, etc.), hereinafter referred to as the producer
- Capacitor is the comparator, the repeater, the torch, and the observer
- The transporter is the redstone wire (transmitting the signal)
- Consumer is to receive signals, such as pistons, transmitters, etc., hereinafter collectively referred to as consumers
- Rails? What are rails?