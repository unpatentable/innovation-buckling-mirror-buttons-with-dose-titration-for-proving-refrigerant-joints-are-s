# Buckling-Mirror Buttons with Dose Titration for Proving Refrigerant Joints Are Sealed

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Cold Chain Technology](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=cold-chain-technology)

---

### Why We Invented This Technology
Small fridges, shop freezers, walk-in cold rooms and split air conditioners often lose cooling gas through pinhole leaks at joints and coils. Repairers without costly detectors, nitrogen and brazing gear often can't find or permanently seal these leaks, so owners pay for another top-up that escapes too. Those hit hardest are small food sellers, fishers, rural clinics and low-income households in hot countries. My rough estimate, not a measured count, is tens of millions of affected units a year. The harm is usually moderate but repeated (lost stock, repair bills, higher power use, early scrapping), and sometimes severe when medicines spoil or flammable gas builds up indoors. In one commercial refrigeration dataset, 17% of service records, covering about a tenth of the gas added, showed gas being added even though no leak was found or a different fault was blamed (https://openresearch.lsbu.ac.uk/download/27f54919ff973337965af7fff8a99a1dd59184313120025f56edb98ad10eac89/1604090/ijr%20paper%20maidment.pdf). A Malaysian survey found joints were the most common leak point (https://www.researchgate.net/publication/379811351_Survey_and_Review_of_Refrigerant_Leakage_Sources_and_Solutions_in_Malaysian_Refrigeration_and_Air_Conditioning_RAC_Systems). I found no reliable global figure for small units in poorer countries. Today's options are soap bubbles, electronic sniffers, dye and pour-in sealants. Bubbles are cheap but miss slow or hidden leaks, sniffers and dye find leaks but don't seal them, and sealants can be unreliable or clog the system. The problem stays open because top-ups bring repeat income, manufacturers gain from replacement sales, and the owner, repairer and climate each bear only part of the loss.

### The Innovation
## Abstract
A repairer wraps each suspect joint in butyl mastic to form a one-millilitre pocket, then connects a small button. The button holds a shallow metallised-film dome, a spherical shell that buckles at a few kilopascals. Before buckling, the dome is a concave mirror that fills with green. After buckling it is convex, and the green disappears. A cheap insulin syringe measures how much air each pocket needs to trip its dome, both with the loop unpressurised and under nitrogen. The difference between the two doses, divided by time, is the joint's leak rate. The method finds slow leaks at accessible joints, gives a numerical seal limit before new gas is added, and needs no electronics or tracer gas.

## Background & Prior Work
Repairers today combine a nitrogen standing-pressure test with soap solution, sometimes adding an electronic sniffer. **For a leak equal to 1 g/year of isobutane, this design needs about 2,600 times less time than the standing gauge.**
*Basis: a 1 psi (6.9 kPa) readable drop (recalled) in a 2 L loop is 136 mL of gas; at 3.5 µL/min that takes 27 days. This design holds for 15 minutes: 38,900 ÷ 15 ≈ 2,600.*

Soap typically shows leaks above roughly 6 µL/min (recalled) and gives no pass number.

