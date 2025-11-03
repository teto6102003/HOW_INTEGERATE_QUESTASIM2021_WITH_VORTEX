# QuestaSim Integration - Quick Reference

## File Checklist

### Required Files (Copy These)

```
Location: ~/vortex/verification/sim/questa/scripts/
📄 generate_flist.py           ← Python script to find RTL files

Location: ~/vortex/build32/verification/sim/questa/
📄 Makefile                     ← Build automation
📄 tb/tb_top.sv                 ← Basic testbench
📄 tb/test_examples.sv          ← Test suite (optional)
```

### Auto-Generated Files (Don't Copy)

```
📁 work/                        ← QuestaSim library
📄 work/rtl_files.f            ← RTL file list
📄 modelsim.ini                 ← QuestaSim config
📄 transcript                   ← Simulation log
```

---

## Common Commands

### Compilation

```bash
# Navigate to QuestaSim directory
cd ~/vortex/build32/verification/sim/questa

# Check configuration
make info

# Clean everything
make clean

# Compile all (DPI + RTL + TB)
make compile

# Compile with custom cores
make compile NUM_CORES=4

# See all options
make help
```

### Simulation

```bash
# Run in command-line mode
make sim

# Run in GUI mode
make sim GUI=1

# Run with waveforms
make sim WAVES=1

# Run GUI with waveforms
make sim GUI=1 WAVES=1

# Run specific test
vsim -lib vortex_lib tb_test_suite
```

### Debugging

```bash
# View compilation log
cat transcript

# Check RTL file list
cat work/rtl_files.f | wc -l   # Should show 161 files

# Verify library
vdir work/vortex_lib

# Check what's compiled
vlog -work vortex_lib -l
```

---

## Quick Tests

### Test 1: Verify Setup

```bash
cd ~/vortex/build32/verification/sim/questa
make info
```

**Expected Output:**
```
Configuration:
  VORTEX_ROOT : /home/user/vortex
  RTL_DIR     : /home/user/vortex/hw/rtl
  DPI_DIR     : /home/user/vortex/hw/dpi
  XLEN        : 32
  NUM_CORES   : 2
  LIB         : vortex_lib
```

### Test 2: Compile Check

```bash
make clean
make compile
```

**Expected Output:**
```
Creating QuestaSim library: vortex_lib
Library created successfully
Compiling DPI sources...
DPI compilation complete
Generating RTL file list...
Generated .../rtl_files.f with 161 files
Compiling RTL files (XLEN=32, NUM_CORES=2)...
RTL compilation complete
Compiling testbench...
Testbench compilation complete

====================================
Compilation successful!
XLEN: 32
NUM_CORES: 2
====================================
```

### Test 3: Run Simulation

```bash
make sim
```

**Expected Output:**
```
Running simulation...
# ========================================
#   Vortex GPGPU Basic Testbench
#   QuestaSim Integration Test
# ========================================
# [0] Reset released
# [0] Starting test sequence
# [1000] Test completed successfully!
# ========================================
#   TEST PASSED
# ========================================
```

### Test 4: GUI Test

```bash
make sim GUI=1
```

**Expected:** QuestaSim GUI window opens

### Test 5: Run Test Suite

```bash
# First, copy test_examples.sv to tb/
cp test_examples.sv tb/

# Compile with test suite
vlog -sv -work vortex_lib tb/test_examples.sv

# Run test suite
vsim -c -lib vortex_lib tb_test_suite -do "run -all; quit -f"
```

**Expected:** All 7 tests pass

---

## Troubleshooting Quick Fixes

### "Library not found"
```bash
make clean
make lib
```

### "Cannot find RTL files"
```bash
# Check paths
make info

# Regenerate file list
rm work/rtl_files.f
make flist
```

### "TCU errors"
Already fixed in provided Makefile (TCU disabled)

### "Simulation hangs"
```bash
# Check timeout in tb_top.sv
# Default is 10000 cycles
```

### "No waveforms generated"
```bash
# Make sure to use WAVES=1
make sim WAVES=1

# Check for .vcd or .wlf files
ls -la *.vcd *.wlf
```

---

## Build Matrix

### Supported Configurations

| XLEN | Cores | Status | Command |
|------|-------|--------|---------|
| 32   | 1     | ✅     | `make compile NUM_CORES=1` |
| 32   | 2     | ✅     | `make compile NUM_CORES=2` (default) |
| 32   | 4     | ✅     | `make compile NUM_CORES=4` |
| 64   | 1     | ✅     | In build64/ |
| 64   | 2     | ✅     | In build64/ (default) |

### Not Yet Supported

| Feature | Status | Notes |
|---------|--------|-------|
| TCU Extension | ⚠️ Disabled | Needs special config |
| AFU (FPGA) | ⚠️ Disabled | FPGA-specific |
| Full Vortex DUT | 🚧 WIP | Need port connections |
| SimX Integration | 🚧 Future | DPI-C bridge needed |

---

## Performance Tips

### Faster Compilation

```bash
# Use multiple CPU cores (if available)
# Edit Makefile, add to VLOG_FLAGS:
# -parallel=4
```

### Faster Simulation

```bash
# Use optimized compile (no debug)
# Edit Makefile, remove -g flag
```

### Reduce Waveform Size

```bash
# Log only specific signals
vsim -do "log /tb_top/clk /tb_top/reset; run -all; quit"
```

---

## File Locations Reference

```
~/vortex/
├── hw/
│   ├── rtl/              ← 161 RTL source files
│   └── dpi/              ← DPI interface files
├── verification/
│   └── sim/questa/
│       └── scripts/
│           └── generate_flist.py
└── build32/
    └── verification/
        └── sim/questa/
            ├── Makefile
            ├── tb/
            │   ├── tb_top.sv
            │   └── test_examples.sv
            └── work/     ← Generated
```

---

## Next Steps

1. ✅ **Current:** Basic integration working
2. 🎯 **Next:** Connect Vortex DUT ports in testbench
3. 🎯 **Then:** Create DPI-C bridge to SimX
4. 🎯 **Future:** Build UVM environment

---

## Key Numbers to Remember

- **161 files**: Total RTL files compiled
- **2**: Default number of cores
- **32/64**: Supported XLEN values
- **10ns**: Default clock period (100 MHz)
- **10000**: Default timeout cycles

---

## Help & Support

**For compilation issues:**
```bash
make clean
make info
make compile 2>&1 | tee compile.log
# Share compile.log
```

**For simulation issues:**
```bash
make sim 2>&1 | tee sim.log
# Check transcript file
cat transcript
```

**Check versions:**
```bash
vsim -version
python3 --version
make info
```
