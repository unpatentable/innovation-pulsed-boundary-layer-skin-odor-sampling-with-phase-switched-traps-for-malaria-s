# Pulsed Boundary-Layer Skin Odor Sampling with Phase-Switched Traps for Malaria Screening

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Infectious Disease Control](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=infectious-disease-control)

---

### Why We Invented This Technology
Docket: open problem #12691 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Malaria infection alters skin odor, including in some carriers whom microscopy misses, but published protocols need long collections and laboratory mass spectrometry. This invention makes the air boundary layer over the skin the measuring instrument. A foot plate alternately thins and thickens that layer while holding total airflow constant. Low-volatility aldehydes held in skin lipid pulse with the layer. Village air, trap artifacts and light metabolites do not. Two reusable microtraps switch in step with the pulses, so their difference isolates the skin aldehydes before detection. The design time to result is 54 seconds, with no blood and no per-test cartridge. Sampling performance is calculated here. Clinical accuracy still requires field validation.

## Background & Prior Work
De Moraes et al. (PNAS 2018) reported that skin-volatile models identified asymptomatic infections, including some missed by microscopy. A 2021 review lists 100% sensitivity for foot samples and 78% for arm samples. Collection took about an hour, with GC-MS readout. Sampling without a laboratory remains the gap.

Existing skin samplers use passive accumulation (US20210068719A1) or a heated steady sweep onto sorbent (OSTI 3675686). CA 2743107 uses pulsed jets to lift surface residues. US 6,588,255 and US 6,941,825 use boundary layers to calibrate uptake at the sorbent. Building-material studies infer emission regimes from air speed. Relaxed eddy accumulation, used in micrometeorology, sorts air into two reservoirs by wind direction. In the material reviewed, none imposes a constant-flow boundary-layer oscillation on skin and demodulates it with phase-switched traps.

## Competitive Landscape & Strategic Edge
Rapid antigen tests are cheap but need blood and miss low-density infections. PCR and LAMP are sensitive but need blood, reagents and time. Photoacoustic and optical devices avoid needles but interrogate only the blood passing a small aperture, so sparse parasites become a counting problem. Trained dogs show that odor screening is plausible but are hard to scale. Electronic-nose developers mainly pursue better sensors and classifiers. Their blind spot is upstream: the aldehydes of interest are also common in ambient air and sorbent artifacts, so a better sensor measures the wrong source more precisely. This design labels skin-derived molecules physically, by phase, before any sensor sees them.

## Core Concept
**Principle.** Skin emission passes through two resistances in series: supply from the skin and diffusion through the air film. For a compound with lipid/air partition coefficient K held in an accessible lipid-equivalent depth L, the reservoir capacity is KL. If KL is large, the skin surface holds an equilibrium air concentration C_eq, and flux follows the air-film conductance h. If KL is small, the reservoir empties and flux simply equals supply, whatever the film does. Switching the film with dwell time T therefore creates an adjustable volatility cutoff:

K* ≈ Δu·T/L

Here Δu is the change in effective transfer velocity between states. With Δu = 2.35 mm/s, T = 3.5 s and L ≈ 1.5 µm (assumed), K* ≈ 5,500, or log K ≈ 3.7. Octanal and nonanal (log K roughly 4.4 and 4.8 at 25 °C, somewhat lower on warm skin) should pulse. Heptanal, near the cutoff, should be partly attenuated and is corrected with a one-reservoir model. Acetone and isoprene fall far below it. Shortening T lowers the cutoff.

**Skin cell.** The bare foot rests under a hinged, segmented plate covering 100 cm² of the dorsum. From the skin upward:

- 1.5 mm gap set by rounded standoff pins.
- 5 mm-deep honeycomb with 2 mm cells and inert-coated, thin aluminum walls.
- 2.5 mm cross-flow channel leading to the outlet.
- Supply plenum feeding about 156 tubes (0.5 mm bore, 8 mm pitch) that pass through the honeycomb and end 1.5 mm above the skin.

Supply air passes through activated carbon and an ozone scrubber and is heated to 40 °C. Extraction is fixed at Q = 50 cm³/s (3 L/min). Supply is about 10% higher, so clean air leaks outward past a fluoropolymer skirt. Because warm air lies above cooler skin, the gas is stably stratified and natural convection does not disrupt the thick layer.

