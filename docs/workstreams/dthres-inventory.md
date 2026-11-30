# Inventario del repositorio DT-HRES-S (estructura y evidencia)

Status: To investigate

- **Workstream:** D (DT-HRES-S Feasibility)
- **Issue:** #3
- **Referencias:** Document B §6.2 a §6.4 (`docs/baseline/`), DEC-13, DEC-17 (Pending validation, solo se cita), DEC-22, TC-04.
- **Alcance:** inventario con evidencia. Este documento no propone ni describe un integration contract.

## Convención de evidencia

Cada afirmación sobre DT-HRES-S es `VERIFIED` (cita `path:line` en el commit indicado abajo) o `ASSUMPTION` (con lo que la confirmaría), según `docs/ai-workflow.md`.

- Todas las rutas son relativas a la raíz de DT-HRES-S.
- Las líneas se leyeron del commit con `git show <commit>:<path>`, no de la copia de trabajo.
- En los notebooks (`.ipynb`), `path:line` se refiere a la línea del archivo JSON tal como está guardado, no a una celda.

## 1. Commit inspeccionado

| Campo | Valor |
|---|---|
| Repositorio | `https://github.com/Technical-Arts-MTY/DT-HRES-S` (remote `origin`) |
| Rama | `main` |
| Commit | `9374f0e22432ec91b72fb4ab80540058ab79fd21` |
| Fecha del commit | 2026-10-02T10:15:47-06:00 |
| Mensaje | `tuning: nested leave-one-city-out NN search with physical feature ablation (#1)` |
| Fecha de inspección | 2026-11-30 |

`git ls-remote origin` devolvió ese mismo hash para `HEAD` y `refs/heads/main` el 2026-11-30, así que la copia local coincidía con el remoto. No se ejecutó `git fetch` ni ningún otro comando que escriba en DT-HRES-S.

Archivos versionados en el commit: 52 (`git ls-tree -r`).

## 2. Estructura de primer nivel

Tamaños en bytes, tomados del blob en el commit (`git ls-tree -l`).

| Elemento | Tipo | Contenido (VERIFIED por listado del árbol) |
|---|---|---|
| `.gitignore` | archivo (637 B) | Exclusiones. Excluye modelos serializados (`.gitignore:31-32`), logs de telemetry (`.gitignore:41`) y corridas de tuning (`.gitignore:44-46`). |
| `CITATION.cff` | archivo (1 134 B) | Metadatos de citación. |
| `LICENSE` | archivo (1 105 B) | CC BY-NC-SA 4.0 (`LICENSE:1`). |
| `README.md` | archivo (9 294 B) | Descripción del sistema, hardware y flujo de Colab a Raspberry Pi. |
| `README_actual.md` | archivo (19 438 B) | Segundo README. Su relación con `README.md` no se revisó. Ver Preguntas abiertas. |
| `community/` | directorio | Solo `case_studies/.gitkeep` y `tutorials/.gitkeep`. Vacío en la práctica. |
| `data/` | directorio | `README.md`, `metadata/data_dictionary.md`, `processed/` (5 CSV), `raw/` (1 XLSX). Ver §3. |
| `docs/` | directorio | `4D_methodology/` (7 .md), `RESEARCH_GUIDE.md`, `architecture.md`, `model_selection.md`, `img/` (3 PNG), `images/.gitkeep`. |
| `notebooks/` | directorio | `11_digital_twin_prototype.ipynb`, `12_community_interface.ipynb`, `13_4D_methodology_walkthrough.ipynb`, `20_raspberry_deployment.ipynb`. |
| `requirements.txt` | archivo (410 B) | Dependencias de Python (`requirements.txt:1-21`). |
| `results/` | directorio | Solo `.gitkeep` en `figures/`, `models/`, `reports/`, `telemetry/`. No hay resultados versionados. |
| `src/` | directorio | 12 módulos de Python: `__init__`, `auto_correction`, `battery_model`, `data_loader`, `hres_simulator`, `ml_models`, `pv_model`, `sensors`, `telemetry`, `tuning`, `uncertainty`, `wind_model`. |
| `tests/` | directorio | `test_data_quality.py`, `test_tuning.py`. |

En la copia local también hay directorios ignorados por git (`.idea/`, `.pytest_cache/`, `.venv/`, `results/tuning/`). No forman parte del commit y no se inspeccionaron.

### Datasets (solo ruta y tamaño; no se leyeron)

