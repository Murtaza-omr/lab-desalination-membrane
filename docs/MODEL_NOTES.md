# Model notes — LAB 47 Desalination & Membrane Engineering Lab

Educational simplified/approximate models only. Nothing here is desalination
plant design, a safety assessment, code/permit compliance, or a substitute
for a licensed engineer, pilot data, or manufacturer projection software.
المطور مرتضى / Developer Mortada.

## ملخص بالعربية
كل النماذج تعليمية مبسّطة/تقريبية موسومة: TDS كمكافئ NaCl وضغط فان هوف
التناضحي تقريبي؛ Cp من رفض ملحوظ تقريبي وCb موازنة (دقيقة فقط ضمن التقريبات)؛ استقطاب
تركيز مقترن بغشاء رقيق وk ثابت مدخل؛ تلوث بمقاومة مجمعة ونمو Rf خطي موسوم؛
NF/UF/MF بمسام أسطوانية هاغن–بوازوي ورفض لوجستي تجريبي؛ ED بمكافئ NaCl
وتيار حدي تقريبي؛ MED مرتبة مقدار بGOR مدخل ومساحة تقريبية جداً؛ تصريف
بخلط كامل فقط. ليست تصميم محطة ولا سلامة ولا مطابقة كود.

Constants: R = 8.314462618 J/(mol·K), F = 96485.33212 C/mol,
M(NaCl) = 58.44 g/mol. Flux LMH = L/(m²·h); 1 bar·m³/h = 1/36 kW.

## 1. Reverse osmosis RO
C [mol/m³] = TDS [mg/L = g/m³] / 58.44 (NaCl-equivalent only).
π ≈ 2φCRT/10⁵ bar (van't Hoff, **labelled approximation**; φ input, default
0.93; real seawater needs activity/ion-specific models — e.g. Pitzer — and
divalent scaling chemistry is absent). Cp ≈ (1−rej)·Cf (observed-rejection
**approximation**). Cb = (Cf − R·Cp)/(1−R) is a mass balance, exact only
within that approximation. Cfb is the log-mean feed–brine concentration,
computed stably near Cb≈Cf as m·x/atanh(x), x=(Cb−Cf)/(Cb+Cf), m=(Cb+Cf)/2
(series for small x).
NDP = Pf − Pp − (π(Cfb) − π(Cp)) − ΔP/2; Jw = A·NDP (solution-diffusion
form, no temperature correction of A, no element/stage distribution).
Area = Qp·1000/Jw; elements = ceil(area/element area).
P_pump = Pf·Qf/(36η_pump) kW; P_ERD = η_ERD·(Pf−ΔP)·Qb/36 kW;
SEC = (P_pump − P_ERD)/Qp. Ideal thermodynamic minimum
SEC_min ≈ πf·(−log1p(−R)/R)/36 kWh/m³ (**labelled ideal approximation**,
reversible, NaCl-equivalent πf; R→0 limit πf/36 via series). Max osmotic
recovery R_max ≈ 1 − πf/(Pf − Pp − ΔP) (**labelled approximation** neglecting
Cp and polarization); undefined (null/— with warning) when Pf−Pp−ΔP≤0 or
the result would exceed 100%; a negative value is shown only with an explicit
impossible-recovery warning. ERD efficiency 0% (no ERD) is valid.
NDP ≤ 0 ⇒ Jw/area/elements/SEC undefined (shown —), never negative; SEC below
the approximate thermodynamic minimum also warns.
Reference check (defaults: Cf 35000 mg/L, R 45%, Pf 60 bar, Pp 0, A 1.0
LMH/bar, rejection 99.5%, ΔP 2 bar, η 85%/95%, Qp 100 m³/h, 25 °C, φ 0.93,
element 37 m²): πf = 27.61 bar, Cp = 175 mg/L, Cb = 63,493 mg/L,
Cfb = 47,841 mg/L, π(Cfb) = 37.75 bar, NDP = 21.39 bar, Jw = 21.39 LMH,
area = 4,675 m², elements = 127, Qf = 222.2, Qb = 122.2 m³/h,
pump = 435.7 kW, ERD = 187.1 kW, SEC = 2.487 kWh/m³,
SEC_min ≈ 1.019 kWh/m³, R_max ≈ 52.4%.

## 2. Concentration polarization (film theory)
Coupled film theory: (Cw−Cp)/(Cfb−Cp) = exp(Jw/k) ≡ CP together with
Cp = B·Cw/(Jw+B) = α·Cw, α=B/(Jw+B), solved analytically as
Cw = CP·Cfb/(1+α(CP−1)), Cp = α·Cw, using live Jw/Cfb from section 1; k and B
are user inputs (k is **not** computed from channel/spacer hydrodynamics).
Intrinsic rejection 1−Cp/Cw; observed vs Cfb 1−Cp/Cfb. This Cp differs
methodologically from section 1 Cp. Warning above CP 1.3, stronger above 1.5; plausibility warnings also fire
for huge salt permeability B (>1 LMH for a typical RO membrane) and for
collapsed intrinsic rejection (<95%), even when Cp,implicit still stays
below Cfb (no negative observed rejection).
exp(Jw/k) overflow (tiny k) ⇒ CP/Cw/Cp undefined (null/—) with warning.
Reference check (k = 90 LMH, B = 0.05 LMH, defaults above): CP = 1.268,
Cw = 60,639 mg/L, Cp,implicit = 141.4 mg/L, intrinsic rejection 99.767%,
observed vs Cfb 99.704%.

