# Balance dinámico de H1-CAND-01

**Expediente:** `EXP-LUNA-002`  
**Versión:** 0.2  
**Estado:** especificación de evaluación; sin parámetros físicos fijados ni simulaciones propias.  
**Alcance:** colisión posterior a la formación lunar, no el impacto gigante de origen del sistema Tierra–Luna.

## 1. Propósito y alcance

Este documento define las restricciones que debe satisfacer H1-CAND-01: una colisión de alta energía sobre una Luna ya formada y al menos parcialmente consolidada, seguida de fragmentación parcial o extensa y reacreción de parte del material.

La hipótesis no se considera demostrada por los datos registrados en EXP-LUNA-002. El objetivo es establecer una evaluación reproducible sin asignar valores no establecidos ni confundir etapas:

1. El impacto transfiere energía y momento.
2. El cuerpo se deforma, fragmenta, funde o vaporiza según la respuesta material.
3. El material se distribuye entre destinos gravitacionales distintos.
4. Una fracción puede reacrecer.
5. El cuerpo resultante debe satisfacer restricciones observables de la Luna actual.

Que ocurra una etapa no demuestra las siguientes. Fragmentar no implica retención; retener no implica reacreción; reacrecer no implica compatibilidad con la Luna actual.

## 2. Parámetros de entrada pendientes

Todo parámetro no especificado se registra como **`PENDIENTE`**. No se trata como valor medido ni se infiere solo para completar una simulación.

### 2.1 Estado previo de la Luna

| Parámetro | Descripción | Estado |
|---|---|---|
| Masa \(M_{\mathrm L}\) | Masa lunar previa al evento | `PENDIENTE` |
| Radio \(R_{\mathrm L}\) | Radio previo al evento | `PENDIENTE` |
| Estructura interna | Corteza, manto, núcleo y perfiles de densidad | `PENDIENTE` |
| Estado térmico | Temperatura, gradientes y fracción fundida | `PENDIENTE` |
| Reología | Resistencia, daño, porosidad y respuesta a choque | `PENDIENTE` |
| Estado orbital | Órbita respecto de la Tierra y fase orbital | `PENDIENTE` |
| Rotación | Velocidad, eje y orientación del giro | `PENDIENTE` |

### 2.2 Impactor y geometría

| Parámetro | Descripción | Estado |
|---|---|---|
| Masa \(m_i\) y relación \(m_i/M_{\mathrm L}\) | Masa absoluta y relativa | `PENDIENTE` |
| Velocidad \(v_{\mathrm{imp}}\) | Velocidad relativa en el instante de contacto y marco definido | `PENDIENTE` |
| Parámetro de impacto \(b\) | Geometría del encuentro, con convención explícita | `PENDIENTE` |
| Composición y estructura | Silicatos, metal, volátiles, diferenciación y porosidad | `PENDIENTE` |
| Rotación del impactor | Magnitud y orientación, si es relevante | `PENDIENTE` |

La velocidad de escape lunar local (~2.38 km/s) es solo una escala. No determina por sí misma la retención en el sistema Tierra–Luna. Deben calcularse velocidades relativas, energía orbital y potencial gravitatorio de los cuerpos incluidos.

### 2.3 Modelo material

Debe declararse la ecuación de estado (EOS), la tabla de fases y el modelo de resistencia/daño utilizado. La EOS debe cubrir el rango de presión y temperatura alcanzado y describir de forma adecuada los estados sólido, fundido, vapor y mezclas de fases cuando sean relevantes. La elección de EOS no es un detalle intercambiable: puede cambiar la fracción de vapor, el transporte de momento angular y la convergencia numérica.

No se fija aquí una EOS concreta. La selección, calibración, dominio de validez y sensibilidad a modelos alternativos quedan `PENDIENTE`.

## 3. Escalas de impacto y disrupción

Como descriptor inicial puede calcularse la energía específica de impacto en el marco del centro de masa:

\[
Q_R = \frac{1}{2}\frac{\mu v_{\mathrm{imp}}^2}{M_{\mathrm{tot}}},
\qquad
\mu=\frac{M_{\mathrm L}m_i}{M_{\mathrm L}+m_i},
\qquad
M_{\mathrm{tot}}=M_{\mathrm L}+m_i.
\]