| Ruta | Tamaño (B) |
|---|---|
| `data/raw/SolarDataofMexicanCities.xlsx` | 7 681 465 |
| `data/processed/campeche_tmy.csv` | 1 455 805 |
| `data/processed/mexico_city_tmy.csv` | 1 506 001 |
| `data/processed/monterrey_tmy.csv` | 1 497 304 |
| `data/processed/san_ignacio_tmy.csv` | 1 486 170 |
| `data/processed/cities_summary.csv` | 522 |

## 3. Ubicación de los elementos solicitados

| Elemento | Dónde vive | Evidencia |
|---|---|---|
| Telemetry | `src/telemetry.py`. Clase `TelemetryLogger`, logger append-only en JSONL. Por defecto escribe en `results/telemetry/telemetry_<fecha>_<session_id>.jsonl`. `read_log()` carga un log como DataFrame. No hay logs versionados (solo `.gitkeep`), y los `.jsonl` están ignorados. | VERIFIED: `src/telemetry.py:33`, `src/telemetry.py:50`, `src/telemetry.py:55`, `src/telemetry.py:64-72`, `src/telemetry.py:160`, `.gitignore:41`. Uso en `notebooks/13_4D_methodology_walkthrough.ipynb:290-292`. |
| AutoCorrector | `src/auto_correction.py`. Clase `AutoCorrector`, detección de drift entre predicción y medición. Puede leer un log de telemetry (`load_from_telemetry`). Su docstring indica que se activa cuando HRES 5 (mediciones reales) esté en operación. | VERIFIED: `src/auto_correction.py:31`, `src/auto_correction.py:88`, `src/auto_correction.py:109`, `src/auto_correction.py:10-12`. Uso en `notebooks/13_4D_methodology_walkthrough.ipynb:244-246`. |
| Modelo serializado (joblib) | No hay ninguno en el commit. `.gitignore` excluye `results/models/*.joblib` y `*.pkl`. El notebook 20 genera `results/models/dt_hres_s_deployment.joblib` (un dict con `model`, `features`, `target`, `config`, `trained_on`, `created_utc`, `version`). En la copia local tampoco hay archivos ignorados en `results/models/`. | VERIFIED: `.gitignore:31-32`; `notebooks/20_raspberry_deployment.ipynb:187-204`. Tamaño: no aplica (no está en el repositorio). |
| Lectura de sensores en la Raspberry Pi | No hay código implementado. `src/sensors.py` define la interfaz `DataSource` y `PiranometerSource`, que es un esqueleto: `read()` lanza `NotImplementedError` (`/dev/ttyUSB0`, 9600 baudios, "Modbus RTU over RS-485, or MQTT over LTE" como protocolo probable). El único `DataSource` implementado es `TMYFileSource`, que lee CSV. El README dice que la lectura local de sensores ocurre en la Raspberry Pi y que la entrada usa `gpiozero`, pero `gpiozero` no aparece en ningún archivo `.py` ni en `requirements.txt`. | VERIFIED: `src/sensors.py:28`, `src/sensors.py:64`, `src/sensors.py:196-229`; `README.md:90`, `README.md:168`; `requirements.txt:1-21`. |
| Simulador y generación de datos | `src/hres_simulator.py` (`HRESConfig`, `run`, `summarize`; combina PV + viento + batería + demanda) sobre `src/pv_model.py`, `src/wind_model.py`, `src/battery_model.py`. Los CSV procesados salen de `data_loader.process_raw()` a partir del XLSX. El barrido y la construcción del dataset de entrenamiento están en `src/tuning.py` (`build_dataset`). | VERIFIED: `src/hres_simulator.py:27`, `src/hres_simulator.py:78`, `src/hres_simulator.py:145`, `src/data_loader.py:88`, `src/tuning.py:205`. |

## 4. Interfaces found

Solo se listan las que existen en el código del commit. No se ejecutó ninguna.

### Command-line entry points

| Entry point | Argumentos | Evidencia |
|---|---|---|
| `python -m src.tuning` | `--out`, `--phases {inner,outer,final}`, `--n-jobs`, `--smoke` | VERIFIED: `src/tuning.py:456-478` |
| `src/data_loader.py` como script | `--process-all`, `--raw`, `--out` | VERIFIED: `src/data_loader.py:157-172` |

Además, los módulos que siguen tienen un bloque `if __name__ == '__main__'` sin argumentos que corre una prueba rápida (smoke test). Son verificables, pero no son interfaces de uso.

| Módulo | Evidencia |
|---|---|
| `src/auto_correction.py` | VERIFIED: `src/auto_correction.py:186` |
| `src/pv_model.py` | VERIFIED: `src/pv_model.py:211` |
| `src/sensors.py` | VERIFIED: `src/sensors.py:268` |
| `src/telemetry.py` | VERIFIED: `src/telemetry.py:172` |
| `src/uncertainty.py` | VERIFIED: `src/uncertainty.py:171` |
| `src/wind_model.py` | VERIFIED: `src/wind_model.py:144` |

