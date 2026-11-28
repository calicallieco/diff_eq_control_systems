# Can feedback stabilize an unstable equilibrium?

An interactive simulation for a differential equations class. Students drag a
robot off its equilibrium and watch feedback pull it back (or fail to). The math
updates live: closed-loop ODE, eigenvalues, parameter tests, pole plot, phase
portrait, and trace–determinant plane.

> **Version: v1.1**
> **Status:** written by an AI assistant and checked against the code by hand
> (including the Routh–Hurwitz gains). Run the [verification checklist](#verification-checklist)
> in your own browser before presenting it.

Static site: no build step, no server, works on GitHub Pages.
Laptop and projector first; on phones and narrow or portrait windows the robot
is on top and the tabs are at the bottom. The page is locked to the viewport,
so it never shows a page scrollbar.

---

## Contents

1. [What's new in v1.1](#whats-new-in-v11)
2. [What it teaches](#what-it-teaches)
3. [Using the simulation](#using-the-simulation)
4. [Math reference (for presentations)](#math-reference-for-presentations)
5. [Project layout](#project-layout)
6. [Setup and deployment](#setup-and-deployment)
7. [Numerical and modeling notes](#numerical-and-modeling-notes)
8. [Verification checklist](#verification-checklist)
9. [Roadmap](#roadmap)

---

## What's new in v1.1

- **Viewport-locked layout with no scrolling.** The robot and its parameters are on the left. A summary strip and a tabbed inspector are on the right.
- **Phone and portrait layout:** robot on top, tab bar at the bottom.
- **Equations tab is a step-through** (◀ ▶ or dots, one equation at a time), with the live control-law bars under it.
- **Presets are a dropdown. Advanced is a slide-over drawer.**
- **Real wheel motion in Mode 2.** The wheel rolls without slipping and the ground scrolls under the robot.
- **"Hold position" (Mode 2, off by default).** It feeds back the wheel position and speed, so the robot stops rolling after it recovers. This makes the system 4th order. With it off, Mode 2 is exactly the 2nd-order system from v1.

---

## What it teaches

| Mode | System | Key ideas |
|---|---|---|
| **1st order**: cart on a rail | $x' = ax + bu$, $u = -kx$ | One real eigenvalue $\lambda = a - bk$. Stable iff $k > a/b$. |
| **2nd order**: self-balancing robot (drawn over an inverted pendulum) | $\theta'' = \frac{g}{L}\sin\theta + u$, $u = -K_p\theta - K_d\theta'$ | Characteristic polynomial, trace/determinant tests, node vs. spiral. P-only control gives a center, so you need $K_d > 0$. |

A top-bar switch adds a constant disturbance $d$ (**Non-homogeneous**). Stability
depends only on the eigenvalues, so $d$ changes only where the equilibrium is,
not whether it is stable.

---

## Using the simulation

- **Push the robot:** drag it and release. The release point is the initial condition.
- **Nudge** (◀ / ▶ or arrow keys): Mode 1 moves $x$ by ±0.3 m. Mode 2 adds ±0.9 rad/s to $\theta'$. Both are *initial-condition changes*, not forcing terms.
- **Feedback ON/OFF** (`F`): watch the open-loop fall, then switch control on mid-run.
- **Presets** (dropdown): "No control", "Kp too low (saddle)", "Marginal: P only", "Underdamped", "Critically damped", "Overdamped", "Too aggressive", and "Self-stabilizing (hold position)". The classic presets turn Hold off. Only the last one turns it on.
- **Parameters dock:** the main gains ($k$, or $K_p$ and $K_d$). The disturbance slider appears here when **Non-homogeneous** is selected. Red marks on the sliders show the stability thresholds.
- **Advanced drawer** (⚙): $a$, $b$ (Mode 1); $L$, the sin θ toggle, $K_x$ and $K_v$, and the wheel-display toggle (Mode 2); saturation and $u_{max}$ (both modes).
- **Hold position** (checkbox, Mode 2): see [Hold position](#hold-position-4th-order-optional).

### Inspector tabs

| Tab | Shows |
|---|---|
| **Response** | Simulation (blue) vs. the solution predicted from the eigenvalues (dashed orange), the envelope $e^{\mathrm{Re}(\lambda)t}$, and the offset line $\theta_p$ / $x_p$ when $d \neq 0$. Control effort $u(t)$ is below. |
| **Equations** | Step-through of the live equations with your numbers substituted, plus control-law bars. |
| **Tests** | ✓/✗ parameter tests, the verdict, and "What to notice". |
| **Poles** | Closed-loop poles in the complex plane, left half-plane shaded, fading trail, open-loop poles as ○. |
| **Phase** | Phase portrait with eigen-directions (Mode 2), or a phase line (Mode 1). |
| **Trace–Det** | (tr, det) plane with the Δ = 0 parabola (Mode 2, Hold off). |
| **Gain plane** | Draggable $(K_p, K_d)$ dot over the stability regions (Mode 2), or λ vs. $k$ (Mode 1). Hidden when Hold is on. |

**⤢ Enlarge** blows the inspector up to nearly full screen for projectors (`Esc` closes).

### Keyboard

| Key | Action |
|---|---|
| `←` / `→` | Nudge left / right |
| `Space` | Pause / resume |
| `R` | Reset |
| `F` | Toggle feedback |
| `Esc` | Close the drawer or the enlarged view |

---

## Math reference (for presentations)

This section lists every equation the simulation uses. Each symbol and its
units are defined here.

### Conventions and symbols

- **Sign convention:** positive $\theta$ leans right, and positive $u$ pushes $\theta$ to the right.
- $g = 9.81\ \mathrm{m/s^2}$. In the math panel angles are in **radians** (so $\lambda$ is in 1/s). On the robot and plots they are shown in **degrees**.
- The pendulum has **no friction**. That is deliberate (see [Why no friction](#why-no-friction)).

| Symbol | Meaning | Units | Default (range) |
|---|---|---|---|
| $x$ | Cart position (Mode 1) | m | starts at 0 |
| $a$ | Instability rate | 1/s | 1.0 (0.2–3) |
| $b$ | Actuator gain | – | 1.0 (0.5–3) |
| $k$ | Feedback gain (Mode 1) | – | 2.0 (0–6) |
| $\theta$, $\theta'$ | Tilt angle and angular speed | rad, rad/s | 0 |
| $L$ | Pendulum length | m | 1.0 (0.4–1.5) |
| $K_p$ | Proportional gain | 1/s² | 20 (0–40) |
| $K_d$ | Derivative (damping) gain | 1/s | 4 (−2–10) |
| $d$ | Constant disturbance | m/s (Mode 1), rad/s² (Mode 2) | 0.5 and 2 |
| $u$ | Control input | m/s (Mode 1), rad/s² (Mode 2) | – |
| $u_{max}$ | Saturation limit | same as $u$ | 3 and 30 |
| $K_x$, $K_v$ | Hold-position gains | rad/s² per m, per m/s | 1.0, 1.2 (0–5) |

---

### Part 1. First-order system (Mode 1)

**Open-loop model (a cart pushed away from $x = 0$):**

$$x' = a\,x + b\,u + d \qquad (a > 0)$$

With $u = 0$ and $d = 0$ this is $x' = ax$, so $x(t) = x_0 e^{at}$ and it grows
exponentially. The equilibrium $x = 0$ is unstable.

**Control law:**

$$u = -k\,x$$

**Closed-loop ODE** (a first-order linear ODE):

$$x' + (bk - a)\,x = d$$

- **Homogeneous** ($d = 0$): $x' + (bk - a)x = 0$.
- **Non-homogeneous** ($d \neq 0$): the right side is the constant $d$.

**Characteristic equation and eigenvalue:**

$$\lambda + (bk - a) = 0 \;\Rightarrow\; \boxed{\lambda = a - bk}$$

**Stability test:**

$$\lambda < 0 \iff k > \frac{a}{b}$$

The simulation shows the margin $k - a/b$. At $k = a/b$ we get $\lambda = 0$ (marginal).

**Solution** (integrating factor or the standard method):

- Homogeneous: $x(t) = x_0\,e^{\lambda t}$
- Non-homogeneous: split into homogeneous plus particular parts.

$$x_p = \frac{d}{bk - a} = -\frac{d}{\lambda}, \qquad x(t) = \underbrace{(x_0 - x_p)\,e^{\lambda t}}_{\text{homogeneous (transient)}} + \underbrace{x_p}_{\text{particular (steady state)}}$$

- If $\lambda = 0$ there is no constant particular solution, and the solution is $x(t) = x_0 + d\,t$.

**Useful numbers the page shows:**

- Time constant (stable): $\tau = 1/|\lambda|$. About $3\tau$ to settle within 5%.
- Doubling time (unstable): $t_2 = \ln 2 / \lambda$.

**Worked example (defaults, $d = 0.5$):**

- $\lambda = 1 - (1)(2) = -1$, so $\tau = 1$ s.
- $x_p = 0.5/(2 - 1) = 0.5$ m.
- If $x_0 = 1$: $x(t) = 0.5\,e^{-t} + 0.5$.

**Teaching points**

- Feedback moves the eigenvalue: $\lambda$ goes from $a$ to $a - bk$.
- $d$ moves the equilibrium to $x_p$, but does not change $\lambda$.
- Larger $k$ shrinks the offset $x_p$ but never makes it zero.

---

### Part 2. Second-order system (Mode 2, Hold off)

**Physical model (inverted pendulum, $u$ is an angular acceleration):**

$$\theta'' = \frac{g}{L}\sin\theta + u + d$$

**Linearization** near the upright position: $\sin\theta \approx \theta$, so

$$\theta'' = \frac{g}{L}\,\theta + u + d$$

With $u = 0$ the eigenvalues are $\lambda = \pm\sqrt{g/L}$, a saddle. Any tilt grows.
A longer pendulum (smaller $g/L$) falls more slowly.

**Control law (PD feedback):**

$$u = -K_p\,\theta - K_d\,\theta'$$

**Closed-loop ODE** (a second-order linear ODE with constant coefficients):

$$\boxed{\theta'' + K_d\,\theta' + \left(K_p - \frac{g}{L}\right)\theta = d}$$

- **Homogeneous** when $d = 0$; **non-homogeneous** when $d \neq 0$.

**State-space form**, with $\mathbf{x} = (\theta,\ \theta')^T$:

$$\mathbf{x}' = (A - BK)\,\mathbf{x} + \begin{bmatrix}0\\1\end{bmatrix} d$$

$$A = \begin{bmatrix}0 & 1\\ g/L & 0\end{bmatrix},\quad B = \begin{bmatrix}0\\1\end{bmatrix},\quad K = \begin{bmatrix}K_p & K_d\end{bmatrix}$$

$$A - BK = \begin{bmatrix}0 & 1\\ \frac{g}{L} - K_p & -K_d\end{bmatrix}$$

**Characteristic polynomial and eigenvalues:**

$$\lambda^2 + K_d\,\lambda + \left(K_p - \frac{g}{L}\right) = 0$$

$$\mathrm{tr} = -K_d,\qquad \det = K_p - \frac{g}{L},\qquad \Delta = \mathrm{tr}^2 - 4\det = K_d^2 - 4\left(K_p - \frac{g}{L}\right)$$

$$\lambda_{1,2} = \frac{\mathrm{tr} \pm \sqrt{\Delta}}{2}$$

**Parameter tests (the ✓/✗ card):**

| Test | Condition | In terms of gains |
|---|---|---|
| Trace | $\mathrm{tr} < 0$ | $K_d > 0$ |
| Determinant | $\det > 0$ | $K_p > g/L$ |
| Discriminant | sign of $\Delta$ | $\Delta > 0$ node (real λ), $\Delta < 0$ spiral (complex λ) |

Both the trace and determinant tests must pass for stability.

**Classification** (tolerance $10^{-3}$ counts as zero):

| Condition | Type |
|---|---|
| $\det < 0$ | Saddle (unstable) |
| $\det \approx 0$ | Zero eigenvalue |
| $\mathrm{tr} \approx 0,\ \det > 0$ | Center (marginal) |
| $\mathrm{tr} < 0,\ \det > 0,\ \Delta > 0$ | Stable node |
| $\mathrm{tr} < 0,\ \det > 0,\ \Delta < 0$ | Stable spiral |
| $\mathrm{tr} > 0,\ \det > 0$ | Unstable node or spiral |
| $\Delta \approx 0$ | Repeated eigenvalue (degenerate node) |

**Regions in the $(K_p, K_d)$ plane** (the Gain plane tab). The boundaries are:

- $K_p = g/L$ (det = 0)
- $K_d = 0$ (tr = 0)
- $K_d^2 = 4(K_p - g/L)$ (Δ = 0, the parabola)

**Proportional control alone cannot stabilize.** If $K_d = 0$ then
$\lambda = \pm i\sqrt{K_p - g/L}$ (a center), so the robot oscillates forever.
Damping needs the derivative term.

**Damping descriptors** (when $\det > 0$):

$$\omega_n = \sqrt{K_p - g/L},\qquad \zeta = \frac{K_d}{2\omega_n}$$

- Critical damping: $K_d = 2\sqrt{K_p - g/L}$ ($\Delta = 0$, $\zeta = 1$).
- Damped period for complex roots $\alpha \pm i\beta$: $T_d = 2\pi/\beta$.

**Solutions** from initial conditions $\theta(0) = \theta_0,\ \theta'(0) = \omega_0$.

Let $\theta_p = d/(K_p - g/L)$ (use $\theta_p = 0$ when $d = 0$), $y_1 = \theta_0 - \theta_p$ and $y_2 = \omega_0$.

| Case | Solution |
|---|---|
| Complex ($\Delta < 0$), $\lambda = \alpha \pm i\beta$ | $\theta(t) = \theta_p + e^{\alpha t}\big(C_1\cos\beta t + C_2\sin\beta t\big)$, with $C_1 = y_1$, $C_2 = \dfrac{y_2 - \alpha y_1}{\beta}$ |
| Real distinct ($\Delta > 0$) | $\theta(t) = \theta_p + c_1 e^{\lambda_1 t} + c_2 e^{\lambda_2 t}$, with $c_1 = \dfrac{y_2 - \lambda_2 y_1}{\lambda_1 - \lambda_2}$, $c_2 = \dfrac{\lambda_1 y_1 - y_2}{\lambda_1 - \lambda_2}$ |
| Repeated ($\Delta = 0$) | $\theta(t) = \theta_p + (c_1 + c_2 t)\,e^{\lambda t}$, with $c_1 = y_1$, $c_2 = y_2 - \lambda y_1$ |

Eigenvectors are $\mathbf{v} = (1,\ \lambda)^T$. They are the dashed lines on the phase portrait for real eigenvalues.

**Non-homogeneous case:** the equilibrium moves from the origin to $(\theta_p, 0)$ with

$$\theta_p = \frac{d}{K_p - g/L}$$

The eigenvalues do not change. Raising $K_p$ shrinks the lean but never makes it zero.

**Worked example (defaults: $L = 1$, $K_p = 20$, $K_d = 4$, $d = 2$):**

| Quantity | Value |
|---|---|
| $g/L$ | 9.81 |
| $\mathrm{tr}$, $\det$ | −4, 10.19 |
| $\Delta$ | $16 - 40.76 = -24.76$ (spiral) |
| $\lambda$ | $-2 \pm 2.49\,i$ |
| $\omega_n$, $\zeta$ | 3.19 rad/s, 0.63 |
| $T_d$ | about 2.5 s |
| $\theta_p$ | $2/10.19 = 0.196$ rad $\approx 11.2^\circ$ |

---

### Hold position (4th order, optional)

**Why it exists:** with angle-only feedback the wheel never stops. The controller
cannot see the wheel, so after a push the wheel ends up rolling at a constant speed.
Stopping it needs feedback on the wheel's position and speed.

**Wheel dynamics.** The wheel acceleration needed to produce $u$ comes from the
cart-pole relation $\theta'' = \frac{g}{L}\sin\theta - \frac{a}{L}\cos\theta$, which gives

$$x'' = -\frac{L\,u}{\cos\theta} \;\approx\; -L\,u$$

The simulation always integrates the wheel. When Hold is off it is only drawn
(display only) and does not affect $\theta$.

**Control law with hold:**

$$u = -K_p\theta - K_d\theta' - K_x x - K_v x'$$

**Closed-loop equations.** The $\theta$-equation is still second order, but it is now driven by the wheel:

$$\theta'' + K_d\,\theta' + \left(K_p - \frac{g}{L}\right)\theta = -K_x\,x - K_v\,x' + d$$

$$x'' = L\left(K_p\theta + K_d\theta' + K_x x + K_v x'\right)$$

**State-space** with $\mathbf{x} = (\theta,\ \theta',\ x,\ x')^T$:

$$A - BK = \begin{bmatrix} 0 & 1 & 0 & 0\\ \frac{g}{L} - K_p & -K_d & -K_x & -K_v\\ 0 & 0 & 0 & 1\\ LK_p & LK_d & LK_x & LK_v \end{bmatrix}$$

**Characteristic polynomial** (4th order):

$$\lambda^4 + (K_d - LK_v)\,\lambda^3 + \left(K_p - \tfrac{g}{L} - LK_x\right)\lambda^2 + gK_v\,\lambda + gK_x = 0$$

Write it as $\lambda^4 + a_3\lambda^3 + a_2\lambda^2 + a_1\lambda + a_0$.

**Stability test (Routh–Hurwitz for a quartic).** All of these must hold:

1. $a_3, a_2, a_1, a_0 > 0$, i.e. $K_d > LK_v$, $K_p - g/L > LK_x$, $K_v > 0$, $K_x > 0$
2. $\Delta_2 = a_3 a_2 - a_1 > 0$
3. $\Delta_3 = a_1\Delta_2 - a_3^2 a_0 > 0$

The Tests tab shows each quantity. The Poles tab shows all four roots, which the
page finds numerically (Durand–Kerner).

**Equilibrium with a disturbance.** At rest $u = 0$, so gravity alone must balance $d$:

$$\theta_p = -\frac{dL}{g},\qquad x_p = -\frac{K_p\,\theta_p}{K_x}$$

- The lean does **not** shrink as $K_p$ rises. This differs from the Hold-off case.
- The wheel parks away from the start (several meters with the default $d = 2$).

**Checked by hand** (Routh–Hurwitz at $L = 1$):

| Gains | $a_3, a_2, a_1, a_0$ | $\Delta_2$ | $\Delta_3$ | Result |
|---|---|---|---|---|
| Preset: $K_p = 30,\ K_d = 7,\ K_x = 3,\ K_v = 2.5$ | 4.5, 17.2, 24.5, 29.4 | 52.8 | about 700 | stable |
| Defaults: $K_p = 20,\ K_d = 4,\ K_x = 1,\ K_v = 1.2$ | 2.8, 9.19, 11.8, 9.81 | 14.0 | about 87 | stable, but slow |
| $K_p = 19.8,\ K_d = 1.5,\ K_x = 1,\ K_v = 1.2$ | 0.3, 9.0, 11.8, 9.81 | −9.0 | – | **unstable** ($\Delta_2 < 0$) |

**What changes in the UI when Hold is on:** the Trace–Det and Gain-plane tabs are
hidden (they describe only the 2-D angle loop). The phase portrait drops its vector
field. The dashed prediction has no envelope, because it is a sum of four modes.

---

### Optional model extensions

| Option | Equation change | Effect on the analysis |
|---|---|---|
| **Saturation** | $u \to \mathrm{sat}_{\pm u_{max}}(u)$ | Linear eigenvalue analysis becomes approximate. Large pushes can still fall. |
| **Nonlinear (sin θ)** | Simulate $\frac{g}{L}\sin\theta$ instead of $\frac{g}{L}\theta$ | Prediction is accurate for small angles, drifts at large ones. |

A warning badge appears when either is on. The tests and predictions always use the
linearized, unsaturated model.

### Why no friction

With friction the P-only case would no longer be a pure center, which hides the
lesson that proportional control alone cannot stabilize this system.

---

### Suggested slide outline for the group presentation

1. **The question:** can feedback stabilize an unstable equilibrium? Show the open-loop cart or robot running away.
2. **First order:** $x' = ax + bu$, then $u = -kx$, then $\lambda = a - bk$. Demonstrate the threshold $k = a/b$ using the red mark on the slider.
3. **Non-homogeneous:** add $d$. Show the homogeneous plus particular decomposition and the offset line on the Response tab.
4. **Second order:** the pendulum ODE, linearization, then the closed loop $\theta'' + K_d\theta' + (K_p - g/L)\theta = d$.
5. **Eigenvalues and the trace–det plane:** tr, det, Δ, and the classification. Use the Poles and Trace–Det tabs.
6. **P alone fails:** set $K_d = 0$ and show the center. Then raise $K_d$ and watch the poles move left and then split onto the real axis.
7. **Where it breaks:** saturation and sin θ. A stable linear design can still fall.
8. **Bonus:** Hold position. The wheel stops, but the system is now 4th order, so it needs Routh–Hurwitz instead of tr/det.

---

## Project layout

```
index.html          page structure
style.css           light, high-contrast theme; responsive, no-scroll layout
js/model.js         pure math: dynamics, RK4, eigenvalues, closed-form solutions, 4th-order analysis
js/sim.js           fixed-step simulator, history buffer, prediction anchor
js/plots.js         poles, phase, trace–det, gain plane, time series
js/robot.js         cart and robot drawing (rolling wheel, scrolling ground), hit-testing
js/math-panel.js    KaTeX equation stepper, summary strip, parameter tests, "what to notice"
js/main.js          wiring, controls, drawer, tabs, animation loop
vendor/katex/       KaTeX (you add this; see below)
README.md
```

Where each piece of math lives: dynamics and closed-form solutions are in
`model.js`. The equation text shown on the page is built in `math-panel.js`.

Scripts are classic `<script>` tags (not ES modules), so `index.html` also works
opened directly from disk.

---

## Setup and deployment

### 1. Vendor KaTeX (one time)

KaTeX is vendored instead of loaded from a CDN, because classroom Wi-Fi is unreliable.

```bash
npm install katex@0.16
mkdir -p vendor
cp -r node_modules/katex/dist vendor/katex
```

Commit `vendor/katex/` (it needs `katex.min.js`, `katex.min.css`, and `fonts/`). You
don't need to commit `node_modules/`. If KaTeX is missing, the page still runs and
shows the raw LaTeX in monospace.

### 2. Run locally

Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

### 3. Deploy to GitHub Pages

1. Push the repo to GitHub (including `vendor/katex/`).
2. **Settings → Pages → Build and deployment → Deploy from a branch**, then choose your branch and `/ (root)`.
3. After a minute the site appears at `https://<user>.github.io/<repo>/`.

All paths are relative, so it works from a project subpath.

---

## Numerical and modeling notes

- **Integrator:** fixed-step RK4 at $dt = 2$ ms, independent of the display refresh rate. History is sampled every 20 ms and the last 14 s are kept.
- **Fall conditions:** Mode 2 stops at $|\theta| = 90^\circ$. Mode 1 stops at the rail ends ($\pm 2$ m).
- **Predictions are linear.** The dashed curve is exact for the linearized, unsaturated model. It is anchored at the last push or parameter change and recomputed from that state. With Hold on it comes from integrating the linear 4×4 closed loop.
- **True centers drift slightly.** RK4 has tiny numerical dissipation, so a marginal case shows very slight amplitude change over a long run.
- **Wheel display:** the wheel and ground are driven by the integrated wheel state. In nonlinear mode the $\cos\theta$ in $x'' = -Lu/\cos\theta$ is clamped to at least 0.2 to avoid blow-up.
- **With Hold on and $K_x = K_v = 0$,** the outer loop does nothing and two poles sit at 0. The Tests tab will show failures.
- **Limits of the physical story:** $u$ is an angular acceleration, not a torque, and the model has no friction, no wheel inertia, and no motor dynamics.

---

## Verification checklist

Check these in your own browser before presenting:

- [ ] Page loads with no console errors. Every `<script>` file must exist.
- [ ] KaTeX renders: step through every row on the Equations tab in both Hold states and look for raw LaTeX.
- [ ] No scrollbars appear at laptop, projector, and phone sizes. On a phone-shaped window the robot is on top and the tabs are at the bottom.
- [ ] Mode 1: with $k < a/b$ the cart runs away. With $k > a/b$ it returns to center.
- [ ] Mode 2, Hold off, $K_d = 0$, $K_p > g/L$: sustained oscillation and a "Center" label.
- [ ] Eigenvalues on the Poles tab match the numbers in the Tests tab.
- [ ] Simulated $\theta(t)$ lies on the dashed prediction (linear mode, no saturation).
- [ ] $d \neq 0$: the response settles onto the offset line $\theta_p$ or $x_p$.
- [ ] Mode 2, stable gains, Hold off: the wheel rolls toward the lean and then keeps rolling. The chip reads "Balanced, but still rolling".
- [ ] "Self-stabilizing (hold position)" preset: after a 15–20° push the robot rolls back near the orange "start" marker and stops. The chip reads "Balanced and parked", and the Poles tab shows four ✕ in the left half-plane.
- [ ] Hold on with $K_p = 19.8$, $K_d = 1.5$, $K_x = 1$, $K_v = 1.2$: unstable, with a red $\Delta_2$ row in the Tests tab.
- [ ] Dragging the gain-plane dot updates the sliders. The Advanced drawer opens and closes.
- [ ] Keyboard shortcuts work and focus outlines are visible.

---

## Roadmap

**Not in v1.1:**

- Mode 3 (full nonlinear two-wheeled robot)
- Challenge mode ("recover from a 20° push in under 2 s with ≤ 5° overshoot")
- URL-hash parameter sharing (e.g. `#mode=2&kp=12&kd=0.5`)
- Sinusoidal forcing and resonance
- Sensor delay or noise
- Export (screenshot or results summary)

---

## Accessibility

Stability is shown with text labels and ✓/✗ marks as well as color. Controls are
keyboard-accessible with visible focus outlines. Flash and slide animations respect
`prefers-reduced-motion`.

## License

Add a license of your choice (for example MIT for the code). KaTeX is MIT-licensed;
keep its license file in `vendor/katex/`.
