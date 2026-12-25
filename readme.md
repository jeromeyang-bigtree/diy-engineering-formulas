# DIY Engineering Formulas & Quick-Reference Cheat Sheet

A curated, open reference of practical calculation formulas for **woodworking & epoxy resin**, **12V/24V/48V off-grid solar & DC wiring**, and **residential HVAC / mini-split / duct airflow sizing**. Every formula links to a free, browser-based interactive calculator (no signup, shareable URL results, printable spec sheets).

---

## 1. Woodworking & Epoxy Resin

### Core Formulas

* **Board Feet (BF):**

  $$
  \text{BF} = \frac{\text{Thickness (in.)} \times \text{Width (in.)} \times \text{Length (in.)}}{144}
  $$
* **Epoxy Pour Volume (cu in. → US Gallons):**

  $$
  \text{Gallons} = \frac{L \times W \times D}{231} \times (1 + \text{Waste \%})
  $$

  *(1 US Gallon = 231 cu in.; 1 Liter ≈ 61.02 cu in. Typical waste factor: 10%–15% for deep-pour molds.)*
* **Resin-to-Hardener Mix by Weight vs. Volume:** Volume ratios (e.g., `2:1` or `1:1`) do **not** equal weight ratios because Part A (resin) and Part B (hardener) have different densities. Always check the brand's specific weight ratio.

### Quick Benchmarks

| Hardwood / Project | Typical Weight / Pour Note |
| --- | --- |
| Air-dried Walnut (\~10% MC) | \~3.2–3.5 lbs / board foot |
| White Oak (\~10% MC) | \~3.8–4.0 lbs / board foot |
| Deep-pour epoxy max layer | 1.5–2.0 in. per lift (verify ambient temp) |
| Tabletop flood coat | \~12–16 sq ft per gallon (\~1/8 in. thick) |

### Interactive Calculators & Guides (`Timber & Pour`)

