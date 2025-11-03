Start with INSTALLATION_CHECKLIST.md - Follow step by step
Reference QUICK_REFERENCE.md - For common commands
Detailed guide in QUESTASIM_INTEGRATION_GUIDE.md - For understanding

-----------------------------------------------------------
what in this repo 
    1) QUESTASIM_INTEGRATION_GUIDE.md - Complete step-by-step guide

        Architecture overview
        Prerequisites check
        Detailed installation steps
        File structure explanation
        Running tests
        Troubleshooting


    2) QUICK_REFERENCE.md - Command quick reference

        Common commands
        Quick tests
        Troubleshooting quick fixes
        Performance tips
        File locations


    3) INSTALLATION_CHECKLIST.md - Step-by-step verification

        Pre-installation checklist
        Installation steps with verification
        All compilation tests
        All simulation tests
        Success criteria


    Code Files

        4) generate_flist.py - RTL file list generator 
        5) Makefile - Build automation 
        6) tb_top.sv - Basic testbench 
        7) test_examples.sv - Test suite with 7 example tests

---------------------------------------------------------------------------
How to run and compile test_example.sv

bash

    cd ~/vortex/build32/verification/sim/questa
    make clean
    make compile

    # Compile test suite
    vlog -sv -work vortex_lib tb/test_examples.sv

    # Run test suite
    vsim -c -lib vortex_lib tb_test_suite -do "run -all; quit -f"           