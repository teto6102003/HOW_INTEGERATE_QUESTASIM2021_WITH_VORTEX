# QuestaSim Integration - Installation Checklist

Use this checklist to verify your installation step-by-step.

---

## Pre-Installation Checklist

- [ ] Vortex installed at `~/vortex`
- [ ] At least one build directory exists (`build32` or `build64`)
- [ ] QuestaSim installed and working (`vsim -version` works)
- [ ] Environment variables set:
  - [ ] `$QUESTASIM_HOME` is set
  - [ ] `$LM_LICENSE_FILE` or `$MGLS_LICENSE_FILE` is set
  - [ ] `vsim` is in `$PATH`
- [ ] Python 3 installed (`python3 --version`)
- [ ] UVM library found (`find $QUESTASIM_HOME -name "uvm_pkg.sv"`)

---

## Installation Steps

### Step 1: Create Directory Structure ✅

```bash
cd ~/vortex
mkdir -p verification/sim/questa/{scripts,tb,work}
mkdir -p verification/dpi
mkdir -p verification/tests/{basic,smoke}
mkdir -p verification/uvm/{env,agents,tests}
```

**Verify:**
```bash
ls -la verification/sim/questa/
# Should see: scripts/ tb/ work/
```

- [ ] Directories created successfully

---

### Step 2: Create generate_flist.py ✅

**Location:** `~/vortex/verification/sim/questa/scripts/generate_flist.py`

**Content:** Copy from QUESTASIM_INTEGRATION_GUIDE.md Step 2

**Make executable:**
```bash
chmod +x verification/sim/questa/scripts/generate_flist.py
```

**Verify:**
```bash
python3 verification/sim/questa/scripts/generate_flist.py
# Should show: Usage: generate_flist.py ...
```

- [ ] Script created
- [ ] Script executable
- [ ] Script runs without errors

---

### Step 3: Create Makefile ✅

**Location:** `~/vortex/build32/verification/sim/questa/Makefile`

**Content:** Copy from QUESTASIM_INTEGRATION_GUIDE.md Step 3

**Verify:**
```bash
cd ~/vortex/build32/verification/sim/questa
make help
# Should show help message
```

- [ ] Makefile created in build32
- [ ] `make help` works
- [ ] (Optional) Makefile created in build64

---

### Step 4: Create Testbench ✅

**Location:** `~/vortex/build32/verification/sim/questa/tb/tb_top.sv`

**Content:** Copy from QUESTASIM_INTEGRATION_GUIDE.md Step 4

**Verify:**
```bash
ls -la ~/vortex/build32/verification/sim/questa/tb/tb_top.sv
# File should exist
```

- [ ] Testbench created
- [ ] File is not empty

---

### Step 5: Create Symlinks ✅

```bash
# For build32
cd ~/vortex/build32
ln -s ../verification ./verification

# For build64 (if exists)
cd ~/vortex/build64
ln -s ../verification ./verification
```

**Verify:**
```bash
cd ~/vortex/build32
ls -la verification
# Should show symlink to ../verification
```

- [ ] Symlink created for build32
- [ ] (Optional) Symlink created for build64

---

### Step 6: Test Configuration ✅

```bash
cd ~/vortex/build32/verification/sim/questa
make info
```

**Expected Output:**
```
Configuration:
  VORTEX_ROOT : /home/<user>/vortex
  RTL_DIR     : /home/<user>/vortex/hw/rtl
  DPI_DIR     : /home/<user>/vortex/hw/dpi
  XLEN        : 32
  NUM_CORES   : 2
  LIB         : vortex_lib
```

**Check:**
- [ ] VORTEX_ROOT points to correct location
- [ ] RTL_DIR points to `~/vortex/hw/rtl`
- [ ] DPI_DIR points to `~/vortex/hw/dpi`
- [ ] XLEN shows correct value (32 or 64)

---

## Compilation Tests

### Test 1: Library Creation ✅

```bash
cd ~/vortex/build32/verification/sim/questa
make lib
```

