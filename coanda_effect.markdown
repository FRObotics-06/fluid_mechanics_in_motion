### Fluid Dynamics: Coanda Effect and Jet Levitation

***

| Coanda Effect & Jet Levitation | Our Levitation Apparatus |
| :----------------------------: | :----------------------: |
| The Coanda Effect describes the physical tendency of a moving fluid jet to stay attached to and follow the contour of a nearby curved surface rather than continuing in a straight line. When a lightweight sphere is placed in an upward air jet, velocity differences around the ball create static pressure differences governed by Bernoulli's equation, trapping the sphere stably in mid-air. | *(Apparatus Diagram / Photo)* |

***

**Coanda Effect & Bernoulli's Principle:**
Along a steady, incompressible, frictionless streamline, Bernoulli's equation relates static pressure ($P$), fluid velocity ($v$), and elevation ($z$):

$$P_1 + \frac{1}{2}\rho v_1^2 + \rho g z_1 = P_2 + \frac{1}{2}\rho v_2^2 + \rho g z_2$$

For air ($\rho \approx 1.20\text{ kg/m}^3$) flowing over small vertical distances ($\Delta z$ of a few centimeters), the hydrostatic elevation term ($\rho g \Delta z$) is negligible compared to dynamic pressure ($\frac{1}{2}\rho v^2$), simplifying Bernoulli's equation to:

$$P_1 + \frac{1}{2}\rho v_1^2 = P_2 + \frac{1}{2}\rho v_2^2$$

When a high-velocity air jet attaches to the curved surface of a ping-pong ball via the Coanda Effect, the fast-moving air along the ball's surface has a much lower static pressure than the surrounding still ambient air ($v_\infty = 0$, $P = P_\infty$). This Bernoulli pressure difference ($\Delta P = \frac{1}{2}\rho v^2$) both supports the ball vertically and creates a self-centering restoring force that pulls the ball back into the jet, enabling stable levitation even when the nozzle is tilted ($\theta \approx 30^\circ\text{--}45^\circ$).

***

## Project Description:
To demonstrate the Coanda Effect and Bernoulli's principle, we designed a compact, desk-friendly apparatus utilizing a low-voltage DC micro air pump, a 3D-printed converging nozzle, a pivoting protractor stand, and a standard ping-pong ball.

The micro air pump feeds air through flexible silicone tubing into a smooth converging nozzle ($D_{\text{inlet}} = 12\text{ mm} \rightarrow D_{\text{exit}} = 3.5\text{ mm}$), accelerating the flow into a steady upward jet. The nozzle is mounted on a 3D-printed pivoting base equipped with an angle indicator ($0^\circ\text{ to }60^\circ$) and thumb-screw detent pin, allowing students to tilt the nozzle systematically and measure the critical tilt angle ($\theta_{\text{max}}$) before the ball drops.

All governing relationships for the apparatus are derived directly from Continuity and Bernoulli's equation:

1. **Nozzle Acceleration (Continuity & Bernoulli's Equation):**
   As the cross-sectional area narrows from inlet ($1$) to exit ($2$), velocity increases ($\dot{Q} = A_1 v_1 = A_2 v_2$), and Bernoulli's equation gives the pressure drop driving the jet:

$$P_1 - P_2 = \frac{1}{2}\rho \left(v_2^2 - v_1^2\right)$$

2. **Vertical Equilibrium Height (Bernoulli Stagnation Pressure):**
   At the bottom of the ball, the upward jet decelerates toward a stagnation point ($v \rightarrow 0$), creating a localized high-pressure zone above ambient pressure ($\Delta P_{\text{support}} = \frac{1}{2}\rho v_{\text{local}}^2$). At equilibrium, this Bernoulli pressure acting over the ball's projected area ($A_{\text{proj}} = \frac{\pi}{4}D_{\text{ball}}^2$) balances the ball's weight ($W = m_{\text{ball}} g$):

$$F_{\text{upward}} = \left(\frac{1}{2}\rho v_{\text{local}}^2\right) A_{\text{proj}} = m_{\text{ball}} g$$

3. **Lateral Self-Centering & Restoring Force (Bernoulli Pressure Differential):**
   Comparing the fast-moving air stream attached to the ball ($v_{\text{jet}}$) to the stationary ambient air outside the jet ($v_\infty = 0$), Bernoulli's equation shows that static pressure on the jet-facing surface drops below atmospheric pressure:

$$P_{\text{surface}} + \frac{1}{2}\rho v_{\text{jet}}^2 = P_\infty + \frac{1}{2}\rho (0)^2 \implies \Delta P_{\text{lateral}} = P_\infty - P_{\text{surface}} = \frac{1}{2}\rho v_{\text{jet}}^2$$

   Acting over the effective lateral surface area ($A_{\text{eff}}$), this pressure differential generates the restoring force that keeps the ball centered:

$$F_{\text{restoring}} = \Delta P_{\text{lateral}} \cdot A_{\text{eff}} = \left(\frac{1}{2}\rho v_{\text{jet}}^2\right) A_{\text{eff}}$$

4. **Maximum Tilt Angle Before Dropping ($\theta_{\text{max}}$):**
   When the nozzle is tilted at angle $\theta$ from vertical, the lateral restoring force from Bernoulli's pressure differential must balance the sideways component of gravity ($W\sin\theta$). The ball drops when $\theta$ exceeds $\theta_{\text{max}}$:

$$\sin\theta_{\text{max}} = \frac{F_{\text{restoring, max}}}{W} = \frac{\left(\frac{1}{2}\rho v_{\text{jet}}^2\right) A_{\text{eff}}}{m_{\text{ball}} g}$$

***

**Video of Final Project**

*(Demonstration video showcasing air pump operation, measuring levitation height at 0° vertical alignment, tilting the nozzle to observe Coanda surface attachment, and finding the maximum tilt angle before the ball drops.)*

***

**Bill of Materials**

| Item | Quantity (Required) | Image of Part | Link | Price |
| ---- | :-----------------: | :-----------: | ---- | :---: |
| DC Micro Air Pump (5V/12V DC, 3–5 L/min) | 1 | | [Part](#) | $6.00 |
| 3D-Printed Nozzle & Pivoting Protractor Base | 1 set | | [Part](#) | $2.50 |
| Flexible Silicone Tubing (6mm ID, 1m) | 1 | | [Part](#) | $1.50 |
| Standard Ping-Pong Balls ($m \approx 2.7\text{ g}$, $D = 40\text{ mm}$) | 1 pack | | [Part](#) | $0.50 |
| **Total Price** | | | | **$10.50** |

***

## Construction of Levitation Stand

| Part Name | Quantity Needed |
| --------- | :-------------: |
| Pivoting Protractor Base | 1 |
| Converging Nozzle Body | 1 |
| Hose Barb Adapter (6mm ID) | 1 |
| Angle Pointer & Thumb-Screw Detent Pin | 1 |
| Zip File for All CAD Parts | 1 |

*All parts were modeled in SolidWorks and prepared for FDM 3D printing in PLA/PETG.*

## Construction / Assembly Details:
1. Print the 3D-printed protractor base, nozzle body, and hose barb adapter.
2. Insert the hose barb adapter into the bottom inlet of the converging nozzle body.
3. Attach the nozzle body to the pivoting protractor arm using an M4 bolt and thumb-screw detent pin.
4. Press-fit the flexible silicone tubing onto the barbed fitting and connect the opposite end to the DC micro air pump outlet.
5. Place the assembly on a flat desk, zero the angle indicator at $0^\circ$ (vertical), and connect the air pump to a 5V/12V power source.
6. Place the ping-pong ball directly above the nozzle orifice to initiate stable levitation.

***

## Experiment Results

### Test Parameters:
* **Air Flow Rate ($\dot{Q}$):** $3.6\text{ L/min} = 6.0 \times 10^{-5}\text{ m}^3/\text{s}$
* **Nozzle Inlet / Exit Diameter:** $D_1 = 12\text{ mm}$, $D_2 = 3.5\text{ mm}$ ($A_2 = 9.621 \times 10^{-6}\text{ m}^2$)
* **Air Density ($\rho_{\text{air}}$):** $1.20\text{ kg/m}^3$
* **Ping-Pong Ball Mass ($m_{\text{ball}}$):** $2.70\text{ g} = 0.0027\text{ kg}$ ($W = 0.0265\text{ N}$)
* **Ping-Pong Ball Diameter ($D_{\text{ball}}$):** $40\text{ mm} = 0.040\text{ m}$ ($A_{\text{proj}} = 1.257 \times 10^{-3}\text{ m}^2$)

### Summary Data Table:

| Test Case | Nozzle Angle ($\theta$) | Jet Exit Velocity ($v_2$) | Hovering Height ($z$) | Bernoulli Dynamic Pressure ($\frac{1}{2}\rho v_2^2$) | Levitation State |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 0° (Vertical) | 6.24 m/s | 35 mm | 23.3 Pa | Stable Vertical Hover |
| 2 | 15° Tilt | 6.24 m/s | 32 mm | 23.3 Pa | Stable Coanda Attachment |
| 3 | 30° Tilt | 6.24 m/s | 26 mm | 23.3 Pa | Stable Inclined Levitation |
| 4 | 45° Tilt (Critical) | 6.24 m/s | 18 mm | 23.3 Pa | Marginal Stability / Oscillating |
| 5 | 50° Tilt | 6.24 m/s | 0 mm (Dropped) | 23.3 Pa | Detached / Gravity Failure |

***

## **Coanda Effect Problems**

## **Math Questions:**

1. A micro air pump delivers air ($\rho = 1.20\text{ kg/m}^3$) at $\dot{Q} = 3.6\text{ L/min}$ through a converging nozzle with an inlet diameter $D_1 = 12\text{ mm}$ and exit diameter $D_2 = 3.5\text{ mm}$. Using Continuity and Bernoulli's equation, calculate the inlet velocity $v_1$, exit velocity $v_2$, and the gauge pressure $P_{1,\text{gauge}}$ at the nozzle inlet (assuming atmospheric pressure $P_2 = P_{\text{atm}}$ at the exit).

   **Answer:**
   $$ \dot{Q} = \frac{3.6\text{ L/min}}{60 \times 1000} = 6.0 \times 10^{-5}\text{ m}^3/\text{s} $$
   $$ A_1 = \frac{\pi}{4}(0.012\text{ m})^2 = 1.131 \times 10^{-4}\text{ m}^2 \implies v_1 = \frac{\dot{Q}}{A_1} = \mathbf{0.531\text{ m/s}} $$
   $$ A_2 = \frac{\pi}{4}(0.0035\text{ m})^2 = 9.621 \times 10^{-6}\text{ m}^2 \implies v_2 = \frac{\dot{Q}}{A_2} = \mathbf{6.24\text{ m/s}} $$
   $$ P_{1,\text{gauge}} = P_1 - P_2 = \frac{1}{2}\rho\left(v_2^2 - v_1^2\right) = \frac{1}{2}(1.20)\left(6.24^2 - 0.531^2\right) = \mathbf{23.2\text{ Pa}} $$

***

2. At vertical alignment ($\theta = 0^\circ$), a ping-pong ball ($m = 2.70\text{ g}$, $D = 40\text{ mm}$) hovers in equilibrium when the Bernoulli stagnation pressure beneath the ball balances its weight ($W = m g = 0.0265\text{ N}$). Using Bernoulli's equation ($\Delta P = \frac{1}{2}\rho v_{\text{local}}^2$), compute the required pressure difference $\Delta P_{\text{support}}$ and local air velocity $v_{\text{local}}$ at the hovering height.

   **Answer:**
   $$ A_{\text{proj}} = \frac{\pi}{4}(0.040\text{ m})^2 = 1.257 \times 10^{-3}\text{ m}^2 $$
   $$ \Delta P_{\text{support}} = \frac{W}{A_{\text{proj}}} = \frac{0.0265\text{ N}}{1.257 \times 10^{-3}\text{ m}^2} = \mathbf{21.1\text{ Pa}} $$
   $$ \Delta P_{\text{support}} = \frac{1}{2}\rho v_{\text{local}}^2 \implies 21.1 = \frac{1}{2}(1.20)v_{\text{local}}^2 \implies v_{\text{local}} = \sqrt{\frac{2(21.1)}{1.20}} = \mathbf{5.93\text{ m/s}} $$

***

3. When the nozzle is tilted, the air jet ($v_{\text{jet}} = 6.24\text{ m/s}$, $\rho = 1.20\text{ kg/m}^3$) creates a Bernoulli pressure drop relative to still ambient air ($\Delta P_{\text{lateral}} = \frac{1}{2}\rho v_{\text{jet}}^2$) across an effective lateral surface area $A_{\text{eff}} = 8.0 \times 10^{-4}\text{ m}^2$ on the ping-pong ball ($W = 0.0265\text{ N}$). Calculate the lateral restoring force $F_{\text{restoring}}$ and the maximum tilt angle $\theta_{\text{max}}$ before the ball drops.

   **Answer:**
   $$ \Delta P_{\text{lateral}} = \frac{1}{2}\rho v_{\text{jet}}^2 = \frac{1}{2}(1.20)(6.24)^2 = \mathbf{23.3\text{ Pa}} $$
   $$ F_{\text{restoring}} = \Delta P_{\text{lateral}} \cdot A_{\text{eff}} = (23.3\text{ Pa})(8.0 \times 10^{-4}\text{ m}^2) = \mathbf{0.0186\text{ N}} $$
   $$ \sin\theta_{\text{max}} = \frac{F_{\text{restoring}}}{W} = \frac{0.0186\text{ N}}{0.0265\text{ N}} = 0.702 \implies \theta_{\text{max}} = \arcsin(0.702) = \mathbf{44.6^\circ} $$

***

## **Conceptual Questions:**

1. How does Bernoulli's equation explain why the ping-pong ball stays trapped inside the air stream even when the nozzle is tilted?

   **Answer:**
   According to Bernoulli's equation ($P + \frac{1}{2}\rho v^2 = \text{const}$), faster-moving fluid has lower static pressure. Because the Coanda Effect keeps the high-speed air jet attached to the curved surface of the ball, the static pressure in the jet is lower than the surrounding stationary atmospheric air ($v = 0$). Whenever the ball shifts toward the edge of the jet, the higher ambient pressure on the outside pushes it back into the low-pressure center of the stream.

***

2. Why can the elevation term ($\rho g z$) in Bernoulli's equation be neglected in this air jet experiment?

   **Answer:**
   Because air has a very low density ($\rho \approx 1.20\text{ kg/m}^3$) and the vertical height changes across the nozzle and ball are only a few centimeters ($\Delta z \approx 0.04\text{ m}$), the hydrostatic pressure change $\rho g \Delta z \approx 0.47\text{ Pa}$ is tiny compared to the dynamic pressure $\frac{1}{2}\rho v^2 \approx 23\text{ Pa}$.

***

3. What happens to the hovering height and maximum tilt angle if you increase the air pump flow rate ($\dot{Q}$)?

   **Answer:**
   Increasing $\dot{Q}$ increases the jet velocity $v_2$. By Bernoulli's equation, dynamic pressure ($\frac{1}{2}\rho v^2$) increases with the square of velocity, which raises both the upward stagnation support force (allowing the ball to hover higher) and the lateral Bernoulli restoring force (allowing the nozzle to be tilted to a larger $\theta_{\text{max}}$ before the ball drops).

***

## **Conclusion:**

This project demonstrates the Coanda Effect and aerodynamic jet levitation through Bernoulli's equation using a compact micro air pump, a 3D-printed converging nozzle, and a ping-pong ball. By applying Bernoulli's pressure-velocity relationship to nozzle acceleration, vertical stagnation support, and lateral low-pressure centering, students can predict hovering velocity and the critical tilt angle ($\theta_{\text{max}} \approx 45^\circ$). The low build cost ($\sim \$10.50$), open-access CAD files, and step-by-step Bernoulli derivations provide an accessible fluid mechanics clinic demonstration.

***

### References
Çengel, Y. A., & Cimbala, J. M. (2018). *Fluid Mechanics: Fundamentals and Applications* (4th ed.). McGraw-Hill Education.  
Fox, R. W., McDonald, A. T., & Mitchell, J. W. (2020). *Fox and McDonald's Introduction to Fluid Mechanics* (10th ed.). Wiley.  
Tritton, D. J. (1988). *Physical Fluid Dynamics* (2nd ed.). Oxford University Press.  
