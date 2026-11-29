# EXP-LUNA-002 | Lunar Phases

**Estado:** expediente de investigación en construcción  
**Versión documental:** 0.2.0  
**Hipótesis:** comparar una historia lunar convencional de impactos, diferenciación y evolución mareal (H₀) con la hipótesis alternativa de fragmentación y reacumulación global posterior a la formación lunar (H₁).

## Propósito

Este repositorio conserva la trazabilidad de la investigación: pregunta inicial, hipótesis rivales, DAG, reglas de inferencia, fichas de muestras, fuentes, incertidumbres y decisiones metodológicas. No presenta H₁ como un hecho ni convierte anomalías locales en evidencia global.

## Estado actual

- **Metodología:** DAG de cuatro capas y filtro F-CM-001 definidos.
- **Caso 1:** Apollo 17, muestra 72255, brecha de fundido de impacto con clasto Civet Cat norite. Clasificación provisional Nivel 1.
- **Caso 2:** Apollo 16, brecha de regolito 65745,7. Clasificación provisional Nivel 1.
- **Caso 3:** meteorito lunar SaU 169, con relación publicada con brechas Apollo 12; no se cuenta como región/evento independiente sin resolver pairing y procedencia.
- **Modelo candidato:** H1-CAND-01, fragmentación posterior a la formación lunar y reacreción, aún sin contraste discriminante.
- **Balance dinámico:** especificación de restricciones físicas, conservación, arquitectura numérica y criterios de evaluación; sin parámetros ni simulaciones propios.
- **Estructura interna:** modelo uniforme provisional de dos capas, con solución matemática para masa y momento de inercia; compatibilidad física con EOS y perfil térmico pendiente. Véase `docs/estructura-interna-two-layer-uniform-v0.1.md`.
- **Plantillas:** F-CM-001-A (estructura/dinámica global) y F-CM-001-B (isótopos/mineralogía).
- **Pendientes:** cotejo de suplementos y datos puntuales, conciliación de masa de 72255, auditoría de SaU 169 y parametrización dinámica.

## Estructura

- `docs/origen-y-pregunta.md`: inicio, motivación y alcance.
- `methodology/dag-v0.1.md`: arquitectura del grafo y reglas de inferencia.
- `methodology/F-CM-001.md`: filtro de convergencia multiescala.
- `docs/modelo-candidato-H1-CAND-01.md`: mecanismo y predicciones obligatorias de H₁.
- `docs/balance-dinamico-H1-CAND-01.md`: balance físico y especificación de simulación para H1-CAND-01.
- `docs/estructura-interna-two-layer-uniform-v0.1.md`: solución matemática provisional del modelo uniforme de dos capas.
- `docs/estado-hipotesis-plantillas.md`: estado consolidado y registro de casos.
- `templates/`: plantillas de discriminación geofísica y mineralógica.
- `samples/`: expedientes por muestra, incluido SaU 169 en `samples/meteoritos-lunares/`.
- `data/registro-evidencias.csv`: registro compacto de afirmaciones y estados.
- `sources/bibliografia.md`: fuentes y alcance documental.
- `article/esquema-substack.md`: posible estructura de divulgación.

## Regla central

**CLAIM ≠ EVIDENCE ≠ INTERPRETATION.** La ausencia de un dato se registra como `PENDIENTE`, nunca como evidencia a favor o en contra. Ninguna observación de una muestra puntual puede saltar directamente a H₁.

## Cómo leer los estados

- `VERIFICADO`: dato cotejado con una fuente primaria o catálogo pertinente, dentro del alcance indicado.
- `PENDIENTE`: falta recuperar o cotejar la fuente/dato necesario.
- `REQUIERE CONCILIACIÓN`: existen registros discrepantes que no deben resolverse por conjetura.
- `INTERPRETACIÓN`: lectura publicada o hipótesis de trabajo, no observación directa.

Este archivo es un expediente de investigación en evolución, no una conclusión científica definitiva.
