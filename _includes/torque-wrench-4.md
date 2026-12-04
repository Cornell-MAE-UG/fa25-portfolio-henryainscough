## 4. Final design: CAD and FEM

> **[To add]** Fusion CAD images with all key dimensions. Diagram of loads and boundary conditions. Normal stress contour plot.

| Result | Hand calc | FEM |
|---|---|---|
| Max normal stress | [ ] | [ ] |
| Load-point deflection at 600 in-lbf | [ ] | [ ] |
| Sensitivity (in per 100 in-lbf) | [ ] | [ ] |
| Weight / material cost | [ ] | – |
| Recyclability / machinability / corrosion resistance | [ ] | – |

---

## 5. Reflection

> **[To write in my own words]** (1) Other environmental, economic, safety and aesthetic factors for a product I would sell. (2) Knowledge and skills I would still need to design, cost and manufacture it. (3) How I would learn these beyond search and AI. (4) Why lifelong learning matters for engineers, and how I plan to approach it.

---

<details>
<summary><strong>Hand-calculation script (Python)</strong></summary>

{% highlight python %}
import math

def analyze(name, M, L, h, b, E, su, KIC, sfatigue, rho, cost_per_lb, a=0.04, Y=1.12):
    F = M / L                       # lateral load at grip (lbf)
    I = b * h**3 / 12               # h = depth in the load direction
    sigma = 6 * M / (b * h**2)      # max bending stress at the root
    delta = F * L**3 / (3 * E * I)  # cantilever tip deflection
    K = Y * sigma * math.sqrt(math.pi * a)
    X_o, X_K, X_S = su / sigma, KIC / K, sfatigue / sigma
    weight = rho * b * h * L
    print(f"{name}: delta={delta:.3f} in, sigma={sigma/1e3:.2f} ksi, "
          f"Xo={X_o:.2f}, XK={X_K:.2f}, XS={X_S:.2f}, "
          f"W={weight:.2f} lb, cost=${weight*cost_per_lb:.2f}")

analyze("M42 baseline", M=600, L=16, h=0.45, b=0.5, E=32e6, su=370e3,
        KIC=15e3, sfatigue=150e3, rho=0.29, cost_per_lb=6)
{% endhighlight %}

</details>

*Course: MAE 3270, Fall 2026. Worked with: [partner name, or "individual"].*
