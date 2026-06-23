# Industrial Controls & Robotics Portfolio

**Span**: 15 years of production work at the seam between mechanical systems and software  
**Domains**: Robotics, PLC programming, plant-wide network architecture, SCADA integration, OEM control systems  
**Constraint**: Every system had to work first time on the plant floor. Software failures meant line downtime, equipment damage, or injuries.

---

## The operating environment

Industrial equipment doesn't ship with good documentation. You inherit systems designed in the 80s, modified in the 90s, retrofitted in the 2000s, and you have to integrate new machinery into the existing mess without breaking production.

The six projects below span that problem space.

---

## Project 1: Pick-and-pack robotics (ice cream facility)

**What it did**: Robotic arm that picked individual ice cream cartons off a high-speed packaging line and placed them into shipping cases.

**The challenge**: The packaging line runs at a fixed rate. If the robot misses a carton, the line backs up and you lose time (and money — ice cream starts melting). The robot had to:
- Track incoming cartons (they arrive at irregular intervals)
- Orient each carton (labels have to face outward)
- Navigate to the correct position in the case
- Avoid collisions with the upstream packaging machine
- Maintain target throughput (match line speed or trigger backup alarms)

**The solution**: A finite-state machine for the carton pipeline. Every carton is tracked from arrival to bin-placement. If a carton is misaligned or missing, the system logs it and routes around the problem (skips that slot, alerts the line operator). The arm never attempts placement without confirming the position, which sounds obvious but required tight tolerance on the vision system and the mechanical placement.

**What I learned**: Robotics at line-speed isn't about the robot. It's about the instrumentation. Most arm failures in production come from bad sensor data (a photo-eye covered in packaging dust, a conveyor timing sensor aging). The solution was redundant confirmation — optical + mechanical + timing all have to agree before placement happens.

---

## Project 2: Robotic glue and screw insertion (automotive lighting)

**What it did**: Multi-axis robot that applied structural adhesive and inserted screws into headlamp assemblies on a tier-1 automotive supplier line.

**The challenge**: Headlamps are high-precision optical assemblies. The adhesive has to cure for 30 seconds, but the line can't wait. The screw holes have to be aligned to ±0.5mm or the lens-to-housing fit doesn't work. The robot cycles 3000+ times per shift.

