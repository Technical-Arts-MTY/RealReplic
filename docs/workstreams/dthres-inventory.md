# Inventario del repositorio DT-HRES-S (estructura y evidencia)

Status: To investigate

- **Workstream:** D (DT-HRES-S Feasibility)
- **Issues:** #3 (inventario inicial), #13 (D1: actualización con el notebook 20 y el paper)
- **Referencias:** Document B §6.2 a §6.5 (`docs/baseline/`), DEC-13, DEC-17 (Pending validation, solo se cita), DEC-22, DEC-25, TC-04; `docs/sources.md` (SRC-01 a SRC-04).
- **Alcance:** inventario con evidencia. Este documento no propone ni describe un integration contract.

## Convención de evidencia

Cada afirmación sobre DT-HRES-S lleva una de tres etiquetas, según `docs/ai-workflow.md` y DEC-25:

- `VERIFIED`: cita `path:line` en el commit indicado en §1.
- `DOCUMENTED`: cita una fuente de `docs/sources.md` con página o tabla y fecha. No está comprobada contra código ni hardware.
- `ASSUMPTION`: indica qué la confirmaría.

Reglas de lectura:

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
| Fecha de inspección | 2026-11-30; revisado de nuevo el 2026-12-10 y el 2026-12-22 (solo `git ls-remote`) |

El 2026-11-30, el 2026-12-10 y el 2026-12-22, `git ls-remote` devolvió ese mismo hash para `HEAD` y `refs/heads/main`. `main` no cambió entre las dos inspecciones, así que todas las citas `VERIFIED` de este documento valen para ese commit. El 2026-12-10 se hizo un clon nuevo, de solo lectura, fuera del árbol de RealReplic. Después de leerlo, `git status` en el clon estaba limpio. No se escribió nada en DT-HRES-S (TC-04, DEC-22).

Archivos versionados en el commit: 52 (`git ls-tree -r`).

## 2. Estructura de primer nivel

Tamaños en bytes, tomados del blob en el commit (`git ls-tree -l`).

| Elemento | Tipo | Contenido (VERIFIED por listado del árbol) |
|---|---|---|
| `.gitignore` | archivo (637 B) | Exclusiones. Excluye modelos serializados (`.gitignore:31-32`), logs de telemetry (`.gitignore:41`) y corridas de tuning (`.gitignore:44-46`). |
| `CITATION.cff` | archivo (1 134 B) | Metadatos de citación. Versión declarada `0.2.0` (`CITATION.cff:16`). |
| `LICENSE` | archivo (1 105 B) | CC BY-NC-SA 4.0 (`LICENSE:1`). |
| `README.md` | archivo (9 294 B) | Descripción del sistema, hardware y flujo de Colab a Raspberry Pi. |
| `README_actual.md` | archivo (19 438 B) | Segundo README. Su relación con `README.md` no se revisó. Ver Preguntas abiertas. |
| `community/` | directorio | Solo `case_studies/.gitkeep` y `tutorials/.gitkeep`. Vacío en la práctica. |
| `data/` | directorio | `README.md`, `metadata/data_dictionary.md`, `processed/` (5 CSV), `raw/` (1 XLSX). Ver §3. |
| `docs/` | directorio | `4D_methodology/` (7 .md), `RESEARCH_GUIDE.md`, `architecture.md`, `model_selection.md`, `img/` (3 PNG), `images/.gitkeep`. |
| `notebooks/` | directorio | `11_digital_twin_prototype.ipynb`, `12_community_interface.ipynb`, `13_4D_methodology_walkthrough.ipynb`, `20_raspberry_deployment.ipynb` (ver §5). |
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
| Modelo serializado (joblib) | No hay ninguno en el commit. `.gitignore` excluye `results/models/*.joblib` y `*.pkl`. El notebook 20 genera `results/models/dt_hres_s_deployment.joblib` (ver §5.2). En la copia local tampoco hay archivos ignorados en `results/models/`. | VERIFIED: `.gitignore:31-32`; `notebooks/20_raspberry_deployment.ipynb:187-204`. Tamaño: no aplica (no está en el repositorio). SRC-03 da 8.7 MB para el bundle desplegado (ver §6). |
| Lectura de sensores en la Raspberry Pi | No hay código implementado. `src/sensors.py` define la interfaz `DataSource` y `PiranometerSource`, que es un esqueleto: `read()` lanza `NotImplementedError` (`/dev/ttyUSB0`, 9600 baudios, "Modbus RTU over RS-485, or MQTT over LTE" como protocolo probable). El único `DataSource` implementado es `TMYFileSource`, que lee CSV. El README dice que la lectura local de sensores ocurre en la Raspberry Pi y que la entrada usa `gpiozero`, pero `gpiozero` no aparece en ningún archivo `.py`, ni en `requirements.txt`, ni en celdas de código de notebooks (solo en markdown, ver §5.5). | VERIFIED: `src/sensors.py:28`, `src/sensors.py:64`, `src/sensors.py:196-229`; `README.md:90`, `README.md:168`; `requirements.txt:1-21`; `notebooks/20_raspberry_deployment.ipynb:374`. |
| Suscriptor MQTT | No hay código. `git grep -i mqtt` en el commit solo coincide con el docstring de `PiranometerSource` y con un plan descrito en `docs/4D_methodology/05_universe_principles.md` ("Sensors push to MQTT broker", "No streaming yet. Need MQTT or Kafka integration in HRES 5"). Tampoco hay `paho` ni otra biblioteca MQTT en `requirements.txt`. El paper lo describe como fuente de datos (ver §6). | VERIFIED: `src/sensors.py:200`; `docs/4D_methodology/05_universe_principles.md:75`, `:82`; `requirements.txt:1-21`. |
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

