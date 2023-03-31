All modern personal computers including desktops, notebooks, smartphones, and tablets, are examples of general-purpose computers. General-purpose computing incorporates ‘Von Neumann’ approach, which states that an instruction fetch and a data operation cannot occur simultaneously. Therefore, being sequential machines, their performance is also limited.

On the other hand, we have the Application Specific Integrated Circuits (ASICs) which are customized for a particular task like a digital voice recorder or a high-efficiency Bitcoin miner. An ASIC uses a spatial approach to implement only one application and provides maximum performance. However, it can’t be used for the tasks other than those for which it has been originally designed.

![image](https://user-images.githubusercontent.com/102989131/229051194-8181a326-f059-4388-a374-518fb96f78fd.png)

         Figure 1: Trading off the performance of ASICs for the flexibility of general-purpose processors
**FPGAs act as a middle ground between these two architectural paradigms!**
Having said that, FPGAs are less energy efficient when compared to ASICs and also not suitable for large volume productions. However, they are reprogrammable and have low NRE(Non Recurring Engineering refers to the one-time cost to research, design, develop and test a new product or product enhancement) costs when compared to an ASIC.

**3 major components of FPGA architecture**
* Configurable Logic Blocks — which implement logic functions
* Programmable Interconnects — which implement routing.
* Programmable I/O Blocks — which connect with external components.

<img src="https://user-images.githubusercontent.com/102989131/229052848-0dff8a74-905c-4da9-8972-408737b45278.png" height=500, width=500>
                                
         Figure 2: Basic architecture of FPGA


Logic blocks implement the logical functions required by the design and consist of various components such as transistor pairs, look-up tables (LUTs), flip flops, and multiplexers.

Logic blocks can be thought of as a separate modules like lego blocks which can operate in parallel. Unlike a lego block, a logic block is configurable i.e. its internal state can be controlled and can hook these together by programming the interconnects in order to build something meaningful.


Programmable interconnection is used for allocating resources among configurable logic blocks (CLBs); where routing paths contain wire segments of varying lengths that can be connected via anti-fuse or memory-based techniques.