**The solution**: Pre-cured substrate with position-locked tooling. The robot places the lens with mechanical registration (it can't go wrong by more than 0.3mm), then applies adhesive around the perimeter, then inserts screws while the adhesive is still green (partially cured). The timing had to be cycle-locked to the curing window — too soon and adhesive isn't there, too late and it's already hard.

The trickiest part: screw insertion at speed. A typical "just drive the screw" approach stalls out. The solution was ramp-up speed (low torque initially, increasing as the screw engages), with stall detection to prevent cross-threading. If stall happens, the arm backs out, realigns, and tries again.

**What I learned**: Automotive suppliers care about one thing: yield rate. Every assembly that comes off the line has to be good. That's where the engineering effort goes — not the happy path, but the exception handling. The 3000+ cycles per shift means if you have a 0.1% failure rate, you're rejecting 3 assemblies per day. The design has to drive the failure rate toward zero.

---

## Project 3: Aluminum smelter crane retrofit

**What it did**: Overhead crane that handled carbon block sequencing. After smelting, carbon blocks are hot and fragile. The crane had to pick a row of blocks from the press, organize them in a cooling array in a specific sequence, then hours later, pick them back up and load them onto the conveyor feeding the saw.

**The problem inherited**: The existing PLC program was inconsistent. It missed blocks, required manual intervention, and ran at about 60% the speed it should. Debugging it was a nightmare — the program was 15,000 lines of ladder logic from 1998.

**The solution**: Full rewrite from scratch. Instead of one giant state machine, I broke it into composable pieces:

- **Block detection**: IR sensors confirm each block is present before the arm moves
- **Position state machine**: Track which blocks have been picked, where they're staged, what the cooling order is
- **Mechanical sequencing**: The arm can only hold 4 blocks at a time, but the sequence requires 8. It has to understand partial moves and continuation.
- **Fault recovery**: If the cooling array fills up, the arm knows to stop picking from the press and wait. If a block gets knocked off (happens), log it and skip that slot.

**What I learned**: The original program failed because it tried to be too clever. It modeled every possible edge case and got tangled in its own complexity. The rewrite succeeded because it modeled only the happy path clearly, then gave each exception its own simple handler. Clarity beats cleverness in production code.

The time savings were real: 100 blocks/hour instead of 60. That translated to 20 blocks/day that didn't need to be re-run, which at a smelter with high re-work costs, pays for the engineering in a month.

---

## Project 4: Glass bottle line kick-out controls

**What it did**: Formed glass bottles come off the forming machine at high speed and need to be spaced evenly onto a conveyor. If spacing is wrong (too close → bottles jam, too far apart → gaps), downstream packaging jams.

**The challenge**: The spacing has to be controlled by a mechanical arm (the "kick-out") that pushes bottles onto the conveyor. The timing depends on the forming machine's cycle rate (which varies), the conveyor speed (which should be constant but fluctuates), and the air gap needed between bottles (tight but positive).

**The solution**: Closed-loop control on the conveyor speed sensor. Every bottle that comes out of the forming machine triggers a sensor. That signal hits the PLC. The PLC calculates where the next bottle needs to go based on conveyor speed and the target spacing, and coordinates the kick-out arm to push it at exactly the right moment.

The trick is precision. A 50ms delay is death — the bottle either jams with the previous one or flies off the conveyor. The solution required:
- Tight interrupt handling (sensor → PLC decision → actuator in <30ms)
- Smooth ramp-up of the kick-out arm (no sudden accelerations that would bounce the bottle)
- Feedback from the conveyor to confirm spacing is good, with automatic re-trim if drift occurs

**What I learned**: Timing controls on high-speed mechanical systems are where software design meets mechanical reality. You can't ignore either side. A perfect algorithm that doesn't account for motor inertia or arm deceleration distance is useless.

---

## Project 5: Plant-wide network architecture (ice cream facility)

**What it did**: Connected an entire ice cream production facility — 4 lines, each with 10-15 machines, all feeding data up to a unified plant visibility system.

**The problem**: Each line was independent. Each machine had its own PLC. They didn't talk to each other. Management had no view of:
- Which line was running, which was down, and why
- How many cases per hour each line was producing
- Where bottlenecks were forming

Data existed but was siloed. Pulling a production report meant walking the floor with a clipboard and manually recording downtime from each line's display panel.

**The solution**: Network architecture using Network Address Translation (NAT) to maintain security boundaries while enabling data flow:

```
Line Network (PLC + machines) ←NAT→ Machine Network (local monitoring) ←NAT→ Plant Network (reporting)
```

Every line has a "line gateway" — a small computer that reads Modbus/OPC-UA from the PLCs and publishes the data to the machine network. The machine network collects from all four line gateways and publishes aggregates to the plant network. Each network is logically separate (a failure on one line can't cascade to others) but all data flows up the stack.

The data flow: discrete inputs (is machine X running?), production counters (how many cases this hour), and fault codes (what error is blocking the line). At the plant level, dashboards show:

- **Live production**: cases/hour per line, trend over the shift
- **Downtime tracking**: which line, what equipment, how long, what was the fault code
- **Efficiency**: which line is bottlenecking the plant, which is running ahead

**What I learned**: This is where controls work intersects with software architecture. The technology (Modbus, OPC-UA, NAT, VLANs) is standard. The insight is structural: don't try to build one unified system. Build a hierarchy where each layer has a clear responsibility and failures are contained.

Five years later, that architecture is still running. It's reliable because it's boring — predictable data flow, clear boundaries, no magic.

---

## Project 6: Glass factory control system

**What it did**: Controls for a glass bottle forming and curing line — timing and temperature sequencing for bottles as they move through the forming machine.

**The challenge**: Glass forming requires precise timing. A bottle has to spend exactly 2.3 seconds in the forming chamber, then move to cooling stage 1 (80°C) for 45 seconds, then stage 2 (40°C) for 60 seconds, then stage 3 (ambient) for another 30 seconds. Any variance and the bottle either cracks or isn't fully formed.

The old system was hard-coded timing. Every bottle assumed the same dwell time in each stage. But if the forming machine slowed down (thermal creep, mechanical wear), bottles stayed in stages longer and over-cooled. If it sped up, under-cooling. The system had to adapt.

**The solution**: Proportional feedback on chamber temperature. The PLC measures the actual temperature at each stage and adjusts the bottle's dwell time. If stage 1 is running 5°C cooler than target, extend dwell by 8%. If stage 2 is above target, reduce dwell.

The math: `dwell_time = base_time * (target_temp / actual_temp)^scaling_factor`

The scaling factor was tuned empirically (what ratio of temperature difference to time adjustment minimizes defects). It took two days of test runs to get it right, but once tuned, the system ran rock-steady.

**What I learned**: Adaptive control teaches you humility. The first instinct is "let's get the system perfectly calibrated so it never needs adjustment." Reality doesn't work that way. Mechanical systems drift. Tuning a system to be adaptive (respond to real measurements, not setpoints) is actually simpler and more robust than trying to engineer away the drift.

---

## What connects these projects

They all have the same structure:

1. **Understand the constraint** — what is the line trying to do, and what can't break?
2. **Find the critical measurement** — what one sensor reading tells you the system is working?
3. **Build the feedback loop** — measure, decide, actuate, repeat
4. **Handle the exception** — design for the 1% that goes wrong, not the 99% that works
5. **Deploy conservatively** — test on the actual line before going live, and have a rollback plan

---

## Why this matters

These projects span 15 years because solving them is hard. You can't test them in simulation. You have to get on the floor, install the system, debug with the operator on the phone at 2 AM when the line goes down.

That experience taught me:
- How to talk to people who understand mechanical reality (operators, maintenance) and translate into something engineers can build
- How systems that work in theory fail in practice (dust on sensors, temperature variance, mechanical tolerance stack-up)
- How to ship something incomplete but functional instead of waiting for perfect
- How to design for failure rather than trying to engineer failure away

That's the foundation of the FDE work. The domain changes (robotics → SaaS, PLC → web app), but the thinking stays the same.

---

## Files

- This README
- `ice-cream-plant-network-diagram.png` — the four-line layout and data flow
- `cooling-array-sequence-diagram.txt` — how the smelter crane sequences blocks
- `glass-kiln-feedback-formula.md` — the adaptive control equation and tuning notes

---

**Worked at**: Blackmon Industries, Hardluck Industries (consulting), others  
**Span**: 2009–2026  
**Status**: Still shipping — current work in field service and AI infrastructure uses these same patterns
