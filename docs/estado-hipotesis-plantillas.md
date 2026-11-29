# EXP-LUNA-002 | Estado del expediente, hipótesis y plantillas F-CM-001

> **Principio rector:** reconstruir historias físicas posibles a partir de observaciones verificables sin forzar los datos hacia una hipótesis. Ninguna observación se convierte automáticamente en evento; la falta de datos no es refutación ni confirmación.

## 1. Arquitectura de inferencia

El DAG analítico conserva cuatro capas: **ESTADOS**, **EVENTOS**, **OBSERVACIONES** e **INTERPRETACIONES**. Los procesos recurrentes se despliegan como episodios sucesivos (t₁, t₂, …, tₙ) para mantener aciclicidad en el grafo de análisis.

Reglas:
1. Dato medido y proceso inferido ocupan nodos distintos.
2. Las observaciones compatibles con varias historias se ramifican hacia alternativas competitivas (equifinalidad).
3. La ausencia de señal solo restringe si el mecanismo la exige, es preservable y el método tiene cobertura/resolución suficientes; de lo contrario, PENDIENTE.
4. No fusionar edades de cristalización, choque, brechificación, matriz ni exposición cósmica.

## 2. Hipótesis contrastadas

### H₀
La historia lunar se explica mediante formación inicial, diferenciación, enfriamiento, magmatismo/volcanismo, evolución mareal/orbital e impactos discretos locales, regionales o de cuenca sobre un cuerpo lunar coherente. H₀ incluye impactos gigantes y formación de cuencas; no significa ausencia de catástrofes.

### H₁
La Luna ya formada experimentó uno o varios episodios posteriores de fragmentación parcial o extensa a escala global y reacreción gravitacional. H₁ es distinta del impacto gigante que originó el sistema Tierra–Luna.

### H1-CAND-01
Modelo candidato en especificación: colisión posterior a la formación lunar, fragmentación global parcial/extensa y reacreción de material ligado al sistema Tierra–Luna. Parámetros abiertos: impactor, geometría, energía, estado térmico/reológico, fracciones ligadas/escapadas, momento angular y cronología. No está contrastado ni respaldado de forma discriminante frente a H₀.

Predicciones obligatorias:
- balance dinámico con SPH/N-cuerpos y compatibilidad con el sistema actual;
- cronología diferenciable de cristalización heredada, choque/fragmentación, reacreción/enfriamiento e impactos posteriores;
- huella estructural global definida a priori;
- registro mineralógico/isotópico replicable en regiones independientes;
- cuantificación de eyección a Tierra/espacio y preservación de sus consecuencias.

## 3. F-CM-001 | Filtro de Convergencia Multiescala

Los seis filtros deben superarse simultáneamente. **No se compensan filtros insatisfechos.** La falta de datos se registra PENDIENTE.

| Filtro | Pregunta | Regla |
|---|---|---|
| Distribución | ¿Hay señales en al menos dos regiones lunares geológicamente distintas? | Una muestra o misión no basta. |
| Independencia | ¿Son contextos sin vínculo de eyección/pairing? | Secciones, clastos de una brecha y meteoritos emparejados no cuentan como sitios independientes. |
| Familias | ¿Convergen dos familias de evidencia? | Ej. isotopía + textura/geofísica; revisar dependencias. |
| Cronología | ¿Las edades forman una secuencia compatible dentro de incertidumbres? | No agrupar edades distintas en un evento. |
| Poder discriminante | ¿El patrón es más esperable bajo H₁ que bajo H₀? | Si ambas predicen lo mismo, NO DISCRIMINANTE. |
| Predicción global | ¿H₁ anticipa consecuencias verificables fuera del sitio inicial? | Formular antes de inspeccionar los datos de contraste. |

### Niveles de clasificación

- **Nivel 0:** evidencia insuficiente para evaluar por falta de trazabilidad o datos esenciales.
- **Nivel 1:** compatible con procesos locales/regionales/de cuenca bajo H₀; no discrimina H₁.
- **Nivel 2:** anomalía multisitio con señales independientes; H₀ aún puede explicarlas.
- **Nivel 3:** candidato serio para H₁; supera todos los filtros y produce predicciones globales contrastables que H₀ no explica con igual facilidad.

No se promueve Nivel 1 directamente a Nivel 3. Nivel 2 tampoco equivale a confirmación.

### Controles

- Procedencia de meteoritos: NO DETERMINADA salvo evidencia suficiente.
- Pairing/eyección común: revisar antes de contar meteoritos como independientes.
- Coincidencias ~3.9 Ga: no son convergencia hacia H₁ por sí solas; contrastar frente a impactos de cuenca bajo H₀.

## 4. Plantillas de discriminación

- [F-CM-001-A: estructura y dinámica lunar global](../templates/F-CM-001-A-estructura-dinamica.md)
- [F-CM-001-B: patrón isotópico y mineralógico](../templates/F-CM-001-B-isotopos-mineralogia.md)

Ambas son propuestas de prueba, no evidencia.

## 5. Registro de casos

| Código | Caso | Estado resumido | Clasificación |
|---|---|---|---|
| EXP-LUNA-002-A | Apollo 17, 72255 | Circones antiguos, fosfatos ~3.922 Ga, matriz resumida ~3.8 Ga; masa requiere conciliación. | Nivel 1 provisional |
| EXP-LUNA-002-B | Apollo 16, 65745,7 | Dos clastos con rangos U–Pb reportados; tablas/suplemento pendientes. | Nivel 1 provisional |
| EXP-LUNA-002-C | Meteorito SaU 169 | Brecha dilitológica; edad U–Pb de circones ~3.920 Ga; relación publicada con brechas Apollo 12. | Nivel 1 provisional; independencia regional no demostrada |

## 6. Balance y siguiente paso

Con los casos actualmente incorporados no hay observación que exija H₁ ni que supere F-CM-001. Las señales revisadas son compatibles con impactos locales/regionales/de cuenca y procesos térmicos/isotópicos bajo H₀.

Siguiente trabajo:
1. Aplicar formalmente F-CM-001-B a 72255 y 65745,7.
2. Auditar SaU 169 y su relación con el grupo Apollo 12.
3. Acotar parámetros mínimos de H1-CAND-01 mediante balance dinámico y simulaciones, sin ajustar el modelo a posteriori.
