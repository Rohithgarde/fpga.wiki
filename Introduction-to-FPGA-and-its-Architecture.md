All modern personal computers including desktops, notebooks, smartphones, and tablets, are examples of general-purpose computers. General-purpose computing incorporates ‘Von Neumann’ approach, which states that an instruction fetch and a data operation cannot occur simultaneously. Therefore, being sequential machines, their performance is also limited.

On the other hand, we have the Application Specific Integrated Circuits (ASICs) which are customized for a particular task like a digital voice recorder or a high-efficiency Bitcoin miner. An ASIC uses a spatial approach to implement only one application and provides maximum performance. However, it can’t be used for the tasks other than those for which it has been originally designed.

![image](https://user-images.githubusercontent.com/102989131/229051194-8181a326-f059-4388-a374-518fb96f78fd.png)

         Figure 1: Trading off the performance of ASICs for the flexibility of general-purpose processors
**FPGAs act as a middle ground between these two architectural paradigms!**
Having said that, FPGAs are less energy efficient when compared to ASICs and also not suitable for large volume productions. However, they are reprogrammable and have low NRE(Non Recurring Engineering refers to the one-time cost to research, design, develop and test a new product or product enhancement) costs when compared to an ASIC.

### **FPGA Resources**

The optimal amount of FPGA resources required, and additionally, the kind of FPGA resources required is dependent on project requirements. Some projects may require a high number of I/Os whereas some projects may just need the DSP slices of an FPGAs. Following are the major FPGA resources:

* Logic resources (LUTs, Flip-Flop, etc)
* Memory resources (Distributed RAM, Block RAM, etc)
* Clock resources (PLL, MMCM, etc)
* I/Os (Single-ended and differential)
* DSP slices
* Hard-blocks such as ARM cores, PCIe, 100G Ethernet, Interlaken, etc
* MGT Transceivers



**The 3 major components of FPGA architecture**
* Configurable Logic Blocks — which implement logic functions
* Programmable Interconnects — which implement routing.
* Programmable I/O Blocks — which connect with external components.

<img src="https://user-images.githubusercontent.com/102989131/229052848-0dff8a74-905c-4da9-8972-408737b45278.png" height=500, width=500>
                                
         Figure 2: Basic architecture of FPGA


Logic blocks implement the logical functions required by the design and consist of various components such as transistor pairs, look-up tables (LUTs), flip flops, and multiplexers.

Logic blocks can be thought of as a separate modules like lego blocks which can operate in parallel. Unlike a lego block, a logic block is configurable i.e. its internal state can be controlled and can hook these together by programming the interconnects in order to build something meaningful.


Programmable interconnection is used for allocating resources among configurable logic blocks (CLBs); where routing paths contain wire segments of varying lengths that can be connected via anti-fuse or memory-based techniques.

Each CLB is tied to a switch matrix to access the general routing structure. The switch matrix provides programmable multiplexers, which are used to select the signals in a given routing channel and thereby connect vertical and horizontal lines.

The I/O blocks (IOBs) are used to interface the CLBs and routing architecture to the external components.

In earlier FPGAs, there was no processor to run any software; hence implementing an application implied designing the circuit from scratch. So, we could have configured an FPGA to be as simple as an OR gate or as complex as the multi-core processor.

The basic FPGA architecture has developed through the addition of more specialized programmable function blocks like ALUs, block RAM, multiplexers, DSP-48, and microprocessors.

### FPGA Design Flow
The design flow illustrates the pipeline for implementing and programming any given logic on the physical board. I chose to dub this design flow as FPGA Development Life Cycle or FDLC because of its analogy with SDLC.

FPGA architectural design flow comprises design entry, logic synthesis, design implementation, device programming, and design verification. However, the exact steps vary with manufactures.

![image](https://user-images.githubusercontent.com/102989131/229097958-6fb99604-9ffa-4489-b368-ab3323781e58.png)

**Design Entry**
The description of the logic can be made using either a schematic editor, a finite state machine (FSM) editor, or a hardware description language (HDL). This is done by selecting components from a given library and providing a direct mapping of the design functions to selected computing blocks.

When designs with a very large amount of function become difficult to manage graphically, HDL may be used to capture the design either in a structural or in a behavioral way. Besides VHDL and Verilog, which are the most established HDLs, several C-like languages are also available such as Handel-C, Impulse C, and System C.

**Logic Synthesis**

This process translates the above VHDL code into a device netlist format for depicting a complete circuit with logical elements. Synthesis involves checking the code syntax and analyzing the hierarchy of the design architecture. Next, the code is compiled along with optimization and the generated netlist is saved as a .ngc file.

**Design Implementation**

The design implementation process consists of the following steps:

![image](https://user-images.githubusercontent.com/102989131/229098649-858a6ca9-e5ef-47ab-8243-01f88b124d83.png)

* **Translate:** This process combines all the input netlists into the logic design file which is saved as a .ngd file. Here user constraints file assigns the ports to the physical elements.

![image](https://user-images.githubusercontent.com/102989131/229098904-d61b07a7-43e8-4c2e-97cc-6a6f2e58968e.png)

* **Map:** This involves mapping the logic defined by the .ngd file into the components of FPGA and then generating a .ncd file.

![image](https://user-images.githubusercontent.com/102989131/229099144-20f6ce6e-cfb9-43f8-abd6-1a93e57fb19f.png)

* **Place and Route:** Here routing places the sub-blocks from the above process into the logic blocks according to the constraints and then connect those blocks.

**Device Programming**

The above mentioned routed design must be loaded and converted into a format supported by the FPGA. Hence, the routed .ncd file is given to the BitGen program, which generates a bitstream file that contains all the programming information for an FPGA.

**Design Verification**

This is done all along with the design flow for ensuring that the logic behaves as intended. The following simulations are involved in this process:

* Behavioral Simulation (RTL Simulation)
* Functional Simulation
* Static Timing Simulation

These simulations are done in order to emulate the behavior of the components by providing test patterns to the inputs of the design and observing the outputs.







