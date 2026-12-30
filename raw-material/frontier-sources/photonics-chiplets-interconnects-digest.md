# Primary Sources Digest: Silicon Photonics, Chiplets & AI Interconnects

This digest pins the four foundational pillars and eight verified published engineering references that anchor the course `Silicon Photonics, Chiplets & AI Interconnects from First Principles`.

## Four Foundational Pillars

1. **Energy Cost of Data Movement vs. Computation** — Establishing from first principles why moving bits across millimeters of on-chip wire and meters of rack copper consumes far more energy than performing arithmetic inside transistors, and why optical interconnects become energetically favorable at shorter and shorter distances.
2. **Reticle Limits, Yield Physics & Chiplet Packaging** — Explaining why monolithic silicon dies hit a physical lithography ceiling near 858 square millimeters, how defect density destroys yield on giant dies, and how 2.5D silicon interposers, bridges, and open die-to-die standards link smaller chiplets together.
3. **Copper Attenuation, Silicon Photonics & Co-Packaged Optics** — Quantifying why electrical signals above 200 gigabits per second per lane fade rapidly in copper traces, how silicon waveguides and modulators encode bits onto laser light, why co-packaged optical engines cut energy per bit, and how wavelength-division multiplexing packs dozens of colors onto a single glass fiber.
4. **Laser Thermals, Optical Circuit Switching & 2031 Roadmaps** — Addressing why laser diodes degrade inside hot AI racks and require external laser sources, how optical circuit switches rewire whole clusters in the light domain without electrical conversion, and how co-packaged optics, glass substrates, and optical memory fabrics converge through 2031.

## Eight Verified Published Engineering References

### 1. Mark Horowitz — Computing's Energy Problem (and what we can do about it), IEEE ISSCC 2014
- **Author / Venue:** Mark Horowitz (Stanford University), IEEE International Solid-State Circuits Conference (ISSCC), 2014
- **Core Contribution:** Landmark quantitative breakdown of transistor and wire energy costs in modern silicon, demonstrating that fetching data from off-chip memory or moving bits across long wires costs orders of magnitude more picojoules than performing an integer or floating-point multiply-add.

### 2. David A. B. Miller — Attojoule Optoelectronics for Low-Energy Information Processing and Communications, IEEE JLT 2017
- **Author / Venue:** David A. B. Miller (Stanford University), IEEE Journal of Lightwave Technology (JLT), Vol. 35, No. 3, 2017
- **Core Contribution:** Fundamental physical analysis of optical versus electrical interconnect energy, establishing why optical links bypass distance-dependent resistive and capacitive charging losses and mapping the device physics required to drive optical signaling energy down toward femtojoules and attojoules per bit.

### 3. Universal Chiplet Interconnect Express (UCIe) Specification
- **Organization:** UCIe Consortium
- **URL:** `https://www.uciexpress.org/`
- **Core Contribution:** Open industry standard defining the physical layer, die-to-die adapter, and protocol mapping for high-density, low-energy chiplet-to-chiplet links across standard organic packages and advanced silicon interposers and bridges.

### 4. Optical Internetworking Forum (OIF) — 3.2T Co-Packaged Optics (CPO) Framework
- **Organization:** Optical Internetworking Forum (OIF)
- **URL:** `https://www.oiforum.com/`
- **Core Contribution:** Industry implementation framework specifying 3.2-terabit-per-second co-packaged optical engine modules, external laser small form-factor pluggable (ELSFP) sources, electrical-to-optical interfaces, and thermal/mechanical envelopes for data center switches and AI fabrics.

### 5. TSMC — CoWoS & 3DFabric Advanced Chiplet Packaging Technical Overview
- **Organization:** Taiwan Semiconductor Manufacturing Company (TSMC)
- **Core Contribution:** Technical architecture for Chip-on-Wafer-on-Substrate (CoWoS-S, CoWoS-R, CoWoS-L) and 3DFabric packaging, showing how silicon interposers, local silicon interconnect bridges, and hybrid bonding connect multiple compute dies and high-bandwidth memory stacks inside one multi-reticle package.

### 6. NVIDIA — NVLink, NVSwitch & Spectrum-X Silicon Photonics Architecture
- **Organization:** NVIDIA Corporation
- **Core Contribution:** System-scale interconnect architecture spanning high-speed copper rack backplanes (NVLink and NVSwitch) and co-packaged silicon photonics Ethernet and InfiniBand switches (Spectrum-X Photonics), illustrating where short-reach copper ends and co-packaged optical engines take over across multi-rack AI factories.

### 7. Broadcom — Bailly 51.2-Tbps Co-Packaged Optical Switch Brief
- **Organization:** Broadcom Inc.
- **Core Contribution:** Production architecture brief for the Bailly 51.2-terabit-per-second co-packaged optical Ethernet switch, integrating eight 6.4-terabit-per-second silicon photonics optical engines directly onto the switch substrate with external laser modules to cut optical interconnect power compared to front-panel pluggables.

### 8. Ayar Labs — TeraPHY In-Package Optical I/O Architecture
- **Organization:** Ayar Labs
- **Core Contribution:** Chiplet-scale optical input/output architecture combining TeraPHY silicon photonics chiplets co-packaged beside compute processors with SuperNova multi-wavelength remote laser sources, demonstrating multi-terabit-per-second wavelength-division multiplexed optical links directly from the compute package.
