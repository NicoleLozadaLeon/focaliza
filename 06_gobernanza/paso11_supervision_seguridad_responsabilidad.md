# Supervisión humana, seguridad y responsabilidad de Focaliza-IA

Anexo del artículo *Auditoría ética: inteligencia artificial para asignar bonos contra la pobreza en Bolivia* (Nicole Lozada León, UCB Santa Cruz). Los números salen del notebook `04_notebooks/auditoria_focaliza_ia.ipynb`, secciones 7, 8 y 11.a. **Todos los criterios de este anexo son propuestas normativas de la autora:** el cupo, la tolerancia de 5 puntos, la zona gris, los plazos, los idiomas y las reglas de suspensión. No son normas vigentes ni estándares externos.

## 1. Supervisión humana

El modelo **propone** y una persona **decide** en los casos dudosos (*human-in-the-loop*). El sistema completo se vigila de forma continua (*human-on-the-loop*). Ninguna exclusión es definitiva sin la posibilidad de revisión humana.

### Por qué una zona gris simétrica no basta

| Zona de revisión | % de postulaciones a revisar | % de revisados que son pobres | % de pobres urbanos excluidos que alcanza | % de pobres rurales excluidos que alcanza |
|---|---|---|---|---|
| ±5 pts alrededor del umbral (0,504) | 9,5 % | 47,8 % | 12,7 % | 15,7 % |
| ±10 pts | 18,6 % | 50,3 % | 25,4 % | 39,7 % |
| Solo por debajo del umbral, −10 pts | 10,2 % | 46,4 % | 25,4 % | 39,7 % |
| Solo por debajo del umbral, −20 pts | 21,5 % | 40,8 % | 48,7 % | 66,9 % |

El hogar pobre urbano excluido tiene una probabilidad media de 0,29 (promedio de 520 hogares de prueba), muy por debajo del umbral. Por eso el diseño combina tres vías.

### Diseño

| Mecanismo | Diseño propuesto |
|---|---|
| 1. Zona gris | Hogares con probabilidad entre **0,404 y 0,504** pasan a revisión de trabajo social antes de la decisión (10,2 % de las postulaciones). |
| 2. Verificación de ingresos urbana | Los hogares urbanos no seleccionados pueden pedir una verificación de ingresos con declaración jurada y cruce con registros de empleo formal y aportes. Es la respuesta al hallazgo central: el modelo no mide el ingreso. |
| 3. Rechazo provisional | Toda exclusión se comunica como provisional durante 30 días, con la explicación de los factores principales. |
| Apelación | Canales presenciales, telefónicos y comunitarios, sin exigir internet. Idiomas: castellano, quechua, aymara y guaraní, con intérprete para otros idiomas oficiales. Plazo para apelar: 30 días; respuesta en **15 días hábiles**; pago retroactivo si prospera. |
| Hogares fuera de la zona gris | Un hogar muy por debajo del umbral puede pedir revisión por apelación (vía 3) o por verificación de ingresos (vía 2). La resuelve un trabajador social distinto del que hizo la primera evaluación, en el mismo plazo de 15 días hábiles. |
| Capacidad de anular | El revisor puede cambiar la decisión y debe registrar el motivo en un campo obligatorio del registro. |
| Sesgo de automatización | Capacitación sobre los límites del modelo; **revisión ciega**, sin ver el puntaje, en el 20 % de los casos; auditoría del equipo si la coincidencia revisor–modelo supera el 95 % en un trimestre. |

### Capacidad operativa (estimación con supuestos)

| Escenario | Revisiones | Supuestos | Personal estimado |
|---|---|---|---|
| Despliegue con zona gris | 10,2 % de las postulaciones | 20 000 postulaciones por ciclo; 8 revisiones diarias por persona; 60 días hábiles | 20 000 × 0,102 / (8 × 60) ≈ **5 trabajadores sociales** |
| Piloto con revisión de todos los rechazos | ≈ 70 % del lote (los no seleccionados) | 10 municipios; 20 000 postulaciones; mismos rendimientos | 20 000 × 0,70 / (8 × 60) ≈ **29 trabajadores sociales** |

Los supuestos de volumen y rendimiento son ilustrativos. Antes del piloto deben medirse en campo, junto con el costo por revisión.

## 2. Seguridad