Este valor resume una escala energética por unidad de masa total; no representa la energía realmente acoplada a la Luna ni determina por sí solo el resultado. La geometría oblicua puede hacer que solo una fracción del impactor interactúe directamente con el objetivo.

La literatura utiliza el umbral de disrupción catastrófica \(Q^*_{RD}\), asociado a que el remanente mayor tenga aproximadamente la mitad de la masa total, y extensiones para impactos oblicuos. Su valor depende de la razón de masas, velocidad, parámetro de impacto, densidad y propiedades materiales. En este expediente se usará, si procede, como descriptor comparativo y no como umbral universal transferible sin validación a una Luna diferenciada, coherente y posiblemente estratificada.

La energía de ligadura gravitatoria de una esfera uniforme,

\[
U_{\mathrm{grav,L}} \sim \frac{3}{5}\frac{G M_{\mathrm L}^{2}}{R_{\mathrm L}},
\]

ofrece otra escala, pero tampoco es un umbral suficiente de fragmentación. No sustituye la hidrodinámica, la resistencia material ni la gravedad propia.

## 4. Balance de masa

Cada ejecución deberá cerrar el inventario del sistema modelado:

\[
M_{\mathrm{inicial}} =
M_{\mathrm{final,contabilizada}} + \Delta M_{\mathrm{numérico}}.
\]

Aquí \(M_{\mathrm{inicial}}=M_{\mathrm L}+m_i\). El término final debe separar destinos mutuamente excluyentes:

- remanente lunar reacrecionado;
- otros remanentes ligados a la Luna o en órbita lunar;
- material ligado a la Tierra o en órbita terrestre;
- material que impacta la Tierra u otro cuerpo;
- material no ligado que escapa del sistema definido;
- material que cruza el límite del dominio computacional y cuyo destino aún no puede determinarse.

Se informarán inventario inicial, masa de cada destino, criterio de clasificación, residuo y tolerancia. El signo de \(\Delta M_{\mathrm{numérico}}\) se define como masa inicial menos masa final contabilizada. Una salida por el borde del dominio no equivale automáticamente a escape físico. Si el residuo excede la tolerancia predefinida, el resultado no es evaluable hasta resolverlo.

## 5. Balance de energía

La contabilidad debe declarar el sistema y separar, sin doble conteo:

- energía cinética de traslación y rotación;
- energía potencial gravitatoria propia y entre cuerpos incluidos;
- energía interna;
- cambios de fase y energía asociada;
- trabajo de deformación y disipación;
- flujo de energía a través de los límites del dominio;
- torques o transferencias con cuerpos excluidos, cuando correspondan;
- error numérico.

La conversión de energía mecánica en energía interna, fusión, vaporización o trabajo no es una pérdida de energía total. Las categorías, signos y términos incluidos deben definirse antes de interpretar resultados. Comparar energía inicial y final requiere el mismo sistema contable y marco de referencia.

## 6. Balance de momento lineal y angular

La simulación deberá declarar el sistema considerado: Luna–impactor, Tierra–Luna–impactor o sistema ampliado. Si se excluyen cuerpos que ejercen fuerzas o torques relevantes, sus efectos deberán registrarse como intercambios externos o como limitaciones del modelo.

El momento angular debe tratarse como **vector**, no solo como magnitud escalar. Se informarán:

- componentes orbitales y rotacionales iniciales y finales;
- contribución del impactor;
- redistribución entre cuerpos, disco y fragmentos;
- momento angular transportado por material que escapa o impacta otros cuerpos;
- torques externos;
- residuo y tolerancia numérica.

También se informará el balance de momento lineal del sistema definido. Las comparaciones con el sistema Tierra–Luna actual deberán indicar qué evolución posterior se incluye o excluye, por ejemplo mareas y torques solares. No se permite comparar directamente un estado inmediatamente posterior al choque con el sistema actual sin modelar o declarar esa evolución intermedia.

## 7. Reacreción y compatibilidad con la Luna actual

La fracción reacumulada no basta para considerar viable una configuración. El estado final deberá contrastarse con restricciones observables fijadas **antes** de examinar los resultados:

- masa total y distribución de masa;
- estructura interna y diferenciación;
- composición global y distribución de elementos;
- estado térmico y evolución de enfriamiento;
- órbita, excentricidad e inclinación;
- rotación y orientación del eje;
- momento angular del sistema Tierra–Luna;
- inventario de material transferido, perdido o retenido.

La lista concreta, fuentes, incertidumbres y tolerancias quedan `PENDIENTE`. No debe seleccionarse después de la simulación únicamente aquello que el resultado sí reproduce.

### Escalas de tiempo

Se compararán tiempos de fragmentación, dispersión, colisión, reacreción, enfriamiento, solidificación y recristalización. Debe indicarse qué materiales permanecen sólidos, se funden o vaporizan, reacrecionan antes de enfriarse o se consolidan posteriormente.

Las edades minerales no se asignarán automáticamente a fragmentación o reacreción. Se mantendrán separados los relojes de cristalización heredada, choque, brechificación/formación de matriz, recristalización y exposición a rayos cósmicos.

### Material no reacumulado

Se cuantificarán las fracciones que permanecen en órbita, impactan la Tierra u otros cuerpos, escapan del sistema o quedan en destinos no resueltos. Para cada destino se evaluarán masa, distribución de tamaños y velocidades, trayectorias, detectabilidad y mecanismos de preservación, alteración o borrado. Todo flujo no calculado queda `PENDIENTE`.

## 8. Arquitectura numérica y controles de simulación

La evaluación puede requerir métodos acoplados, no una sola simulación indiferenciada:

1. **Hidrodinámica del impacto:** resolver choque, deformación, fragmentación, calentamiento y cambios de fase con autogravedad y EOS apropiada.
2. **Transición de régimen:** documentar cuándo y con qué criterio el material puede pasar de resolución hidrodinámica a representación de cuerpos/partículas gravitacionales.
3. **Evolución gravitacional:** seguir dispersión, encuentros, colisiones y reacreción mediante un método N-cuerpos o equivalente, conservando trazabilidad de masa y momento angular.
4. **Evolución posterior:** incorporar mareas y perturbaciones externas solo si están dentro del alcance; de lo contrario, declararlas fuera del modelo.

Cada etapa deberá registrar código y versión, método, resolución, paso temporal, dominio, condiciones de frontera, autogravedad, suavizado gravitatorio, tratamiento de colisiones, viscosidad artificial u otros términos numéricos y criterios de transición entre métodos.

### Verificación y convergencia

No se fija un número universal de partículas o celdas. La resolución requerida depende del método, EOS y magnitud de interés. Como mínimo:

- repetir configuraciones con resoluciones crecientes;
- comprobar convergencia de masa del remanente mayor, fracciones por destino, energía, momento angular y distribución de fragmentos;
- variar tamaño del dominio y condiciones de frontera;
- comparar, cuando sea viable, métodos o códigos independientes;
- ejecutar pruebas de conservación y problemas de referencia;
- documentar sensibilidad a EOS, reología, resistencia, porosidad y parámetros numéricos.

La literatura muestra que EOS y resolución pueden alterar el resultado y su aparente convergencia. Una ejecución visualmente plausible no constituye validación.

## 9. Salidas mínimas por ejecución

1. Identificador y hash de configuración, código y versión.
2. Parámetros iniciales, unidades, marco de referencia y procedencia de cada valor.
3. Balance de masa por destino, residuo y tolerancia.
4. Balance energético con sistema contable, términos y residuo.
5. Balance de momento lineal y angular, torques y residuos.
6. Distribución de masa, tamaños, velocidades, composición y estado térmico, según capacidad del modelo.
7. Cronología de impacto, fragmentación, dispersión, colisiones y reacreción.
8. Propiedades del remanente y contraste con restricciones observables fijadas previamente.
9. Sensibilidad a resolución, dominio, EOS, condiciones iniciales y método.
10. Limitaciones, física omitida, incertidumbres y fallos conocidos.

Los datos de entrada, archivos de configuración, salidas y scripts de análisis deberán conservar hashes para permitir repetición y auditoría.

## 10. Relación con F-CM-001 y protocolo observacional

Toda salida dinámica propuesta como observación discriminante deberá documentarse mediante cinco pasos:

1. **Observación concreta:** magnitud, soporte físico, método, cobertura y resolución.
2. **Predicción diferencial:** resultado esperado bajo H1-CAND-01 y bajo H₀.
3. **Alternativas locales:** procesos capaces de producir la misma señal.
4. **Replicación independiente:** observaciones o líneas de evidencia no correlacionadas que deberían mostrar coherencia.
5. **Criterio de refutación:** resultado que debilitaría o contradiría la predicción específica.

Después deberá evaluarse contra los **seis criterios vigentes de F-CM-001**. Completar el protocolo no implica superar el filtro. Las plantillas F-CM-001-A y F-CM-001-B siguen siendo aplicables. Ninguna coincidencia de edades ni señal aislada sustituye una predicción diferencial.

## 11. Reglas de interpretación

- **`PENDIENTE`:** falta un parámetro, simulación, fuente, cobertura o cotejo necesario. No es evidencia a favor ni en contra.
- **`DEBILITA ESTA CONFIGURACIÓN`:** una configuración concreta incumple una restricción necesaria o produce resultados incompatibles con condiciones fijadas.
- **`NO DISCRIMINANTE`:** el resultado es explicable de forma comparable bajo H1-CAND-01 y alternativas de H₀.
- **`CONTRADICCIÓN DE MODELO`:** datos adecuados contradicen una consecuencia necesaria de una versión especificada, con cobertura y resolución suficientes.

Rechazar una configuración no descarta automáticamente todas las variantes imaginables de H₁. Una variante nueva deberá declarar por adelantado qué mecanismo o parámetros modifica y qué predicciones nuevas implica. No se permite rescatar una configuración fallida mediante ajustes post hoc sin registrarla como variante distinta.

## 12. Estado actual y próximos pasos

**Estado de H1-CAND-01:** mecanismo candidato; aún no está parametrizado ni evaluado mediante simulaciones específicas.

Antes de una evaluación física se deberá:

- fijar una configuración inicial explícita y justificar parámetros o rangos;
- seleccionar EOS, modelo material y métodos numéricos;
- definir el sistema físico y contable, dominios y condiciones de frontera;
- establecer tolerancias de conservación y pruebas de convergencia;
- fijar restricciones observables de compatibilidad con la Luna actual;
- registrar criterios de comparación y refutación antes de examinar resultados.

Hasta completar esos pasos, no se asigna un resultado favorable o desfavorable a H1-CAND-01 ni se modifican las clasificaciones de muestras de EXP-LUNA-002.

## 13. Referencias metodológicas

1. Canup, R. M. (2014). “Lunar-forming impacts: processes and alternatives.” *Philosophical Transactions of the Royal Society A*, 372, 20130175. https://doi.org/10.1098/rsta.2013.0175  
   Revisión de dinámica de impactos, momento angular, formación de discos, SPH, EOS y evolución posterior.
2. Leinhardt, Z. M. & Stewart, S. T. (2012). “Collisions between gravity-dominated bodies. I. Outcome regimes and scaling laws.” *The Astrophysical Journal*, 745, 79. https://doi.org/10.1088/0004-637X/745/1/79  
   Definiciones de \(Q_R\), \(Q^*_{RD}\), masa del remanente mayor y dependencia de geometría y razón de masas. Sus leyes de escala no se transfieren automáticamente a una Luna diferenciada sin validación.
3. Meier, T., Reinhardt, C. & Stadel, J. (2021). “The EOS/Resolution Conspiracy: Convergence in Proto-Planetary Collision Simulations.” *Monthly Notices of the Royal Astronomical Society*, 505, 1806–1816. https://doi.org/10.1093/mnras/stab1441  
   Sensibilidad conjunta del resultado a EOS y resolución numérica.
4. “Effect of Equation of State and Cutoff Density in Smoothed Particle Hydrodynamics Simulations of the Moon-forming Giant Impact” (2024). *The Planetary Science Journal*. https://doi.org/10.3847/PSJ/ad02f7  
   Ejemplo reciente de sensibilidad a EOS y densidad de corte en simulaciones SPH. Se cita como advertencia metodológica, no como modelo directo de H1-CAND-01.

**Nota de alcance:** estas referencias sustentan controles y herramientas metodológicas de simulación de impactos. No constituyen evidencia empírica a favor de H1-CAND-01.
