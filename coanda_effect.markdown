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
To demonstrate the Coanda Effect and Bernoulli's principle, we designed a compact, desk-friendly project utilizing a mattress air pump, a 3D-printed converging nozzle, and a standard ping-pong ball.

The air pump feeds air through a smooth converging nozzle ($D_{\text{inlet}} = 30\text{ mm} \rightarrow D_{\text{exit}} = 15\text{ mm}$), accelerating the flow into a steady upward jet. 

All governing relationships for the apparatus are derived directly from Conservation of Mass and Bernoulli's equation:

1. **Nozzle Acceleration (Conservation of Mass & Bernoulli's Equation):**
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


**Bill of Materials**

| Item | Quantity (Required) | Link | Price |
| ---- | :-----------------: | ---- | :---: |
| Air Pump | 1 |  [Part](https://www.amazon.com/Electric-Quick-Fill-Inflatables-AC110-120V-Inflatable/dp/B0BZ7ZBB53/ref=sr_1_8?crid=35DNOHCV1SSS4&dib=eyJ2IjoiMSJ9.xr26OhlKqLAOy9Z_x3cKoX2ftmZ8HqJZyJdFT5bHkvMHwu0kzLgL0YOG_oWstdROD1jhwRSgcRURQ4YFuJqWrtLVNu8d6GntTSIjusVxrn8cj2BmkJwxzuCAsq8WV9qxkLSrG9yXebQAXnpE90nsm9I9YFSUJAH4-dEYcN5_CLiAXJYndeRZ2XcaO970PD3KjCOXa3gKHTO5os3xdvKVcE9uq4dlpobL50nNxk3sh5Vu20Gft6KNqGTQ9Qlu-irTXAepG6PF4MEqTKGN-Lt6TzpQl8xopTQ-7liGEb8yr6c.0Ki0_ArPwEa5rixmw-08xRYJmn6XfaIDE_39GjMJwEA&dib_tag=se&keywords=air%2Bmattress%2Bpump&qid=1776973504&sprefix=air%2Bmattress%2Bpump%2Caps%2C171&sr=8-8&th=1) | $8.98 |
| Standard Ping-Pong Balls | 1 pack | [Part](https://www.amazon.com/Tennis-Elasticity-Outdoor-Accessories-Durability/dp/B0CPSXYXBD/ref=sr_1_4?crid=27JVIW7PW6CPL&dib=eyJ2IjoiMSJ9.OUMBIlJKbv_-42qKX0m_sfcSEa1M_Ezp_7i99Q1soVVvxPd3hNUsyqv6U7WKTR-umq8yEhDU0WSFFb4u_5tGSM3bdA0bwfORFCDP86Go3GM8ocxAwz5McVbiWic9Mt5Nws-J6GurbUYRx9_1tIoFZ2eGDDPUQa8sD9sBeRg6F5saNZwnPcDGNvSdh1WP0kCzC6w5ktxn7D_J7_KYm6Z_UFEE4XGYIrOBewuPpoz7BaL02NQHisDIz3s1jDKx6t7UAs5NbQle5T-IHgEOUfJV3uacxUhC5bqh_o5HanV2j40.u_M5R-qRzeCOB6LgfIRGHm0IzmuAmE1MZU-YDK6Dv3w&dib_tag=se&keywords=ping+pong+balls&qid=1797242875&sprefix=ping+pong+balls%2Caps%2C154&sr=8-4) | $1.29 |
| **Total Price** | | | **$10.50** |

***

## Construction of Levitation Stand

| Part Name | Quantity Needed |
| --------- | :-------------: |
| Converging Nozzle | 1 |

## Construction / Assembly Details:
1. Print the 3D-printed nozzle.
2. Attach the nozzle to the air pump.
3. Place the ping-pong ball directly above the nozzle orifice to initiate stable levitation.

***

## Experiment Results

### Test Parameters:
* **Air Flow Rate ($\dot{Q}$):** $320\text{ L/min} = 0.0053\text{ m}^3/\text{s}$
* **Nozzle Inlet / Exit Diameter:** $D_1 = 30\text{ mm}$, $D_2 = 15\text{ mm}$ ($A_2 = 176.715\text{ mm}^2$)
* **Air Density ($\rho_{\text{air}}$):** $1.20\text{ kg/m}^3$
* **Ping-Pong Ball Mass ($m_{\text{ball}}$):** $20\text{ g} = 0.0020\text{ kg}$ ($W = 0.024\text{ N}$)
* **Ping-Pong Ball Diameter ($D_{\text{ball}}$):** $40\text{ mm}$ ($A_{\text{proj}} = 1257 \text{ mm}^2$)

### Summary Data Table:
Students should fill out this table with their recorded height as well as the state of the ball, whether it is stably floating, oscillating rapidly, or falling

| Test Case | Nozzle Angle ($\theta$) | Jet Exit Velocity ($v_2$) | Hovering Height ($z$) | Bernoulli Dynamic Pressure ($\frac{1}{2}\rho v_2^2$) | Levitation State |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 0° (Vertical) | 30.18 m/s | ___ mm | 546.5 Pa | ______________ |
| 2 | 15° Tilt | 30.18 m/s | ____ mm | 546.5 Pa | ______________ |
| 3 | 30° Tilt | 30.18 m/s | ____ mm | 546.5 Pa | ______________ |
| 4 | 45° Tilt | 30.18 m/s | ____ mm | 546.5 Pa | ______________ |
| 5 | 50° Tilt | 30.18 m/s | ____ mm | 546.5 Pa | ______________ |

***

## **Coanda Effect Problems**

## **Math Questions:**

1. A micro air pump delivers air ($\rho = 1.20\text{ kg/m}^3$) at $\dot{Q} = 3.6\text{ L/min}$ through a converging nozzle with an inlet diameter $D_1 = 12\text{ mm}$ and exit diameter $D_2 = 3.5\text{ mm}$. Using Continuity and Bernoulli's equation, calculate the inlet velocity $v_1$, exit velocity $v_2$, and the gauge pressure $P_{1,\text{gauge}}$ at the nozzle inlet (assuming atmospheric pressure $P_2 = P_{\text{atm}}$ at the exit).

  <details>
  <summary>Answer</summary>
   $\dot{Q} = \frac{3.6\text{ L/min}}{60 \times 1000} = 6.0 \times 10^{-5}\text{ m}^3/\text{s}$
   $A_1 = \frac{\pi}{4}(0.012\text{ m})^2 = 1.131 \times 10^{-4}\text{ m}^2 \implies v_1 = \frac{\dot{Q}}{A_1} = \mathbf{0.531\text{ m/s}}$
   $A_2 = \frac{\pi}{4}(0.0035\text{ m})^2 = 9.621 \times 10^{-6}\text{ m}^2 \implies v_2 = \frac{\dot{Q}}{A_2} = \mathbf{6.24\text{ m/s}}$
   $P_{1,\text{gauge}} = P_1 - P_2 = \frac{1}{2}\rho\left(v_2^2 - v_1^2\right) = \frac{1}{2}(1.20)\left(6.24^2 - 0.531^2\right) = \mathbf{23.2\text{ Pa}}$
   </details>

***

2. At vertical alignment ($\theta = 0^\circ$), a ping-pong ball ($m = 2.70\text{ g}$, $D = 40\text{ mm}$) hovers in equilibrium when the Bernoulli stagnation pressure beneath the ball balances its weight ($W = m g = 0.0265\text{ N}$). Using Bernoulli's equation ($\Delta P = \frac{1}{2}\rho v_{\text{local}}^2$), compute the required pressure difference $\Delta P_{\text{support}}$ and local air velocity $v_{\text{local}}$ at the hovering height.

  <details>
  <summary>Answer</summary>   
   $A_{\text{proj}} = \frac{\pi}{4}(0.040\text{ m})^2 = 1.257 \times 10^{-3}\text{ m}^2$
   $\Delta P_{\text{support}} = \frac{W}{A_{\text{proj}}} = \frac{0.0265\text{ N}}{1.257 \times 10^{-3}\text{ m}^2} = \mathbf{21.1\text{ Pa}}$
   $\Delta P_{\text{support}} = \frac{1}{2}\rho v_{\text{local}}^2 \implies 21.1 = \frac{1}{2}(1.20)v_{\text{local}}^2 \implies v_{\text{local}} = \sqrt{\frac{2(21.1)}{1.20}} = \mathbf{5.93\text{ m/s}}$
  </details>

***

3. When the nozzle is tilted, the air jet ($v_{\text{jet}} = 6.24\text{ m/s}$, $\rho = 1.20\text{ kg/m}^3$) creates a Bernoulli pressure drop relative to still ambient air ($\Delta P_{\text{lateral}} = \frac{1}{2}\rho v_{\text{jet}}^2$) across an effective lateral surface area $A_{\text{eff}} = 8.0 \times 10^{-4}\text{ m}^2$ on the ping-pong ball ($W = 0.0265\text{ N}$). Calculate the lateral restoring force $F_{\text{restoring}}$ and the maximum tilt angle $\theta_{\text{max}}$ before the ball drops.

  <details>
  <summary>Answer</summary>   
   $\Delta P_{\text{lateral}} = \frac{1}{2}\rho v_{\text{jet}}^2 = \frac{1}{2}(1.20)(6.24)^2 = \mathbf{23.3\text{ Pa}}$
   $F_{\text{restoring}} = \Delta P_{\text{lateral}} \cdot A_{\text{eff}} = (23.3\text{ Pa})(8.0 \times 10^{-4}\text{ m}^2) = \mathbf{0.0186\text{ N}}$
   $\sin\theta_{\text{max}} = \frac{F_{\text{restoring}}}{W} = \frac{0.0186\text{ N}}{0.0265\text{ N}} = 0.702 \implies \theta_{\text{max}} = \arcsin(0.702) = \mathbf{44.6^\circ}$
  </details>

***

## **Conceptual Questions:**

1. How does Bernoulli's equation explain why the ping-pong ball stays trapped inside the air stream even when the nozzle is tilted?

  <details>
  <summary>Answer</summary>
  According to Bernoulli's equation ($P + \frac{1}{2}\rho v^2 = \text{const}$), faster-moving fluid has lower static pressure. Because the Coanda Effect keeps the high-speed air jet attached to the curved surface of the ball, the static pressure in the jet is lower than the surrounding stationary atmospheric air ($v = 0$). Whenever the ball shifts toward the edge of the jet, the higher ambient pressure on the outside pushes it back into the low-pressure center of the stream.
  </details>

***

2. Why can the elevation term ($\rho g z$) in Bernoulli's equation be neglected in this air jet experiment?

  <details>
  <summary>Answer</summary>
   Because air has a very low density ($\rho \approx 1.20\text{ kg/m}^3$) and the vertical height changes across the nozzle and ball are only a few centimeters ($\Delta z \approx 0.04\text{ m}$), the hydrostatic pressure change $\rho g \Delta z \approx 0.47\text{ Pa}$ is tiny compared to the dynamic pressure $\frac{1}{2}\rho v^2 \approx 23\text{ Pa}$.
  </details>

***

3. What happens to the hovering height and maximum tilt angle if you increase the air pump flow rate ($\dot{Q}$)?

  <details>
  <summary>Answer</summary>
  Increasing $\dot{Q}$ increases the jet velocity $v_2$. By Bernoulli's equation, dynamic pressure ($\frac{1}{2}\rho v^2$) increases with the square of velocity, which raises both the upward stagnation support force (allowing the ball to hover higher) and the lateral Bernoulli restoring force (allowing the nozzle to be tilted to a larger $\theta_{\text{max}}$ before the ball drops).
  </details>

***

## **Conclusion:**

This project demonstrates the Coanda Effect and aerodynamic jet levitation through Bernoulli's equation using a compact micro air pump, a 3D-printed converging nozzle, and a ping-pong ball. By applying Bernoulli's pressure-velocity relationship to nozzle acceleration, vertical stagnation support, and lateral low-pressure centering, students can predict hovering velocity and the critical tilt angle ($\theta_{\text{max}} \approx 45^\circ$). The low build cost ($\sim \$10.50$), open-access CAD files, and step-by-step Bernoulli derivations provide an accessible fluid mechanics clinic demonstration.

***

### References
Çengel, Y. A., & Cimbala, J. M. (2018). *Fluid Mechanics: Fundamentals and Applications* (4th ed.). McGraw-Hill Education.  
Fox, R. W., McDonald, A. T., & Mitchell, J. W. (2020). *Fox and McDonald's Introduction to Fluid Mechanics* (10th ed.). Wiley.  
Tritton, D. J. (1988). *Physical Fluid Dynamics* (2nd ed.). Oxford University Press.  
