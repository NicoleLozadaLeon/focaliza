# Auditoría ética de Focaliza-IA

**Proyecto final:** auditoría ética de un sistema de inteligencia artificial que asigna un bono contra la pobreza en Bolivia.

*Focaliza-IA* es un sistema **hipotético** de focalización (*Proxy Means Test*). Un modelo estima la probabilidad de que un hogar sea pobre a partir de su vivienda, sus bienes y su composición, y el bono se entrega al 30 % de hogares con mayor probabilidad. Se entrena y se audita con los microdatos públicos de la **Encuesta de Hogares 2025 del INE Bolivia** (12 726 hogares).

## Contenido del repositorio

| Archivo | Qué demuestra |
|---|---|
| [04_notebooks/auditoria_focaliza_ia.ipynb](04_notebooks/auditoria_focaliza_ia.ipynb) | **Notebook ejecutado de principio a fin** (32 celdas de código con sus salidas): limpieza, sesgos, modelos, fairness, mitigación, SHAP, privacidad e insumos de gobernanza. GitHub lo muestra con todos sus resultados y gráficos. |
| [07_informe/informe_final.docx](07_informe/informe_final.docx) | **Informe final** en formato de artículo científico de la Revista 3i (12 páginas) |
| [05_outputs/figuras/](05_outputs/figuras/) | Gráficos generados por el notebook y usados en el informe |

## Resultado principal

| Indicador | Valor |
|---|---|
| AUC (regresión logística / XGBoost) | 0,796 / 0,802 |
| Hogares pobres excluidos por el modelo (FNR global) | 44,3 % (641 de 1 448 en el conjunto de prueba) |
| **FNR urbana vs. rural** | **55,4 % vs. 23,8 %**: brecha de 31,6 pts, IC 95 % de 26,6 a 36,6 |
| Mitigación con cupo fijo del 30 % | La brecha baja a 0,9 pts, pero la FNR rural sube de 23,8 % a 47,9 % |
| **Veredicto** | **No desplegar** en su forma actual |

## Gráficos

| Archivo | Contenido |
|---|---|
| `fairness_errores_area.png` | Tasa de exclusión (FNR) e inclusión (FPR) por área: Figura 1 del informe |
| `fairness_errores_idioma_grp.png` | Lo mismo por idioma materno de la jefatura del hogar |
| `shap_global.png` | Importancia global de las variables (SHAP) |
| `shap_caso_tipo_excluido_urbano.png` | Caso tipo del hogar pobre urbano excluido: Figura 2 del informe |
| `shap_caso_tipo_excluido_rural.png` | Caso tipo del hogar pobre rural excluido |

## Cómo reproducir

1. Crea el entorno con **Python 3.12**:
   ```powershell
   py -3.12 -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
2. Descarga los microdatos de la EH 2025 desde el ANDA del INE: <https://anda.ine.gob.bo/index.php/catalog/256>. Coloca `EH2025_Persona.sav`, `EH2025_Vivienda_1.sav` y `EH2025_Equipamiento.sav` en `02_datos/raw/EH2025/`.
3. Ejecuta todas las celdas del notebook en orden. Usa semilla fija (`SEED = 42`), así que se obtienen los mismos números.

## Datos y privacidad

Este repositorio **no contiene microdatos ni tablas de datos**: ni las bases `.sav` del INE ni la base limpia ni archivos CSV. Las bases son pesadas y, según las condiciones de uso del INE, no se redistribuyen. Las tablas de resultados se regeneran al ejecutar el notebook. Los gráficos SHAP usan **casos tipo** (promedios de grupos), no hogares reales.

Fuente: Instituto Nacional de Estadística (INE), Encuesta de Hogares 2025 (BOL-INE-EH-2025), <https://anda.ine.gob.bo/index.php/catalog/256>. Condición de uso: archivos de uso público.
