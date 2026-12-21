<h1 align="center">NeoSorter: AI-Powered Autonomous Waste & Recycling Sorting System</h1>

<p align="center">
  <b>Co-Founder & Head of Electrical & Computer Engineering</b> · Manhattan University<br />
  <b>Status: Patent Pending</b> · Total Innovation Grants & Awards: <b>$4,500</b>
</p>

<p align="center">
  <img width="680" alt="NeoSorter Team Winning Innovation Challenge with Competition Award Checks" src="NeoSorter_Portfolio_Assets/images/fig5_sorting_mechanism_detail.png" /><br />
  <sub><b>Fig. 1.</b> NeoSorter co-founders awarded <b>$4,500</b> across collegiate innovation and pitch challenges at Manhattan University and Fordham University.</sub>
</p>

---

## Overview
**NeoSorter Engineering** is a patent-pending cleantech startup founded at Manhattan University. We design and manufacture autonomous, point-of-disposal waste sorting systems that eliminate human sorting errors, prevent recycling stream contamination, and optimize municipal waste processing using onboard computer vision and embedded mechanical actuation.

According to EPA and municipal data, over 25% of recyclable material is sent to landfills due to point-of-disposal cross-contamination, while manual recycling sorting centers face severe occupational hazards and high operational costs. NeoSorter solves this problem at the receptacle level: when waste is dropped into the intake chute, an onboard vision sensor classifies the material (paper, plastic, landfill) within fractions of a second and directs an automated multi-position diverter to deposit the item into its appropriate bin.

## Key Accomplishments
- **$4,500 in Innovation Awards:** Awarded top honors and non-dilutive seed funding across collegiate entrepreneurship and engineering competitions at **Manhattan University** and **Fordham University**.
- **Intellectual Property:** Patent application filed and currently patent-pending for the mechanical diversion architecture, optical classification integration, and point-of-disposal intake mechanism.
- **Functional Proof of Concept:** Built and validated working hardware prototypes demonstrating real-time distinction between paper products and plastic containers with zero manual intervention.

<p align="center">
  <img width="500" alt="Innovation Award and Branding" src="NeoSorter_Portfolio_Assets/images/fig7_innovation_award.png" /><br />
  <sub><b>Fig. 2.</b> Innovation challenge award certificate and project milestone (originally incubated as Sustain-A-Bin).</sub>
</p>

| Dimension | Specification |
|---|---|
| Classification Speed | Real-time optical inference (< 500 ms) |
| Target Sorting Streams | Landfill, Paper & Cardboard, Plastic Recyclables |
| Microcontroller Architecture | Distributed processing (HuskyLens / Raspberry Pi 4 + Arduino Uno) |
| Actuation Mechanism | Precision PWM-driven high-torque servos with custom 3D-printed diverter flippers |
| Enclosure Integration | Modular drop-in intake unit compatible with standard commercial dual/triple receptacles |

## Contents
- [Proof of Concept Hardware](#proof-of-concept-hardware)
- [System Architecture](#system-architecture)
- [Next-Generation Prototype Design](#next-generation-prototype-design)
- [Team & Multidisciplinary Leadership](#team--multidisciplinary-leadership)
- [Future Roadmap](#future-roadmap)
- [Intellectual Property Notice](#intellectual-property-notice)

## Proof of Concept Hardware
To validate the autonomous point-of-disposal sorting concept, two iterative functional benchtop prototypes were built and evaluated:

<table align="center">
  <tr>
    <td align="center">
      <img width="380" alt="Proof of Concept #1 - Real-Time Sorting" src="NeoSorter_Portfolio_Assets/images/fig3_proof_of_concept_2.jpg" /><br />
      <sub><b>Fig. 3 (Proof of Concept #1).</b> Real-time optical sorting test discriminating between paper products and plastic containers.</sub>
    </td>
    <td align="center">
      <img width="380" alt="Proof of Concept #2 - Benchtop Test Setup" src="NeoSorter_Portfolio_Assets/images/fig2_proof_of_concept_1.png" /><br />
      <sub><b>Fig. 4 (Proof of Concept #2).</b> Benchtop testing apparatus featuring Arduino Uno, breadboard wiring, servos, and HuskyLens sensor.</sub>
    </td>
  </tr>
</table>

## System Architecture
NeoSorter employs a decoupled "brain and muscle" hardware topology to ensure reliable real-time sensor processing without delaying mechanical actuation:

<p align="center">
  <img width="460" alt="Hardware Circuitry and Actuation" src="NeoSorter_Portfolio_Assets/images/fig1_neosorter_prototype_cad.png" /><br />
  <sub><b>Fig. 5.</b> Embedded control circuitry, breadboard jumper connections, and servo power distribution.</sub>
</p>

- **Intelligent Vision ("The Brain"):** Prototype v1 utilizes a **HuskyLens AI camera** trained on material surface textures and shapes. v2 incorporates an onboard **Raspberry Pi 4** running a lightweight, custom-quantized **YOLO** model for broader multi-class classification and robustness against crumpled or soiled containers.
- **Embedded Motor Control ("The Muscle"):** An **Arduino Uno** handles closed-loop PWM servo actuation, intake limit switches, and LCD user feedback displays, communicating with the vision computer over a lightweight serial protocol.

## Next-Generation Prototype Design
Following successful benchtop proof-of-concept sorting, the team engineered a modular standalone receptacle enclosure:

<p align="center">
  <img width="260" alt="Full NeoSorter Prototype Receptacle CAD" src="NeoSorter_Portfolio_Assets/images/fig6_circuitry_breadboard.png" /><br />
  <sub><b>Fig. 6.</b> 3D CAD design of the full NeoSorter bin prototype, featuring an optical intake hopper and dual-stream internal bins slated for campus deployment.</sub>
</p>

## Team & Multidisciplinary Leadership
NeoSorter was co-founded by engineering and business students at Manhattan University. As **Co-Founder & Head of Electrical & Computer Engineering**, Daniel Rawdah led the technical division and organized the cross-functional startup structure:

<p align="center">
  <img width="560" alt="Pitch Competition Presentation Slide" src="NeoSorter_Portfolio_Assets/images/fig4_team_and_hardware.png" /><br />
  <sub><b>Fig. 7.</b> Innovation challenge pitch presentation outlining the problem, target market, and autonomous sorting technology.</sub>
</p>

- **Electrical & Computer Engineering:** Led by Daniel Rawdah; responsible for sensor selection, embedded Arduino/Raspberry Pi programming, vision model training, power management, and PCB schematic design.
- **Mechanical Engineering:** Responsible for full-scale chassis design, finite element stress testing on diverter hinges, 3D printing rapid prototyping, and bin volume optimization.
- **Business & Operations:** Responsible for financial modeling, competition pitches, customer discovery interviews with university facilities managers, and grant proposals.

## Future Roadmap
- **Custom KiCAD PCB:** Consolidating breadboard prototyping into an integrated, surface-mount control board with onboard buck regulators and motor drivers.
- **Multi-Sensor Fusion:** Adding inductive metal detection and weight cells to prevent optical misclassifications of composite packaging (e.g., foil-lined coffee cups).
- **Campus Pilot Deployment:** Installing full-scale NeoSorter intake prototypes in high-traffic student dining centers at Manhattan University to collect real-world sorting metrics.

## Intellectual Property Notice
*Notice: The mechanical design, deflection flipper architecture, optical classification pipeline, and integrated intake geometry described herein are the proprietary intellectual property of NeoSorter Engineering and are subject to pending patent protection. This repository serves as a public portfolio demonstration of engineering leadership and prototyping milestones.*
