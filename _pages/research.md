---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

------

## <span style="border-left:10px solid #003f87; padding-left:12px; font-size:1.3rem; font-weight:800;">Research Vision</span>

Electrification is reshaping how energy is generated, converted, and used, from all-electric ships and electric vehicles to inverter-dominated grids and the AI data centers now driving unprecedented load growth. In each of these systems, power electronic converters determine efficiency, power density, and, increasingly, reliability and resilience. Yet converters are still largely designed with conservative margins and operated with little awareness of their own thermal and health state.

My research vision is to build **thermally aware, reliable, and intelligent power electronic systems for resilient electrified energy infrastructure**: converters that sense their condition, anticipate degradation, and adapt their operation in real time, and that are designed through digital engineering rather than trial and error.

My work is built on four cross-cutting capabilities that I apply across application domains:

<div class="research-box">
<ol>
  <li><strong>Model predictive and multi-objective control</strong></li>
  <li><strong>Electro-thermal modeling, degradation forecasting, and reliability</strong></li>
  <li><strong>Digital engineering and virtual prototyping</strong>, supported by metaheuristic and AI/ML optimization</li>
  <li><strong>Real-time validation</strong> through hardware-in-the-loop (HiL) testing, including controller and power HiL (CHiL/PHiL), and hardware prototypes</li>
</ol>
</div>

My research is organized around three application thrusts.

## <span style="border-left:10px solid #003f87; padding-left:12px; font-size:1.3rem; font-weight:800;">Thrust 1: Power Electronics for Electrified Transportation</span>

Electrified ships, aircraft, and ground vehicles demand converters that deliver high power density under severe thermal and mission constraints.

### <span style="border-left:6px solid #1E90FF; padding-left:10px;">All-electric ships and PEBBs</span>

My Ph.D. research at Clemson's Real-Time COntrols and Optimization Laboratory (RT-COOL), under the supervision of Dr. Christopher Edrington, addressed this challenge for Modular Multilevel Converter (MMC)-based **Power Electronics Building Blocks (PEBBs)** in all-electric ships. I developed an improved nearest level control for PEBB-based MMCs, finite control set model predictive control for electro-thermal management, active thermal control with power-module health monitoring, and a real-time framework that couples electro-thermal management with data-driven degradation forecasting, building on two comprehensive reviews of converter thermal management.

I also led the design, prototyping, and validation of a propulsion test bed: a dual-PMSM dynamometer (10 kW and 12 kW) with a digital torque transducer, and a 10 kW SiC-MOSFET three-level NPC inverter with air and liquid cooling, validated through CHiL on dSPACE and OPAL-RT platforms.

### <span style="border-left:6px solid #1E90FF; padding-left:10px;">Vehicle electrification</span>

With RT-COOL colleagues, I worked on vehicle electrification, including:
- battery degradation of plug-in hybrid vehicles during vehicle-to-grid (V2G) operation;
- a real-time prognostic-based control framework for hybrid electric vehicles, which received the **2026 Typhoon HiL Best Paper Award**;
- degradation abatement and dual energy management for hybrid electric vehicles;
- active thermal management of NPC converters in electric vehicles;
- fault diagnosis and cyber-physical security of motor drives;
- co-simulation for motor-drive thermal management, hardware-integrated distributed laboratories, and EV charger topologies.

### <span style="border-left:6px solid #1E90FF; padding-left:10px;">System-level Navy power and energy systems</span>

At UW–Milwaukee's Center for Sustainable Electrical Energy Systems (SEES), working with Dr. Robert Cuzner, I extended this work from components to **system-level design of Navy integrated power and energy systems**, contributing to Office of Naval Research (ONR) programs on Power Distribution Control and Resilience (PDC&R), the Navy Integrated Power and Energy Corridor (NiPEC), and shipboard battery energy storage sizing (PETTIS). Current work includes system-level multi-objective optimization linking equipment technology and connection variables, and CHiL-based reduced-order ship-scale models. Recent results include fault-tolerant MMC operation for shipboard drives, graph-theory-based survivability of integrated power architectures, machine-learning fault detection for battery storage, and electro-thermal stress of MMCs under subsynchronous oscillation.

**Future directions:**
- **Mission-aware, self-protecting PEBBs and MMCs** that combine thermal-aware control, AI/ML-based health prognostics, and digital-twin visualization for predictive maintenance;
- **Electrified aviation**, through power–reliability–harmonics co-optimization of high-density hybrid multilevel inverters;
- **Reliability-aware traction drives and battery-aware energy management** for electric and autonomous ground vehicles;
- **Fault-tolerant and cyber-resilient** converter and drive operation for mission-critical platforms.

