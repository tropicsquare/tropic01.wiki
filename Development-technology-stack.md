Following should provide some ideas about our plans and direction in terms of tools and development technologies used in TASSIC development.

# ASIC development
* It is TASSIC project main target - production ready ASIC.  
* RTL coding primarily in Verilog due to better support in FOSS tools. 
* Reuse of available code from Librecores and other sources.
 

# FPGA prototyping
* Lattice ECP5 (@ ULX3S board) and [SymbiFlow tools](https://symbiflow.readthedocs.io/en/latest/index.html).
* Xilinx's Artix7 (@ ARTYA7 Board) as a potential alternative.
* Purpose - validation of ASIC RTL code base, demonstration vehicle, early application development platform, host controller side driver and SW development.   

# Functional verification
* [cocotb](https://docs.cocotb.org/en/stable/) looks really good as a UVM alternative, reusable verification framework.
* Like the idea of simulator independent solution as we will use FOSS tools like verilator, icarus as well as commercial simulator tools.
*  


# Documentation
* Project documentation will be done in [Sphinx-doc.org](Sphinx-doc.org) - inspired by other project like [SymbiFlow].(https://symbiflow.readthedocs.io/en/latest/index.html), [cocotb](https://docs.cocotb.org/en/stable/) and others. 
* Separation of content and structure is important as well as portfolio of powerful extensions like wavedrom, block diagrams creation, requirements tracing and similar extentions... 
* If you know a role model example, please suggest project or utility in the [TASSIC discussion forum](https://github.com/tropicsquare/tassic/discussions). 
   