## 3. Membrane fouling (resistances in series)
J[LMH] = NDP[bar]·10⁵/(μ[mPa·s]·10⁻³·(Rm+Rf)[×10¹⁴/m]·10¹⁴)·3.6×10⁶, at live
section-1 NDP. Decline = Rf/(Rm+Rf) (exact within the model). Required NDP for
target flux = (J_target[LMH]/3.6×10⁶)·μ[mPa·s]·10⁻³·(Rm+Rf)[×10¹⁴/m]·10¹⁴/10⁵
bar; approximate hydraulic feed pressure ≈ NDP_req + Pp + (πfb−πp) + ΔP/2
(inverting section-1 NDP = Pf − Pp − (πfb−πp) − ΔP/2; Pp from section 1).
Cleaning removes an input fraction of Rf; lost-flux recovery =
(J_after − J_fouled)/(J_clean − J_fouled). Time to the required-NDP limit
(same NDP basis) assumes **labelled linear Rf growth** at an input rate:
Rf,max[×10¹⁴/m] = NDP_lim[bar]·10⁵/(μ[mPa·s]·10⁻³·(J_target[LMH]/3.6×10⁶))/10¹⁴
− Rm[×10¹⁴/m], t = (Rf,max−Rf)[×10¹⁴/m]/(growth[×10¹²/m/day]·10⁻²).
Single lumped resistance: no cake/pore-blocking/adsorption mechanism, no
compaction, no cleaning chemistry.
Reference check (Rm 3×10¹⁴ /m, Rf 1×10¹⁴ /m, μ 0.89 mPa·s, J_target 20 LMH,
cleaning 80%, growth 2×10¹² /(m·day), required-NDP limit 25 bar): J_fouled = 21.63 LMH,
J_clean = 28.84 LMH, decline = 25.0%, NDP_req = 19.78 bar,
J_after = 27.04 LMH, lost-flux recovery = 75.0%, NDP_req = 19.78 bar,
approx. feed pressure ≈ 58.4 bar (Pp = 0 at defaults), time to required-NDP limit (25 bar)
≈ 52.8 days. (The 19.78 bar figure is required NDP, not feed TMP.)

## 4. NF/UF/MF (labelled approximations)
Hagen–Poiseuille cylindrical pores (**labelled**; straight pores, constant
porosity/tortuosity; real membranes have pore-size distributions, charge,
adsorption, polarization). Permeability[LMH/bar] =
ε·(r[nm]·10⁻⁹)²·10⁵/(8·μ[mPa·s]·10⁻³·τ·δ[µm]·10⁻⁶)·3.6×10⁶, computed
directly so it stays defined at ΔP=0 (where J = permeability·ΔP[bar] = 0).
Empirical logistic rejection R ≈ 1/(1 + (1/9)(MWCO/MW)^s) (**labelled
empirical**, = 90% at MW = MWCO by construction; not DSPM, not a measured
MWCO). Process class by pore diameter 2r is an approximate teaching guide
(<1 nm RO/NF dense, 1–2 NF, 2–100 UF, 100–10,000 MF, beyond MF particle
filtration).
Reference check (r 1 nm, ε 30%, δ 0.2 µm, τ 2, ΔP 5 bar, μ 0.89 mPa·s,
MW 500 Da, MWCO 300 Da, s 2): J = 189.6 LMH, permeability 37.92 LMH/bar,
rejection 96.15%, class NF range.

## 5. Electrodialysis ED
NaCl-equivalent only. ṅ = Q·ΔTDS/(58.44·3600) mol/s;
I = zFṅ/(Nξ), z = 1, ξ input current efficiency; P = N·V_pair·I; SEC = P/Q.
Limiting current density i_lim[A/m²] ≈ F·D[×10⁻⁹ m²/s]·10⁻⁹·C[mol/m³]/
(δ[µm]·10⁻⁶·(t_m−t_s)) (**labelled approximation**), shown both for mean
diluate C and for outlet (product) C; warnings use the conservative outlet
limit (product TDS 0 ⇒ outlet limit 0). Identical cell pairs; no water/co-ion
transport or scaling. Warning above 80% and 100% of the outlet i_lim.
Reference check (Q 10 m³/h, 3000→500 mg/L, N 200, ξ 90%, 0.8 V/pair,
area 1 m², D 1.6×10⁻⁹ m²/s, δ 100 µm, t_m 0.95, t_s 0.45): salt removed
25 kg/h, I = 63.70 A, stack 160 V, P = 10.19 kW, SEC = 1.019 kWh/m³,
i = 63.7 A/m², i_lim,mean ≈ 92.5 A/m² (68.9%), i_lim,outlet ≈ 26.4 A/m²
(241% — above the conservative outlet limit, so the default case warns).

