# air-cooled-water-cooler-thermal-modelling
Python-based thermal rating and parametric optimization of a finned-tube air cooler.
Finned-Tube Air Cooler — Thermal Rating and Design Study
Independent engineering project | Python | Heat Transfer | Fluid Flow
Project overview
A preliminary thermal-hydraulic model of a finned-tube water cooler, developed in Python and evaluated for a representative outdoor data-centre cooling application.

The study examines how fin pitch, number of water passes, and fan speed influence cooling duty, pressure drop, and fan power. The goal is to identify practical design trade-offs rather than maximize heat-transfer duty alone.
Modelling approach
- Steady-state thermal rating using an effectiveness–NTU (ε–NTU) approach.
- Three sequential water passes represented as coupled crossflow stages, with both fluids assumed unmixed.
- Air-side heat-transfer and friction correlations for staggered finned-tube banks.
- Tube-side turbulent heat transfer and friction calculations.
- Fin efficiency, tube-to-fin thermal contact resistance, fouling, and local losses at 180° return bends.
- Axial-fan selection assessed against airflow, static-pressure, and power requirements using manufacturer performance data.
Important assumptions
- Uniform incoming air velocity; no air bypass.
- Negligible longitudinal heat conduction.
- Tube/fin surface temperature remains above the air dew point (dry cooling).
- Equal allocation of total NTU across the three modelled passes.
- Preliminary engineering model; experimental or independent software validation is not documented in the project report.
Baseline model results
Parameter	Predicted value
Water mass-flow rate	3.0 kg/s
Air mass-flow rate	4.0 kg/s
Water inlet / outlet temperature	50 / 44.6 °C
Air inlet / outlet temperature	25 / 41.7 °C
Heat duty	67.36 kW
Water-side pressure drop	12.55 kPa
Air-side pressure drop	80 Pa
Overall effectiveness	67%
Fan power (two fans)	~690 W
Finned-tube geometry	147 tubes, 6 rows, 3 water passes


Figures are simulation outputs from the preliminary case study, not tested equipment performance.
Parametric investigations
1. Fin pitch: Compared thermal capacity with fan-power demand. The reported study selected approximately 400 fins/m as a practical trade-off.
2. Number of water passes: Examined heat duty and hydraulic losses as pass count changed.
3. Fan speed: Compared predicted cooling duty, electrical power, and manufacturer fan performance over a range of speeds.
Engineering observations
- Increasing fin density raised air-side resistance and fan-power requirements.
- Increasing the number of water passes could improve heat transfer but substantially increased tube-side pressure losses.
- Higher fan speed produced diminishing cooling gains relative to its additional power demand.
Repository contents
When available, organize the project as follows:
air-cooled-water-cooler-python/
├── README.md
├── src/                 # Python solver and model functions
├── examples/            # Input parameters and reproducible baseline case
├── results/             # Performance plots and tables
└── reports/             # Technical case-study PDF
Code availability: The Python source code has not been included in this repository template. Add your actual model files and run instructions before describing the repository as reproducible.
Scope and limitations
This is an independent, preliminary engineering study. It does not represent a constructed or experimentally tested air cooler. The model includes simplifying assumptions on air distribution, pass-to-pass modelling, and operating conditions.

The noise discussion in the original working report should be revised before public release: OSHA occupational-exposure thresholds and ISO 1996 environmental-noise assessment guidance cannot be used directly as fan sound-power acceptance limits.
References
The full project report cites published correlations and references for air-side and tube-side heat transfer, friction, multi-pass effectiveness, and return-bend pressure losses. Verify the citations and any third-party images or fan curves before public distribution.
