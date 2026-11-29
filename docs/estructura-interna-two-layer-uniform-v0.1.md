# Estructura interna lunar: modelo uniforme de dos capas

**Identificador:** `two-layer-uniform-v0.1`  
**Expediente:** `EXP-LUNA-002`  
**Estado:** referencia matemática provisional; no constituye una reconstrucción física validada.

---

## 1. Parámetros de entrada

- **Masa lunar de referencia:** $M_{\mathrm{L}} = 7.342 \times 10^{22}\ \mathrm{kg}$
- **Radio medio de referencia:** $R_{\mathrm{L}} = 1737.4\ \mathrm{km} = 1.7374 \times 10^{6}\ \mathrm{m}$
- **Factor de momento de inercia:** $\dfrac{I}{M_{\mathrm{L}} R_{\mathrm{L}}^2} = 0.393$
- **Radio nominal del núcleo:** $R_c = 380\ \mathrm{km} = 3.80 \times 10^{5}\ \mathrm{m}$ *(valor nominal de referencia provisional)*

---

## 2. Densidad media

Para una esfera de masa $M_{\mathrm{L}}$ y radio $R_{\mathrm{L}}$:

$$\bar{\rho} = \frac{3 M_{\mathrm{L}}}{4 \pi R_{\mathrm{L}}^3}$$

$$\boxed{\bar{\rho} \approx 3342.15294\ \mathrm{kg/m^3}}$$

---

## 3. Sistema de ecuaciones (dos capas uniformes)

Definimos las fracciones geométricas normalizadas de volumen y momento de inercia del núcleo:

$$x = \left(\frac{R_c}{R_{\mathrm{L}}}\right)^3, \qquad y = \left(\frac{R_c}{R_{\mathrm{L}}}\right)^5$$

y las densidades adimensionales normalizadas respecto a $\bar{\rho}$ (para el núcleo y para el manto, respectivamente):

$$a = \frac{\rho_c}{\bar{\rho}}, \qquad b = \frac{\rho_m}{\bar{\rho}}$$

Imponiendo la conservación de masa total y el momento de inercia normalizado $I / (M_{\mathrm{L}} R_{\mathrm{L}}^2) = 0.393$ (con factor geométrico $2/5 = 0.4$, de modo que $0.393 / 0.4 = 0.9825$):

$$x a + (1 - x) b = 1$$

$$y a + (1 - y) b = 0.9825$$

La solución analítica del sistema es:

$$a = \frac{1 - y - 0.9825(1 - x)}{x - y}, \qquad b = \frac{0.9825 x - y}{x - y}$$

---

## 4. Resultado para $R_c = 380\ \mathrm{km}$

Con $R_c = 380\ \mathrm{km}$ y $R_{\mathrm{L}} = 1737.4\ \mathrm{km}$:

$$x \approx 0.0104628823, \qquad y \approx 0.0005005171$$

$$a \approx 2.73823176, \qquad b \approx 0.98162079$$

Multiplicando por $\bar{\rho}$:

$$\boxed{\rho_c \approx 9151.59\ \mathrm{kg/m^3}}$$

$$\boxed{\rho_m \approx 3280.73\ \mathrm{kg/m^3}}$$

---

## 5. Sensibilidad al radio del núcleo

Variación de las densidades del núcleo ($\rho_c$) y del manto ($\rho_m$) al modificar el radio nominal del núcleo $R_c$ (manteniendo fijos $M_{\mathrm{L}}$, $R_{\mathrm{L}}$ e $I / (M_{\mathrm{L}} R_{\mathrm{L}}^2) = 0.393$):

| Radio del núcleo ($R_c$) | Densidad núcleo ($\rho_c$, $\mathrm{kg/m^3}$) | Densidad manto ($\rho_m$, $\mathrm{kg/m^3}$) |
| --- | --- | --- |
| $350\ \mathrm{km}$ | $10737.98$ | $3281.19$ |
| $380\ \mathrm{km}$ | $9151.59$ | $3280.73$ |
| $400\ \mathrm{km}$ | $8341.39$ | $3280.39$ |

---

## 6. Interpretación, alcance y decisión

- **Qué satisface:** estos valores satisfacen simultáneamente las restricciones matemáticas de masa total y factor de momento de inercia dentro del modelo uniforme de dos capas.
- **Qué NO demuestra:** no demuestran que $\rho_c$ y $\rho_m$ representen la estructura mineralógica, composicional o térmica real de la Luna.
- **Estado y decisión:** se conserva `two-layer-uniform-v0.1` con $R_c = 380\ \mathrm{km}$ como **referencia matemática provisional** de anclaje. Queda `PENDIENTE` la comprobación de compatibilidad con ecuaciones de estado (EOS), composición, presión y perfil térmico; no se ajusta $R_c$ *ad hoc* para forzar compatibilidad con una EOS, y si el modelo uniforme resulta insuficiente, se sustituirá por una parametrización radialmente variable en una versión posterior.
