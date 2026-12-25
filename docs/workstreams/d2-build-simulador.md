# Build frente al simulador de DT-HRES-S

Status: To investigate

- **Workstream:** D (DT-HRES-S Feasibility)
- **Issue:** #14 (D2), con el alcance ajustado el 2026-12-10
- **Referencias:** Document A §06 y §17; Document B §2.4 y §8; `docs/user-flow.md` (STG-03, CHL-04, CHL-05, PLT-03); `docs/workstreams/dthres-inventory.md`; DEC-15 y DEC-17 (solo se citan).
- **Alcance:** qué acepta y qué devuelve el simulador para cubrir MVP-04 y MVP-05. Este documento no propone un integration contract, no elige el primer flujo y no fija las reglas del reto.

## Resumen

- El simulador puede evaluar el dimensionamiento que pide Build: recibe tamaños de paneles, turbina y batería, y devuelve la cobertura (§2, §3).
- La cobertura es la fracción de **energía** demandada que se atendió. No es un porcentaje del tiempo (§3).
- `HRESConfig` no valida nada. Los límites de lo que el aprendiz puede elegir no existen en el simulador (§2.3).
- DT-HRES-S no define un formato para guardar o exportar una solución, y sus tests no revisan soluciones (§5, §6). Son las brechas principales para MVP-05 y `CHL-05`.

## Convención de evidencia

Se usan las etiquetas de `docs/ai-workflow.md` y DEC-25. Todas las rutas son relativas a la raíz de DT-HRES-S y las líneas corresponden al commit de §1. En los notebooks, la línea es la del archivo JSON.

`VERIFIED (ejecución)` indica que, además de leer el código citado, se ejecutó en una copia fuera del clon. El comando está en §8.

## 1. Commit inspeccionado

| Campo | Valor |
|---|---|
| Repositorio | `https://github.com/Technical-Arts-MTY/DT-HRES-S` |
| Rama | `main` |
| Commit | `9374f0e22432ec91b72fb4ab80540058ab79fd21` |
| Fecha de inspección | 2026-12-24 |

`git ls-remote` devolvió ese hash para `HEAD` y `refs/heads/main`. `main` no se ha movido desde el inventario (D1).

## 2. Entrada: `HRESConfig`

`HRESConfig` agrupa tres dataclasses y tres interruptores. VERIFIED: `src/hres_simulator.py:26-34`.

| Campo | Tipo | Valor por defecto | Evidencia |
|---|---|---|---|
| `pv` | `PVSystem` | ver §2.1 | VERIFIED: `src/hres_simulator.py:29` |
| `wind` | `WindTurbine` | ver §2.1 | VERIFIED: `src/hres_simulator.py:30` |
| `battery` | `Battery` | ver §2.1 | VERIFIED: `src/hres_simulator.py:31` |
| `has_pv`, `has_wind`, `has_battery` | `bool` | `True` | VERIFIED: `src/hres_simulator.py:32-34` |

### 2.1 Los tres tamaños que pide `PLT-03`

| Tamaño | Campo | Unidad | Valor por defecto | Evidencia |
|---|---|---|---|---|
| Paneles | `pv.n_panels` × `pv.p_rated_W` | paneles × W | 10 × 400 W = 4 kWp | VERIFIED: `src/pv_model.py:45-46`, `:54-56` |
| Turbina | `wind.rated_power_W` | W | 3000 | VERIFIED: `src/wind_model.py:33` |
| Batería | `battery.capacity_kWh` | kWh | 10 | VERIFIED: `src/battery_model.py:22` |

Las unidades no son uniformes: la turbina va en W y la batería en kWh. El arreglo fotovoltaico no tiene un campo en kWp; se obtiene del número de paneles.

### 2.2 Resto de los campos