**Two states, one flow.** A three-way valve routes the same supply flow in one of two ways:

- **Thin state (P):** all flow leaves the tubes as laminar jets (about 1.6 m/s, Re ≈ 50), strikes the skin and returns through the honeycomb. Estimated h ≈ 6 mm/s.
- **Thick state (N):** all flow crosses the upper channel. The honeycomb shelters the skin beneath an effective diffusion layer of about 4.5 mm, allowing for some recirculation into the cells. Estimated h ≈ 1.3 mm/s.

Outlet concentration is C = εC_eq, where ε = 1 − exp(−hA/Q). This gives ε ≈ 0.70 (thin) and 0.23 (thick). The stagnant layer relaxes in about 1.4 s, so the usable difference, Δε, is taken as 0.30 rather than the steady 0.47. The mean transfer velocity, about 2.3 mm/s, is within roughly a factor of two of that around a person at rest, which limits reservoir drainage.

**Phase-switched trapping.** Extracted air enters one of two matched microtraps (Tenax TA, about 60 mg, bed 10 mm wide × 3 mm deep). A second valve switches traps after each state change, delayed by the measured transit time (expected 0.8–1.5 s). Eight 3.5 s dwells follow the order N-P-P-N-P-N-N-P, which cancels linear and quadratic drift. Each trap receives 700 mL. Because trap flow never changes, sorbent uptake does not depend on state. Leaked village air, scrubber breakthrough and sorbent artifacts load both traps equally. Hydrophobic Tenax retains little water, and acetone and isoprene largely break through.

**Per-person calibration.** Two reagent-free references travel with every reading:

1. *Film check.* Thermistors measure inlet, outlet and skin temperatures. Air cools toward the skin with thermal effectiveness θ = (T_in − T_out)/(T_in − T_skin). Then hA/Q for mass ≈ −ln(1 − θ)·Le^(−n), with Le ≈ 3.8, n ≈ 2/3 for jets and n ≈ 1 for the stagnant state. Wall heat exchange is calibrated on a heated phantom. This corrects for foot shape, hair and poor seating.
2. *Null check.* A permeation tube adds a constant trace of 2-octanone downstream of the skin but upstream of the traps. It must read equally in both. Any imbalance corrects channel gain or triggers a fault.

**Readout.** Both traps are flash-heated to 200 °C in 2 s, each releasing about 1 mL into its own 20 cm multicapillary column (about 60 mL/min scrubbed air, 60→150 °C ramp) and metal-oxide microsensor. Trap roles swap between people to cancel mismatch. For each compound i:

C_eq,i = (M_P,i − M_N,i) / (Q·t_s·Δε), with t_s = 14 s per state

M is trapped mass. With a conservative design assumption of C_eq = 1 µg/m³ for nonanal, the differential mass is 0.30 × 700 mL × 1 µg/m³ ≈ 0.21 ng. In 1 mL this is about 36 ppb, or about 12 ppb after threefold column dilution. A compound at 0.1 µg/m³ gives about 1.5 ppb, which sets a sensor noise target of ≤0.5 ppb.

**Timing and decision.** Docking and flush take 0–5 s, sampling 5–33 s, desorption 33–35 s, separation 35–53 s, and the result appears at 54 s. A second trap pair lets the next person start at about 35 s. The classifier is a fixed logistic score on log-ratios of heptanal, octanal, nonanal, decanal and other validated peaks. Values are normalized to the running median of the day's screened group, which removes shared diet and environment effects. This holds while infected people remain a minority.

**Built-in answers to cost, supply and rules.** Traps regenerate with every desorption, and carbon is baked out nightly. A heated blank plate, read every 25 people, measures pulsing wall emission for subtraction. Traps, sensors and columns form one swappable cartridge. The device applies only warm air to skin and is positioned as triage, with positives confirmed by an approved test.

## Physics & Logical Feasibility
Mass balance holds. With C_eq = 1 µg/m³, the traps collect about 0.65 ng of nonanal per person. If skin emits about 12 µg/m²/h (a design assumption), 100 cm² supplies about 0.9 ng in 28 s. Heat flows from air to skin at roughly 0.2 W over 100 cm², which is comfortable. Tube pressure drop is only about 30 Pa.

