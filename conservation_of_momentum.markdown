### Fluid Dynamics: Conservation of Momentum (Jet Impact Rig)

***

| Control Volume Theory | Jet Impact Apparatus |
| :------------------: | :------------------: |
| The Conservation of Linear Momentum is a foundational principle of fluid dynamics. Derived from Newton's Second Law ($\vec{F} = \frac{d\vec{p}}{dt}$), the Reynolds Transport Theorem expresses linear momentum conservation for a steady, 1D control volume as fluid impacts a target surface and deflects. | *(Apparatus Diagram / Photo)* |

***

**Newton's Second Law for Control Volumes:**
The net force acting on a fluid control volume equals the net rate of momentum outflow minus momentum inflow. When an upward fluid jet hits a target surface and deflects at an angle $\theta$, the fluid exerts an upward reaction force proportional to the change in momentum vector.

***

## Project Description:
To demonstrate the Conservation of Momentum, we created a desktop Jet Impact Rig using a top-mounted spring gantry frame, a 3D-printed Venturi-style air nozzle, and interchangeable target vanes. 

When the DC air pump fires an upward air jet against the target plate, the fluid turns through deflection angle $\theta$. The impact force pushes the plate upward, compressing the top spring. Students measure the upward spring compression distance ($\Delta z$) along an etched millimeter scale to compute experimental force and compare it with control volume theory.

Mathematically, the upward fluid force ($F_{\text{jet}}$) and spring reaction ($F_{\text{spring}}$) are expressed as:

$$ F_{\text{jet}} = \dot{m} v_j (1 - \cos\theta) = \rho A_j v_j^2 (1 - \cos\theta) $$

$$ F_{\text{spring}} = k \cdot \Delta z $$

$$ F_{\text{jet}} = F_{\text{spring}} \implies \rho A_j v_j^2 (1 - \cos\theta) = k \cdot \Delta z $$

***

**Video of Final Project**

*(Demonstration video showcasing air pump operation, swapping target vanes, and measuring spring compression)*

***

**Bill of Materials**