| Clase | Campo | Unidad | Valor por defecto | Evidencia |
|---|---|---|---|---|
| `PVSystem` | `eta_inverter` | fracción 0-1 | 0.96 | VERIFIED: `src/pv_model.py:47` |
| `PVSystem` | `gamma_pmpp` | 1/°C | -0.0040 | VERIFIED: `src/pv_model.py:48` |
| `PVSystem` | `noct_C` | °C | 45 | VERIFIED: `src/pv_model.py:49` |
| `PVSystem` | `derate` | fracción | 0.85 | VERIFIED: `src/pv_model.py:50` |
| `PVSystem` | `tilt_deg` | grados | 20 | VERIFIED: `src/pv_model.py:51` |
| `PVSystem` | `azimuth_deg` | grados (180 = sur) | 180 | VERIFIED: `src/pv_model.py:52`, `:43` |
| `WindTurbine` | `name` | texto | `Generic 3 kW` | VERIFIED: `src/wind_model.py:32` |
| `WindTurbine` | `rotor_diameter_m` | m | 4.0 | VERIFIED: `src/wind_model.py:34` |
| `WindTurbine` | `hub_height_m` | m | 12 | VERIFIED: `src/wind_model.py:35` |
| `WindTurbine` | `cut_in_ms`, `rated_ms`, `cut_out_ms` | m/s | 2.5, 11, 25 | VERIFIED: `src/wind_model.py:36-38` |
| `WindTurbine` | `power_curve` | lista de (m/s, W) | `None`: usa una curva cúbica sintética | VERIFIED: `src/wind_model.py:41`, `:43-54`, `:97` |
| `Battery` | `p_max_charge_kW`, `p_max_discharge_kW` | kW | 3.0, 3.0 | VERIFIED: `src/battery_model.py:23-24` |
| `Battery` | `eta_charge`, `eta_discharge` | fracción 0-1 | 0.95, 0.95 | VERIFIED: `src/battery_model.py:25-26` |
| `Battery` | `soc_min`, `soc_max`, `soc_initial` | fracción 0-1 | 0.20, 0.95, 0.50 | VERIFIED: `src/battery_model.py:27-29` |
| `Battery` | `self_discharge_per_h` | fracción por hora | 0.00002 | VERIFIED: `src/battery_model.py:30` |

Dos consecuencias para Build:

- `rotor_diameter_m` no cambia el resultado: ningún cálculo lo usa. VERIFIED (ejecución): `src/wind_model.py:34`, `:90-108`; con 1 m y con 40 m la cobertura es idéntica.
- La potencia de carga y descarga no crece con la capacidad: aunque la batería sea mayor, sigue en 3 kW salvo que también se cambien esos campos. VERIFIED: `src/battery_model.py:22-24`, `:72`, `:85`.

### 2.3 Rangos válidos

**Not found.** Las dataclasses no tienen `__post_init__` ni comprobaciones, y `run()` no revisa la configuración. VERIFIED: `src/hres_simulator.py:26-34`, `:78-139`; `src/pv_model.py:30-56`; `src/wind_model.py:26-54`; `src/battery_model.py:16-30`.

Qué pasa con valores fuera de lo razonable, en Campeche y con el resto por defecto:

| Entrada | Resultado | Evidencia |
|---|---|---|
| `capacity_kWh = 0` con `has_battery = True` | `ZeroDivisionError` | VERIFIED (ejecución): `src/battery_model.py:79` |
| `capacity_kWh = -5` | No falla. Cobertura 42.1 %, igual que sin batería | VERIFIED (ejecución): `src/battery_model.py:75-93` |
| `n_panels = -10` | No falla. Cobertura -465.0 % | VERIFIED (ejecución): `src/pv_model.py:54-56` |
| `rated_power_W = -3000` | No falla. Cobertura 56.9 % | VERIFIED (ejecución): `src/wind_model.py:48-53` |
| `n_panels = 7.5` | No falla. Se simula como 3 kWp | VERIFIED (ejecución): `src/pv_model.py:54-56` |

