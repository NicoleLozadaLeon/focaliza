# Auditoría ética de Focaliza-IA

**Proyecto final de Aspectos Éticos y Sociales de la Inteligencia Artificial.** Nicole Lozada León, Ingeniería en Inteligencia Artificial, Universidad Católica Boliviana "San Pablo", Sede Santa Cruz.

*Focaliza-IA* es un sistema **hipotético** de focalización (*Proxy Means Test*). Un modelo estima la probabilidad de que un hogar sea pobre a partir de su vivienda, sus bienes y su composición, y el bono se entrega al 30 % de hogares con mayor probabilidad. Se entrena y se audita con los microdatos públicos de la **Encuesta de Hogares 2025 del INE Bolivia** (12 726 hogares).

## Contenido del repositorio

| Archivo | Qué demuestra |
|---|---|
| [04_notebooks/auditoria_focaliza_ia.ipynb](04_notebooks/auditoria_focaliza_ia.ipynb) | **Notebook ejecutado de principio a fin** (34 celdas de código con sus salidas): limpieza, sesgos, modelos con intervalo pareado del AUC y calibración, fairness con intervalos por diseño, mitigación con el mismo presupuesto, SHAP, privacidad y gobernanza |
| [07_informe/informe_final.docx](07_informe/informe_final.docx) | **Informe final** en formato de artículo científico de la Revista 3i (12 páginas) |
| [06_gobernanza/paso11_supervision_seguridad_responsabilidad.md](06_gobernanza/paso11_supervision_seguridad_responsabilidad.md) | Anexo: supervisión humana, capacidad operativa, seguridad, **matriz RACI completa** y protocolo de alertas |
| [06_gobernanza/paso12_impacto_social_riesgos.md](06_gobernanza/paso12_impacto_social_riesgos.md) | Anexo: impacto social, simulación expandida con intervalo y **matriz de riesgos completa** |
| [05_outputs/figuras/](05_outputs/figuras/) | Gráficos generados por el notebook y usados en el informe |

## Resultado principal

Todos los valores son cálculos propios sobre el conjunto de prueba (3 818 hogares), salvo que se indique otra cosa.

| Indicador | Valor |
|---|---|
| AUC (regresión logística / XGBoost) | 0,796 / 0,802; diferencia pareada 0,005 (IC 95 % por diseño: −0,001 a 0,012), no significativa |
| Calibración de XGBoost (ponderada) | 37,6 % predicho vs. 37,5 % observado; subestima la pobreza urbana (29,8 % vs. 31,2 %) y sobreestima la rural (53,9 % vs. 50,6 %) |
| Hogares pobres excluidos (FNR global) | 44,3 % (641 de 1 448) |
| **FNR urbana vs. rural** | **55,4 % vs. 23,8 %**: brecha de 31,6 pts, IC 95 % por diseño (UPM/estrato) de 27,2 a 36,2 |
| FNR por sexo de la jefatura | 47,7 % (mujer) vs. 42,5 % (hombre): 5,2 pts, IC 95 % de 0,2 a 10,0 |
| Mitigación con el **mismo número de bonos** (1 146) | Brecha −1,1 pts, pero +23 hogares pobres excluidos (−93 urbanos, +116 rurales) |
| Simulación expandida nacional | ≈ 614 000 hogares pobres excluidos (IC 95 %: 557 000 a 677 000); no es un impacto observado |
| **Veredicto** | **No desplegar** en su forma actual |

## Gráficos

| Archivo | Contenido |
|---|---|
| `fairness_errores_area.png` | Exclusión (FNR) e inclusión (FPR) por área: Figura 1 del informe |
| `fairness_errores_idioma_grp.png` | Lo mismo por idioma materno de la jefatura del hogar |
| `shap_global.png` | Importancia global de las variables (SHAP) |
| `shap_caso_tipo_excluido_urbano.png` | Caso tipo del hogar pobre urbano excluido: Figura 2 del informe |
| `shap_caso_tipo_excluido_rural.png` | Caso tipo del hogar pobre rural excluido |
| `calibracion_xgb_area.png` | Curva de calibración de XGBoost, total y por área |

## Cómo reproducir

1. Crea el entorno con **Python 3.12**:
   ```powershell
   py -3.12 -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
2. Descarga los microdatos de la EH 2025 desde el ANDA del INE: <https://anda.ine.gob.bo/index.php/catalog/256>. Coloca `EH2025_Persona.sav`, `EH2025_Vivienda_1.sav` y `EH2025_Equipamiento.sav` en `02_datos/raw/EH2025/`.
3. Ejecuta todas las celdas del notebook en orden desde `04_notebooks/`. Las carpetas de salida se crean solas. La semilla es fija (`SEED = 42`), así que se obtienen los mismos números.

## Datos y privacidad

Este repositorio **no contiene microdatos ni tablas de datos**: ni las bases `.sav` del INE ni la base limpia ni archivos CSV. Según las condiciones de uso del INE, no se redistribuyen. Las salidas del notebook no muestran grupos de menos de 10 hogares o personas. Los gráficos SHAP usan **casos tipo** (promedios de grupos), no hogares reales. Los resultados son cálculos propios y no constituyen estadísticas oficiales.

Fuente: Instituto Nacional de Estadística (INE), Encuesta de Hogares 2025 (BOL-INE-EH-2025), <https://anda.ine.gob.bo/index.php/catalog/256>. Archivos de uso público, consultados el 18 de noviembre de 2026.