* [Epoxy River Table Calculator](https://timberandpour.com/epoxy/river-table-calculator/)
* [Epoxy Mix Ratio Calculator (Volume vs. Weight)](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Fepoxy%2Fmix-ratio-calculator%2F)
* [Deep Pour Epoxy Volume Calculator](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Fepoxy%2Fdeep-pour-volume-calculator%2F)
* [Board Foot Calculator](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Flumber%2Fboard-foot-calculator%2F)
* [Plywood Cut List Calculator](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Flumber%2Fplywood-cut-list-calculator%2F)
* [Hardwood Slab Weight Calculator](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Flumber%2Fslab-weight-calculator%2F)
* [Wood Movement Calculator](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Flumber%2Fwood-movement-calculator%2F)
* [Dining Table Size & Seating Guide](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Fguides%2Fdining-table-size-and-seating-guide%2F)
* [Board Foot Formula & Lumber Chart](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Fguides%2Fboard-foot-formula-and-lumber-chart%2F)
* [Nominal vs. Actual Lumber Sizes Chart](https://www.google.com/search?q=https%3A%2F%2Ftimberandpour.com%2Fguides%2Fnominal-vs-actual-lumber-sizes-chart%2F)

---

## 2. Off-Grid Solar, LiFePO4 Batteries & 12V/24V/48V DC Wiring

### Core Formulas

* **Power / Current Relationship:**

  $$
  I\text{ (Amps)} = \frac{P\text{ (Watts)}}{V\text{ (Volts)}}
  $$
* **DC Voltage Drop (Copper Conductors, Round-Trip):**

  $$
  \Delta V = \frac{2 \times L\text{ (ft)} \times I\text{ (A)} \times R\text{ (\Omega/1000 ft)}}{1000}
  $$

  $$
  \%\text{ Drop} = \frac{\Delta V}{V_{\text{system}}} \times 100
  $$

  *(Common targets: ≤ 3% for critical DC loads, solar PV leads & charging circuits.)*
* **LiFePO4 Usable Battery Capacity:**

  $$
  \text{Ah} = \frac{\text{Daily Wh Load}}{V_{\text{nominal}} \times \text{DoD} \times \eta_{\text{inverter}}}
  $$

  *(Typical LiFePO4 DoD: 80%–90%; pure-sine inverter efficiency: 85%–92%.)*
* **MPPT Cold-Weather Voc Safety Adjustment:**

  $$
  V_{\text{oc,cold}} = V_{\text{oc,STC}} \times \left[1 + \beta_V \times (T_{\text{min}} - 25^\circ\text{C})\right]
  $$

  *(Keep string $V_{\text{oc,cold}}$ safely below the MPPT controller's maximum input voltage.)*

### Quick Benchmarks

| System Voltage | 2,000 W Continuous Load | Typical Inverter Efficiency |
| --- | --- | --- |
| 12V DC | \~185 A (at \~90% eff.) | \~85%–90% |
| 24V DC | \~93 A | \~88%–92% |
| 48V DC | \~46 A | \~90%–94% |

### Interactive Calculators & Guides (`Amp & Wire`)

* [DC Wire Gauge & Voltage Drop Calculator](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fwire%2Fvoltage-drop-calculator%2F)
* [LiFePO4 Battery Bank Sizing Calculator](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fbattery%2Flifepo4-bank-sizing-calculator%2F)
* [Inverter Size Calculator](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fbattery%2Finverter-size-calculator%2F)
* [DC Fuse Sizing Calculator](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fwire%2Ffuse-sizing-calculator%2F)
* [DC-DC Charger Wire Size Calculator](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fwire%2Fdc-dc-charger-wire-size-calculator%2F)
* [Solar Panel MPPT Calculator](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fsolar%2Fpanel-mppt-calculator%2F)
* [MPPT Cold-Weather Voc Calculator](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fsolar%2Fmppt-voc-cold-weather-calculator%2F)
* [12V Wire Gauge Ampacity Chart](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fguides%2F12v-wire-gauge-ampacity-chart%2F)
* [Series vs. Parallel Solar Panel Wiring Guide](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fguides%2Fseries-vs-parallel-solar-wiring%2F)
* [DC Fuse Types & Sizing Chart](https://www.google.com/search?q=https%3A%2F%2Fampandwire.com%2Fguides%2Fdc-fuse-types-and-sizing-chart%2F)

---

## 3. Residential HVAC, Mini-Split BTU, Ductwork & Ventilation

### Core Formulas

* **Cooling Tonnage & Airflow:**

  $$
  \text{Tons} = \frac{\text{BTU/h}}{12{,}000}, \qquad \text{CFM} = \frac{\text{Sensible BTU/h}}{1.08 \times \Delta T}
  $$

  *(At a typical 20°F cooling $\Delta T$, 1 ton ≈ 400 CFM.)*
* **Huebscher Round-to-Rectangular Equivalent Duct Diameter:**

  $$
  d_e = 1.30 \times \frac{(a \cdot b)^{0.625}}{(a + b)^{0.25}}
  $$

  *(Where $a$ and $b$ are rectangular duct sides in inches.)*
* **Air Changes per Hour (ACH):**

  $$
  \text{ACH} = \frac{\text{CFM} \times 60}{\text{Room Volume (cu ft)}}
  $$
* **Total Effective Length (TEL) Fitting Rules (Rigid Metal Baseline):**
  * `45° Elbow`: +5 ft equivalent length
  * `90° Elbow`: +10 ft equivalent length
  * `180° Return Bend`: +20 ft equivalent length
  * `Branch Takeoff`: +25–35 ft equivalent length
  * *Flexible duct*: multiply fitting equivalent lengths by \~1.5×.

### Quick Benchmarks (0.08 in. wg / 100 ft Friction Rate)

| Round Duct | Approx. Max CFM | Typical Use |
| --- | --- | --- |
| 6 in. | \~105 CFM | Bedroom / office branch |
| 8 in. | \~225 CFM | Primary bedroom / living zone |
| 12 in. | \~640 CFM | 1.5-ton trunk section |
| 16 in. | \~1,350 CFM | 3–3.5-ton main trunk |

### Interactive Calculators & Guides (`BTU & CFM`)

* [Mini-Split Size Calculator](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fbtu%2Fmini-split-size-calculator%2F)
* [Garage & Workshop HVAC Calculator](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fbtu%2Fgarage-workshop-hvac-calculator%2F)
* [Mini-Split Breaker & Wire Size Calculator](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fbtu%2Fmini-split-breaker-wire-size-calculator%2F)
* [Duct Size Calculator (0.08 in. wg)](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fduct%2Fduct-size-calculator%2F)
* [Round to Rectangular Duct Converter](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fduct%2Fround-to-rectangular-duct-calculator%2F)
* [Duct Static Pressure (TESP) Calculator](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fduct%2Fduct-static-pressure-calculator%2F)
* [SEER2 Savings Calculator](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fenergy%2Fseer2-savings-calculator%2F)
* [Heat Pump vs. Gas Furnace Calculator](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fenergy%2Fheat-pump-vs-gas-furnace-calculator%2F)
* [Mini-Split Size Chart by Square Footage](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fguides%2Fmini-split-size-chart-by-sq-ft%2F)
* [Duct Sizing CFM Chart](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fguides%2Fduct-sizing-cfm-chart%2F)
* [SEER vs. SEER2 Conversion Chart](https://www.google.com/search?q=https%3A%2F%2Fbtuandcfm.com%2Fguides%2Fseer-vs-seer2-conversion-chart%2F)

---

## Disclaimer

All formulas and linked calculators are intended for educational planning and early project estimation. For structural loads, electrical circuits (NEC), refrigerant handling, makeup air (IRC), and stamped HVAC designs (ACCA Manual J/D/S), always verify against manufacturer installation manuals and local building codes.