Para simular "sin batería" hay que usar `has_battery = False`, no capacidad cero. VERIFIED (ejecución): `src/hres_simulator.py:125-137`.

El repositorio sí contiene rangos en otros lugares. Son referencias, no límites del simulador:

| Fuente | Paneles | Turbina | Batería | Evidencia |
|---|---|---|---|---|
| Sliders del notebook 12 | 1 a 15 kWp, paso 0.5 | 0 a 10 kW, paso 0.5 | 2 a 40 kWh, paso 1 | VERIFIED: `notebooks/12_community_interface.ipynb:88-93` |
| Barrido descrito en la metodología (sin código) | 2 a 12 kWp | 0, 1, 3, 5 kW | 5 a 25 kWh | VERIFIED: `docs/4D_methodology/02_body_optimization.md:105-107` |

## 3. Cálculo: `run()`, `summarize()` y la cobertura

### 3.1 `run(df, config, demand_W=None)`

| Elemento | Contenido | Evidencia |
|---|---|---|
| Entrada `df` | Un año horario de una ciudad, de `load_city()`. Ciudades: Monterrey, Campeche, Mexico City, San Ignacio. 8,737 filas. | VERIFIED: `src/data_loader.py:19-32`, `:42-70`; `tests/test_data_quality.py:14-18` |
| Entrada `demand_W` | Demanda horaria en W. Si es `None`, usa un perfil sintético comunitario (pico 2.0 kW, base 0.2 kW). | VERIFIED: `src/hres_simulator.py:40-43`, `:80`, `:121-122` |
| Salida | El mismo `DataFrame` con columnas por hora: `poa_Wm2`, `t_cell_C`, `p_pv_W`, `v_hub_ms`, `p_wind_W`, `p_supply_W`, `p_demand_W`, `soc`, `p_charge_W`, `p_discharge_W`, `p_curtailed_W`, `p_unserved_W`, `p_grid_W`. | VERIFIED (ejecución): `src/hres_simulator.py:100-139`; `src/battery_model.py:100-107` |

Con `has_battery = False` no aparecen `p_charge_W`, `p_discharge_W` ni `p_grid_W`, y `soc` queda en `NaN`. VERIFIED (ejecución): `src/hres_simulator.py:133-137`.

La demanda por defecto es un sustituto: el docstring dice que se usa hasta tener datos reales de Ixil. En Campeche suma unos 21.3 kWh por día. VERIFIED (ejecución): `src/hres_simulator.py:52-53`.

### 3.2 `summarize(out, config)`

Devuelve un `dict`. VERIFIED: `src/hres_simulator.py:158-174`; el umbral de 1 W de `LOLE_h` está en `src/battery_model.py:123`.

| Clave | Significado | Unidad |
|---|---|---|
| `pv_kWp`, `wind_kW`, `battery_kWh` | Tamaños simulados | kWp, kW, kWh |
| `E_demand_kWh_yr`, `E_pv_kWh_yr`, `E_wind_kWh_yr` | Energía demandada y generada | kWh/año |
| `E_curtailed_kWh_yr` | Generación que no se usó ni se guardó | kWh/año |
| `E_unmet_kWh_yr` | Demanda no atendida | kWh/año |
| `CF_pv`, `CF_wind` | Factor de planta | fracción |
| `LPSP` | Energía no atendida entre energía demandada | fracción |
| `LOLE_h` | Horas con más de 1 W sin atender | horas/año |
| **`coverage_pct`** | **Cobertura: `(1 - LPSP) × 100`** | **%** |
| `renewable_fraction` | (Generación - excedente) entre demanda | fracción |

`renewable_fraction` no sirve como sustituto de la cobertura: no descuenta las pérdidas de la batería y puede pasar de 1 (1.044 con 12 kWp, 5 kW y 25 kWh). VERIFIED (ejecución): `src/hres_simulator.py:172-173`.

### 3.3 Cómo se calcula la cobertura, paso a paso