**Expected Output:**
```
Creating QuestaSim library: vortex_lib
vlib ...
vmap ...
Library created successfully
```

**Check:**
- [ ] No errors
- [ ] `work/vortex_lib/` directory created
- [ ] `modelsim.ini` file created

---

### Test 2: DPI Compilation ✅

```bash
make compile_dpi
```

**Expected Output:**
```
Compiling DPI sources...
-- Compiling package util_dpi_vh_unit
-- Compiling package float_dpi_vh_unit
End time: ... Errors: 0, Warnings: 0
DPI compilation complete
```

**Check:**
- [ ] 0 errors
- [ ] 2 packages compiled
- [ ] `work/dpi_types.h` generated

---

### Test 3: RTL File List Generation ✅

```bash
make flist
```

**Expected Output:**
```
Generating RTL file list...
Generated .../rtl_files.f with 161 files
```

**Check:**
- [ ] File `work/rtl_files.f` created
- [ ] Contains ~161 files
- [ ] Files have correct paths

```bash
cat work/rtl_files.f | wc -l
# Should show: 161
```

- [ ] File count is correct

---

### Test 4: RTL Compilation ✅

```bash
make compile_rtl
```

**Expected Output:**
```
Compiling RTL files (XLEN=32, NUM_CORES=2)...
-- Compiling package VX_gpu_pkg
-- Compiling package VX_trace_pkg
-- Compiling package VX_fpu_pkg
... (many modules) ...
End time: ... Errors: 0, Warnings: 0
RTL compilation complete
```

**Check:**
- [ ] 0 errors (some warnings OK)
- [ ] All 161 files compiled
- [ ] No TCU errors
- [ ] Compilation completes in < 5 minutes

---

### Test 5: Testbench Compilation ✅

```bash
make compile_tb
```

**Expected Output:**
```
Compiling testbench...
Testbench compilation complete
```

**Check:**
- [ ] No errors
- [ ] tb_top module compiled

---

### Test 6: Full Compilation ✅

```bash
make clean
make compile
```

**Expected Final Output:**
```
====================================
Compilation successful!
XLEN: 32
NUM_CORES: 2
====================================
```

**Check:**
- [ ] Clean works (removes work directory)
- [ ] Full compile succeeds
- [ ] Success message displayed
- [ ] Total time < 5 minutes

---

## Simulation Tests

### Test 7: Command-Line Simulation ✅

```bash
make sim
```

**Expected Output:**
```
Running simulation...
# ========================================
#   Vortex GPGPU Basic Testbench
# ========================================
# [0] Reset released
# [1000] Test completed successfully!
# ========================================
#   TEST PASSED
# ========================================
```