Boundary-layer control solves sampling speed and background rejection. It does not create a disease signal. Low-density sensitivity therefore depends on the infection-linked odor reported in the literature, which is not a parasite count and so is not limited by sampled blood volume. Critical assumptions are the lipid depth, C_eq values, sub-ppb sensor noise and persistence of the signature in a 28 s dorsal-foot sample. Uncancelled background must stay below about five times the differential signal if trap mismatch is 3%.

## Implementation Readiness & Key Constraints
All component types exist commercially. The skin cell and timing are new. An estimated 18-month, US$850,000 plan:

- **Months 0–6 ($220,000):** build the cell. Test it on a 34 °C lipid-coated phantom loaded with known aldehydes. Go/no-go: Δε ≥ 0.25 and ambient aldehyde rejection ≥ 30-fold.
- **Months 5–9 ($130,000):** healthy volunteers. Compare readings with GC-MS and test sweat, soap, smoke and dust.
- **Months 9–18 ($400,000):** blinded community study of about 600 people against ultrasensitive qPCR, with a locked classifier and held-out villages.
- **Documentation and open design release ($100,000).**

The hardest dependencies are fast column separation, matched traps, silicone-free construction to avoid sensor poisoning, and ethics approval. The plan funds validation, not full regulatory clearance.

## Utility & Purpose
People without symptoms sustain malaria transmission, and elimination programs struggle to find them. This device targets whole-community screening: a person removes one shoe, rests a foot for about half a minute and gets a triage result within a minute of docking. There is no needle, biohazard waste or cartridge inventory. Two trap pairs give a calculated ceiling of about 100 people per hour per foot station. Immediate users include national malaria programs, school surveys, border posts and outbreak-response teams. Performance targets, not yet demonstrated, are ≥90% sensitivity at 1–100 parasites/µL and ≥90% specificity, with every positive confirmed before or alongside treatment under national policy.

## Potential Applications & Impact
The sampling method is an enabling technology independent of malaria. Any condition that alters low-volatility skin compounds could use the same cell with a different peak list. Candidates include tuberculosis, metabolic disease and skin-barrier disorders. Varying dwell time turns the plate into a volatility-selective probe of skin lipid, potentially useful in dermatology and exposure science. The same principle could separate surface emissions from room background when testing food, crops or building materials.

In precision health, the thermal film check provides something odor studies often lack: a per-person correction for sampling geometry. If results become comparable between sites, volatile biomarkers could be pooled and tested across populations. The longer-term effect could be a shift from searching for ever more sensitive sensors toward encoding the source of a molecule during sampling.

## Market/Adoption Feasibility (If Applicable)
Estimated parts cost is US$2,000 per unit at small volume. Spread over 50,000 screens, that is US$0.04 each. Wipes, power and cartridge refurbishment should keep the incremental cost below about US$0.10, excluding labor and confirmatory tests. Skirts are cleaned with 70% ethanol, which Tenax retains poorly. A battery and solar panel can support field use. At 1% prevalence, even 90% specificity yields about ten false positives per true positive, so confirmation costs must be budgeted. Adoption would depend on field evidence, national approval and local repair capacity. Open drawings and swappable cartridges reduce supplier dependence.

## Risk & Counterarguments
The largest risk is biological: the malaria signature may vary by region, age, diet or co-infection. Tuberculosis has also been linked to nonanal, heptanal and octanal, so aldehydes alone may not be specific. Lotions, soaps and cooking residues on skin also pulse, and phase switching cannot reject them. Unusual peaks or a failed film check return "retest," not "negative." Heptanal may be too attenuated or too dilute to measure. Heavy sweat could change the skin film. Published accuracy came from long collections and may not transfer to 28 seconds. Consent, privacy and protection from stigma are essential. Field failure would leave a useful sampler, not a malaria screen.