1. **Generación.** En cada hora se suman paneles y turbina: `p_supply_W = p_pv_W + p_wind_W`. VERIFIED: `src/hres_simulator.py:120`.
2. **Balance.** Se resta la demanda: `net_W = p_supply_W - p_demand_W`. VERIFIED: `src/battery_model.py:68`.
3. **Si sobra energía**, carga la batería hasta `p_max_charge_kW` y `soc_max`. Lo que no cabe se registra como `p_curtailed_W`. VERIFIED: `src/battery_model.py:70-81`.
4. **Si falta energía**, descarga la batería hasta `p_max_discharge_kW` y `soc_min`. Lo que no alcanza se registra como `p_unserved_W`. VERIFIED: `src/battery_model.py:82-93`.
5. **Pérdida de suministro.** `LPSP = Σ p_unserved_W / Σ p_demand_W`. Si la demanda es cero, `LPSP = 0`. VERIFIED: `src/battery_model.py:120-122`.
6. **Cobertura.** `coverage = 1 - LPSP`, y `summarize()` la devuelve como `coverage_pct`. VERIFIED: `src/battery_model.py:127`; `src/hres_simulator.py:147-149`, `:171`.

**Es energía, no tiempo.** El notebook 12 muestra `coverage_pct` como "% del tiempo tendrás electricidad" (`notebooks/12_community_interface.ipynb:231`, `:276`), pero el cálculo es sobre energía. La diferencia se nota: con 4 kWp, 3 kW y 10 kWh en Campeche, la cobertura es 70.1 %, mientras que hay demanda sin atender en 3,897 de 8,737 horas, es decir, servicio completo en 55.4 % del tiempo. VERIFIED (ejecución): `src/battery_model.py:120-127`.

### 3.4 El umbral de cobertura

`PLT-03` pide más de 90 %. DT-HRES-S usa dos valores distintos:

| Umbral | Dónde | Evidencia |
|---|---|---|
| Más de 90 % es "aceptable" | Notebook 12 | VERIFIED: `notebooks/12_community_interface.ipynb:216`, `:277`, `:294` |
| `LPSP < 5%`, que equivale a más de 95 % | Metodología, "community minimum requirement" | VERIFIED: `docs/4D_methodology/02_body_optimization.md:57`, `:68`, `:113` |

