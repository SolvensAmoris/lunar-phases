# EXP-LUNA-002 | DAG v0.1

## Arquitectura de cuatro capas

1. **ESTADOS:** condiciones físicas de cuerpos, materiales o subsistemas en un momento.
2. **EVENTOS:** procesos físicos desplegados en episodios temporales: impacto, choque, fusión, fragmentación, eyección, reacumulación, enfriamiento.
3. **OBSERVACIONES:** mediciones y registros documentados: U–Pb, Ar–Ar, Rb–Sr, Sm–Nd, texturas, mineralogía, petrología, geofísica y dinámica orbital.
4. **INTERPRETACIONES:** explicaciones posibles, hipótesis rivales, alternativas y niveles de incertidumbre.

## Bifurcación de escala obligatoria

```text
OBSERVACIONES
  └─→ interpretación y evaluación de procedencia
       ├─→ IMPACTO LOCAL / REGIONAL / DE CUENCA
       │     └─→ choque, fundido, mezcla de eyecta,
       │          brechificación o reinicio isotópico localizado
       │          (compatible con H₀)
       └─→ CANDIDATO A FRAGMENTACIÓN Y REENSAMBLAJE GLOBAL (H₁)
             └─→ solo tras superar F-CM-001 y contrastar
                  predicciones globales independientes
```

Un impacto de cuenca puede ser enorme y regional sin implicar la desintegración global de la Luna. No se equiparan las escalas local, regional, de cuenca y global.

## Despliegue temporal y aciclicidad

La historia física puede contener ciclos o procesos recurrentes. El DAG analítico permanece acíclico al representar cada episodio con un identificador temporal nuevo: impacto₁, brechificación₁, impacto₂, etc. Las flechas expresan dependencia, compatibilidad o producción posible, no causalidad demostrada por sí mismas.

## Reglas de inferencia

- Ninguna observación se convierte automáticamente en evento.
- Una observación puede ser compatible con varias historias físicas (equifinalidad).
- No se generalizan datos de submuestras, granos o clastos a la muestra completa.
- No se generaliza una muestra a una región lunar ni a toda la Luna sin evidencia independiente.
- La ausencia de evidencia solo restringe una hipótesis si se conocen detectabilidad, preservación y sesgo de muestreo. En caso contrario, se registra como PENDIENTE.
- La cronología de cada reloj debe conservar sistema isotópico, material analizado, incertidumbre, nivel de confianza y significado geológico.
- Coincidencia de edades no equivale a identidad de evento.
- Los datos dependientes (misma brecha, mismo clasto, misma sección, mismo laboratorio o mismo evento de eyección) no se cuentan como réplicas independientes sin justificación.

## Esquema de trazabilidad

Cada afirmación debe registrar, cuando esté disponible:

- ID estable.
- Material y subunidad exactos.
- Tipo de observación y método.
- Valor, unidad e incertidumbre.
- Edad o proceso que el método puede fechar.
- Fuente, DOI/URL, tabla/figura/suplemento/página.
- Estado: VERIFICADO, PENDIENTE, REQUIERE CONCILIACIÓN o INTERPRETACIÓN.
- Alternativas H₀/H₁ y límites de inferencia.

## Estado del DAG

La bifurcación local/regional frente a global está incorporada conceptualmente. La representación gráfica formal y la incorporación de líneas geofísicas/dinámicas siguen abiertas.
