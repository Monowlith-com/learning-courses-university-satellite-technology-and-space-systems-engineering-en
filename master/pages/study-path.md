---
document_id: "university_satellite_technology_and_space_systems_engineering_en:study-path"
series_id: "university_satellite_technology_and_space_systems_engineering_en:_index"
series_part: 50
document_version: "1.0.6"
created: "2026-11-25"
updated: "2026-11-25"
title: "Study path"
author: "Stephan Kühn"
document_type: "Supplementary material"
project_name: "Learning Courses"
course: "Satellite Technology and Space Systems Engineering"
language: "en"
group: "Supplementary material"
study_level: "University"
study_role: "Study path"
categories: ["Education/Learning Courses", "University/Satellite Technology and Space Systems Engineering"]
keywords: ["Satellite Technology and Space Systems Engineering"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-satellite-technology-and-space-systems-engineering-en"
license: "CC BY-NC-SA 4.0 International"
---

# Study path {#studienweg}

## Foundations {#S1}

Work through M1–M7 in order. Independently recalculate orbital, structural, energy and thermal examples. Record quantities with units, time and reference frame.

## Advanced study {#S2}

M8–M14 build on the foundations. For a fictional Earth observation satellite create a requirements list, interfaces, data budget, verification matrix and operations plan.

## Elective profiles and project {#S3}

M15 covers small satellites and constellations. M16 integrates optimization, model validation and project design. Check that budgets close under identical boundary conditions. A complete report requires sources, assumptions, results and remaining risks.

- [M1 – Mission design and requirements](../M1-L1.md)
- [M2 – Mathematics and space environment](../M2-L1.md)
- [M3 – Orbital mechanics](../M3-L1.md)
- [M4 – Space propulsion](../M4-L1.md)
- [M5 – Structures and mechanisms](../M5-L1.md)
- [M6 – Thermal control](../M6-L1.md)
- [M7 – Electrical power systems](../M7-L1.md)
- [M8 – Attitude and orbit control](../M8-L1.md)
- [M9 – Communications and RF engineering](../M9-L1.md)
- [M10 – Onboard computers and flight software](../M10-L1.md)
- [M11 – Payloads and remote sensing](../M11-L1.md)
- [M12 – System integration and verification](../M12-L1.md)
- [M13 – Ground segment and mission operations](../M13-L1.md)
- [M14 – Space sustainability](../M14-L1.md)
- [M15 – Elective: small satellites and constellations](../M15-L1.md)
- [M16 – Elective: research and design](../M16-L1.md)

## Curriculum orientation {#S4}

- [TU Berlin – Curriculum (Master of Space Engineering)](https://mse.tu-berlin.de/masters-programme/curriculum/) · A–D; Fundamentals, Satellite Technology, Space System Design, Technology Project, Sensors, Operations · Last accessed: 2026-11-25
- [Universität Stuttgart – Luft- und Raumfahrttechnik Bachelor, Aufbau & Inhalte](https://www.uni-stuttgart.de/studium/bachelor/luft-und-raumfahrttechnik-b.sc./studium/) · Studienaufbau, Zeilen 318–338; Mathematik, Physik, Mechanik, Thermodynamik, Systemtechnik · Last accessed: 2026-11-25
- [Universität Stuttgart – Luft- und Raumfahrttechnik M.Sc., Studienaufbau](https://www.student.uni-stuttgart.de/studiengang/Luft-und-Raumfahrttechnik-M.Sc-00002./?page=studienaufbau) · Studienaufbau, Zeilen 247–287; Vertiefung, Spezialisierung, Masterarbeit · Last accessed: 2026-11-25
- [JMU Würzburg – Satellite Technology: Courses](https://www.uni-wuerzburg.de/satec/courses/) · System Analysis, Design, Implementation and Prototype Design; lines 24–66 · Last accessed: 2026-11-25
- [JMU Würzburg – Satellite Technology: Subdivided Module Catalogue (2018)](https://www2.uni-wuerzburg.de/mhb/MHB2-en-88-i85-H-2018.pdf) · Catalogue p. 4, generated 10 Dec 2025; group structure and module titles · Last accessed: 2026-11-25
- [Universität Stuttgart – Luft- und Raumfahrttechnik B.Sc., Studienaufbau](https://www.student.uni-stuttgart.de/studiengang/Luft--und-Raumfahrttechnik-B.Sc./?page=studienaufbau) · Studienaufbau, lines 238–274; foundation, core, application, internship · Last accessed: 2026-11-25

## Advanced practice and limits of self-study {#S5}

After the foundations, choose a coherent technical project. The following four proposals are independent computational and simulation assignments; they do not replace supervised university laboratories, internships or final examinations.

- **Orbits and control:** Study [M3-L1](../M3-L1.md), [M4-L3](../M4-L3.md), [M8-L3](../M8-L3.md) and [M13-L3](../M13-L3.md). Simulate an unperturbed circular orbit for one orbital period and the linear single-axis control model separately. Document energy error, time-step refinement and maximum control effort. Acceptance: errors below a justified tolerance chosen in advance and demonstrable convergence under time-step refinement.
- **Communications and computer performance:** Combine [M9-L1](../M9-L1.md), [M9-L2](../M9-L2.md) and [M10-L2](../M10-L2.md). Compare two data rates analytically at constant received power and investigate a simulated periodic workload. Acceptance: explicit definitions of bit rate, bandwidth and margin; recorded execution times and missed deadlines for both variants.
- **Payload and data processing:** Combine [M11-L1](../M11-L1.md), [M11-L2](../M11-L2.md) and [M10-L3](../M10-L3.md). Generate synthetic pixel values with known offset and gain, calibrate them and investigate quantization error. Acceptance: comparison with known reference values, stated error metric and consistent data-volume budget.
- **System prototype:** Study [M12-L1](../M12-L1.md), [M15-L1](../M15-L1.md) and [M16-L3](../M16-L3.md). Produce a digital system description with interfaces, bill of materials, mass, energy and data budgets, and a verification matrix. Acceptance: each selected requirement has a verification method and open risks are identified. A physical CanSat or FloatSat experiment requires an appropriate supervised laboratory environment.

This course teaches selected undergraduate foundations and graduate topics in satellite technology. University elective groups provide orientation, not ECTS allocation to this course. Initial mathematical extensions on constrained optimization, coupled state-space models and complex SAR image data are provided in [M4-L3](../M4-L3.md), [M8-L3](../M8-L3.md) and [M11-L3](../M11-L3.md). Numerical trajectory optimization, robust controller design, full SAR focusing and hardware laboratories remain additional study tasks.

Statistical state estimation and performance analysis are extended in [M8-L2](../M8-L2.md), [M10-L2](../M10-L2.md) and [M16-L2](../M16-L2.md). Synthetic examples do not replace hardware measurements.

Extensions in [M2-L2](../M2-L2.md), [M11-L1](../M11-L1.md) and [M11-L2](../M11-L2.md) address electrostatic plasma shielding, multispectral indices and quality masks. They do not demonstrate a complete plasma simulation or analysis of real satellite data.

Extensions in [M9-L2](../M9-L2.md), [M10-L3](../M10-L3.md) and [M11-L2](../M11-L2.md) cover coherent reception, lossless compression and digital decimation. They do not demonstrate a standards-compliant codec or hardware receiver.

Extensions in [M8-L3](../M8-L3.md), [M8-L2](../M8-L2.md) and [M6-L1](../M6-L1.md) cover robust stability for a bounded model family, calibration and nonlinear thermal dynamics. Full robust controller synthesis and hardware qualification remain advanced tasks.
