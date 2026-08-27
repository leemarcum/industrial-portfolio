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

**The challenge**: Headlamps are high-precision optical assemblies, and the real question wasn't how to program the robot — it was how much of the job the robot should do. The alternative was a split path: robot lays adhesive and sets the lens, then the assembly has to cool enough for a person to handle it, then an operator drives the fasteners by hand.

I was assigned the human-versus-robot efficiency study that decided it. The finding that settled the architecture was that the cooling wait and the manual fastener step only exist because a *person* has to pick the assembly up. Keep it in the fixture and the wait disappears with it.

**The solution**: The robot owns the whole sequence — adhesive application, lens placement, tool change, fastener insertion — on a Yaskawa/Motoman platform. The assembly never leaves the fixture, so there is no cool-to-handle delay in the cycle at all.

The trickiest part was fastener insertion at speed. A "just drive the screw" approach stalls out. The solution was a torque ramp — low initially, increasing as the fastener engages — with stall detection to prevent cross-threading. On a stall the arm backs out, realigns, and retries.

**What I learned**: Automotive suppliers care about one thing: yield rate. Every assembly that comes off the line has to be good. That's where the engineering effort goes — not the happy path, but the exception handling. At production volume a fractional-percent failure rate is still scrap every single shift, so the design has to drive it toward zero rather than merely make the happy path fast.

The second thing: the study mattered more than the code. Nobody had asked whether the cooling wait was a property of the adhesive or a property of the handoff. It was the handoff.

---

## Project 3: Aluminum smelter crane retrofit

*Controls Systems Engineer, Blackmon Industrial Electrical Services*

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

## Project 6: Glass container plant — timing adjustment moved into software

*Controls Systems Engineer, Blackmon Industrial Electrical Services*

**What it did**: Container line running everything from one-gallon jugs down to quart mason jars. Spacing and timing drifted over a run, and correcting it was a hardware adjustment — someone physically re-trimming the machine.

**The problem**: A mechanical adjustment means stopping, adjusting, restarting, and checking. Drift is continuous and the correction was discrete and expensive, so operators tolerated bad spacing until it got bad enough to justify the stop. Downtime attributable to it ran roughly four to six hours a week.

**The solution**: Rewrote the HMI so the timing correction became a software setpoint, adjustable to a tenth of a second, from the panel, without stopping the line. Same physical machine, same sensors — the change was moving the correction from a wrench to a number an operator could type.

After the rewrite, downtime from that cause ran under an hour a week.

**What I learned**: The highest-leverage controls work is often not a better algorithm. It's noticing that a correction people already know how to make is gated behind a procedure expensive enough that they don't make it. Move the adjustment to where the operator already is and the problem mostly solves itself.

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

**Worked at**: Blackmon Industrial Electrical Services, a tier-1 automotive lighting supplier, and controls integrators across the Missouri Bootheel and northeast Arkansas. Later ran my own controls and automation firm, Hardluck Industries.  
**Span**: 2011–2026  
**Status**: Still shipping — current work in field service and AI infrastructure uses these same patterns
