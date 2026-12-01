# Impacto social y matriz de riesgos de Focaliza-IA

Anexo del artículo *Auditoría ética: inteligencia artificial para asignar bonos contra la pobreza en Bolivia* (Nicole Lozada León, UCB Santa Cruz). Los números salen del notebook `04_notebooks/auditoria_focaliza_ia.ipynb`: secciones 7, 8 y 12.a. Son **cálculos propios** con los microdatos de la Encuesta de Hogares 2025 del INE, no estadísticas oficiales.

## 1. Impacto social

| Positivo | Negativo |
|---|---|
| Regla igual para todos, más rápida y consistente | Exclusión sistemática de los pobres urbanos: FNR de 55,4 % frente a 23,8 % de los rurales |
| Menos discrecionalidad y clientelismo | Opacidad: el hogar no sabe que el modelo no mide su ingreso |
| Llega a la pobreza rural visible en la vivienda | Hogares no pobres que reciben el bono (error de inclusión) |
| Base para evaluar la política con datos | Estigmatización, conflicto entre vecinos y acceso desigual a la apelación |

### Simulación expandida a escala nacional

Esta simulación aplica el modelo al conjunto de prueba y lo expande con el factor de expansión. **No es un impacto observado.** El intervalo de confianza del 95 % y el coeficiente de variación se obtienen remuestreando las UPM dentro de cada estrato (1 000 réplicas).

| Indicador | Estimación | IC 95 % | CV |
|---|---|---|---|
| Hogares pobres excluidos | ≈ 614 000 | 557 000 a 677 000 | 4,8 % |
| de ellos, urbanos | ≈ 458 000 | 418 000 a 500 000 | 4,6 % |
| Hogares no pobres con bono | ≈ 384 000 | — | — |

Con un cupo del 30 % y una pobreza del 37,8 %, incluso un modelo perfecto dejaría fuera al 20,6 % de los hogares pobres. El resto de la exclusión es error del modelo y recae sobre todo en hogares urbanos con educación y algunos bienes durables, pero con ingresos bajo la línea de pobreza. En el área rural, los hogares pobres excluidos son sobre todo **hogares pequeños** (2,5 personas en promedio), posiblemente de personas mayores. Esta hipótesis no se verificó.

### Efecto de la mitigación con el mismo presupuesto

| Regla (prueba) | Bonos | Excluidos urbanos | Excluidos rurales | Total excluidos | FNR global |
|---|---|---|---|---|---|
| Umbral único | 1 146 | 520 | 121 | 641 | 44,3 % |
| Umbrales por área calibrados | 1 109 | 442 | 244 | 686 | 47,4 % |
| Umbrales por área, **mismo número de bonos** | 1 146 | 427 | 237 | 664 | 45,9 % |

Con el mismo número de bonos, igualar la FNR entre áreas aumenta en 23 los hogares pobres excluidos: 93 urbanos menos y 116 rurales más. De los 45 excluidos adicionales de la regla calibrada, unos 22 se deben a que entrega 37 bonos menos.

## 2. Matriz de riesgos

Probabilidad (P) e impacto (I) en escala de 1 a 3. Nivel = P × I: 1–2 bajo, 3–4 medio, 6–9 alto. Las calificaciones son juicio propio a partir de la evidencia indicada.

| Riesgo | Evidencia | P | I | Nivel | Mitigación | Quién decide | Qué activa la intervención |
|---|---|---|---|---|---|---|---|
| Exclusión desproporcionada de hogares pobres urbanos | FNR 55,4 % vs. 23,8 %; brecha 31,6 pts (IC 95 % por diseño 27,2 a 36,2) | 3 | 3 | **9 alto** | Verificación de ingresos urbana, zona gris, suspensión | Comité de ética | Brecha > 5 pts en el monitoreo mensual |
| La mitigación traslada la exclusión al área rural | Con el mismo presupuesto, +116 excluidos rurales y +23 en total | 2 | 3 | 6 alto | No usar umbrales por grupo con cupo fijo sin evaluación previa | Ministro/a | Propuesta de recalibración |
| Brecha por sexo de la jefatura | FNR 47,7 % vs. 42,5 %; 5,2 pts (IC por diseño 0,2 a 10,0) | 2 | 2 | 4 medio | Monitoreo específico de jefaturas femeninas | Equipo técnico | Brecha > 5 pts |
| Uso indirecto del área | Las entradas predicen el área con AUC 0,968 | 3 | 2 | 6 alto | Auditar siempre por área | Auditor | Cada auditoría semestral |
| Exclusión de hogares pobres pequeños | Caso tipo rural: 2,5 personas, 0,39 menores | 2 | 3 | 6 alto | Zona gris; apelación presencial con intérprete | Coordinador/a | Apelaciones exitosas de hogares pequeños |
| Uso administrativo de la encuesta | Art. 5 del D.L. 1405 | 2 | 3 | 6 alto | Registro administrativo con base jurídica propia | Ministro/a | Cualquier propuesta de uso operativo |
| Reidentificación de hogares | Con UPM + tamaño, 80,8 % en clases con k < 5 (unicidad muestral) | 2 | 3 | 6 alto | Publicar solo agregados con k ≥ 10, sin UPM | Equipo técnico | Cada publicación |
| Error de inclusión | ≈ 384 000 hogares no pobres con bono (simulación) | 3 | 2 | 6 alto | Verificación de campo aleatoria | Coordinador/a | Muestra de verificación > 30 % no pobres |
| Sesgo de etiqueta o medición del ingreso | `p0` mide pobreza por ingreso declarado | 2 | 2 | 4 medio | Contrastar con medida multidimensional | Equipo técnico | Revisión anual |
| Uso político | Cambios de cupo o variables en periodo electoral | 2 | 3 | 6 alto | Comité independiente, reglas publicadas | Comité de ética | Cambio de reglas fuera del calendario |
| Deriva del modelo | Marco 2012, canasta 2016 | 2 | 2 | 4 medio | Monitoreo trimestral, reentrenamiento anual | Equipo técnico | Cambio de distribución de entradas |
| Sobrecarga de revisión | Zona gris: 10,2 %; piloto: ≈ 70 % | 2 | 2 | 4 medio | Dimensionar personal (≈ 5 a 29 personas, con supuestos) | Coordinador/a | Plazo de respuesta > 15 días hábiles |
| Grupos pequeños no auditables | Idiomas minoritarios con n < 30 en prueba | 3 | 1 | 3 medio | Ampliar la muestra o usar registros | Auditor | Cada auditoría |

En todos los casos el hogar puede apelar por las vías del anexo de supervisión: rechazo provisional de 30 días y respuesta en 15 días hábiles.
