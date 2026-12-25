<h1 align="center">NeoSorter: AI-Powered Waste & Recycling Sorting System</h1>

<p align="center">
  <b>Co-Founder & Head of Electrical & Computer Engineering</b> · Manhattan University<br />
  <b>Status: Early-stage prototype</b> · Total Innovation Grants & Awards: <b>$4,500</b>
</p>

<p align="center">
  <img width="620" alt="NeoSorter team members holding competition award checks" src="NeoSorter_Portfolio_Assets/images/fig1_neosorter_prototype_cad.png" /><br />
  <sub><b>Fig. 1.</b> NeoSorter team winning <b>$2,000 Third Place</b> and <b>$1,000 Fan Favorite</b> at the 5th Annual Battle of the Bronx (Fordham University & Manhattan University), contributing to <b>$4,500</b> total in innovation grants.</sub>
</p>

---

## Overview
**NeoSorter Engineering** is a cleantech startup founded at Manhattan University. We are developing point-of-disposal waste sorting systems that aim to reduce recycling contamination by using onboard computer vision and embedded mechanical actuation.

The concept works at the receptacle level: when waste is dropped into the intake chute, a vision sensor classifies the material (paper, plastic, landfill) and an automated multi-position diverter directs the item to the appropriate bin. The system is a work in progress, and the performance figures below have not yet been benchmarked.

## Accomplishments & Innovation Awards
- **$4,500 in Innovation Awards:** Awarded across collegiate entrepreneurship and engineering competitions, including the **5th Annual Battle of the Bronx** ($2,000 Third Place & $1,000 Fan Favorite) and Manhattan University innovation challenges.
- **Benchtop Proof of Concept:** Built two benchtop prototypes that use a HuskyLens AI camera to distinguish paper products from plastic containers and drive servo-actuated diverters.

<table align="center">
  <tr>
    <td align="center">
      <img width="380" alt="Dimensioned engineering drawing of the Sustain-A-Bin Mk3 receptacle" src="NeoSorter_Portfolio_Assets/images/fig7_innovation_award.png" /><br />
      <sub><b>Fig. 2.</b> Engineering drawing for the Sustain-A-Bin Mk3 receptacle, including orthographic views and principal dimensions.</sub>
    </td>
  </tr>
</table>

| Dimension | Specification |
|---|---|
| Classification speed | Not yet benchmarked |
| Target sorting streams | Landfill, Paper & Cardboard, Plastic Recyclables |
| Controller architecture | Prototype v1: HuskyLens + Arduino Uno. Planned v2: Raspberry Pi 4 + Arduino Uno |
| Actuation mechanism | PWM-driven servos with 3D-printed diverter flippers |
| Enclosure integration | Designed as a modular drop-in intake unit for standard dual/triple receptacles |

## Contents
- [Team & Multidisciplinary Leadership](#team--multidisciplinary-leadership)
- [Proof of Concept Hardware](#proof-of-concept-hardware)
- [System Architecture & Embedded Control](#system-architecture--embedded-control)
- [Next-Generation Prototype CAD](#next-generation-prototype-cad)
- [Future Roadmap](#future-roadmap)
- [Notice](#notice)

## Team & Multidisciplinary Leadership
NeoSorter was co-founded by engineering and business students at Manhattan University. As **Co-Founder & Head of Electrical & Computer Engineering**, Daniel Rawdah led the technical division and organized the startup into three functional pillars:

<p align="center">
  <img width="700" alt="Collage documenting support from local community members and businesses" src="NeoSorter_Portfolio_Assets/images/fig5_sorting_mechanism_detail.png" /><br />
  <sub><b>Fig. 3.</b> Community outreach collage documenting conversations and support from local businesses and community members.</sub>
</p>

<p align="center">
  <img width="760" alt="NeoSorter team organizational chart" src="NeoSorter_Portfolio_Assets/images/fig4_team_and_hardware.png" /><br />
  <sub><b>Fig. 4.</b> Team organization chart showing the Electrical and Computer Engineering, Mechanical Engineering, and Business and Finance groups.</sub>
</p>

- **Electrical & Computer Engineering:** Led by Daniel Rawdah; responsible for sensor selection, embedded Arduino/Raspberry Pi programming, vision model training, power management, and PCB schematic design.
- **Mechanical Engineering:** Responsible for chassis design, diverter hinge design, 3D-printed rapid prototyping, and bin volume optimization.
- **Business & Operations:** Responsible for financial modeling, competition pitches, community and customer outreach, and grant proposals.

## Proof of Concept Hardware
To explore the point-of-disposal sorting concept, two benchtop prototypes were built and demonstrated using an Arduino Uno, a HuskyLens AI camera, servos, and custom 3D-printed parts:

<table align="center">
  <tr>
    <td align="center">
      <img width="420" alt="Red-framed NeoSorter benchtop prototype" src="NeoSorter_Portfolio_Assets/images/fig3_proof_of_concept_2.jpg" /><br />
      <sub><b>Fig. 5 (Proof of Concept #1).</b> Photograph of the red-framed benchtop prototype, showing its intake area and illuminated internal test area.</sub>
    </td>
    <td align="center">
      <img width="340" alt="NeoSorter benchtop prototype displayed beside its design and components poster" src="NeoSorter_Portfolio_Assets/images/fig2_proof_of_concept_1.png" /><br />
      <sub><b>Fig. 6 (Proof of Concept #2).</b> Benchtop prototype displayed beside a project poster describing its design components and intended recycling benefits.</sub>
    </td>
  </tr>
</table>

## System Architecture & Embedded Control
NeoSorter uses a decoupled "brain and muscle" topology so sensor processing does not delay mechanical actuation:

- **Vision ("The Brain"):** Prototype v1 uses a **HuskyLens AI camera** trained on material surface textures and shapes. Version 2 is planned to use a **Raspberry Pi 4** running a lightweight YOLO model for broader multi-class classification; model optimization and benchmarking are still to be done.
- **Motor control ("The Muscle"):** An **Arduino Uno** drives the servos with PWM and communicates with the vision computer over a serial link.

## Next-Generation Prototype CAD
Following benchtop testing, the team designed a modular standalone receptacle enclosure:

<p align="center">
  <img width="260" alt="3D CAD rendering of the NeoSorter dual-stream receptacle enclosure" src="NeoSorter_Portfolio_Assets/images/fig6_circuitry_breadboard.png" /><br />
  <sub><b>Fig. 7.</b> 3D CAD rendering of the proposed NeoSorter receptacle enclosure, showing the upper intake housing and two collection compartments.</sub>
</p>

## Future Roadmap
- **Benchmark the system:** Measure classification accuracy and end-to-end latency on a labeled test set.
- **Raspberry Pi 4 + YOLO (v2):** Train, optimize, and evaluate a lightweight YOLO model for multi-class classification.
- **Custom KiCAD PCB:** Consolidate breadboard prototyping into an integrated control board with onboard regulators and motor drivers.
- **Multi-sensor fusion:** Add inductive metal detection and weight cells to reduce optical misclassifications of composite packaging (e.g., foil-lined coffee cups).
- **Campus pilot:** Plan full-scale intake prototypes in high-traffic dining areas at Manhattan University, targeted for Spring 2027.

## Notice
This repository is a public portfolio demonstration of engineering leadership and prototyping milestones for NeoSorter Engineering. The designs described here are the work of the NeoSorter team.
