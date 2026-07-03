<h1 align="center">Parameterized Multi-Port AXI4-Stream Switch Core</h1>

<p align="center">
  <b>RTL Design, Arbitration & Verification in SystemVerilog</b><br>
  <i>(Note: RTL implementation and testbenches are currently being pushed from local environment)</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SystemVerilog-005288?style=for-the-badge&logo=c&logoColor=white" alt="SystemVerilog"/>
  <img src="https://img.shields.io/badge/AXI4--Stream-FF6600?style=for-the-badge&logo=arm&logoColor=white" alt="AXI4-Stream"/>
  <img src="https://img.shields.io/badge/Vivado-D15112?style=for-the-badge&logo=xilinx&logoColor=white" alt="Vivado"/>
</p>

---

## 🎯 Architecture Overview

This project implements a parameterized (N x M) routing switch designed for Network-on-Chip (NoC) interconnects. It dynamically routes incoming packet streams from multiple input ports to targeted output ports based on header tags, strictly adhering to the AXI4-Stream protocol (TVALID, TREADY, TDATA, TLAST).

### Core Hardware Modules:
* **Round-Robin Arbiter FSM:** Resolves simultaneous output port requests fairly, utilizing combinational priority logic and state tracking to prevent starvation.
* **Synchronous Input FIFOs:** Manages downstream backpressure by accumulating data during arbitration conflicts and pulling TREADY low when full.
* **Header Parsing Logic:** Latches destination routing IDs from the first flit of a packet stream and holds the route until TLAST asserts.
* **Combinational Crossbar Matrix:** Dynamically maps physical data paths from winning inputs to targeted outputs based on arbiter grant signals.

## 🛠️ Verification Strategy (SystemVerilog)

The design is validated against a robust, transaction-level verification environment:
* **Constrained Random Stimulus:** Generates unpredictable packet sizes, random destination IDs, and interleaved delays to stress arbitration logic.
* **Queue-Based Scoreboard:** Utilizes SystemVerilog queues (`scoreboard_queue[M_OUTPUTS][$]`) to independently track packets entering inputs and verify them upon exit, ensuring zero data corruption or misrouting.
* **Concurrent Assertions (SVA):** Proves mutual exclusion (no single output granted to multiple inputs) and guarantees no starvation (bounded grant latency).
