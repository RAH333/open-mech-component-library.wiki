# Kinematic Synthesis, Degrees of Freedom & 4-Bar Linkages

Before running finite element stress analysis on moving machinery, every mechanism in `kinematics/` is verified for mobility, continuous rotation capability, and smooth force transmission.

---

## 1. Gruebler’s Planar Mobility Equation
For a planar linkage with $n$ total links (including the fixed ground frame), $j_1$ lower pairs (1-DOF revolute or prismatic joints), and $j_2$ higher pairs (2-DOF gear or cam contacts):

$$F = 3(n - 1) - 2j_1 - j_2$$

* **Standard 4-Bar Chain ($n = 4, j_1 = 4, j_2 = 0$):** $F = 3(3) - 2(4) = 1\text{ DOF}$ (a single motor input drives the entire mechanism deterministically).

## 2. Grashof’s Law (Continuous Crank Rotation)
Let $s$ be the shortest link, $l$ be the longest link, and $p, q$ be the remaining two links:

$$s + l \le p + q$$

* When satisfied and the shortest link ($s$) is adjacent to the fixed frame, the mechanism operates as a **Crank-Rocker** capable of full $360^\circ$ input rotation without locking.

## 3. Transmission Angle ($\mu$) Quality Check
The transmission angle $\mu$ between the coupler ($L_3$) and output rocker ($L_4$) governs mechanical efficiency and prevents jamming near dead-center positions:

$$\cos(\mu) = \frac{L_3^2 + L_4^2 - (L_1 \mp L_2)^2}{2 \cdot L_3 \cdot L_4}$$

* **Best Practice:** Keep $40^\circ \le \mu \le 140^\circ$ across the full crank cycle to avoid excessive bearing pin loads.
