# Fluid Dynamics: Conservation of Momentum (Jet Impact Rig)

***

| Control Volume Theory | Jet Impact Apparatus |
| :------------------: | :------------------: |
| The Conservation of Linear Momentum is a foundational principle of fluid dynamics. Derived from Newton's Second Law ($\vec{F} = \frac{d\vec{p}}{dt}$), this expresses linear momentum conservation for a steady, 1D control volume as fluid impacts a target surface and deflects. | *(Apparatus Diagram / Photo)* |

***

**Newton's Second Law for Control Volumes:**
The net force acting on a fluid control volume equals the net rate of momentum outflow minus momentum inflow. When an upward fluid jet hits a target surface and deflects at an angle $\theta$, the fluid exerts an upward reaction force proportional to the change in momentum vector.

***

## Project Description:
To demonstrate the Conservation of Momentum, we created a desktop Jet Impact Rig using a top-mounted spring gantry frame, a 3D-printed air nozzle, and interchangeable target surfaces. 

When the DC air pump fires an upward air jet against the target plate, the fluid turns through deflection angle $\theta$. The impact force pushes the plate upward, compressing the top spring. Students measure the upward spring compression distance ($\Delta z$) along an etched millimeter scale to compute experimental force and compare it with control volume theory.

Mathematically, the upward fluid force ($F_{\text{jet}}$) and spring reaction ($F_{\text{spring}}$) are expressed as:

$$ F_{\text{jet}} = \dot{m} v_j (1 - \cos\theta) = \rho A_j v_j^2 (1 - \cos\theta) $$

$$ F_{\text{spring}} = k \cdot \Delta z $$

$$ F_{\text{jet}} = F_{\text{spring}} \implies \rho A_j v_j^2 (1 - \cos\theta) = k \cdot \Delta z $$


<img src="Conservation_of_Momentum_Diagram.png" width="1000"><br>

***

***

## **Bill of Materials**