[US337116A](https://patents.google.com/patent/US337116A) describes a pipe-joint jacket whose diaphragm bulges to close an electrical contact. [US4282743](https://www.freepatentsonline.com/4282743.html) encloses joints for helium spectrometry. NASA's [leak-test guide](https://ntrs.nasa.gov/api/citations/19670028318/downloads/19670028318.pdf) calibrates enclosures with measured helium doses. This design instead uses the shell's buckling point as a fixed endpoint and measures the leak as missing dose.

## Competitive Landscape & Strategic Edge
Tool makers sell heated-diode, infrared and ultrasonic detectors, vacuum gauges and digital manifolds. Sniffers find refrigerant, but not nitrogen, so they cannot check a repair before recharging. Pressure and vacuum gauges watch the whole loop. At 11 bar absolute, a 1 °C change moves pressure by 3.7 kPa, equal to 74 mL of gas in a 2 L loop. In a 1 mL external pocket, the same change equals only 3.4 µL. The missed opportunity is measuring outside the pipe, where the volume is tiny, rather than inside. Shell buckling has also been treated as too scattered for metrology. Titrating each installed button removes the need for a repeatable factory threshold.

## Core Concept
**The button.** Aluminised biaxial PET film, 36 µm thick, is warm-formed at about 110–130 °C over a 32 mm steel ball. It is then clamped between rings with an 8 mm opening. The dome has radius R ≈ 16 mm, height h ≈ 0.5 mm and a convex side facing the trapped gas. A barbed nipple connects that side to the pocket. The other side faces a vented chamber with a clear window 8 mm away. All materials and forming methods are already commercial.

**Buckling threshold.** Classical shell theory gives p = 2E(t/R)²/√[3(1−ν²)]. With E ≈ 3 GPa and ν ≈ 0.38, p is about 19 kPa. Real shells buckle lower and with scatter. A deliberate central dimple, about 1 mm wide and 0.05–0.1 mm deep, is pressed in from the gas side. Because its depth exceeds the film thickness, it should place the shell where strength is low but less sensitive to accidental defects. Using an assumed 0.15–0.25 strength factor, the estimated trip pressure pₛ is 2.8–4.7 kPa; 3.5 kPa is used below. The shell parameter, [12(1−ν²)]^¼·a/√(Rt), is about 9.4 for opening radius a = 4 mm. This is above the approximately 5.6 bistability limit reported for spherical caps, so the dome should stay flipped. Clamped-edge behaviour needs bench confirmation.

**Ballast rule.** Flipping sweeps ΔV ≈ 25 µL, which lowers pocket pressure. If the pocket is too small, the flip could stall halfway. The free volume V must therefore satisfy V ≥ ΔV·p₀/pₛ, or about 0.75 mL, where p₀ is atmospheric pressure. The working range is 0.75–2 mL. A short length of capped tubing adds volume when needed.

**Optical readout.** A concave mirror's focal length is R/2, here 8 mm. A 3 mm fluorescent-green dot sits on the window's inner face at that focus. An observer or phone camera within about ±10° of the axis sees the dot magnified across the whole dome, as in a cat's-eye reflector. Buckling reverses the curvature, and the green fill vanishes. Deflection before buckling is only a few micrometres, so the change is abrupt. The dot also hides the dimple. A poor viewing angle looks "not green", so it prompts another look rather than a false pass.

**The pocket.** The joint is cleaned, and a strip of polyester mesh is laid across it as a gas path. Butyl mastic tape is wrapped over the mesh and sealed to bare pipe on both sides, with the nipple embedded. A thick butyl bead serves as a syringe septum. Flare nuts need both the front and back of the nut enclosed. An identical control pocket is fitted to plain pipe nearby.

**Procedure.**
1. Recover the refrigerant, purge with nitrogen and leave the loop open to atmosphere.
2. *Calibrate.* Use a 0.3 mL insulin syringe, filled to the same mark each time. Inject slowly until the dome flips. This is dose D ≈ V·pₛ/p₀ plus pocket stretch, typically 26–70 µL. Reset by gently withdrawing air, vent through an open needle, and repeat. The two doses should agree within 5 µL.
3. *Blank.* Inject 0.6D, wait time t (15 minutes), then inject until the dome flips. Record this remaining dose as r_b. A value more than 5 µL above 0.4D means the pocket leaks and must be rewrapped.
4. *Pressurise.* Reset and vent. Fill the loop with regulated dry nitrogen to 10 bar gauge or the lowest rated limit on the nameplate, whichever is lower. Wait 10 minutes for temperatures to settle.
5. *Test.* Inject 0.6D, wait the same time t, then inject until the dome flips. Record r_t.
6. *Calculate.* Q = (r_b − r_t)/t. A dome that flips during the wait fails its joint. If the control's dose shifts by more than 5 µL, void the run.

The blank is essential. A leaking pocket could otherwise lose gas as fast as the joint supplies it, producing a false pass. With the loop at atmospheric pressure, joint flow is negligible, so the blank isolates pocket leakage, creep and stretch.

**Acceptance limit.** One gram per year of isobutane is 0.79 µL/min of gas. For viscous flow, leakage scales with (p₁²−p₂²)/viscosity. Moving from isobutane at 3.5 bar absolute to nitrogen at 11 bar absolute multiplies volumetric flow by about 4.4, giving 3.5 µL/min. In 15 minutes that supplies 52 µL, enough to flip a typical preloaded dome. A joint passes if it does not flip and r_b − r_t ≤ 10 µL. Adding 5 µL of estimated uncertainty bounds the leak at 1.0 µL/min, or about 0.3 g/year. A 60-minute blank and test tighten this to about 0.07 g/year. Other refrigerants and pressures need their own conversion.

**Repair and proof.** The invention does not replace approved sealing methods. A failed joint is remade with a compression lock-ring coupling, a new flare, or brazing where safe. The repair is warmed to 60 °C and cooled three times, then rewrapped and retested. The before-and-after leak rates form the repair record. Pockets are removed before recharging.

**Optional hidden-tube embodiment.** Foamed-in tubing cannot be wrapped. It can be isolated and compared with a sealed reference coil placed in the same cabinet, both at test pressure. The button sits in a clear bowl rated above that pressure, with the reference side facing the dome's convex surface. An equalising valve stays open during filling and is then closed. For a 0.25 L evaporator, a 3.5 kPa imbalance represents 8.6 mL of gas. A four-hour hold therefore detects only about 36 µL/min, or 10 g/year. The coil must track within about 0.3 °C. This is a coarse screen, and bowl failure is a stored-pressure hazard.

## Physics & Logical Feasibility
The leak supplies all the gas and the shell stores the elastic energy, so no power is needed. A 1 mL pocket reaches 3.5 kPa after receiving about 35 µL, consistent with the ideal gas law. After a flip, the pressure falls by about 2.5 kPa but remains positive. Atmospheric drift of 100 Pa equals about 1 µL per millilitre of pocket.

A 3.5 µL/min leak through a 1 mm wall corresponds to a bore radius near 0.8 µm. Capillary pressure from trapped oil is then about 75 kPa, well below the test pressure. Key assumptions are viscous flow, stable room temperature and good mastic adhesion. PET creep could lower the trip point during the hold. The 0.6D preload leaves margin, and the equal-duration blank exposes this drift.

## Implementation Readiness & Key Constraints
The estimated programme is 24–30 months and under $1.5 million.

- **Months 0–6:** form domes, measure trip pressure, repeatability and optical angle, and confirm latching.
- **Months 6–12:** compare titrated rates with calibrated capillary leaks from 0.3 to 30 µL/min.
- **Months 12–20:** run blinded trials with repairers on fridges, freezers, cold rooms and split air conditioners.
- **Months 20–30:** release tooling drawings, pocket-wrapping guides and conversion tables.

The main challenges are forming thin film consistently, preserving mirror quality and sealing around cramped compressor stubs. Dependencies are dry nitrogen, a pressure regulator, a relief valve and refrigerant-recovery equipment. Stop development if doses cannot repeat within 5 µL or if trained users cannot reliably identify bad pockets.

## Utility & Purpose
The method answers two questions at every accessible joint: is it leaking, and did the repair hold? Several buttons can work at once, so the repairer need not watch for bubbles. Benefits follow from preventing repeat undercharging: less spoiled food, wasted electricity, compressor damage and refrigerant release. Proof with inert nitrogen comes before flammable gas enters the appliance. Early users include neighbourhood fridge workshops, clinic equipment technicians, small cold-room owners and air-conditioner installers. If every accessible joint passes but charge is still being lost, the evidence points to hidden tubing, helping the repairer choose a bypass or coil replacement.

## Potential Applications & Impact
Near-term uses include appliance repair, installer training, flare-joint commissioning and checks after moving equipment. Small manufacturers could use the buttons to audit joints without a helium spectrometer. The same method could test low-pressure compressed-air fittings, laboratory gas lines and medical-gas equipment out of service, subject to applicable rules.

The wider contribution is an enabling measurement principle: an imprecise buckling shell can be a useful instrument when calibrated in place by dose. Curvature reversal turns a microlitre event into a full-aperture optical change. This could support other low-cost titrations and package-integrity tests. If adopted widely, photographed before-and-after rates could make repair warranties practical and reveal which joint types fail most often. Greater confidence in hydrocarbon repairs may also support the move away from high-warming refrigerants.

## Market/Adoption Feasibility (If Applicable)
Estimated volume-production cost is $1.50–3 per reusable button, or about $15–30 for ten. Mastic, mesh and syringes add roughly $3 per job. Nitrogen equipment is extra, but the current standing test needs it too. Local workshops can make domes with a steel ball, clamp and temperature-controlled heater, then sort them by trip dose. The main barrier is time: wrapping, calibration, blank and test may take 60–90 minutes of partly unattended work. Training must emphasise clean surfaces and the blank. Appliance brands, technical colleges, refrigerant-transition programmes and warranty providers are plausible adoption channels.

## Risk & Counterarguments
The greatest limitation is coverage: untested or hidden tubing can still leak, so passing joints do not certify the entire machine. Dirt, poor wrapping or blocked mesh can hide leakage; dose checks catch pocket leaks but not every blocked path. Some leaks open only during vibration or cold operation. Critics may prefer soap because it is faster for large leaks, and it should remain the first check. Nitrogen can burst weak parts or displace air, so regulation, relief, eye protection and ventilation are mandatory. Never use oxygen. Needles require safe disposal. Refrigerant recovery, technician certification and brazing rules still apply.

## Open Questions & Future Research Directions
How many flips can the dome survive before its dose drifts? What dimple gives the least scatter in a shallow clamped shell? Tests should map humidity, creep, temperature and mastic age against error. Trials should also measure false passes among first-time users, especially on flare nuts and compressor stubs. The viscous conversion needs checking against isobutane, propane and R32 leaks of different shapes. Blunt-tip ports could replace needles, and reusable split housings could replace mastic on standard fittings. An open phone tool could timestamp green states and calculate rates, although paper records remain sufficient.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis. The closest structural art found, [US337116A](https://patents.google.com/patent/US337116A), traps joint leakage and moves a diaphragm, so neither is claimed as new. NASA's [guide](https://ntrs.nasa.gov/api/citations/19670028318/downloads/19670028318.pdf) already covers known-dose calibration using helium concentration. The new combination is: (1) leak rate from the difference between residual buckling doses in equal unpressurised and pressurised holds; (2) a sub-threshold preload that exposes pocket leakage; (3) a ballast rule ensuring complete snap-through; and (4) a shell that is both pressure endpoint and focus-reversing mirror. The searches did not find this combination, but they reviewed excerpts and are not a legal clearance.

## References & Prior Art Checks
- [US337116A](https://patents.google.com/patent/US337116A), joint jacket with diaphragm alarm
- [US3624627A](https://patents.google.com/patent/US3624627), diaphragm gas-leak indicator
- [US4282743](https://www.freepatentsonline.com/4282743.html), helium joint enclosure
- [US7716967B2](https://patents.google.com/patent/US7716967B2/en), colour-indicating sleeve
- [NASA Quantitative Leak Test Design Guide](https://ntrs.nasa.gov/api/citations/19670028318/downloads/19670028318.pdf)
- [Taffetani et al., bistable spherical caps](https://pmc.ncbi.nlm.nih.gov/articles/PMC5990688/)
- [Curvature-induced shell instabilities](https://arxiv.org/pdf/1706.03888), classical buckling equation
- [Delayed viscoelastic buckling](https://arxiv.org/pdf/2104.02554)
- Lee et al. (2016), *Journal of Applied Mechanics*, engineered shell imperfections (recalled)

**Prior art searched:**
1. "patent leak detection enclosure around pipe joint snap-through bistable dome diaphragm visual indicator trapped leaking gas pressure refrigerant fitting". Used: US337116A, US3624627A, US7716967B2.
2. "bistable buckling spherical shell metallized film mirror curvature inversion optical readout pressure threshold sensor microlitre leak rate measurement syringe". Used: Taffetani et al., arXiv 1706.03888, arXiv 2104.02554.
3. "leak rate measurement local enclosure around fitting accumulation known volume injected calibration residual volume to trip pressure switch snap diaphragm patent bagging leak test nitrogen pressurized joint". Used: NASA guide, US4282743.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/buckling-mirror-buttons-with-dose-titration-for-proving-refrigerant-joints-are-sealed)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-buckling-mirror-buttons-with-dose-titration-for-proving-refrigerant-joints-are-sealed)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-buckling-mirror-buttons-with-dose-titration-for-proving-refrigerant-joints-are-sealed)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Buckling-Mirror-Buttons-with-Dose-Titration-for-Proving-Refrigerant-Joints-Are-Sealed.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Buckling-Mirror-Buttons-with-Dose-Titration-for-Proving-Refrigerant-Jo.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Buckling-Mirror-Buttons-with-Dose-Titration-for-Proving-Refrigerant-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/n-KZTRu2qpDRPwY2-nLJ1HSJpYIfdPmBgnXAmv1qsBc)
- [View Implementation Guide on Arweave](https://arweave.net/keaiyXY3zq1moVYMyYNZtwTXqaW4frL28O6wC4gdRco)

**Suggested Citation:**
> Unpatentable.org (2026). *Buckling-Mirror Buttons with Dose Titration for Proving Refrigerant Joints Are Sealed.* Defensive Publication Series.
> https://unpatentable.org/innovation/buckling-mirror-buttons-with-dose-titration-for-proving-refrigerant-joints-are-sealed

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Cold Chain Technology",
  "published": "2026-12-31",
  "arweave_main_tx": "n-KZTRu2qpDRPwY2-nLJ1HSJpYIfdPmBgnXAmv1qsBc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "keaiyXY3zq1moVYMyYNZtwTXqaW4frL28O6wC4gdRco",
  "value_unlocked": "$0.15B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
