# Playing with Physika

**Live site:** https://nirbaan13.github.io/playing-with-physika/

An interactive physics notebook built in vanilla HTML, CSS, and JavaScript. I started this project to challenge common pop-science explanations of quantum mechanics and relativity by simulating the actual equations from the original experiments directly in the browser.

## Simulations

1. **Double-Slit Experiment: Sensor vs. Myth** (`simulations/double-slit/`)
   - Inverse-CDF Monte Carlo sampling of the partial-decoherence interference distribution $P(y) = P_A + P_B + 2V\sqrt{P_A P_B}\cos\Delta\phi$ with $V = \sqrt{1 - D^2}$.
   - Tests the "human observer" myth against real physical which-path coupling (Bach et al. 2013; Dürr, Nonn & Rempe 1998; Buks et al. 1998).
2. **How a Quantum Sensor Interferes** (`simulations/sensor-interaction/`)
   - Mode 1: Probe-photon scattering (Feynman's microscope) varying $\lambda_{\text{probe}} / d$.
   - Mode 2: Zero-kick orthogonal polarization tagging ($V = \cos\theta$, $D = \sin\theta$).
3. **Entanglement & No-Signaling** (`simulations/entanglement/`)
   - Spin-singlet $|\Psi^-\rangle$ No-Communication Theorem test (local flip & angle rotation vs. 50/50 marginal statistics).
   - Live CHSH Bell inequality test ($S \le 2$ vs. $2\sqrt{2}$) and Ekert (1991) E91 eavesdropper detection.
4. **Special Relativity** (`simulations/special-relativity/`)
   - Interactive light clock, Lorentz length contraction, and relativistic Doppler redshift.
5. **Why Some Light Can Never Reach Earth** (`simulations/cosmic-horizon/`)
   - Midpoint numerical integration of the flat $\Lambda$CDM Friedmann equation using Planck 2018 parameters ($H_0 = 67.4\text{ km/s/Mpc}$, $\Omega_\Lambda = 0.685$) and Davis & Lineweaver (2004) cosmological horizons.
6. **Gravity Without the Rubber Sheet** (`simulations/curved-spacetime/`)
   - Schwarzschild gravitational time dilation ($\sqrt{1 - r_s/r}$) and the 1919 Eddington solar eclipse light-deflection test.

## Running Locally

No build step or external framework is required:

```bash
python3 -m http.server 8000
```