Este documento solo registra la diferencia. El umbral del reto se define en A3 (#20).

### 3.5 Resultados de referencia

Campeche, demanda por defecto. VERIFIED (ejecución): `src/hres_simulator.py:78-174`.

| Paneles | Turbina | Batería | `coverage_pct` | `LOLE_h` | Generación sin usar |
|---|---|---|---|---|---|
| 4 kWp | 3 kW | 10 kWh | 70.1 % | 3,897 | 16 % |
| 6 kWp | 1 kW | 17.5 kWh | 90.4 % | 1,190 | 19 % |
| 12 kWp | 5 kW | 25 kWh | 99.1 % | 92 | 58 % |

El umbral de `PLT-03` es alcanzable. Si solo se pide cobertura, sobredimensionar siempre la cumple: el simulador no lo penaliza.

## 4. `estimate_demand` y `recommend_system`

Están documentadas en `docs/workstreams/dthres-inventory.md` §5.4 y no se repiten aquí. Para Build importa un punto: `recommend_system` devuelve una cobertura constante, no calculada, así que no puede ser la fuente de la cobertura que revisa el reto. VERIFIED: `notebooks/20_raspberry_deployment.ipynb:345-356`.

El notebook 12 tiene otra función útil como contexto: `estimar_costo`, con precios en MXN por kWp, kW y kWh. No cita la fuente de los precios y no está en `src/`. VERIFIED: `notebooks/12_community_interface.ipynb:163-172`. El LCOE no está implementado. VERIFIED: `docs/4D_methodology/02_body_optimization.md:85`.

## 5. Export: qué define el repositorio

`STG-03` y MVP-05 piden exportar con la estructura del repositorio de DT-HRES-S. **Ese formato no está definido: queda abierto.** No se encontró un archivo de configuración, un esquema ni una función que guarde o lea un `HRESConfig`. La propia metodología señala que la configuración está fija en el código en algunos lugares y que debería pasar a archivos YAML. VERIFIED: `docs/4D_methodology/05_universe_principles.md:40`.

Lo más cercano que existe:

| Elemento | Qué es | Por qué no basta | Evidencia |
|---|---|---|---|
| Constructor de `HRESConfig` | La configuración escrita como código Python | No es un archivo de datos | VERIFIED: `src/tuning.py:194-202`; `notebooks/12_community_interface.ipynb:198-203` |
| Clave `config` del bundle | `pv_kWp`, `wind_kW`, `battery_kWh` | Describe el sistema con que se entrenó el modelo, dentro de un `.joblib` que no está versionado | VERIFIED: `notebooks/20_raspberry_deployment.ipynb:187-204`; `.gitignore:32` |
| `community/case_studies/` | Carpeta vacía, solo `.gitkeep` | No hay ejemplo ni instrucciones | VERIFIED: listado del árbol en el commit |

### Qué contendría el repositorio del aprendiz

La estructura publicada es `data/`, `src/`, `notebooks/`, `docs/`, `tests/` y `requirements.txt`. VERIFIED: `README.md:173-182`. A partir de ella hay dos lecturas de "con la estructura del repositorio":

| Lectura | Qué contendría | Estado |
|---|---|---|
| Copia completa con los valores del aprendiz | Toda la estructura anterior, más sus tamaños | `ASSUMPTION`. La confirmarían el equipo DT-HRES y C3 (#22), porque copiar código implica la licencia CC BY-NC-SA 4.0 (VERIFIED: `LICENSE:1`). |
| Solo los valores, en un archivo que DT-HRES-S pueda usar | Los tres tamaños, la ciudad, la demanda y el commit | `ASSUMPTION`. La confirmaría el equipo DT-HRES: hoy no hay código que lea ese archivo. |

Para reproducir un resultado hacen falta, como mínimo, los campos de `HRESConfig`, la ciudad y la demanda, porque son las entradas de `run()`, además del commit. VERIFIED: `src/hres_simulator.py:78-80`.

## 6. Mapeo de los pasos de Build

| Paso | Qué provee DT-HRES-S | Qué falta | Qué se desconoce |
|---|---|---|---|
| **Challenge** | Una métrica calculada para `PLT-03`: `coverage_pct`. VERIFIED: `src/hres_simulator.py:171` | Definición de retos y función de evaluación (`CHL-04`): not found | Qué umbral considera vigente el equipo DT-HRES (§3.4) |
| **Composition** | Los tres tamaños como parámetros, y `has_pv`, `has_wind`, `has_battery` para quitar componentes. VERIFIED: `src/hres_simulator.py:26-34` | Rangos válidos y mensajes de error: not found (§2.3). Reglas de conexión: not found; la topología es fija. VERIFIED: `src/hres_simulator.py:102-139` | Qué rangos son realistas para una comunidad como Ixil |
| **Export** | La estructura de carpetas. VERIFIED: `README.md:173-182` | Formato de archivo para una solución: not found (§5) | Qué significa "DT-HRES-S repository format" (§5) |
| **Validation** | `run()` y `summarize()` permiten recalcular la cobertura. VERIFIED: `src/hres_simulator.py:78`, `:145` | Tests que revisen una solución: not found. Los 15 que hay cubren datos y tuning. VERIFIED: `tests/test_data_quality.py:14-71`, `tests/test_tuning.py:16-58`. Telemetry grabada: not found; no hay logs versionados. VERIFIED: `.gitignore:41` | Contra qué telemetry se compararía una solución, dado que el banco real no tiene el tamaño de un sistema comunitario |

Sobre la última celda: `README_actual.md` describe un instrumento con panel de 20 W y batería de 12 V. VERIFIED: `README_actual.md:140-147`. El reto de `PLT-03` está en kWp y kWh. `ASSUMPTION`: las mediciones del banco no validan directamente una solución de Build. Lo confirmaría el equipo DT-HRES.

## 7. Brechas para MVP-04 y MVP-05

| # | Brecha | Afecta | Se atiende en |
|---|---|---|---|
| 1 | No hay rangos válidos ni validación de entradas | MVP-04 | A3 (#20) para los límites del reto; B3 (#21) para el modelo de componentes |
| 2 | La cobertura no penaliza sobredimensionar, y el umbral tiene dos valores | MVP-04 | A3 (#20) |
| 3 | La cobertura se presenta como tiempo en el notebook 12, pero mide energía | MVP-04 | A3 (#20), en el texto para el aprendiz |
| 4 | La demanda es sintética y depende de la ciudad; el reto debe fijar ambas | MVP-04 | A3 (#20) |
| 5 | No hay formato para exportar una solución | MVP-05 | C3 (#22) para el registro; la ronda 3 para el formato |
| 6 | Los tests del repositorio no revisan soluciones, y no hay telemetry grabada (`CHL-05`) | MVP-05 | D3 (#23) y la ronda 3 |
| 7 | El simulador es código Python con `numpy` y `pandas`; no hay API ni servicio | MVP-04 | B3 (#21), junto con TC-01 y TC-02 |

La brecha 7 se apoya en `src/hres_simulator.py:19-23` (VERIFIED) y en `docs/workstreams/dthres-inventory.md` §4. Una simulación de un año tardó unos 0.03 s en la máquina de prueba (§8), así que el tiempo de cálculo no parece un obstáculo. `ASSUMPTION` para un teléfono: lo confirmaría una prueba en el dispositivo.

## 8. Ejecución

Se extrajo el commit con `git archive` a un directorio temporal, fuera del clon. No se modificó DT-HRES-S y `git status` quedó limpio. Entorno: Python 3.13, numpy 2.5.3, pandas 3.0.5.

```bash
git -C <clon> archive 9374f0e | tar -x -C <copia>
cd <copia> && python3 - <<'PY'
from src.data_loader import load_city
from src.hres_simulator import HRESConfig, run, summarize
from src.pv_model import PVSystem
from src.wind_model import WindTurbine
from src.battery_model import Battery

df = load_city('Campeche')
for panels, wind_W, bat_kWh in [(10, 3000, 10), (15, 1000, 17.5), (30, 5000, 25)]:
    c = HRESConfig(pv=PVSystem(n_panels=panels),
                   wind=WindTurbine(rated_power_W=wind_W),
                   battery=Battery(capacity_kWh=bat_kWh))
    k = summarize(run(df, c), c)
    unused = k['E_curtailed_kWh_yr'] / (k['E_pv_kWh_yr'] + k['E_wind_kWh_yr'])
    print(panels * 0.4, wind_W, bat_kWh, round(k['coverage_pct'], 1),
          k['LOLE_h'], round(unused * 100))
PY
```

Los casos de §2.3 se obtienen cambiando un solo campo de `HRESConfig()`. Cada simulación tardó entre 0.01 y 0.03 s.

## 9. Preguntas abiertas

1. ¿Qué debe contener una solución exportada para que DT-HRES-S la reconozca? Responde el equipo DT-HRES.
2. ¿Cuál umbral de cobertura está vigente: más de 90 % o `LPSP < 5%`? Responde el equipo DT-HRES; el del reto lo decide el equipo de RealReplic en A3.
3. ¿Qué tests y qué telemetry aplican a una solución de Build (`CHL-05`)? Responden el equipo DT-HRES y Workstream C.
4. ¿De dónde salen los precios de `estimar_costo`? Responde el equipo DT-HRES. Solo hace falta si el reto usa costos.