## <span style="border-left:10px solid #003f87; padding-left:12px; font-size:1.3rem; font-weight:800;">Thrust 2: Renewable Energy Systems, Microgrids, and Grid-Edge Power Electronics</span>

As inverter-based resources (IBRs) replace synchronous generation, grids must remain stable and resilient with low inertia, weak interconnections, and highly variable sources.

### <span style="border-left:6px solid #1E90FF; padding-left:10px;">Inverter-based interfaces for PV systems</span>

My research in this area began during my B.Sc. and M.Sc. studies with inverter-based interfaces for PV systems, including Trans-Z-source and quasi-Z-source inverter-fed dynamic voltage restorers (DVRs) for voltage sag compensation and power quality, a comprehensive review of DVR topologies and controls, fast maximum power point tracking (MPPT) methods under partial shading, and control methods for damping oscillations with large PV farms. I also co-authored two book chapters on virtual power plants and a book on modeling renewable energy systems in MATLAB/Simulink.

### <span style="border-left:6px solid #1E90FF; padding-left:10px;">Microgrids and inverter-dominated grids</span>

At Clemson's RT-COOL, I contributed to microgrid research spanning optimization-method benchmarking for hybrid AC–DC microgrids, heuristic evolutionary optimization of renewable-based microgrids, deep reinforcement learning for real-time DC microgrid energy management, real-time battery state-of-health prediction, intelligent energy management of maritime microgrids, and delay compensation for distributed real-time co-simulation of power systems.

More recently, I have studied subsynchronous oscillation in grid-forming MMC-HVDC links of offshore wind farms and digital twins that help inverter-based resources recover from faults in nanogrids. Current work includes power quality assessment of power systems with large penetration of IBRs, and a medium-voltage grid-edge controller to support distribution and transmission resiliency.

**Future directions:**
- **Grid-forming and grid-following control** for IBR-dominated, low-inertia, and weak grids, including fault ride-through and stability assessment;
- **Self-healing, cyber-secure microgrids** with AI-enabled energy management that accounts for storage and converter health;
- **Power quality and grid-edge devices**, including DVRs, D-STATCOMs, and medium-voltage grid-edge controllers;
- **Megawatt-scale validation** of IBR controls through PHiL testing.

## <span style="border-left:10px solid #003f87; padding-left:12px; font-size:1.3rem; font-weight:800;">Thrust 3: Power Electronics for AI Data Centers</span>

AI data centers are becoming some of the largest and fastest-growing loads on the grid, with rack power densities rising sharply and new medium-voltage and high-voltage DC distribution architectures emerging. These facilities need power delivery that is efficient, compact, reliable, and grid-friendly.

This emerging thrust builds directly on my digital-engineering work at UW–Milwaukee, including the **Virtual Prototyping Process (VPP)**, a metaheuristic methodology for power electronics sizing and arrangement. The VPP includes magnetic equivalent circuit (MEC) and thermal equivalent circuit (TEC) models for inductor and magnetics design, based on the multi-objective design approach in Prof. Scott Sudhoff's *Power Magnetic Devices*. I have also applied metaheuristic optimization to conducted electromagnetic interference (EMI) filters for advanced inverter topologies. I am now extending this work toward AI-driven, grid-aware data center power delivery, combining electro-thermal-physical modeling, AI-assisted control, and multi-objective optimization of converters and magnetics, and toward MMC-based solid-state transformers for AI data centers.

**Future directions:**
- **Solid-state transformers and medium-voltage-to-DC conversion** for next-generation data center power architectures;
- **Grid-interactive data centers** that provide flexibility and ride-through while limiting power quality and oscillation impacts on the grid;
- **Electro-thermal co-design and reliability** of high-density converters and magnetics under highly dynamic AI workloads.

## <span style="border-left:10px solid #003f87; padding-left:12px; font-size:1.3rem; font-weight:800;">Collaborations</span>

My research has been collaborative from the start. At Clemson, I worked with Drs. Christopher Edrington, Behnaz Papari, Gokhan Ozkan, and Zheyu Zhang at RT-COOL. At UW–Milwaukee, I work with Dr. Robert Cuzner and collaborate with academic partners including Virginia Tech, Arizona State University, Florida State University, the University of Texas at Arlington, and the University of South Carolina, and with industry partners including Eaton, G&W Electric, GE Aerospace, and Wolfspeed.

------

Together, these thrusts advance thermally aware, reliable, and intelligent power electronics for electrified transportation, renewable-rich grids and microgrids, and AI data centers, unified by predictive control, electro-thermal reliability, digital engineering, and real-time validation. See my [publications]({{ '/publications/' | relative_url }}) for details.