Las funciones del notebook 20 (`estimate_demand`, `recommend_system`, `t`) están definidas dentro de celdas. No son importables desde `src/` (ver §5).

### Network endpoints

None verified. No hay servidor HTTP, socket ni broker en `src/`. La única referencia de red es una URL externa de NASA POWER en `src/sensors.py:138`, que es un cliente sin implementar, no un endpoint expuesto.

## 5. Notebook 20 (`notebooks/20_raspberry_deployment.ipynb`)

El equipo DT-HRES lo presentó el 2026-12-02 como el lugar donde está accesible el código de la Raspberry Pi (SRC-02 en `docs/sources.md`). Todo lo de esta sección es `VERIFIED` en el commit de §1. No se ejecutó el notebook.

### 5.1 Propósito declarado

La celda inicial dice que el notebook consolida el modelo entrenado en un solo artefacto, define la interfaz que corre en el dispositivo y la previsualiza en Colab. Lo llama el puente entre Colab y la Raspberry Pi 5 (`notebooks/20_raspberry_deployment.ipynb:8-22`). En modo Colab, la celda de setup clona la rama `nn-nested-tuning` de DT-HRES-S, no `main` (`:54-56`).

### 5.2 Modelo seleccionado y bundle exportado

| Hecho | Evidencia |
|---|---|
| El modelo elegido es el random forest ("best trade-off of accuracy, robustness and interpretability", corre en la CPU de la Raspberry Pi sin acelerador). | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:80-86` |
| Se entrena un `RandomForestRegressor` con `n_estimators=200, max_depth=20, min_samples_leaf=5` sobre los datos simulados de las cuatro ciudades. Objetivo: `p_pv_W`. | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:96-105`, `:116-127` |
| Antes de exportar, una revisión de consistencia marca como violación toda predicción por debajo de −1 W o por encima de 1.15 × la potencia nominal. Avisa si las violaciones superan 1 %. | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:151-163` |
| El bundle es un dict con `model`, `features`, `target`, `config` (`pv_kWp`, `wind_kW`, `battery_kWh`), `trained_on`, `created_utc` y `version` (`'1.0'`). Se guarda con `joblib.dump(..., compress=3)` en `results/models/dt_hres_s_deployment.joblib`. | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:187-204` |
| Una celda markdown muestra cómo se cargaría en la Raspberry Pi (`joblib.load`). Es un ejemplo en texto, no un programa. | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:215-224` |
| La selección también está documentada en el repositorio: "Random Forest still leads, now on a fair comparison". | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:641`; `docs/model_selection.md:146` |

### 5.3 Tabla de idiomas

`STRINGS` asigna a cada clave de la interfaz un texto en `es`, `en` y `maya`. `t(key, lang)` devuelve el texto y usa español si falta (`notebooks/20_raspberry_deployment.ipynb:255-300`). Un comentario marca las entradas en maya como borrador sin validar, que debe revisar un hablante nativo antes de usarse en la comunidad (`:251-253`, también `:235-241`).

### 5.4 Lógica de dimensionamiento

