# CoreMark RP2040 Timing Mechanism Analysis

## Overview
This document provides a detailed analysis of the timing mechanism used in the CoreMark benchmark implementation for the Raspberry Pi RP2040 microcontroller.

## Low-Level Implementation Details

### 1. Hardware Timer Source

**Hardware Component**: RP2040 Timer Peripheral
- The RP2040 contains a 64-bit microsecond timer that is the source of all timing measurements
- This is a **hardware timer peripheral**, not a software counter or CPU cycle counter
- Located in the RP2040's peripheral address space
- Driven by the crystal oscillator reference clock (typically 12 MHz crystal, though can vary)

**Key Characteristics**:
- **Resolution**: 1 microsecond (1 µs)
- **Width**: 64-bit unsigned integer
- **Range**: Can count for ~584,542 years before overflow
- **Clock Source**: Crystal oscillator reference (not CPU clock)

### 2. Software Implementation

**Location**: `src/core_portme.c:56-64` and `src/core_portme.h`

#### Core Timer Function
```c
CORETIMETYPE barebones_clock()
{
    #ifndef NDEBUG
    return (CORETIMETYPE)to_us_since_boot(get_absolute_time());
    #else
    CORETIMETYPE t = to_us_since_boot(get_absolute_time());
    return t;
    #endif
}
```

**Function Call Hierarchy**:
1. `barebones_clock()` - Custom wrapper function
2. `get_absolute_time()` - Pico SDK function that reads the 64-bit timer
3. `to_us_since_boot()` - Converts absolute time to microseconds since boot

#### Type Definitions
```c
#define CORETIMETYPE uint64_t
typedef CORETIMETYPE CORE_TICKS;
```
- Uses 64-bit unsigned integer to prevent overflow
- Directly represents microseconds

#### Timer Configuration
```c
#define CLOCKS_PER_SEC 1000000.0      // 1 MHz = 1 microsecond resolution
#define TIMER_RES_DIVIDER 1            // No divider applied
#define EE_TICKS_PER_SEC (CLOCKS_PER_SEC / TIMER_RES_DIVIDER)
```

### 3. Timing Mechanism Flow

**Start Timing** (`src/core_portme.c:90-93`):
```c
void start_time(void)
{
    GETMYTIME(&start_time_val);  // Captures current timer value
}
```

**Stop Timing** (`src/core_portme.c:102-105`):
```c
void stop_time(void)
{
    GETMYTIME(&stop_time_val);   // Captures final timer value
}
```

**Calculate Elapsed Time** (`src/core_portme.c:115-120`):
```c
CORE_TICKS get_time(void)
{
    CORE_TICKS elapsed = (CORE_TICKS)(MYTIMEDIFF(stop_time_val, start_time_val));
    return elapsed;  // Returns elapsed microseconds
}
```

**Convert to Seconds** (`src/core_portme.c:128-132`):
```c
secs_ret time_in_secs(CORE_TICKS ticks)
{
    secs_ret retval = ((secs_ret)ticks) / (secs_ret)EE_TICKS_PER_SEC;
    return retval;  // Divides by 1,000,000 to get seconds
}
```

### 4. Hardware Dependencies

**CMakeLists.txt Configuration**:
```cmake
target_link_libraries(${PROJECT_NAME}
    pico_stdlib
    pico_multicore
    hardware_timer      # RP2040 hardware timer library
    hardware_clocks     # Clock configuration library
)
```

**Required Headers** (`src/core_portme.h:94-98`):
```c
#include <stdio.h>
#include "pico/stdlib.h"
#include "pico/time.h"      // Timer functions
#include "pico/types.h"
#include "pico/multicore.h"
```

## Timer Behavior During Debugging

### Does the Timer Halt During Debug?

**Answer: NO - The timer does NOT halt during debugging**

### Technical Explanation

1. **Hardware Independence**:
   - The RP2040's 64-bit timer is a **hardware peripheral**, not a CPU debug counter
   - It runs independently of CPU execution state
   - The timer is clocked by the crystal oscillator reference, not the CPU clock
   - Crystal oscillator continues running even when the CPU cores are halted

2. **Debug Halting Behavior**:
   - When a debugger (SWD, JTAG) halts the RP2040 CPU core(s), only the **processor execution** stops
   - Peripheral timers continue to increment
   - This is standard behavior for ARM Cortex-M0+ peripherals

3. **Implications for Debugging**:
   - **Breakpoint Impact**: If you set a breakpoint during benchmark execution, the timer will continue counting while the CPU is halted
   - **Time Measurements**: This means debug sessions will show **artificially long** execution times
   - **Single-Stepping**: Any single-step debugging will include the time spent halted, making timing measurements invalid
   - **Accurate Measurements**: For valid CoreMark scores, the benchmark must run **without** debugger interference

4. **Contrast with DWT Cycle Counter**:
   - Unlike the ARM DWT (Data Watchpoint and Trace) CYCCNT register which CAN be configured to halt during debug
   - The RP2040 timer peripheral has no debug-halt capability
   - RP2040's Cortex-M0+ does not include DWT anyway (DWT is only in M3/M4/M7)

### Verification in Code

The implementation in `core_portme.c` makes no provisions for debug-aware timing:
- No checks for debug state
- No compensation for halt time
- No use of debug-aware timer peripherals

This is **intentional** - CoreMark is meant to measure real execution time in production conditions, not debug time.

## Summary

### Timer Specifications
| Property | Value |
|----------|-------|
| **Hardware** | RP2040 64-bit Timer Peripheral |
| **Resolution** | 1 microsecond (1 µs) |
| **Width** | 64-bit unsigned |
| **Clock Source** | Crystal Oscillator Reference |
| **Halts on Debug** | ❌ **NO** - Continues running |
| **Overflow Time** | ~584,542 years |
| **Access Method** | Memory-mapped peripheral registers (via Pico SDK) |

### Key Insights
1. ✅ Hardware-based timing (not software or CPU cycles)
2. ✅ High precision (1 microsecond resolution)
3. ✅ No overflow concerns for benchmark duration
4. ❌ **Not debug-aware** - timer continues during CPU halt
5. ⚠️ Debugging will **invalidate** timing measurements

### Recommendations
- Run CoreMark benchmarks **without** debugger attached for valid results
- Use Release build configuration (not Debug)
- Avoid breakpoints during timed execution
- Timer is suitable for production timing but not for measuring instruction cycles

---

**Document Generated**: Analysis of CoreMark-RP2040 timing implementation
**Platform**: Raspberry Pi RP2040 (ARM Cortex-M0+)
**Pico SDK**: hardware_timer library
