# Machine Elements: Analytical Sizing & 3D Parametric Modeling

Every component script in `components/` calculates classical analytical stress and stiffness first, generates a watertight 3D `.step` model, and verifies safety factors automatically.

---

## 1. Helical Compression Springs (`components/01_helical_spring.py`)

### Key Design Parameters
* **Wire Diameter ($d$):** $4.0\text{ mm}$
* **Mean Coil Diameter ($D$):** $32.0\text{ mm}$
* **Active Coils ($N_a$):** $8$
* **Material:** ASTM A228 Music Wire ($G = 79,300\text{ MPa}$, $\sigma_y = 1,450\text{ MPa}$)

### Governing Equations
1. **Spring Index ($C$):**
   $$C = \frac{D}{d}$$
2. **Wahl Curvature & Direct Shear Factor ($K_w$):**
   $$K_w = \frac{4C - 1}{4C - 4} + \frac{0.615}{C}$$
3. **Spring Rate ($k$):**
   $$k = \frac{G \cdot d^4}{8 \cdot D^3 \cdot N_a}$$
4. **Maximum Shear Stress ($\tau_{\max}$):**
   $$\tau_{\max} = K_w \frac{8 \cdot F \cdot D}{\pi \cdot d^3}$$

---

## 2. Involute Spur Gears (`components/02_involute_spur_gear.py`)

### Key Design Parameters
* **Module ($m$):** $2.5\text{ mm}$ | **Teeth ($z$):** $24$ | **Pitch Circle Diameter ($PCD$):** $60.0\text{ mm}$
* **Face Width ($b$):** $20.0\text{ mm}$ | **Pressure Angle ($\alpha$):** $20^\circ$

### Governing Equations
1. **Tangential Transmitted Load ($F_t$):**
   $$F_t = \frac{2 \cdot T}{PCD}$$
2. **Lewis Tooth Root Bending Stress ($\sigma_b$):**
   $$\sigma_b = \frac{F_t}{b \cdot m \cdot Y}$$
   *(where $Y = 0.337$ is the Lewis Form Factor for $z = 24$ teeth at $20^\circ$ pressure angle).*