| Item | Quantity | Link | Price |
| ---- | :-----------------: | :-----------: | :---: |
| Compression Spring Assortment | 1 | [Part](https://www.amazon.com/Dianrui-Compression-Assortment-Mechanical-K-P-051-300/dp/B0BVTDP29W/ref=sr_1_3) | $7.39 |
| Air Pump | 1 | [Part](https://www.amazon.com/Electric-Quick-Fill-Inflatables-AC110-120V-Inflatable/dp/B0BZ7ZBB53/ref=sr_1_8?crid=35DNOHCV1SSS4&dib=eyJ2IjoiMSJ9.xr26OhlKqLAOy9Z_x3cKoX2ftmZ8HqJZyJdFT5bHkvMHwu0kzLgL0YOG_oWstdROD1jhwRSgcRURQ4YFuJqWrtLVNu8d6GntTSIjusVxrn8cj2BmkJwxzuCAsq8WV9qxkLSrG9yXebQAXnpE90nsm9I9YFSUJAH4-dEYcN5_CLiAXJYndeRZ2XcaO970PD3KjCOXa3gKHTO5os3xdvKVcE9uq4dlpobL50nNxk3sh5Vu20Gft6KNqGTQ9Qlu-irTXAepG6PF4MEqTKGN-Lt6TzpQl8xopTQ-7liGEb8yr6c.0Ki0_ArPwEa5rixmw-08xRYJmn6XfaIDE_39GjMJwEA&dib_tag=se&keywords=air%2Bmattress%2Bpump&qid=1776973504&sprefix=air%2Bmattress%2Bpump%2Caps%2C171&sr=8-8&th=1) | $8.98 |
| **Total Price** | | | **$16.37** |

***

## Construction of Target Surfaces & Frame

| Part Name | Quantity Needed |
| --------- | :-------------: |
| Gantry Support Frame | 1 |
| Air Nozzle | 1 |
| Flat Target Surface (90°) | 1 |
| Angled Flat Target Surface (45°) | 1 |
| Semi-Cricle Cup Target Surface (180°) | 1 |

*All 3D models were designed in CAD and prepared for 3D printing.*

## Construction / Assembly Details:
1. Assemble the 3D-printed gantry support frame.
2. Place the air pump at the bottom center of the frame base.
3. Affix the low-stiffness compression spring to the top crossbar of the gantry frame.
4. Attach the lightweight target plate (Flat 90°, Flat 45°, or Cup 180°) to the bottom of the spring.
5. Record the static rest position ($z_0$) of the pointer on the vertical millimeter scale.
6. Turn on the air pump, record the compressed pointer position ($z_{\text{active}}$), and calculate upward displacement ($\Delta z = z_{\text{active}} - z_0$).

***

## Experiment Results

### Test Parameters:
* **Nozzle Exit Diameter ($D_j$):** $15 \text{ mm}$ ($A_j = 1 \times 10^{-5} \text{ m}^2$)
* **Air Density ($\rho_{\text{air}}$):** $1.2 \text{ kg/m}^3$
* **Volumetric Flow Rate ($\dot{Q}$):** $320 \text{ L/min} = 0.005738 \text{ m}^3/\text{s}$
* **Jet Exit Velocity ($v_j$):** $30.18 \text{ m/s}$
* **Mass Flow Rate ($\dot{m}$):** $0.0064 \text{ kg/s}$
* **Spring Constant ($k$):** $1 \text{ N/m}$

### Summary Data Table:
Students should use this table to fill in their experimental results

| Case | Target Geometry | Deflection Angle ($\theta$) | $(1 - \cos\theta)$ | Theoretical Force ($F_{\text{th}}$) | Measured Compression ($\Delta z$) | Experimental Force ($F_{\text{exp}}$) | Percent Error (%) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | Flat Plate | 90° | 1.000 | ___ mN | ___ mm | ___ mN | ___ % |
| 2 | Angled Plate | 45° | 0.293 | ___ mN | ___ mm | ___ mN | ___ % |
| 3 | Hemispherical Cup | 180° | 2.000 | ___ mN | ___ mm | ___ mN | ___ % |

***

## **Conservation of Momentum Problems**

## **Math Questions:**

1. A micro air pump supplies air ($\rho = 1.20 \text{ kg/m}^3$) at a volumetric flow rate of $\dot{Q} = 4.2 \text{ L/min}$ through a nozzle with exit diameter $D_j = 3.5 \text{ mm}$ Calculate the jet exit velocity $v_j$ and mass flow rate $\dot{m}$.

<details>
  <summary>Answer</summary>
   $\dot{Q} = \frac{4.2}{60 \times 1000} = 7.0 \times 10^{-5} \text{ m}^3/\text{s}$
   $A_j = \frac{\pi}{4} (0.0035)^2 = 9.621 \times 10^{-6} \text{ m}^2$
   $v_j = \frac{\dot{Q}}{A_j} = \mathbf{7.28 \text{ m/s}}$
   $\dot{m} = \rho \dot{Q} = (1.20) \times (7.0 \times 10^{-5}) = \mathbf{8.40 \times 10^{-5} \text{ kg/s}}$
</details>

***

2. Using $\dot{m} = 8.40 \times 10^{-5} \text{ kg/s}$ and $v_j = 7.28 \text{ m/s}$, the air jet hits a plate attached to a spring ($k = 0.10 \text{ N/m}$). Calculate the theoretical upward force and spring displacement ($\Delta z$) for a 90° flat plate and a 180° hemispherical cup.

* *Flat Plate (90°):*
<details>
  <summary>Answer</summary>
     $F_{\text{flat}} = \dot{m}v_j(1 - \cos 90^\circ) = \mathbf{0.612 \text{ mN}}$
     $\Delta z_{\text{flat}} = \frac{0.612 \times 10^{-3} \text{ N}}{0.10 \text{ N/m}} = \mathbf{6.12 \text{ mm}}$
</details>

* *Hemispherical Cup (180°):*
<details>
  <summary>Answer</summary>
     $F_{\text{cup}} = \dot{m}v_j(1 - \cos 180^\circ) = \mathbf{1.223 \text{ mN}}$
     $\Delta z_{\text{cup}} = \frac{1.223 \times 10^{-3} \text{ N}}{0.10 \text{ N/m}} = \mathbf{12.23 \text{ mm}}$
</details>

***

## **Conceptual Questions:**

1. Why does a 180° hemispherical cup experience twice the upward force of a 90° flat plate under identical airflow?

<details>
  <summary>Answer</summary>
  A flat plate turns incoming vertical fluid 90° horizontally ($\cos 90^\circ = 0$), transferring its vertical momentum to horizontal momentum. A 180° cup completely reverses fluid direction downward ($\cos 180^\circ = -1$), doubling the momentum change ($\Delta v = 2 v_j$). By Newton's Third Law, this doubled momentum change transfers twice as much upward thrust to the plate.
</details>

***

2. How does pre-extending the spring under the plate's static weight simplify the measurement?

<details>
  <summary>Answer</summary>
  In static equilibrium before the air pump turns on, the plate's gravitational weight ($W_{\text{plate}}$) is balanced by initial spring extension. When the upward air jet fires, net upward compression ($\Delta z$) isolates the aerodynamic impact force ($F_{\text{jet}} = k \Delta z$), eliminating the need to subtract out gravity manually.
</details>

***

## **Conclusion:**

This model demonstrates the Conservation of Linear Momentum using an upward air jet and target deflection surfaces. The deflection angle ($\theta$) dictates the momentum change, controlling the upward force transferred to the target plate. Reversing fluid momentum with a 180° cup produces double the force of a 90° flat plate. Pre-balancing the plate weight on a top-mounted spring enables direct measurement of upward jet force via spring compression ($\Delta z$). Sources of experimental error include friction along the guide stem, non-uniform velocity across the jet exit, and minor flow spill at the surface edges.

***

### References

[1] Çengel, Y. A., & Cimbala, J. M. (2018). *Fluid Mechanics: Fundamentals and Applications* (4th ed.). McGraw-Hill Education.  
