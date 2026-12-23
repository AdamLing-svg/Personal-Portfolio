# About
Third-year Aerospace Engineering student at Toronto Metropolitan University (spacecraft stream), focused on mechanical subsystem design, avionics, and aircraft performance. This repo collects technical reports, design work, and code from coursework and design teams.
---

# Projects

### RC3 2026 — Performance Sizing & Airfoil Selection
*Toronto Metropolitan Aerospace Design (TMAD), Delivery Stream: Jan 2026–Sept 2026*

Built a MATLAB performance-sizing model to derive takeoff speed, an 8 m/s stall speed target, 
power requirements, and wing loading. Evaluated 3 candidate airfoils in XFLR5, improving lift coefficient, static margin, and exceeding elevator trim requirements for a design that proceeded to 
manufacturing. I primarily contributed to dry-fitting, assembling, and epoxy-fitting the fuse, nose, wing, 
and landing gear before applying MonoKote. A successful test flight validated performance before a landing 
incident ended eligibility. Below is the final CDR, MATLAB sizing model, design brief, and manufacturing content.  

- [Relevant CDR content and the MATLAB sizing model](./rc3-2026/)
- [Relevant manufacturing content](./rc3manu-2026/)

---

### TMU CanSat — Mission & Mechanical Design
*STEC Initiative Competition: Jan 2026–July 2026*

Developed the mission profile and mass budget, led mechanical system design (mounting, release 
interfaces, hull), and sized the recovery system. Sourced flight hardware (GPS, altimeter, IMU, RF 
module) and developed wiring schematics for manufacturing. Contributed to manufacturing by sourcing components and soldering/wiring avionics for integration with CanSat mounts and software. Below is the final PDR, avionics documentation, and design brief. 

- [Final PDR and schematic documentation](./tmu-cansat/)

---

### Composite Wing Manufacturing & Glider Development
*Nov 2026–Dec 2026*

Designed, manufactured and flight-tested a lightweight hand-launched glider as part of a five-person engineering team. My contributions focused on composite wing manufacturing, design iteration, weight reduction and hands-on fabrication.

Key contributions and results:
- Manufactured a 29.5-inch NACA M22 carbon fibre and fibreglass composite wing using mould-based wet hand layup.
- Reduced wing mass by 24.5%, from 74.2 g to 56.0 g, through post-cure trimming and sanding.
- Evaluated three airframe concepts based on manufacturability, material availability, structural integrity and weight.
- Contributed to a final glider mass of 128 g, finishing 26.9% below the 175 g design limit.
Technical skills: Composite manufacturing, wet hand layup, epoxy processing, design for manufacturing, physical prototyping, surface finishing, assembly and manufacturing troubleshooting.
- [Final Report](./tmu-composite/)

---

### Cansat Electrical Sensor Board
*Aug 2026–Sept 2026*

Implements the CanSat electrical onboarding design task: a compact 3.3 V IMU + magnetometer breakout board for real-time deployable-boom orientation sensing. Includes component selection and engineering trade-offs, SPI interface design, KiCad schematic and 4-layer PCB layout, M2 mounting, power/ground strategy, sensor placement considerations, design verification, schematic PDF, Gerber/drill manufacturing files, and supporting design documentation. The design targets ≥400 Hz IMU sampling, ≥100 Hz magnetometer sampling, reliable communication over up to 20 cm, and approximately 20 g launch acceleration.

- [GBR and drill files](./tmu-cansat-gbr-drill/)
- [IMU imported footprint files](./tmu-cansat-IMU/)
- [MAG imported footprint files](./tmu-cansat-MAG/)
- [KiCAD project files and design document](./tmu-cansat-KiCAD-Design/)

---

### Flight Simulator Physics Engine
*Mar 2026–Apr 2026*

Built force and moment modules in Simulink for a six-degree-of-freedom flight simulator that modelled 
aerodynamic forces, thrust, gravity, inertia, and rotational dynamics. Modules were integrated with 
FlightGear visualization and joystick input. Results and process were documented. Below are the completed 
final report, Simulink modules, and project brief. To operate the modules, download all files and run 
RunAircraftModel_AdamForceMomentVersion.m and then run the Simulink (slx) file. 

- [Technical report and project brief](./flight-sim-physics-engine/)
- [Force and moment Simulink modules](./flight-sim-physics-code/)

---

### Battlebot Gearbox Redesign
*Jan 2026–Mar 2026*

Redesigned a spur-gear battle-bot gearbox for cost, alignment, and efficiency while preserving 
compatibility with a competitor unit's ratio, output interface, and mounting geometry. Completed and 
documented research, problem analysis, trade-offs, and the preliminary design. I then evaluated the final two 
preliminary design options to yield a final product decision. 

- [Technical report and CAD parts](./gearbox-project/)

---

### Four-Bar Linkage Walking Mechanism
*Mar 2026 – Apr 2026*

Produced a walking robot that utilizes a linkage mechanism to translate rotational motor by a given 
drivetrain into a walking motion without wheels. Evaluated various designs using MATLAB analysis, manufactured
a physical robot that executed a successful walking motion through laser cutting and 3D printing, and documented 
the design in the form of a technical report. 

- [Technical report and MATLAB 3-bar linkage model](./walking-robot-linkage/)

---

### Stepladder Redesign for Aviation Applications
*Jan 2025 – Apr 2025*

In a team setting, designed a step-ladder solution for aircraft cabins to improve accessibility to overhead compartments and reduce work hazards for flight attendants. Defined design requirements from FAA, OSHA, and ANSI regulations, led the conceptual design through two rejected iterations, and finalized a single-step scissor design with a mechanical locking mechanism.

- [Technical Report](./stepladder/)

---