## Open Questions & Future Research Directions
Priority questions are the actual C_eq of each aldehyde on dorsal foot skin, the lipid depth reached in 3.5 s, and whether infection changes production, storage or both. Two dwell times in one session could separate concentration from reservoir depth and add a second diagnostic dimension. Studies should follow signatures after treatment, during gametocyte carriage and across *Plasmodium* species. Ion-mobility detection could replace metal-oxide sensors if noise targets fail. An optional embodiment replaces the solenoid valve with a wall-attachment fluidic switch. It removes a moving part, but may switch unreliably at these low Reynolds numbers, so it is not the primary design.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis with a distinct central mechanism. The closest malaria work is [De Moraes et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5984526/), which supplies the biomarker basis. The closest physical art is [CA 2743107](https://brevets-patents.ic.gc.ca/opic-cipo/cpd/eng/patent/2743107/summary.html) for pulsed jets, [US 6,941,825](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6941825) for boundary-layer calibration, and relaxed eddy accumulation for two-reservoir sampling. New relative to these is the combination of constant total flow, switched skin-film conductance, a dwell-set volatility cutoff, transit-delayed trap switching, and per-person thermal calibration. Three searches found no disclosure of this combination. Only search excerpts were reviewed, so this is not a formal freedom-to-operate or patentability opinion.

## References & Prior Art Checks
- [De Moraes et al., PNAS 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5984526/)
- [Volatile biomarkers review, Diagnostics 2021](https://doi.org/10.3390/diagnostics11122244)
- [Noninvasive malaria detection review](https://pmc.ncbi.nlm.nih.gov/articles/PMC13463358/)
- [US20210068719A1](https://patents.google.com/patent/US20210068719A1/en)
- [US 6,588,255](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6588255)
- [Heated skin sampler, OSTI 3675686](https://www.osti.gov/pages/servlets/purl/3675686)
- [Building-material VOC emission model](https://www.researchgate.net/publication/248343397_An_improved_mass_transfer_based_model_for_analyzing_VOC_emissions_from_building_materials)
- From recall: Businger and Oncley (1990), relaxed eddy accumulation; malaria-detection dog studies.

**Prior art searched:**
1. "skin volatile sampling chamber modulated air jet boundary layer thickness gas-film mass transfer limited emission synchronous differential sorbent traps lock-in patent". Used: CA 2743107, US 6,941,825, US 6,588,255, US20210068719A1.
2. "asymptomatic malaria skin volatile biomarkers heptanal octanal nonanal portable non-invasive sensor device screening low-density infection". Used: PNAS 2018, Diagnostics 2021, noninvasive detection review.
3. "alternating flow velocity over skin to distinguish gas-side boundary layer limited versus skin-limited VOC emission, modulated airflow phase-sensitive detection volatile sampling two alternating sorbent traps difference background subtraction". Used: OSTI 3675686, building-material emission model.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/pulsed-boundary-layer-skin-odor-sampling-with-phase-switched-traps-for-malaria-screening)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-pulsed-boundary-layer-skin-odor-sampling-with-phase-switched-traps-for-malaria-screening)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-pulsed-boundary-layer-skin-odor-sampling-with-phase-switched-traps-for-malaria-screening)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Pulsed-Boundary-Layer-Skin-Odor-Sampling-with-Phase-Switched-Traps-for-Malaria-Screening.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Pulsed-Boundary-Layer-Skin-Odor-Sampling-with-Phase-Switched-Traps-for.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Pulsed-Boundary-Layer-Skin-Odor-Sampling-with-Phase-Switched-Traps-f.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/67YOPQjfvhN2yb10nuP1o_853v65ec_4lZW__5YMtFI)
- [View Implementation Guide on Arweave](https://arweave.net/V9sGlXKfJZcZydodjxlem2UqXgMEttqlOKytBgDUJM4)

**Suggested Citation:**
> Unpatentable.org (2026). *Pulsed Boundary-Layer Skin Odor Sampling with Phase-Switched Traps for Malaria Screening.* Defensive Publication Series.
> https://unpatentable.org/innovation/pulsed-boundary-layer-skin-odor-sampling-with-phase-switched-traps-for-malaria-screening

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Infectious Disease Control",
  "published": "2026-12-26",
  "arweave_main_tx": "67YOPQjfvhN2yb10nuP1o_853v65ec_4lZW__5YMtFI",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "V9sGlXKfJZcZydodjxlem2UqXgMEttqlOKytBgDUJM4",
  "value_unlocked": "$1.18B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
