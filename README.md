<img src="assets/icon.svg" width="64" height="64" alt="">

# highschool_physics_animations

Created in [T3 Code](https://t3.codes).

Animations for physics, biology and chemistry. Each subject has its own folder (`physics/`, `biology/`, `chemistry/`), with one folder per animation holding a single self-contained `index.html` and a `meta.json`. Open the HTML file directly in a browser; no build step or internet connection is needed.

Chapters are numbered in Cambridge International AS & A Level order: 9702 for physics, 9700 for biology and 9701 for chemistry.

## Physics

### 1 Mechanics

- 1.1 [Projectile motion](physics/projectile-motion/index.html): u_x = u cos θ, u_y = u sin θ, a_y = −g; drag the ledge to set its height (up to "very high"), with velocity–time graphs and an optional air-resistance comparison for a tennis ball or a steel ball
- 1.2 [Collisions on a track](physics/collisions/index.html): m_A·u_A + m_B·u_B = m_A·v_A + m_B·v_B; elastic, stick together or spring released, with equal and opposite contact forces, momentum against time, and momentum and kinetic energy before and after
- 1.3 [Glancing collision](physics/glancing-collision/index.html): east and north momentum conserved separately; an elastic off-centre collision of two pucks, B dragged to set the offset, with velocity components, angles and the momentum triangle

### 2 Electricity

- 2.1 [Drift speed](physics/drift-speed/index.html): I = nAvq; electrons drift through a wire past a cross-section, the swept volume Avt is counted, A is set by dragging the wire, copper or a semiconductor, with optional thermal motion

### 3 Wave

- 3.1 [Traveling wave: period, wavelength and phase](physics/traveling-wave/index.html): y = A·sin(2π/T·t − 2π/λ·x)
- 3.2 [Interference of two sources](physics/interference/index.html): y = A₁·sin(2π/T·t − 2π/λ·r₁) + A₂·sin(2π/T·t − 2π/λ·r₂ − φ₀)
- 3.3 [Stationary wave: fixed–fixed and fixed–open](physics/standing-wave/index.html): y = A·sin(2π/T·t − 2π/λ·x) + A·sin(2π/T·t − 2π/λ·(2L − x) + π)
- 3.4 [Stationary wave - resonance](physics/resonance/index.html): two strings side by side, each with its own n; whole-number n builds up a stationary wave, other n stays small
- 3.5 [Plane polarisation](physics/polarisation/index.html): A = A₀·cos θ, I = I₀·cos² θ; rotate the polariser and plot A and I against θ; an unpolarised source sends 24 pulses 15° apart and averages to I₀/2, then keeps sending pulses at random whole-degree angles while speeding up to 2×; starts with the unpolarised source and no polariser in the beam; a Polariser toggle puts it in or takes it out to compare
- 3.6 [Polariser and analyser](physics/polariser-analyser/index.html): I₁ = I₀·cos² θ₁, I₂ = I₁·cos²(θ₂ − θ₁); two filters that can each be turned, with plane-polarised or unpolarised light
- 3.7 [Doppler effect](physics/doppler/index.html): f_o = f_s·v/(v ∓ v_s); a siren drives past a listener, with the wavelength ahead and behind and the frequency heard against time
- 3.8 [Diffraction at a gap](physics/diffraction/index.html): ripple tank with adjustable λ and a fixed 4 cm gap; maximum diffraction at λ = a, "Full diffraction" for λ > a with less energy getting through
- 3.9 [Double slit and diffraction grating](physics/double-slit-grating/index.html): x = λD/a and d sin θ = nλ; fringes on a screen with point P's path difference, grating orders at their true angles and white-light spectra
- 3.10 [Reading a CRO](physics/cro/index.html): T = divisions × time-base, f = 1/T, V = divisions × y-gain; time-base and y-gain knobs, snapping markers, sine/square/triangle input, time-base off, and a hidden input for practice
- 3.11 [Speed of sound with a two-beam CRO](physics/speed-of-sound/index.html): v = fλ; switch the speaker on and the sound travels down the bench, reaching the microphone after a short delay, and the CRO's spot, sweeping on the same slowed clock, starts the Y2 wave where it arrives; drag the microphone along a metre rule until the Y1 (signal generator) and Y2 (microphone) traces come back into phase, mark each position, and the wavelength and speed are worked out from the marks
- 3.12 [Refraction and total internal reflection](physics/refraction/index.html): n₁ sin θ₁ = n₂ sin θ₂, n = c/v, sin C = 1/n; drag the ray box onto a rectangular or semicircular block of glass, water or diamond, with the reflected and refracted shares of the light; optional wavefronts slow down in the block, and zooming in on them shows broad wavefronts bending at the surface
- 3.13 [Pulse-echo scan](physics/pulse-echo/index.html): 2d = vt, λ = v/f; pulses of N cycles go into soft tissue and the echoes from two boundaries and a small object are plotted on an A-scan with the same depth scale; drag the boundaries closer than half the pulse length and their echoes merge, or shrink the object below λ and its echo fades

### 4 Nuclear physics

- 4.1 [Alpha scattering](physics/alpha-scattering/index.html): α particles scatter from gold foil onto a zinc sulfide screen. Click the foil to follow particles past one nucleus, then zoom out to watch particles pass between and around two nuclei. Fast mode runs at 1000× in the experiment and 100× in the two-nucleus view.

### 5 A2-Level

- 5.1 [p–V cycles and the first law](physics/pv-cycles/index.html): ΔU = q + W, W = −pΔV, pV = nRT; gas in a cylinder goes round a p–V cycle (a fall in pressure at constant volume, an expansion at constant pressure and an isothermal return, or a rectangle), with the work shown as the area under each stage and inside the loop, and W, q and ΔU tabulated for a monatomic ideal gas so ΔU adds up to zero round the cycle
- 5.2 [Hand rules](physics/hand-rules/index.html): F = BIL sin θ, E = BLv; the left-hand rule on a wire turned to any angle across a field (fingers along the current, flux into the palm, thumb along the force), the right-hand rule on a rod pushed along rails (fingers along the induced current, thumb along the motion), and the right-hand grip rule for a straight wire and a solenoid, with a thumbs-up right hand drawn beside it and its curl and thumb arrows coloured like the field or current they stand for; the hand turns over to show its back when the field comes out of the page, and can be hidden
- 5.3 [Hall effect](physics/hall-effect/index.html): V_H = BI/(ntq); the Hall voltage builds up until qE = Bqv, with electrons or holes as charge carriers, B and n adjustable, and d and t changed by dragging the slab
- 5.4 [Cyclotron](physics/cyclotron/index.html): r = p/BQ, f = BQ/2πm; a proton, deuteron or α particle spirals out through two dees in a field into the page, gaining QV at each crossing of the gap while the alternating p.d. keeps time with it, then leaves past a deflector; on one fixed slow-down a stronger field or lighter particle turns visibly faster, and a DC supply shows the particle losing on the way back what it gained, so it never spirals out
- 5.5 [Cloud chamber](physics/cloud-chamber/index.html): r = p/BQ, p = BQr; α, β⁻ and β⁺ sources, γ → e⁻ + e⁺ and Λ⁰ → p + π⁻ leave droplet trails in a field into or out of the page; click a track to fit its circle and work out its momentum in kg m s⁻¹ and MeV/c, with the charge and baryon number checks
- 5.6 [Alternating current: r.m.s., rectification and smoothing](physics/alternating-current/index.html): I_r.m.s. = I₀/√2, ⟨P⟩ = ½P₀, τ = RC; a lamp on a.c. flickers beside one on the steady current I_r.m.s., with the power graph's peaks above the mean filling its troughs, for a sine or square wave; then half-wave and bridge rectifiers with the conducting diodes lit and the current shown going round, and a smoothing capacitor whose C and load R set the ripple
- 5.7 [Emission and absorption line spectra](physics/line-spectra/index.html): hf = E₁ − E₂, E_n = −13.6 eV/n²; electrons in hydrogen drop between levels n = 1 to 6 and each photon lands on a spectrum running from ultraviolet through visible to infrared, or white light passes cool gas and loses the same wavelengths; electrons lifted to n = 2 can absorb a second photon, so both the ultraviolet and the visible absorption lines appear, with a note on why that is a simplification; click two levels to pick a transition and work out its frequency and wavelength
- 5.8 [Ultrasound imaging](physics/ultrasound-imaging/index.html): Z = ρc, I_R/I₀ = (Z₁ − Z₂)²/(Z₁ + Z₂)², I = I₀e^(−μx); drag the probe along the skin over fat, muscle, a kidney and a bone, and a B-scan builds up beside the A-scan of the line under the probe; without gel the air reflects almost everything
- 5.9 [X-ray tube](physics/xray-tube/index.html): eV = hc/λ_min, P = VI; electrons from a heated filament speed up across the tube and hit a tungsten target, which mostly heats up while a few X-ray photons leave through the window; the spectrum builds up from the photons, starting at λ_min, with tungsten's Kα and Kβ lines above 69.5 kV; the accelerating p.d. moves λ_min while the tube current only changes how much there is
- 5.10 [PET scanning](physics/pet-scanning/index.html): E = m_ec², x = cΔt/2; FDG made with fluorine-18 is taken up by a brain slice, most by a tumour; one event at a time (slowed 10⁹×) a positron from β⁺ decay annihilates with an electron, two 0.51 MeV photons leave in opposite directions and reach detectors A and B in the ring, and the difference in their arrival times places the annihilation along the line A–B; a fast mode builds up the image of the tracer concentration

## Biology

### 1 Cell structure

## Chemistry
