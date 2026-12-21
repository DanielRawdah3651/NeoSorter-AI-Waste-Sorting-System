<h1 align="center">NeoSorter: AI-Powered Autonomous Waste & Recycling Sorting System</h1>

<p align="center">
  <b>Co-Founder & Head of Electrical & Computer Engineering</b> · Manhattan University<br />
  <b>Status: Patent Pending</b> · Total Innovation Grants & Awards: <b>$4,500</b>
</p>

<p align="center">
  <img width="620" alt="NeoSorter team members holding competition award checks" src="NeoSorter_Portfolio_Assets/images/fig1_neosorter_prototype_cad.png" /><br />
  <sub><b>Fig. 1.</b> NeoSorter team winning <b>$2,000 Third Place</b> and <b>$1,000 Fan Favorite</b> at the 5th Annual Battle of the Bronx (Fordham University & Manhattan University), contributing to <b>$4,500</b> total in non-dilutive innovation grants.</sub>
</p>

---

## Overview
**NeoSorter Engineering** is a patent-pending cleantech startup founded at Manhattan University. We design and manufacture autonomous, point-of-disposal waste sorting systems that eliminate human sorting errors, prevent recycling stream contamination, and optimize municipal waste processing using onboard computer vision and embedded mechanical actuation.

According to EPA and municipal data, over 25% of recyclable material is sent to landfills due to point-of-disposal cross-contamination, while manual recycling sorting centers face severe occupational hazards and high operational costs. NeoSorter solves this problem at the receptacle level: when waste is dropped into the intake chute, an onboard vision sensor classifies the material (paper, plastic, landfill) within fractions of a second and directs an automated multi-position diverter to deposit the item into its appropriate bin.

## Accomplishments & Innovation Awards
- **$4,500 in Innovation Awards:** Awarded top honors across collegiate entrepreneurship and engineering competitions, including the **5th Annual Battle of the Bronx** ($2,000 Third Place & $1,000 Fan Favorite) and Manhattan University innovation challenges.
- **Intellectual Property:** Patent application filed and currently patent-pending for the mechanical diversion architecture, optical classification integration, and point-of-disposal intake mechanism.
- **Functional Proof of Concept:** Built and validated working hardware prototypes demonstrating real-time distinction between paper products and plastic containers with zero manual intervention.

<table align="center">
  <tr>
    <td align="center">
      <img width="380" alt="Dimensioned engineering drawing of the Sustain-A-Bin Mk3 receptacle" src="NeoSorter_Portfolio_Assets/images/fig7_innovation_award.png" /><br />
      <sub><b>Fig. 3.</b> Engineering drawing for the Sustain-A-Bin Mk3 receptacle, including orthographic views and principal dimensions.</sub>
    </td>
  </tr>
</table>

| Dimension | Specification |
|---|---|
| Classification Speed | Real-time optical inference (< 500 ms) |
| Target Sorting Streams | Landfill, Paper & Cardboard, Plastic Recyclables |
| Microcontroller Architecture | Distributed processing (HuskyLens / Raspberry Pi 4 + Arduino Uno) |
| Actuation Mechanism | Precision PWM-driven high-torque servos with custom 3D-printed diverter flippers |
| Enclosure Integration | Modular drop-in intake unit compatible with standard commercial dual/triple receptacles |

