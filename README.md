# Numerical Stability of Differential and Integral Approximations

[![Open In Colab](https://google.com)](https://google.com)
![License: MIT](https://shields.io)
![Python](https://shields.io)

**Wake Technical Community College — Honors Program Research Project**  
**Author:** Greesha Prasad  
**Faculty Mentor:** Dr. Congdon  

---

## Overview
Real-world lithium-ion battery monitors in electric vehicles and consumer electronics rely on low-cost sensors that often suffer from slow sampling rates and electrical noise. This applied mathematics research project tests how core **Calculus 1** operators behave when applied to **168 discharge cycles of NASA lithium-ion battery data (Cell B0005)** under degraded telemetry conditions.

## Honors Symposium Poster
![Honors Research Poster](G.Venkataprasad%20Honors%20Poster.png)

📄 **[Download Full-Resolution Honors Poster (PDF)](G.Venkataprasad%20Honors%20Poster%20(1).pdf)**

---


## Key Mathematical Findings
* **Definite Integration Acts as a Natural Stabilizer:** Left, Right, and Trapezoidal Riemann sums ($L_n, R_n, T_n$) track total capacity fade ($1.86\text{ Ah} \to 1.30\text{ Ah}$) accurately. Under random current noise ($\pm 20\text{ mA}$), positive and negative errors cancel across summation, keeping error at just **0.002%** even up to **90-second** sampling intervals.
* **Secant-Line Differentiation Amplifies Noise:** Approximating Incremental Capacity ($\frac{dQ}{dV}$) via finite secant slopes breaks down under imperfect hardware. Slowing sampling to **30 seconds** flattens and distorts the electrochemical peak ($3.485\text{ V}$) by **61.7%**, while tiny voltage noise ($\pm 10\text{ mV}$) along flat discharge plateaus drives $\Delta V_{\text{noisy}} \to 0$, producing unbounded derivative spikes ($\pm 50\text{ Ah/V}$).

---

## Repository Contents
* `Honors_Project.ipynb` — Complete Python & Calculus 1 analysis notebook (automatically downloads and processes the NASA battery dataset).
* `Honors_Poster.png` — Final 48" × 36" printed research poster presented at the WTCC Honors Fair.
* `LICENSE` — MIT Open-Source License.

## References
* **[SG07]** B. Saha and K. Goebel. *Battery Data Set*. NASA Prognostics Data Repository, NASA Ames Research Center, Moffett Field, CA, 2007.
* **[Blo05]** I. Bloom et al. *Differential voltage analyses of high-power, lithium-ion cells: 1. Technique and application*. Journal of Power Sources, 139:295–303, 2005.