## 6. MED (labelled simplified, order of magnitude)
Steam ≈ 1000/GOR kg/m³ (GOR is an **input**, not computed from stage
balances); thermal ≈ steam·λ/3600 kWh_th/m³; ΔT/stage ≈ (T_top − T_last)/N;
total area ≈ N·Q̇/(U·ΔT_stage) (**very approximate**, same duty per stage).
No heat losses, non-condensables, scaling/corrosion, or pumps.
Not MSF/MED design. Plausibility warnings (all exported): GOR much below or
above stage count, GOR outside 2–25, λ outside 1500–3000 kJ/kg, U outside
0.2–10 kW/(m²K), temperatures outside the usual MED range, low ΔT/stage.
Reference check (Q 100 m³/h, GOR 10, 12 stages, 70→40 °C, U 2.5 kW/(m²K),
λ 2330 kJ/kg): steam 100 kg/m³, thermal 64.72 kWh_th/m³, steam 10 t/h,
duty 6.47 MW, ΔT/stage 2.5 K, area ≈ 12,427 m², specific area
5.18 m²/(m³/day).

## 7. Brine and discharge mixing
Live Qb/Cb from section 1. Concentration factor Cb/Cf.
C_mix = (Qb·Cb + Q_sea·C_sea)/(Qb + Q_sea) — complete-mixing mass balance,
exact only within section-1 approximations (dilution TDS 0 warns explicitly:
mixed TDS then comes from the brine alone). Salt discharge = Qb·Cb·24/10⁶ t/day.
No plume/dispersion, currents, ecology, or regulatory limits; establishes
neither environmental compliance nor a discharge permit.
Reference check (defaults + dilution 500 m³/h at 35000 mg/L): CF = 1.814,
C_mix = 40,597 mg/L, salt = 186.2 t/day, dilution ratio 4.09.

## 8. Flux/TMP CSV (strict)
Header exactly `time_h,flux_lmh` or `time_h,tmp_bar`. Every row exactly two
decimal numbers (scientific notation allowed), finite, time in [0, 10⁶] h
strictly increasing (duplicates rejected), value > 0 (flux ≤ 10⁶ LMH,
TMP ≤ 1000 bar). NaN/Infinity/text, underflow to zero (1e-999), extra/missing
cells, any quote character, a wrong/empty header, or pasted text/file over
5 MB reject the **whole** input with a (truncated) row-naming message —
nothing silently dropped, sorted, clamped or normalized. Underflow is
rejected only for a non-zero mantissa (1e-999); 0e999 is exactly zero.
Limit 10,000 rows, minimum 3. The synthetic tag is decided by comparing
the parsed points (kind + numeric time/value pairs) with the labelled
sample, not by raw text — so CRLF line endings, a BOM, trailing blank
lines, or formatting such as 25.0 for 25 still keep the synthetic tag. A partly incomplete fit (RMSE/R²/half-life non-finite or undefined,
shown as —) warns in the CSV status instead of claiming a clean success
(the warning itself makes no export-blocking claim; export blocking is
governed by section 9), and an
outlier/extreme fit gets a documented clipped chart scale. Fit by log-linear least squares:
flux J = J0·exp(−kt), TMP = TMP0·exp(+kt); half-life/doubling = ln2/k when
k > 0 (else undefined); RMSE and R² in original units. The built-in sample
is **synthetic and labelled** in the UI, event log and exports
(`csv.synthetic: true`, `csv.source`); it is not a measurement. The fit
describes the supplied data only — not a membrane-life prediction.
Reference check (synthetic sample): J0 = 25.00 LMH, k = 0.004001 /h,
half-life = 173.3 h, RMSE = 0.0028 LMH, R² ≈ 1.00000.

## 9. Export
CSV (key,value,unit,source) / JSON of all current inputs and computed
results (plus CSV fit when analyzed), generated in the browser. Every value
carries a unit (dimensionless values say so) and a source; `valid` is true
only when inputs pass range validation and results are finite — it does not
mean the combination is physically realistic or design-valid. Export is
blocked when invalid or non-finite, and the exported `warnings` array
collects every visible warning from all sections (including CSV fit
warnings and plausibility warnings for >1e12 results / <1e-9 vanishing
physical inputs). Text values in
the CSV are sanitized against spreadsheet formula injection. Project-local
data is not sent to the Sabouna service; only general questions typed into
the assistant panel are POSTed to the Sabouna assistant endpoint. Local
project/live-data answers never enter the history sent with general
questions.
