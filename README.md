# diy-engineering-formulas
Free quick-reference formulas and cheat sheets for woodworking &amp; epoxy resin, 12V/24V/48V off-grid solar wiring, and residential HVAC/duct sizing.
DIY Engineering Formulas & Quick-Reference Cheat Sheet

A curated, open reference of practical calculation formulas for woodworking & epoxy resin, 12V/24V/48V off-grid solar & DC wiring, and residential HVAC / mini-split / duct airflow sizing. Every formula links to a free, browser-based interactive calculator (no signup, shareable URL results, printable spec sheets).

1. Woodworking & Epoxy Resin

Core Formulas

Board Feet (BF):

$$
\text{BF} = \frac{\text{Thickness (in.)} \times \text{Width (in.)} \times \text{Length (in.)}}{144}
$$

Epoxy Pour Volume (cu in. → US Gallons):

$$
\text{Gallons} = \frac{L \times W \times D}{231} \times (1 + \text{Waste \%})
$$

(1 US Gallon = 231 cu in.; 1 Liter ≈ 61.02 cu in. Typical waste factor: 10%–15% for deep-pour molds.)

Resin-to-Hardener Mix by Weight vs. Volume: Volume ratios (e.g., 2:1 or 1:1) do not equal weight ratios because Part A (resin) and Part B (hardener) have different densities. Always check the brand's specific weight ratio.

Quick Benchmarks

Hardwood / Project

Typical Weight / Pour Note

Air-dried Walnut (~10% MC)

~3.2–3.5 lbs / board foot

White Oak (~10% MC)

~3.8–4.0 lbs / board foot

Deep-pour epoxy max layer

1.5–2.0 in. per lift (verify ambient temp)

Tabletop flood coat

~12–16 sq ft per gallon (~1/8 in. thick)

Interactive Calculators & Guides (Timber & Pour)

Epoxy River Table Calculator

Epoxy Mix Ratio Calculator (Volume vs. Weight)

Deep Pour Epoxy Volume Calculator

Board Foot Calculator

Plywood Cut List Calculator

Hardwood Slab Weight Calculator

Wood Movement Calculator

Dining Table Size & Seating Guide

Board Foot Formula & Lumber Chart

Nominal vs. Actual Lumber Sizes Chart

2. Off-Grid Solar, LiFePO4 Batteries & 12V/24V/48V DC Wiring

Core Formulas

Power / Current Relationship:

$$
I\text{ (Amps)} = \frac{P\text{ (Watts)}}{V\text{ (Volts)}}
$$

DC Voltage Drop (Copper Conductors, Round-Trip):

$$
\Delta V = \frac{2 \times L\text{ (ft)} \times I\text{ (A)} \times R\text{ (\Omega/1000 ft)}}{1000}
$$

$$
\%\text{ Drop} = \frac{\Delta V}{V_{\text{system}}} \times 100
$$

(Common targets: ≤ 3% for critical DC loads, solar PV leads & charging circuits.)

LiFePO4 Usable Battery Capacity:

$$
\text{Ah} = \frac{\text{Daily Wh Load}}{V_{\text{nominal}} \times \text{DoD} \times \eta_{\text{inverter}}}
$$

(Typical LiFePO4 DoD: 80%–90%; pure-sine inverter efficiency: 85%–92%.)

MPPT Cold-Weather Voc Safety Adjustment:

$$
V_{\text{oc,cold}} = V_{\text{oc,STC}} \times \left[1 + \beta_V \times (T_{\text{min}} - 25^\circ\text{C})\right]
$$

(Keep string $V_{\text{oc,cold}}$ safely below the MPPT controller's maximum input voltage.)

Quick Benchmarks

System Voltage

2,000 W Continuous Load

Typical Inverter Efficiency

12V DC

~185 A (at ~90% eff.)

~85%–90%

24V DC

~93 A

~88%–92%

48V DC

~46 A

~90%–94%

Interactive Calculators & Guides (Amp & Wire)

DC Wire Gauge & Voltage Drop Calculator

LiFePO4 Battery Bank Sizing Calculator

Inverter Size Calculator

DC Fuse Sizing Calculator

DC-DC Charger Wire Size Calculator

Solar Panel MPPT Calculator

MPPT Cold-Weather Voc Calculator

12V Wire Gauge Ampacity Chart

Series vs. Parallel Solar Panel Wiring Guide

DC Fuse Types & Sizing Chart

3. Residential HVAC, Mini-Split BTU, Ductwork & Ventilation

Core Formulas

Cooling Tonnage & Airflow:

$$
\text{Tons} = \frac{\text{BTU/h}}{12{,}000}, \qquad \text{CFM} = \frac{\text{Sensible BTU/h}}{1.08 \times \Delta T}
$$

(At a typical 20°F cooling $\Delta T$, 1 ton ≈ 400 CFM.)

Huebscher Round-to-Rectangular Equivalent Duct Diameter:

$$
d_e = 1.30 \times \frac{(a \cdot b)^{0.625}}{(a + b)^{0.25}}
$$

(Where $a$ and $b$ are rectangular duct sides in inches.)

Air Changes per Hour (ACH):

$$
\text{ACH} = \frac{\text{CFM} \times 60}{\text{Room Volume (cu ft)}}
$$

Total Effective Length (TEL) Fitting Rules (Rigid Metal Baseline):

45° Elbow: +5 ft equivalent length

90° Elbow: +10 ft equivalent length

180° Return Bend: +20 ft equivalent length

Branch Takeoff: +25–35 ft equivalent length

Flexible duct: multiply fitting equivalent lengths by ~1.5×.

Quick Benchmarks (0.08 in. wg / 100 ft Friction Rate)

Round Duct

Approx. Max CFM

Typical Use

6 in.

~105 CFM

Bedroom / office branch

8 in.

~225 CFM

Primary bedroom / living zone

12 in.

~640 CFM

1.5-ton trunk section

16 in.

~1,350 CFM

3–3.5-ton main trunk

Interactive Calculators & Guides (BTU & CFM)

Mini-Split Size Calculator

Garage & Workshop HVAC Calculator

Mini-Split Breaker & Wire Size Calculator

Duct Size Calculator (0.08 in. wg)

Round to Rectangular Duct Converter

Duct Static Pressure (TESP) Calculator

SEER2 Savings Calculator

Heat Pump vs. Gas Furnace Calculator

Mini-Split Size Chart by Square Footage

Duct Sizing CFM Chart

SEER vs. SEER2 Conversion Chart

Disclaimer

All formulas and linked calculators are intended for educational planning and early project estimation. For structural loads, electrical circuits (NEC), refrigerant handling, makeup air (IRC), and stamped HVAC designs (ACCA Manual J/D/S), always verify against manufacturer installation manuals and local building codes.