### Funciones y clases de Python públicas (importables)

Se listan las relevantes para los elementos de §3.

| Símbolo | Evidencia |
|---|---|
| `hres_simulator.HRESConfig`, `run()`, `summarize()` | VERIFIED: `src/hres_simulator.py:27`, `:78`, `:145` |
| `data_loader.load_city()`, `load_all_cities()`, `get_summary()`, `process_raw()` | VERIFIED: `src/data_loader.py:42`, `:73`, `:79`, `:88` |
| `pv_model.PVSystem`, `simulate()` | VERIFIED: `src/pv_model.py:31`, `:171` |
| `wind_model.WindTurbine`, `simulate()` | VERIFIED: `src/wind_model.py:27`, `:111` |
| `battery_model.Battery`, `simulate_dispatch()`, `reliability_metrics()` | VERIFIED: `src/battery_model.py:17`, `:33`, `:110` |
| `ml_models.make_models()`, `benchmark()`, `leave_one_city_out()` | VERIFIED: `src/ml_models.py:68`, `:114`, `:160` |
| `tuning.run()`, `summarize()`, `build_dataset()` | VERIFIED: `src/tuning.py:324`, `:419`, `:205` |
| `sensors.DataSource` (`read()`, `metadata()`), `TMYFileSource`, `make_source()` | VERIFIED: `src/sensors.py:28`, `:36`, `:50`, `:64`, `:249` |
| `telemetry.TelemetryLogger`, `read_log()` | VERIFIED: `src/telemetry.py:33`, `:160` |
| `auto_correction.AutoCorrector` | VERIFIED: `src/auto_correction.py:31` |
| `uncertainty.UncertaintyBudget`, `full_budget_for_pv()`, `full_budget_for_wind()` | VERIFIED: `src/uncertainty.py:30`, `:144`, `:160` |

Hay símbolos que existen pero no están implementados (lanzan `NotImplementedError`): `NASAPowerSource.fetch_year()` y `read()` (`src/sensors.py:151-175`) y `PiranometerSource.read()` (`src/sensors.py:214-229`).

### Network endpoints

None verified. No hay servidor HTTP, socket ni broker en `src/`. La única referencia de red es una URL externa de NASA POWER en `src/sensors.py:138`, que es un cliente sin implementar, no un endpoint expuesto.

## 5. Open questions

1. **Código que corre en la Raspberry Pi.** El README describe inferencia y lectura de sensores en la Raspberry Pi (`README.md:89-90`) y una interfaz con rueda y tres botones vía `gpiozero` (`README.md:168`, `notebooks/20_raspberry_deployment.ipynb:374`). En el commit no hay script ni módulo del dispositivo. `ASSUMPTION`: ese código vive fuera de este repositorio o todavía no existe. Lo confirmaría el equipo de DT-HRES-S.
2. **Modelo desplegado.** No hay `.joblib` versionado. No se puede confirmar cuál modelo, qué features ni qué versión corre hoy en el dispositivo. El notebook 20 entrena un Random Forest (`notebooks/20_raspberry_deployment.ipynb:124-127`), pero `src/tuning.py` tiene una fase `final` que elige la configuración a desplegar (`src/tuning.py:401-414`). Cuál de los dos es el vigente es una pregunta abierta.
3. **Origen de la telemetry en operación.** `TelemetryLogger` y `AutoCorrector` existen, pero solo se usan en notebooks y smoke tests. Las mediciones reales dependen de `PiranometerSource`, que no está implementado (`src/sensors.py:226-229`). No se puede confirmar desde el código qué variables produce el sistema en operación.
4. **Licencia.** DT-HRES-S usa CC BY-NC-SA 4.0 (`LICENSE:1`). Queda para Workstreams B y D cómo se relaciona con TC-03; este inventario no lo evalúa.
5. **`README.md` frente a `README_actual.md`.** Hay dos README y no se determinó cuál es el vigente.
6. **Nodos N1 a N8.** El glosario de RealReplic define N1 a N8 como nodos de DT-HRES-S mostrados en Operation. Esos identificadores no aparecen como texto en `src/`, `notebooks/`, `docs/` ni en los README (`git grep -w` de `N1` a `N8` en el commit solo coincide con imágenes PNG binarias). `ASSUMPTION`: se definen en otro lugar (documentación o diseño de RealReplic).
7. **Forma de referenciar DT-HRES-S.** Sigue abierto si se usa una versión fijada (submódulo) o una copia local de solo lectura (DEC-22). Este inventario usó una copia local en el commit indicado.