| Función | Qué hace | Evidencia |
|---|---|---|
| `APPLIANCE_WH` | Consumo diario de referencia por aparato en Wh/día: `light` 40, `fridge` 1000, `pump` 1500, `tv_radio` 200. | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:332-337` |
| `estimate_demand(houses, appliances, hours)` | Suma el consumo de los aparatos por casa, multiplica por el número de casas y por `hours / 8` (8 h de uso de referencia). Devuelve kWh/día. | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:339-343` |
| `recommend_system(daily_kWh)` | Regla fija: `pv_kWp = daily_kWh / 4.5`, `battery_kWh = daily_kWh × 1.5`, `wind_kW = pv_kWp × 0.5`. `coverage` es una constante (0.80 si `pv_kWp > 0`, si no 0.75). No usa el modelo entrenado. Su docstring dice que en el dispositivo se reemplaza por la estimación del modelo más una revisión de cobertura. | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:345-356` |

### 5.5 Vista previa de la interfaz

- El texto describe el dispositivo: sin teclado ni pantalla táctil, una rueda y tres botones (verde avanza, ámbar regresa, rojo reinicia), una pregunta a la vez. Dice que en la Raspberry Pi esa lógica la maneja `gpiozero` (`notebooks/20_raspberry_deployment.ipynb:370-377`). Esa es la única mención de `gpiozero` en el notebook, y está en una celda markdown, no en código.
- La celda de código construye la vista previa con `ipywidgets`: selector de idioma, casas (1 a 50), horas (1 a 24) y aparatos. Llama a `estimate_demand` y `recommend_system` (`:387-426`). Si `ipywidgets` no está, imprime un resultado fijo (`:427-435`).

### 5.6 Sitio objetivo (Ixil) y permisos de sensores

El notebook dice que no hay permisos para instalar sensores en Ixil, así que no hay datos locales. Por eso la validación deja fuera una ciudad completa como sustituto de Ixil (`notebooks/20_raspberry_deployment.ipynb:445`, `:602-607`). SRC-03 identifica a Ixil, Yucatán, como el sitio prioritario, con Campeche como análogo climático (p. 1, §II-A). SRC-03 no menciona los permisos.

## 6. Afirmaciones del paper (SRC-03)

Afirmaciones de SRC-03 (paper v7, recibido el 2026-12-10, ver `docs/sources.md`) relevantes para este inventario. Son `DOCUMENTED`: no están comprobadas contra código ni hardware. La columna "En el repositorio" indica lo que se encontró en el commit de §1.

| Afirmación | Fuente | En el repositorio |
|---|---|---|
| Los nodos de medición son N1 a N8. | SRC-03, Tabla II, p. 4 | No aparecen como texto (ver Pregunta abierta 6). Definidos en `docs/glossary.md`; no se repiten aquí. |
| ESP32-A lee los INA219 y el sensor DS18B20. ESP32-B lee los ACS712 y el termistor del disipador. Los dos publican JSON a 1 Hz a un broker MQTT en la Raspberry Pi 5, en una red Wi-Fi que crea la Pi, sin internet. Los mensajes llevan la hora de un reloj DS3231, se guardan en el SSD y se leen por la misma interfaz de fuente de datos que los archivos TMY. | SRC-03, p. 4, §III-D.1; Fig. 3 ("Read: MQTT, ≤ 1 Hz") | No encontrado en código. No hay suscriptor MQTT, firmware ESP32 ni esquema JSON de mensajes. El único `DataSource` implementado es `TMYFileSource` (§3). |
| El banco no se ha armado. Sigue una cotización de proveedor de julio de 2026. | SRC-03, p. 1 (Abstract); p. 3, §III-B | No hay código de dispositivo que lo contradiga. Actualización: el banco se está armando y se espera listo a mediados de enero de 2027 (`DOCUMENTED`: SRC-04, 2026-12-22). |
| El modelo seleccionado es el random forest, con R² medio de 0.994 y R² de 0.986 en la peor ciudad. | SRC-03, p. 1 (Abstract); Tabla III, p. 5 | Coincide con lo `VERIFIED` en §5.2 y `docs/model_selection.md:146`. |
| Se despliegan 100 árboles (se probaron 50 y 200). El bundle desplegado pesa 8.7 MB. | SRC-03, p. 3, §III-A; p. 5, §IV-A; nota de la Tabla III | El notebook 20 entrena con `n_estimators=200` (`notebooks/20_raspberry_deployment.ipynb:125`). `docs/model_selection.md:170` también cita 100 árboles, tomado del paper. El equipo DT-HRES confirmó 100 árboles (`DOCUMENTED`: SRC-04, 2026-12-22): el código del notebook 20 no refleja el modelo desplegado. |
| Lo implementado es el digital shadow v0.2.0 (etapa HRES 4). Quedan pendientes el armado físico, la puesta en marcha y la validación experimental. | SRC-03, p. 5, §V | `CITATION.cff:16` declara la versión `0.2.0`. `git ls-remote` no muestra un tag `v0.2.0`. |
| Colab solo se usa para entrenar y reentrenar. Los bundles nuevos viajan a la Pi por USB. | SRC-03, p. 4, §III-E | Coincide con la celda de setup y el export del notebook 20 (§5.1, §5.2). |
| El código se publica bajo CC BY-NC-SA 4.0. | SRC-03, p. 1, §II-A | VERIFIED: `LICENSE:1`. |

## 7. Open questions

Las preguntas del Issue #13 al equipo DT-HRES se registran como comentarios en ese Issue, con quién respondió y cuándo. Hasta tener respuesta, siguen abiertas aquí.

Estado al 2026-12-22, acordado con Braulio: las preguntas 1, 2 (ubicación del `.joblib`) y 3 son contexto y no bloquean D1. El equipo DT-HRES confirmó que el banco físico estará presente en la demostración de I²MTC 2027 (`DOCUMENTED`: SRC-04). Si DEC-15 elige telemetría real en vivo, las preguntas 1 (programa del dispositivo) y 3 (esquema de mensajes) pasan a ser requisitos: sin la primera el banco no produce telemetría, y sin la segunda RealReplic no puede leerla. DEC-15 solo se cita.

1. **Programa en el dispositivo.** El README y el paper describen lectura de sensores, inferencia e interfaz en la Raspberry Pi (`README.md:89-90`, `README.md:168`; SRC-03 p. 4, §III-D). En el commit solo está el notebook 20, que es una vista previa en Colab (§5). No hay suscriptor MQTT, controlador `gpiozero` ni programa que cargue el modelo. `ASSUMPTION`: ese código vive fuera del repositorio o todavía no existe. Lo confirmaría el equipo DT-HRES (pregunta de #13).
2. **Modelo desplegado.** El random forest es el seleccionado (§5.2, SRC-03 p. 1) y tiene 100 árboles (`DOCUMENTED`: SRC-04, 2026-12-22; SRC-03 p. 3, p. 5). El notebook 20 entrena 200 (`notebooks/20_raspberry_deployment.ipynb:125`), así que su código no coincide con el modelo desplegado. Sigue sin respuesta dónde se guarda el `.joblib` desplegado, que no está versionado (pregunta de #13). `src/tuning.py` tiene además una fase `final` que elige la configuración a desplegar (`src/tuning.py:401-414`).
3. **Origen de la telemetry en operación y esquema de mensajes.** SRC-03 dice que los nodos publican JSON por MQTT (p. 4, §III-D.1), pero no da el esquema. En el código, `TelemetryLogger` y `AutoCorrector` solo se usan en notebooks y smoke tests, y `PiranometerSource` no está implementado (`src/sensors.py:226-229`). Falta el esquema JSON de los mensajes (pregunta de #13).
4. **Licencia.** DT-HRES-S usa CC BY-NC-SA 4.0 (`LICENSE:1`; SRC-03 p. 1). Según Aaron (equipo DT-HRES), esa licencia la sugirió el asesor del proyecto, y mientras tanto RealReplic puede trabajar de forma separada (`DOCUMENTED`: SRC-04, 2026-12-22). No se dijo quién toma la decisión final. Este inventario no evalúa la relación con TC-03; eso es C1.
5. **`README.md` frente a `README_actual.md`.** Hay dos README y no se determinó cuál es el vigente.
6. **N1 a N8 en el código.** Los nodos ya están definidos en `docs/glossary.md` a partir del paper. En el commit, esos identificadores no aparecen como texto en `src/`, `notebooks/`, `docs/` ni en los README (`git grep -w` de `N1` a `N8` solo coincide con imágenes PNG binarias). Lo pendiente es solo cómo se nombrarán en el código del dispositivo cuando exista.
7. **Forma de referenciar DT-HRES-S.** Sigue abierto si se usa una versión fijada (submódulo) o una copia local de solo lectura (DEC-22). Este inventario usó una copia local en el commit indicado. La fijación de la línea base del MVP es el Issue #25 (D5).
8. **Resuelta el 2026-12-22.** El equipo DT-HRES confirmó que el paper v7 (SRC-03) es la versión vigente; el pie de página se ignora. El banco se está armando y se espera listo a mediados de enero de 2027 (`DOCUMENTED`: SRC-04). Se mantiene aquí para trazabilidad.