| Amenaza | Ejemplo | Control propuesto |
|---|---|---|
| Manipulación de entradas | Ocultar bienes con mucho peso (refrigerador, internet) | Verificación de campo aleatoria del 5 % de los beneficiarios; priorizar variables difíciles de falsear |
| Intermediarios | Tramitadores que inducen respuestas | Formulario llenado por personal del programa; detección de patrones anómalos; denuncia anónima |
| Envenenamiento de datos | Registros alterados antes de reentrenar | Versionado de datos y modelo con hash; doble aprobación para cambios |
| Acceso no autorizado | Fuga de la base de postulantes | Acceso por rol con mínimo privilegio, cifrado, registro de accesos auditado mensualmente; retención máxima de 5 años y eliminación verificada |
| Cambio de finalidad | Uso tributario, policial o partidario | Prohibición expresa en la norma del programa. La Encuesta de Hogares solo se usa para entrenar y auditar: su uso administrativo está prohibido (art. 5 del D.L. 1405) |
| Reidentificación en publicaciones | Con UPM + tamaño del hogar, el 80,8 % de los hogares de la muestra queda en clases con k < 5 (unicidad muestral) | Publicar solo agregados con k ≥ 10, sin UPM, con supresión complementaria |
| Deriva del modelo | Marco muestral de 2012, canasta de 2016, crisis | Monitoreo trimestral; reentrenamiento anual o ante alerta |
| Falla del sistema | Caída en el periodo de pago | Procedimiento manual de respaldo con la lista vigente |

Estos controles son propuestas de diseño: no se implementaron ni se probaron en un sistema real.

## 3. Responsabilidad

### Matriz RACI completa

R = responsable (ejecuta), A = aprueba (rinde cuentas), C = consultado, I = informado.

| Actividad | Equipo técnico | Comité de ética | Ministro/a | Coordinador/a del programa | Trabajo social | Auditor independiente | Defensoría y sociedad civil | Hogar |
|---|---|---|---|---|---|---|---|---|
| Definir criterios de elegibilidad y cupo | R | C | A | C | C | – | C | I |
| Entrenar y validar el modelo | R | C | I | A | – | – | – | – |
| Auditoría de fairness semestral | C | A | I | I | – | R | C | I |
| Monitoreo mensual de FNR por grupo | R | A | I | I | C | – | – | – |
| Revisión de zona gris y apelaciones | C | – | – | A | R | – | – | I |
| Verificación de ingresos urbana | C | – | – | A | R | – | – | I |
| Activar alerta (brecha 5–10 pts) | R | A | I | C | I | C | I | – |
| Suspender el sistema | C | R | A | I | I | C | I | I |
| Reanudar tras suspensión | C | C | A | C | C | R | C | I |
| Publicar ficha del modelo y de los datos | R | A | I | I | – | C | I | I |

**Autoridad suplente:** si el ministro o ministra no está disponible, la suspensión la aprueba el viceministro o viceministra del área. El comité de ética puede suspender de forma provisional sin esperar esa aprobación.

### Protocolo de alertas y suspensión

| Situación | Acción | Quién | Plazo |
|---|---|---|---|
| Brecha de FNR entre grupos ≤ 5 pts | Operación normal, monitoreo mensual | Equipo técnico | — |
| Brecha entre 5 y 10 pts | **Alerta:** plan de corrección (revisión ampliada del grupo afectado, recalibración o verificación de ingresos) | Equipo técnico (R), comité de ética (A) | Plan en 30 días; nueva medición en 60 |
| Brecha > 10 pts en dos mediciones seguidas, o FNR global > 30 % | **Suspensión** de la asignación automática; vuelta a revisión 100 % humana | Comité de ética (R), ministro/a o suplente (A) | Inmediata |
| Daño grave (error masivo, fuga de datos, uso indebido) | **Alerta inmediata** y suspensión provisional | Comité de ética | 24 horas |
| Reanudación | Solo después de una auditoría independiente que verifique brecha ≤ 5 pts y FNR global ≤ 30 % en validación | Auditor (R), comité y ministro/a (A) | — |

Con los resultados actuales (brecha de 31,6 pts; FNR global de 44,3 %), el sistema no podría empezar a operar.

### Otros mecanismos

- **Registro de cada decisión:** versión del modelo, probabilidad, decisión propuesta, revisor, decisión final y motivo. Se conserva 5 años.
- **Ficha del modelo y ficha de los datos públicas:** deben decir que el modelo no mide ingreso y que excluye más a los hogares pobres urbanos.
- **Participación:** el criterio de equidad (FNR) y la tolerancia de 5 puntos se definieron sin participación de hogares. Un piloto debe consultarlos con organizaciones sociales y con la Defensoría del Pueblo antes de fijarlos.

## 4. Base legal de un sistema real

La Encuesta de Hogares no puede usarse para decidir sobre hogares concretos. Un sistema real necesitaría un registro administrativo propio con **base jurídica** explícita, finalidad limitada, minimización de datos, seguridad, información al hogar, derecho a impugnar y supervisión independiente. El consentimiento informado puede complementar esa base legal, pero no la reemplaza.