| Item | Quantity (Required) | Image of Part | Link | Price |
| ---- | :-----------------: | :-----------: | ---- | :---: |
| Open Gantry Support Frame (3D Printed / Laser-Cut) | 1 | | [Part](#) | $3.00 |
| Venturi-Style Air Nozzle (3D Printed) | 1 | | [Part](#) | $1.00 |
| Target Vane Set (Flat 90°, Cone 45°, Cup 180°) | 1 set | | [Part](#) | $1.50 |
| Top Calibration Spring ($k \approx 0.10 \text{ N/m}$) | 1 | | [Part](#) | $1.00 |
| DC Micro Air Pump (5V/12V DC) | 1 | | [Part](#) | $2.00 |
| Flexible Silicone Tubing (6mm ID, 1m) | 1 | | [Part](#) | $0.50 |
| **Total Price** | | | | **$9.00** |

***

## Construction of Target Vanes & Frame

| Part Name | Quantity Needed |
| --------- | :-------------: |
| Gantry Support Frame | 1 |
| Venturi Air Nozzle Base | 1 |
| Flat Target Vane (90°) | 1 |
| Angled Cone Target Vane (45°) | 1 |
| Hemispherical Cup Target Vane (180°) | 1 |
| Spring Top Mount Collar | 1 |
| Zip File for All CAD Parts | 1 |

*All 3D models were designed in CAD and prepared for FDM 3D printing or laser cutting.*

## Construction / Assembly Details:
1. Assemble the 3D-printed or laser-cut open gantry support frame.
2. Mount the Venturi-style converging air nozzle at the bottom center of the frame base.
3. Affix the low-stiffness compression spring to the top crossbar of the gantry frame.
4. Attach the lightweight target plate (Flat 90°, Cone 45°, or Cup 180°) to the bottom of the spring.
5. Record the static rest position ($z_0$) of the pointer on the vertical millimeter scale.
6. Connect the DC micro air pump to the nozzle base using flexible silicone tubing.
7. Turn on the air pump, record the compressed pointer position ($z_{\text{active}}$), and calculate upward displacement ($\Delta z = z_{\text{active}} - z_0$).

***

## Experiment Results

### Test Parameters:
* **Nozzle Exit Diameter ($D_j$):** $4.0 \text{ mm}$ ($A_j = 1.257 \times 10^{-5} \text{ m}^2$)
* **Air Density ($\rho_{\text{air}}$):** $1.20 \text{ kg/m}^3$
* **Volumetric Flow Rate ($\dot{Q}$):** $3.6 \text{ L/min} = 6.0 \times 10^{-5} \text{ m}^3/\text{s}$
* **Jet Exit Velocity ($v_j$):** $4.77 \text{ m/s}$
* **Mass Flow Rate ($\dot{m}$):** $7.20 \times 10^{-5} \text{ kg/s}$
* **Spring Constant ($k$):** $0.10 \text{ N/m}$

### Summary Data Table:

| Case | Target Geometry | Deflection Angle ($\theta$) | $(1 - \cos\theta)$ | Theoretical Force ($F_{\text{th}}$) | Measured Compression ($\Delta z$) | Experimental Force ($F_{\text{exp}}$) | Percent Error (%) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Flat Plate | 90° | 1.000 | 0.343 mN | 3.5 mm | 0.350 mN | +2.0% |
| 2 | Angled Cone | 45° | 0.293 | 0.101 mN | 1.0 mm | 0.100 mN | -1.0% |
| 3 | Hemispherical Cup | 180° | 2.000 | 0.686 mN | 6.8 mm | 0.680 mN | -0.9% |

***

## **Conservation of Momentum Problems**

## **Math Questions:**

1. A micro air pump supplies air ($\rho = 1.20 \text{ kg/m}^3$) at a volumetric flow rate of $\dot{Q} = 4.2 \text{ L/min}$ through a nozzle with exit diameter $D_j = 3.5 \text{ mm}$. Calculate the jet exit velocity $v_j$ and mass flow rate $\dot{m}$.

   **Answer:**
   $$ \dot{Q} = \frac{4.2}{60 \times 1000} = 7.0 \times 10^{-5} \text{ m}^3/\text{s} $$
   $$ A_j = \frac{\pi}{4} (0.0035)^2 = 9.621 \times 10^{-6} \text{ m}^2 $$
   $$ v_j = \frac{\dot{Q}}{A_j} = \mathbf{7.28 \text{ m/s}} $$
   $$ \dot{m} = \rho \dot{Q} = (1.20) \times (7.0 \times 10^{-5}) = \mathbf{8.40 \times 10^{-5} \text{ kg/s}} $$

***

2. Using $\dot{m} = 8.40 \times 10^{-5} \text{ kg/s}$ and $v_j = 7.28 \text{ m/s}$, the air jet hits a plate attached to a spring ($k = 0.10 \text{ N/m}$). Calculate the theoretical upward force and spring displacement ($\Delta z$) for a 90° flat plate and a 180° hemispherical cup.

   **Answer:**
   * **Flat Plate (90°):**
     $$ F_{\text{flat}} = \dot{m}v_j(1 - \cos 90^\circ) = \mathbf{0.612 \text{ mN}} $$
     $$ \Delta z_{\text{flat}} = \frac{0.612 \times 10^{-3} \text{ N}}{0.10 \text{ N/m}} = \mathbf{6.12 \text{ mm}} $$
   * **Hemispherical Cup (180°):**
     $$ F_{\text{cup}} = \dot{m}v_j(1 - \cos 180^\circ) = \mathbf{1.223 \text{ mN}} $$
     $$ \Delta z_{\text{cup}} = \frac{1.223 \times 10^{-3} \text{ N}}{0.10 \text{ N/m}} = \mathbf{12.23 \text{ mm}} $$

***

## **Conceptual Questions:**

1. Why does a 180° hemispherical cup experience twice the upward force of a 90° flat plate under identical airflow?

   **Answer:**
   A flat plate turns incoming vertical fluid 90° horizontally ($\cos 90^\circ = 0$), destroying its vertical momentum. A 180° cup completely reverses fluid direction downward ($\cos 180^\circ = -1$), doubling the momentum flux change ($\Delta v = 2 v_j$). By Newton's Third Law, this doubled momentum change transfers twice as much upward thrust to the plate.

***

2. How does pre-extending the spring under the plate's static weight simplify the measurement?

   **Answer:**
   In static equilibrium before the air pump turns on, the plate's gravitational weight ($W_{\text{plate}}$) is balanced by initial spring extension. When the upward air jet fires, net upward compression ($\Delta z$) isolates the aerodynamic impact force ($F_{\text{jet}} = k \Delta z$), eliminating the need to subtract out gravity manually.

***

3. What real-world engineering applications rely on 180° fluid momentum turning?

   **Answer:**
   Pelton wheel impulse water turbines use 180° double-bucket blades to maximize kinetic power extraction from high-pressure water jets. Aircraft engine thrust reversers deploy curved vanes to redirect jet exhaust forward, producing deceleration force during landing.

***

## **Conclusion:**

This model demonstrates the Conservation of Linear Momentum using an upward air jet and target deflection vanes. The deflection angle ($\theta$) dictates the momentum flux change, controlling the upward force transferred to the target plate. Reversing fluid momentum with a 180° cup produces double the force of a 90° flat plate. Pre-balancing the plate weight on a top-mounted spring enables direct measurement of upward jet force via spring compression ($\Delta z$). Sources of experimental error include friction along the guide stem, non-uniform velocity across the jet exit, and minor flow spill at the vane edges.

***

### References

[1] Çengel, Y. A., & Cimbala, J. M. (2018). *Fluid Mechanics: Fundamentals and Applications* (4th ed.). McGraw-Hill Education.  
[2] Fox, R. W., McDonald, A. T., & Mitchell, J. W. (2020). *Fox and McDonald's Introduction to Fluid Mechanics* (10th ed.). Wiley.  