## Contents
- [Team & Multidisciplinary Leadership](#team--multidisciplinary-leadership)
- [Proof of Concept Hardware](#proof-of-concept-hardware)
- [System Architecture & Embedded Control](#system-architecture--embedded-control)
- [Next-Generation Prototype CAD](#next-generation-prototype-cad)
- [Future Roadmap](#future-roadmap)
- [Intellectual Property Notice](#intellectual-property-notice)

## Team & Multidisciplinary Leadership
NeoSorter was co-founded by engineering and business students at Manhattan University. As **Co-Founder & Head of Electrical & Computer Engineering**, Daniel Rawdah led the technical division and organized the startup into three functional pillars:

<p align="center">
  <img width="700" alt="Collage documenting support from local community members and businesses" src="NeoSorter_Portfolio_Assets/images/fig5_sorting_mechanism_detail.png" /><br />
  <sub><b>Fig. 2.</b> Community outreach collage documenting conversations and support from local businesses and community members.</sub>
</p>

<p align="center">
  <img width="760" alt="NeoSorter team organizational chart" src="NeoSorter_Portfolio_Assets/images/fig4_team_and_hardware.png" /><br />
  <sub><b>Fig. 3.</b> Team organization chart showing the Electrical and Computer Engineering, Mechanical Engineering, and Business and Finance groups.</sub>
</p>

<p align="center">
  <img width="760" alt="NeoSorter team organizational chart" src="NeoSorter_Portfolio_Assets/images/fig4_team_and_hardware.png" /><br />
  <sub><b>Fig. 3.</b> Team organization chart showing the Electrical and Computer Engineering, Mechanical Engineering, and Business and Finance groups.</sub>
</p>

<p align="center">
  <img width="640" alt="Collage documenting support from local community members and businesses" src="NeoSorter_Portfolio_Assets/images/fig5_sorting_mechanism_detail.png" /><br />
  <sub><b>Fig. 4.</b> Community outreach collage documenting conversations and support from local businesses and community members.</sub>
</p>

- **Electrical & Computer Engineering:** Led by Daniel Rawdah; responsible for sensor selection, embedded Arduino/Raspberry Pi programming, vision model training, power management, and PCB schematic design.
- **Mechanical Engineering:** Responsible for full-scale chassis design, finite element stress testing on diverter hinges, 3D printing rapid prototyping, and bin volume optimization.
- **Business & Operations:** Responsible for financial modeling, competition pitches, customer discovery interviews with university facilities managers, and grant proposals.

## Proof of Concept Hardware
To validate the autonomous point-of-disposal sorting concept, two functional benchtop prototypes were built and demonstrated using an Arduino Uno, HuskyLens AI camera, high-torque servos, and custom 3D-printed parts:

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
NeoSorter employs a decoupled "brain and muscle" hardware topology to ensure reliable real-time sensor processing without delaying mechanical actuation:

- **Intelligent Vision ("The Brain"):** Prototype v1 utilizes a **HuskyLens AI camera** trained on material surface textures and shapes. v2 incorporates an onboard **Raspberry Pi 4** running a lightweight, custom-quantized **YOLO** model for broader multi-class classification and robustness against crumpled or soiled containers.
- **Embedded Motor Control ("The Muscle"):** An **Arduino Uno** handles closed-loop PWM servo actuation, intake limit switches, and LCD user feedback displays, communicating with the vision computer over a lightweight serial protocol.

## Next-Generation Prototype CAD
Following successful benchtop testing, the team engineered a modular standalone receptacle enclosure:

<p align="center">
  <img width="260" alt="3D CAD rendering of the NeoSorter dual-stream receptacle enclosure" src="NeoSorter_Portfolio_Assets/images/fig6_circuitry_breadboard.png" /><br />
  <sub><b>Fig. 7.</b> 3D CAD rendering of the proposed NeoSorter receptacle enclosure, showing the upper intake housing and two collection compartments.</sub>
</p>

## Future Roadmap
- **Custom KiCAD PCB:** Consolidating breadboard prototyping into an integrated, surface-mount control board with onboard buck regulators and motor drivers.
- **Multi-Sensor Fusion:** Adding inductive metal detection and weight cells to prevent optical misclassifications of composite packaging (e.g., foil-lined coffee cups).
- **Campus Pilot Deployment:** Installing full-scale NeoSorter intake prototypes in high-traffic student dining centers at Manhattan University for campus-wide sorting in Spring 2027.

## Intellectual Property Notice
*Notice: The mechanical design, deflection flipper architecture, optical classification pipeline, and integrated intake geometry described herein are the proprietary intellectual property of NeoSorter Engineering and are subject to pending patent protection. This repository serves as a public portfolio demonstration of engineering leadership and prototyping milestones.*