**Check:**
- [ ] Simulation starts
- [ ] "TEST PASSED" message appears
- [ ] No errors
- [ ] Simulation finishes (doesn't hang)

---

### Test 8: GUI Mode ✅

```bash
make sim GUI=1
```

**Check:**
- [ ] QuestaSim GUI window opens
- [ ] Can see design hierarchy
- [ ] Can add signals to wave window
- [ ] Simulation runs when clicking "Run"

---

### Test 9: Waveform Generation ✅

```bash
make sim WAVES=1
ls -la *.vcd *.wlf
```

**Check:**
- [ ] Simulation runs
- [ ] VCD or WLF file created
- [ ] File size > 0 bytes
- [ ] Can open waveform in viewer

---

## Optional Tests

### Test 10: Different Core Counts

```bash
make clean
make compile NUM_CORES=1
make sim

make clean
make compile NUM_CORES=4
make sim
```

**Check:**
- [ ] NUM_CORES=1 compiles and runs
- [ ] NUM_CORES=4 compiles and runs

---

### Test 11: Test Suite (Optional)

**First, create test_examples.sv:**

Copy content from test_examples.sv artifact to:
`~/vortex/build32/verification/sim/questa/tb/test_examples.sv`

```bash
cd ~/vortex/build32/verification/sim/questa

# Compile test suite
vlog -sv -work vortex_lib tb/test_examples.sv

# Run test suite
vsim -c -lib vortex_lib tb_test_suite -do "run -all; quit -f"
```

**Expected:** All 7 tests pass

**Check:**
- [ ] Test 1: Clock and Reset - PASS
- [ ] Test 2: DPI Interface - PASS
- [ ] Test 3: Package Imports - PASS
- [ ] Test 4: Waveform Dump - PASS
- [ ] Test 5: Memory Model - PASS
- [ ] Test 6: Simulation Control - PASS
- [ ] Test 7: Assertions - PASS

---

## Verification Summary

### Installation Complete ✅

After all tests pass, you should have:

**Compilation:**
- [ ] ✅ 161 RTL files compile without errors
- [ ] ✅ DPI packages compile
- [ ] ✅ Testbench compiles
- [ ] ✅ Total compilation time < 5 minutes

**Simulation:**
- [ ] ✅ Command-line simulation works
- [ ] ✅ GUI mode works
- [ ] ✅ Waveforms can be generated
- [ ] ✅ Test PASS message appears

**Integration:**
- [ ] ✅ Makefile automation works
- [ ] ✅ File list generation works
- [ ] ✅ Multiple configurations supported
- [ ] ✅ QuestaSim and Vortex properly integrated

---

## Common Issues Resolution

### If Any Test Fails:

**Compilation fails:**
1. Check `make info` output
2. Verify paths are correct
3. Check QuestaSim version
4. Review `transcript` file

**Simulation hangs:**
1. Check timeout value in testbench
2. Verify clock generation
3. Try GUI mode to debug

**Library errors:**
1. Run `make clean`
2. Run `make lib`
3. Try again

**File not found:**
1. Check symlinks: `ls -la ~/vortex/build32/verification`
2. Verify paths in Makefile
3. Run `make info`

---

## Success Criteria

**Minimum for "Working":**
- [ ] ✅ `make compile` succeeds with 0 errors
- [ ] ✅ `make sim` runs and shows "TEST PASSED"
- [ ] ✅ No critical errors in transcript

**Recommended for "Production Ready":**
- [ ] ✅ All compilation tests pass
- [ ] ✅ All simulation tests pass
- [ ] ✅ GUI mode works
- [ ] ✅ Waveforms can be generated
- [ ] ✅ Optional test suite passes

**Ready for Next Phase (UVM):**
- [ ] ✅ All above tests pass
- [ ] ✅ UVM library located
- [ ] ✅ DPI-C infrastructure ready
- [ ] ✅ Documentation reviewed

---

## Files to Share

When sharing this integration with others, provide:

1. **Documentation:**
   - [ ] QUESTASIM_INTEGRATION_GUIDE.md
   - [ ] QUICK_REFERENCE.md
   - [ ] This INSTALLATION_CHECKLIST.md

2. **Scripts:**
   - [ ] generate_flist.py
   - [ ] Makefile

3. **Testbenches:**
   - [ ] tb_top.sv
   - [ ] test_examples.sv (optional)

4. **Instructions:**
   - [ ] Copy commands for each file
   - [ ] Order of installation
   - [ ] Verification steps

---

## Next Steps After Installation

Once all tests pass:

1. **Study Vortex architecture:**
   - Review `~/vortex/hw/rtl/Vortex.sv` interface
   - Understand port connections
   - Plan testbench modifications

2. **Plan DPI-C integration:**
   - Study SimX interface
   - Design DPI-C bridge
   - Create connection plan

3. **Design UVM environment:**
   - Define agents needed
   - Plan scoreboard architecture
   - Design test library

4. **Start development:**
   - Begin with simple directed tests
   - Add Vortex DUT instantiation
   - Build incrementally

---

## Support & Questions

If you encounter issues not covered here:

1. Check `transcript` file for errors
2. Review QuestaSim documentation
3. Verify QuestaSim environment setup
4. Check Vortex documentation

**Congratulations on completing the integration! 🎉**
