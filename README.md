# APPRC-Adaptive-Pooled-Pilot-Residual-Combining-for-Vehicular-VLC
APPRC — Adaptive Pooled Pilot-Residual Combining for Vehicular VLC
With only four pilots per packet, per-branch noise-variance estimates in an angle-diversity vehicular visible-light (V-VLC) receiver are noisy. Inverse-variance (precision) weighting can then put extreme weight on a branch that just happened to show a small residual. APPRC shrinks each branch's pilot-residual variance toward the pooled mean, using a data-driven coefficient α = D/(D + U + ε). Under the Gaussian model this keeps the second moment of the precision finite. The raw precision's second moment is infinite at four pilots.



Repository contents
File	Description
apprc_reproducible_simulation.py	Main Monte Carlo simulator: geometry, solar-background noise, pilot estimation, all seven combiners, OOK detection, run-level BER/BLER, Student-t summaries
audit_and_diagnostics.py	Re-checks every summary against the integer error counts, then regenerates the paired BER contrasts, the α diagnostics and the zero-error upper bounds. It also runs an independent unit-vector check of the receiver-yaw geometry
make_figure.py	Regenerates Fig. 1 (vector PDF + 350-dpi PNG) from the summary CSV
apprc_run_level_results.csv	2,800 records: one per (scenario, operating point, run, method), with integer bit/block error counts
apprc_summary_results.csv	175 summaries: mean BER/BLER with pointwise 95% Student-t intervals across 16 runs
apprc_simulation_parameters.csv	All fixed simulation parameters and the base seed
paired_ber_contrasts.csv	Paired APPRC-minus-baseline BER differences with 95% intervals (common run indices)
pilot_alpha_diagnostics.csv	Distribution of the APPRC shrinkage coefficient α versus pilot count, with its analytic upper bound
zero_error_upper_bounds.csv	One-sided 95% upper bounds for operating points with zero observed errors
model_and_tail_checks.json	Model constants: branch variances at ρ_b = 12, fixed-shrinkage bias, α bound, finite-moment bound
environment.json	Exact software versions used to produce the archived results
Figure_1_Revised.pdf / .png	Fig. 1 of the letter
requirements.txt	Python dependencies
CITATION.cff, LICENSE	Citation metadata and MIT license
Requirements

Python ≥ 3.10 (results archived with Python 3.12.14, NumPy 2.3.5, pandas 2.2.3, SciPy 1.17.0, Matplotlib 3.10.8, PyMuPDF 1.26.6).

bash
pip install -r requirements.txt
Reproducing the results

Run from the repository root:

bash
# 1. Regenerate all 2,800 run-level records and 175 summaries (about 15 s on a laptop)
python apprc_reproducible_simulation.py .

# 2. Verify the records and regenerate the paired contrasts, alpha diagnostics and zero-error bounds
python audit_and_diagnostics.py

# 3. Regenerate Fig. 1
python make_figure.py

Step 2 ends with PASS: all summaries, integer counts, paired contrasts, alpha bounds, zero-error bounds and independent yaw geometry.

The simulator seeds every run deterministically from base_seed = 271828. Steps 1 and 2 reproduce the archived CSV files byte-for-byte. We checked this with Python 3.13, NumPy 2.5 and pandas 3.0 as well as with the archived environment. To keep the archived files untouched, write to another folder instead, e.g. python apprc_reproducible_simulation.py out/.

Simulation setup
Parameter	Value
Branches K	4, axes β = (−30°, −10°, 10°, 30°)
Field of view Ψc	40°
Lambertian order m	1
LOS jitter θ	N(0, (8°)²)
Solar azimuth φs, exponent r	30°, 8
Peak background/thermal ratio ρb	12 (primary); swept 0–20
Pilots Np	4 (primary); swept 4–16
Payload	256 OOK bits per packet
Statistics	16 independent runs × 500 packets = 2.048 × 10⁶ bits per point
Reference SNR	γ₀ = A²/2, swept 4–18 dB

Scenarios (scenario column): primary_snr (SNR sweep), pilot_sweep (Np at 16 dB), rho_sweep (background imbalance at 16 dB), yaw_robustness (receiver-only yaw δ ~ N(0, (8°)²), 10–18 dB).

Combiners compared: Equal-noise MRC, Raw residual MRC, Floor MRC (variance floored at 0.25τ), Fixed shrinkage (α = 0.5), Moment-MSE shrinkage, APPRC, and Oracle MRC (true gains and variances). All practical methods share the same pilots, clipped gain estimates and decision threshold. The fixed constants are not tuned per SNR.

Statistical notes
BER/BLER intervals are pointwise 95% Student-t intervals over the 16 run-level estimates (15 degrees of freedom). Bits within a packet are not treated as independent observations.
Paired contrasts use common run indices and are not adjusted for multiple comparisons. An interval that contains zero does not establish equivalence.
When a point has zero observed errors, its t-interval collapses to [0, 0]. zero_error_upper_bounds.csv reports the one-sided 95% bound 1 − 0.05^(1/N_blocks) instead. In Fig. 1 such points are drawn at 0.5/N_bits purely for log-scale display.
Key results (4 pilots, ρb = 12, 16 dB)
APPRC BER 8.291 × 10⁻⁴ (95% CI [7.426, 9.156] × 10⁻⁴): 61.6% below raw residual MRC and 46.6% below equal-noise MRC.
Fixed 0.5 shrinkage is 4.7% better than APPRC at this point. At 18 dB the paired difference is not significant.
APPRC's mean α rises from 0.391 (4 pilots) to 0.740 (16 pilots), so it pools less as training gets longer. It needs no re-tuning of a fixed coefficient.
