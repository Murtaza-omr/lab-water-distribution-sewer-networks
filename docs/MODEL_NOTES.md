# LAB 70 — Model notes / ملاحظات النموذج

المطور مرتضى / Developer Mortada · Developer: MURTAZA

Educational only — not network design, not EPANET/SWMM, not code compliance,
not construction. تعليمي فقط.

## Equations
1. Demand/storage: P=P₀(1+r)ⁿ; Qavg=P·q/86400 [L/s]; Qmaxday=Qavg·fMD;
   Qpeak=Qavg·fPH; Veq=feq·Vmaxday; Vfire=Qfire·tfire; Vem=fem·Vmaxday.
   Simplified educational sizing — **not a design standard**; fire flow is a
   user input, **not a code value**.
2. Pipe: HW hf=10.67·L·Q^1.852/(C^1.852·D^4.87); DW hf=f(L/D)V²/(2g);
   Colebrook 1/√f=−2log₁₀(ε/(3.7D)+2.51/(Re√f)) iterated; laminar f=64/Re
   below Re 2300; p_down=ρg(HGL_up−hf,DW−z_down).
3. Hardy–Cross: clockwise positive A→B→C→D→A; h=r|Q|^0.852·Q,
   r=10.67L/(C^1.852 D^4.87); ΔQ=−Σh/(1.852Σ|h/Q|) with a zero-flow guard
   (|Q|≤1e-12 terms skipped); iterate ≤60 until |Σh|<1e-4 m. Initial flows
   satisfy continuity (demands B=Q₁−Q₂, C=Q₂−Q₃, D=Q₃−Q₄, supply
   A=Q₁−Q₄); the uniform correction preserves continuity.
4. Pump/tank: Qop=√((H₀−Hstatic)/(a+K)) only if H₀>Hstatic, else explicit
   no-intersection; Phyd=ρgQH, Pshaft=Phyd/η; **simplified** NPSHa =
   Hatm−Hvap−Hlift−hsuction (no entrance/strainer losses, no real curve);
   tfill=V/(Qin−Qout) if positive else never fills; tdrain symmetric.
5. Chlorine: kT=k₂₀·θ^(T−20) (educational), t=Vpipe/Q, C=C₀e^(−kT·t),
   CT=C·t[min] — **NOT disinfection credit**; flushing V=N·Vpipe,
   Qflush=A·vtarget, t=V/Qflush.
6. Sewer: θ=2acos(1−2d/D); A=D²/8(θ−sinθ); P=Dθ/2; R=A/P;
   V=(1/n)R^(2/3)S^0.5; Q=VA. Q/Qfull peaks ≈1.0757 at d/D≈0.938; target
   solve by bisection on (0,0.938] returns the **lower root** and says so in
   the two-root region (1<target≤1.0757); above the max: honest no-solution.
   Self-cleansing threshold is an educational user input.
7. I/I & wet well: Qpeak,wet=DWF·fpeak+qinf·Lsewer; tfill=V/Qin;
   tdrain=V/(Qpump−Qin) only if Qpump>Qin, else never drains;
   starts/h=3600/(tfill+tdrain).
8. CSV: exact header `time_h,demand_m3h,pressure_kpa`, BOM + quoted fields,
   strict numeric syntax, strictly increasing time, demand/pressure ≥0,
   2–5000 data rows; any bad row rejects the whole file (bilingual reason).
   Built-in sample is **SYNTHETIC**, labelled in UI and exports.

## Limits
One steady loop (no valves/pumps/tanks inside, no extended-period or
water-quality network simulation), one circular sewer at uniform flow (no
sediment, air, surcharge or unsteady routing), I/I from entered factors (no
rainfall model), storage/NPSHa/CT simplifications above. Always verify with
a licensed engineer, site data and local standards.

## References
Chin, *Water-Resources Engineering*; Walski et al., *Water Distribution
Modeling*; Metcalf & Eddy/AECOM, *Wastewater Engineering*; Butler & Davies,
*Urban Drainage*; EPA EPANET 2.2 / SWMM manuals (conceptual reference only);
Colebrook (1939); Manning formula.
