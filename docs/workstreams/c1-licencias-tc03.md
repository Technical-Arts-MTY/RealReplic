# C1: Qué significa "open license" en TC-03 (opciones y consecuencias)

Status: To investigate

- **Workstream:** C (Lifecycle)
- **Issue:** #10
- **Referencias:** TC-03, DEC-08, DEC-11, DEC-12, DEC-16 (solo se citan, no se modifican), MVP-05; Document A §14; Document B §5.5, §5.6 y §7 (`docs/baseline/`).
- **Alcance:** exponer hechos, interpretaciones y consecuencias. Este documento no elige una licencia, no recomienda una política de permisos y no saca conclusiones legales. El equipo decide.
- **Commits inspeccionados:** RealReplic `16754ba78544` (`origin/main`, 2026-12-08); DT-HRES-S `9374f0e22432ec91b72fb4ab80540058ab79fd21` (`main`, mismo commit que cita `docs/sources.md` SRC-02).
- **Fuentes externas:** consultadas el 2026-12-08 (`[F12]` y `[F13]`, el 2026-12-09). Se listan en el [Anexo](#anexo-fuentes-externas) como `[F1]` a `[F13]`.

## Convención de evidencia

- Los hechos de DT-HRES-S son `VERIFIED`: `path:line` leído del commit indicado (`git show 9374f0e:<path>`), con rutas relativas a la raíz de DT-HRES-S.
- Los hechos de RealReplic citan `path:line` en el commit `16754ba78544`.
- Toda afirmación sobre una licencia externa cita el texto de la licencia o una página oficial `[F#]`. Lo que no se pudo sustentar en una fuente se plantea como pregunta (sección 7) o se marca `ASSUMPTION`.
- Las celdas marcadas "abierto" en las tablas son preguntas, no vacíos que este documento deba llenar.

## Input recibido (no son decisiones registradas)

Lo que Aaron indicó, relatado por Felix (2026-12-13). No cambia el `Status` de este documento ni el estado de ningún DEC.

- **Autonomía.** El equipo de RealReplic puede establecer como equipo semi-independiente sus acuerdos de licencia, atribución, contribución y citado. Felix queda a cargo.
- **Alcance.** Esos acuerdos son los del repositorio de RealReplic. La autoría del proyecto HRES completo la lleva el equipo de documentación. Rasikh es hoy el encargado del proyecto, y eso va a cambiar.
- **Licencia actual.** Se mantiene la que ya está en el repositorio, sabiendo que no es open source en sentido estricto (ver 3.6).
- **Relación con HRES.** RealReplic nace como el software que el sistema físico HRES necesitaba: es un proyecto hijo de HRES.
- **Tec.** La licencia y la patente del gemelo físico HRES son para el Tec; se estima de 1 a 2 años para distribuir. Los acuerdos de licencia adicionales los maneja el Tec, y aplican a HRES y por extensión a RealReplic.

- **Technical Arts MTY.** Según Felix, es un capítulo estudiantil del Tec y por lo tanto pertenece al Tec. No se verificó con una fuente institucional.

Queda abierto cómo se refleja esto en los archivos: `LICENSE:3` nombra como titular a "Technical Arts MTY" y no menciona al Tec.

## 1. Hechos de ambos repositorios

| Hecho | RealReplic | DT-HRES-S (`VERIFIED`) |
|---|---|---|
| Licencia | CC BY-NC-SA 4.0 (`LICENSE:1`, `LICENSE:5-7`; `README.md:12`, `README.md:115-117`) | CC BY-NC-SA 4.0 (`LICENSE:1`, `LICENSE:6-8`; `README.md:10`, `README.md:192-194`; `CITATION.cff:18` `license: CC-BY-NC-SA-4.0`) |
| Titular del copyright | "Technical Arts MTY" (`LICENSE:3`) | "DT-HRES-S Team — Tecnológico de Monterrey, Universidad Autónoma de Yucatán, Fundación Internacional de Innovación Social y Sustentabilidad, Villanova University" (`LICENSE:3-4`) |
| Condiciones comerciales | "NonCommercial — not for commercial use" (`LICENSE:16`); "Commercial actors must contact the lead authors for separate licensing arrangements" (`LICENSE:18-20`) | Igual: `LICENSE:16` y `LICENSE:19-21` |
| `CITATION.cff` | `LICENSE:22` dice "For citation, see CITATION.cff". **El archivo no existe** en el commit inspeccionado (`git ls-files` no lista ningún `CITATION.cff`) | Existe. `CITATION.cff:2` describe el proyecto como "Student-Led **Open-Source** Digital Twin…"; `CITATION.cff:18` declara `license: CC-BY-NC-SA-4.0`. `CITATION.cff:19` apunta `repository-code` a `https://github.com/Aaron-Cuevas/DT-HRES-S`, no a `Technical-Arts-MTY/DT-HRES-S` |
| Alcance del `LICENSE` | `LICENSE:5` dice "This work"; no indica si cubre código, documentación o datos. No hay otro archivo de licencia | Igual (`LICENSE:6`). El repositorio contiene `data/processed/*.csv`, `notebooks/`, `src/` y `docs/`, y solo tiene un archivo de licencia (`git ls-files`) |
| Texto | El texto de ambos `LICENSE` es idéntico salvo el titular (`LICENSE:3` en RealReplic; `LICENSE:3-4` en DT-HRES-S), una vez ignorados los finales de línea | |
| Historia del `LICENSE` | Lo agregó el commit `faaab19` (2026-10-05, "Use CC BY-NC-SA 4.0 license"; autor git "Claude") sobre el commit inicial `fc7b06b` (autor "Aaron Max.") | Entró en el commit `00cb0af` (2026-05-27, "v0.2.0 — clean structure…", autor "Aaron Max") como `DT-HRES-S-v0.2.0/LICENSE`; `d6b7b49` (2026-07-17) lo movió a la raíz sin cambiar su contenido (`git log --follow`) |
| Términos para contribuciones | `CONTRIBUTING.md:1-9` no menciona bajo qué licencia entran las contribuciones | No existe `CONTRIBUTING*` ni documento equivalente (`git ls-files`); `README.md` no menciona "contribut", "pull request" ni "fork" |
| Uso de "open" | `README.md:58`: el significado de "open license" está bajo estudio en el Workstream C. `README.md:64`: "open license, no paid dependencies" | `README.md:65`: "an open tool that any community member can open, read and modify"; `CITATION.cff:2`, `CITATION.cff:4` y `CITATION.cff:27` usan "open-source" / "open source" |
| Contexto de EPICS | | `CITATION.cff:7-8`: "Built by undergraduate and graduate students under the EPICS in IEEE 2025-2026 program" |

Los datos de la tabla no se interpretan aquí. En particular, el historial del `LICENSE` y la diferencia entre "Open-Source" (`CITATION.cff:2`) y NC (`CITATION.cff:18`) se registran como hechos; si la elección de NC fue intencional es una pregunta para el equipo (sección 7), no una conclusión. `LICENSE:18-20` indica una razón de la licencia ("aligns with the project's mission of energy democratization for indigenous communities").

## 2. La ambigüedad de TC-03: lo que usamos vs. lo que publicamos

La redacción de TC-03 no dice sobre qué recae "open licenses". Los dos documentos la presentan distinto:

| | Document A | Document B |
|---|---|---|
| Texto | §14 fila 03: "Open license and no paid dependencies." (`document-a-product-engineering-deck.md:151`) | §7 fila TC-03: "Open licenses and no paid dependencies are required." (`document-b-product-technical-brief.md:323`) |
| Número | Singular: "license" | Plural: "licenses" |
| Marco | "Technology choices must satisfy explicit constraints. The repository has not adopted a technology yet. These are requirements for evaluating options." (`:144-145`) | "These constraints are established in Document A. Technology selection remains open." (`:327`) |
| Lectura que sugiere el marco | TC-03 como criterio para evaluar tecnologías: licencias de **lo que usamos**, junto con "no paid dependencies" | Igual en §7. Pero §5.6 trata el licenciamiento como algo de **lo que se publica**: "Existing open licenses are preferred, complemented by RealReplic's own technical contracts. The specific selection of licenses and contribution conditions remain pending collective definition." (`:275`) |

Otros textos relacionados:
- DEC-12 (`docs/decisions.md:20`): "Existing open licenses plus technical contracts: Preference; definition in Workstream C".
- Document B §5.5 (`:259-267`): los Contracts de tipo Attribution y Distribution ("Define reuse permissions and restrictions") acompañan a Component y System publicados.
- Document B §3.5 (`:181`) y §5.2 (`:233`): contribuciones de la comunidad al catálogo (DEC-08), con revisión y validación a definir por el Workstream C.

Lo que ninguno de los dos documentos dice:
1. Si TC-03 aplica a las dependencias, a lo que RealReplic publica, o a ambos.
2. Qué significa "open": una definición concreta (OSI, Open Definition, otra) o la lectura informal de "se puede reutilizar gratis".
3. Si TC-03 aplica a DT-HRES-S. Es un System mantenido en su propio repositorio (DEC-13, TC-04); no está dicho si cuenta como "dependencia".
4. Si "open license" distingue software, documentación, datos y hardware (el Request stage incluye un instrumento físico).

## 3. La ruta de permiso comercial que ya existe

Esta sección describe hechos y fuentes. No evalúa la ruta.

### 3.1 Qué dicen los LICENSE

Los dos repositorios terminan igual: "Commercial actors must contact the lead authors for separate licensing arrangements" (RealReplic `LICENSE:18-20`; DT-HRES-S `LICENSE:19-21`, `VERIFIED`). Esa frase es lo único que describe la ruta en ambos repositorios.

### 3.2 Quién podría otorgar el permiso

- **RealReplic:** el titular es "Technical Arts MTY" (`LICENSE:3`). Qué tipo de entidad es y quién la representa no consta en el repositorio. Según Felix es un capítulo estudiantil del Tec (ver "Input recibido"); quién puede firmar un permiso sigue sin estar definido.
- **DT-HRES-S:** el titular es "DT-HRES-S Team" con cuatro instituciones (`LICENSE:3-4`, `VERIFIED`). `CITATION.cff:10-15` lista autores (una persona con afiliación y correo, y "DT-HRES-S Student Team"), pero no los llama "lead authors".
- **"The lead authors" no está definido** en ninguno de los dos repositorios. Este documento no propone nombres.
- La licencia define "Licensor" como la persona o entidad que otorga los derechos (legal code, Section 1(j) `[F5]`). Quién es el Licensor de cada repositorio depende de quién tenga los derechos, y eso no consta en los archivos (sección 7).

### 3.3 Lo que dice CC BY-NC-SA 4.0 sobre otorgar derechos más allá de la licencia

Del texto legal `[F5]` (paráfrasis):
- **Section 6(c):** el Licensor puede ofrecer el material bajo términos separados, o dejar de distribuirlo, sin que eso termine la licencia pública ya otorgada.
- **Section 7(b):** cualquier acuerdo sobre el material que no esté en la licencia es separado e independiente de ella.
- **Section 1(i):** los Licensed Rights se limitan a los derechos de autor y similares que el Licensor tiene autoridad para licenciar.
- **Section 1(k):** NonCommercial significa no destinado principalmente a obtener ventaja comercial o compensación monetaria.

Del CC FAQ `[F3]` (paráfrasis):
- Todas las licencias CC son no exclusivas: quien tiene los derechos puede hacer acuerdos distintos sobre el mismo material en cualquier momento (*dual-licensing* o *multi-licensing*). Una licencia CC concedida no es revocable salvo incumplimiento.
- Pregunta "Can I enter into separate or supplemental agreements with users of my work?": un ejemplo que da el propio FAQ es ofrecer el material bajo una licencia NonCommercial y ofrecer permisos comerciales a clientes que pagan. Si el acuerdo adicional modifica o contradice los términos de la licencia CC (salvo cuando solo otorga más permisos o levanta condiciones), el arreglo resultante deja de ser un arreglo CC y no debe usar las marcas de CC.
- Pregunta "Who gives permission to use material offered under Creative Commons licenses?": CC no puede otorgar permisos en nombre de nadie; quien quiera permisos adicionales debe contactar al titular de los derechos.
- En la misma pregunta de acuerdos separados, el FAQ remite al protocolo CC+ como mecanismo para ese otorgamiento o renuncia de condiciones.

**¿Documenta Creative Commons un protocolo?** Sí: **CC+** `[F6]`. Según esa página (CC Public Wiki), CC+ combina una licencia CC oficial, sin modificar, con otro acuerdo separado e independiente que otorga más permisos. No es una licencia nueva, y los permisos adicionales deben constar en un documento o recurso aparte. Casos de uso que lista: levantar NonCommercial con un acuerdo comercial, ofrecer un acuerdo separado a quien no quiera aplicar ShareAlike, y permitir uso sin Attribution. La página es una wiki, no un texto de licencia. Marca el enlace con `cc:morePermissions`.

### 3.4 Qué cubriría un permiso y qué no

Un permiso solo puede abarcar derechos que el otorgante tiene (legal code, Section 1(i) `[F5]`; CC FAQ `[F3]`: se dirige al titular de los derechos). Lo que ninguna fuente consultada resuelve, y que por lo tanto se plantea como preguntas:
- Si los contribuyentes de la comunidad (DEC-08) conservan su copyright, ¿un permiso de "Technical Arts MTY" cubre sus aportes?
- ¿Exigiría eso un contributor agreement que otorgue esos derechos? Hoy `CONTRIBUTING.md:1-9` no dice nada sobre la licencia de entrada.
- ¿Y para aportes a DT-HRES-S, que no tiene términos de contribución (sección 1)?
- GNU observa, para las licencias CC NonCommercial en general, que cuando una versión modificada tiene muchos autores, conseguir en la práctica el permiso de uso comercial de todos se vuelve inviable (entrada *Creative Commons NonCommercial*, `[F9]`). Es una afirmación de GNU, no un hallazgo de este documento.
- Un permiso sobre obras derivadas de DT-HRES-S (por ejemplo una exportación, MVP-05) ¿depende del titular de DT-HRES-S o del de RealReplic? Ver sección 7.

### 3.5 Si el permiso llevaría Attribution y ShareAlike, o sería una licencia aparte

Las fuentes describen ambas posibilidades `[F3][F6]`: un acuerdo separado puede levantar solo NonCommercial, o también ShareAlike o Attribution, según lo negociado. Los `LICENSE` solo dicen "separate licensing arrangements" (`LICENSE:19-20`), sin precisar. Queda abierto si el permiso mantendría Attribution y ShareAlike o sería una licencia independiente con términos negociados. Document B §5.5 (`:259-267`) prevé Contracts de Attribution y Distribution; cómo se relacionan con un permiso es pregunta abierta.

### 3.6 Relación de la ruta con la OSD y con Open Definition

Esta sección compara el texto de la ruta con el texto de los estándares. No concluye si un repositorio o una obra "es" open source: eso lo decide cada estándar, no este documento.

**Qué evalúan los estándares.** OSI aprueba *licencias* mediante su proceso de revisión, y lo hace contra la OSD `[F13]`; la OSD se define para software `[F1]`. Open Definition clasifica licencias de contenido y datos `[F7]`.

**Dos piezas distintas:**
- **La licencia pública (CC BY-NC-SA 4.0).** Incluye NonCommercial (`LICENSE:16`). La OSD cláusula 6 (*No Discrimination Against Fields of Endeavor*) dice que la licencia no debe restringir el uso en un campo de actividad, con el negocio como ejemplo `[F1]`; la anotación explica que busca impedir "trampas de licencia" que bloqueen el uso comercial `[F2]`. Open Definition lista las licencias `by-nc-*`, incluida `by-nc-sa`, como no conformes con la cláusula 8 de OD 1.1, porque excluyen el uso comercial `[F7]`.
- **El acuerdo separado (la ruta).** Por Section 7(b) del texto legal `[F5]` es independiente de la licencia pública, así que la licencia pública conserva su restricción NC aunque exista la ruta. La OSD cláusula 7 (*Distribution of License*) pide que los derechos apliquen a todos los destinatarios sin necesidad de una licencia adicional `[F1]`; la ruta, tal como la describen los `LICENSE`, funciona al revés: quien quiere derechos comerciales necesita un acuerdo adicional.

**Lo que el texto de los estándares no resuelve.** Si una obra con licencia pública NC más acuerdos comerciales separados cuenta como "open" depende de qué estándar y de qué lectura de TC-03 se adopte (sección 4). En las interpretaciones 3 y 5, NC es admisible para lo propio por definición; en las interpretaciones 1, 2 (software) y 4, el criterio se aplica a la licencia pública. Queda como pregunta en la sección 7 (pregunta 5).

**Lo verificado sobre OSI y CC.** El FAQ de OSI `[F12]` trata la dedicación CC0: CC la presentó para aprobación en 2012 y la retiró sin que el comité llegara a consenso. No menciona CC BY-NC-SA. La página de licencias aprobadas `[F13]` que pude leer no muestra ninguna entrada de Creative Commons, pero esa copia no parece completa, así que no se usa para afirmar que CC BY-NC-SA no está aprobada. **No verificado:** si OSI ha evaluado alguna vez una licencia CC con NonCommercial, y si OSI o Open Definition opinan sobre obras que combinan una licencia pública NC con acuerdos comerciales.

### 3.7 Lo que hoy no está definido

- A dónde se envía una solicitud (no hay correo, formulario ni proceso en ninguno de los dos repositorios).
- Quién decide, y si en cada repositorio decide la misma persona o institución.
- Cómo se registra un permiso concedido (¿en el repositorio, en `docs/decisions/`, fuera de él?).
- Según el input recibido, los acuerdos adicionales los manejará el Tec; no está definido el proceso ni qué aplica mientras tanto.
- Cómo se relaciona con DEC-11 (Contracts y condiciones de distribución, "Agreed as principle") y con los Contracts de Distribution de Document B §5.5.
- Qué ocurre con las contribuciones de la comunidad (DEC-08) frente a un permiso comercial (sección 3.4).

## 4. Cinco interpretaciones de "open license"

Se numeran 1 a 5. Las definió Felix (responsable del Issue); no son exhaustivas ni están ordenadas por preferencia.

1. **Solo licencias aprobadas por OSI.** Toda licencia que aplique a TC-03 (usada o publicada) debe estar en la lista de OSI.
2. **OSI para software, Creative Commons para contenido y documentación.** Software bajo licencias OSI; documentación y contenido bajo licencias CC. No dice qué variantes CC.
3. **Cualquier licencia que permita reuso libre, incluso NC.** El criterio es que cualquiera pueda reutilizar el material sin pagar; la restricción NonCommercial no descalifica.
4. **Un estándar por material.** OSI para software, Open Definition para contenido y datos, OSHWA para hardware (Request stage).
5. **Dos reglas.** Las dependencias deben tener licencia OSI; el trabajo propio puede ser NC.

Lo que las fuentes dicen de cada estándar:
- **OSI** `[F1]`: diez criterios sobre el software. Las cláusulas 3, 6 y 7 se citan en 3.6 y en la sección 6.
- **Open Definition** `[F7]`: define conformidad para contenido y datos. La página consultada es la lista de licencias no conformes y hace referencia a OD 1.1; no se leyó el texto completo de la definición.
- **OSHWA** `[F8]`: definición de open source hardware (OSHW 1.0), basada en la OSD. Incluye cláusulas equivalentes: *Free redistribution* (5, no restringir que se venda o regale la documentación) y *No Discrimination Against Fields of Endeavor* (8, no restringir el uso del hardware en un negocio).
- **Creative Commons, uso para software** `[F3]`: CC recomienda no usar licencias CC para software y sugiere licencias de software listadas por la FSF y OSI. Aplica a la interpretación 2 (CC solo para contenido) y a la licencia actual de los repositorios, que cubre "this work" sin distinguir (sección 1).
- **FSF/GNU** `[F9]`: la entrada *Creative Commons NonCommercial* dice que esa licencia no califica como libre porque restringe cobrar por copias. Es una evaluación de la FSF, no de OSI.

## 5. Tabla de consecuencias

Las celdas "abierto" pasan a la sección 7. "Software", "docs" y "datos" indican qué tipo de licencia pediría cada interpretación para lo que RealReplic publica (cuando aplica), no una elección.

### 5a. Dependencias, contribuciones y compatibilidad con CC BY-NC-SA

| # | Interpretación | Dependencias usables | Contribuciones (DEC-08, DEC-12) | Compatibilidad con CC BY-NC-SA |
|---|---|---|---|---|
| 1 | Solo OSI | Solo software con licencia OSI. Para contenido y datos, abierto (la OSD define software) | La licencia de entrada de las contribuciones queda por definir; tendrían que ser OSI. Abierto | Las adaptaciones de material BY-NC-SA 4.0 solo pueden compartirse bajo BY-NC-SA 4.0 o posterior, o una licencia "BY-NC-SA Compatible"; hoy no hay ninguna no-CC en esa lista `[F4]` `[F5]` Section 3(b). Una licencia OSI queda fuera de esa lista |
| 2 | OSI para software, CC para contenido y docs | Software OSI; contenido CC. Abierto si incluye variantes NC | Dos regímenes de contribución (código y contenido). Abierto: cuál aplica a cada aporte | Igual que la fila 1 para el software. Para docs, CC BY-NC-SA es una de las licencias CC (compatible consigo misma). CC recomienda no usar CC para software `[F3]` |
| 3 | Reuso libre, incluso NC | Las más amplias: incluye NC | Cualquier licencia de entrada que permita reuso libre. Con NC, un permiso comercial posterior requiere a cada titular (ver 3.4 y `[F9]`) | Compatible con BY-NC-SA |
| 4 | Un estándar por material | Software OSI; contenido y datos conformes con Open Definition (las `by-nc-*` no lo son `[F7]`); hardware según OSHWA | Tres estándares a aplicar según el tipo de contribución. Abierto | Para software, igual que la fila 1. Open Definition lista `by-nc-sa` como no conforme `[F7]`; OSHWA 5 y 8 tampoco admiten restringir venta o campo de uso `[F8]` |
| 5 | Dependencias OSI; lo propio puede ser NC | Software OSI. Abierto si "dependencias" incluye contenido, datos y fuentes tipográficas | Lo propio puede mantener NC; la ruta comercial (sección 3) sigue disponible. Abierto: términos de entrada | Lo propio sigue siendo compatible con BY-NC-SA. Si una exportación adapta material BY-NC-SA, aplica ShareAlike `[F5]` Section 3(b). Abierto si lo es (sección 7) |

### 5b. Relación con DT-HRES-S, ruta comercial y tipos de material

| # | Relación con DT-HRES-S | Ruta de permiso comercial (sección 3) | Software | Docs | Datos |
|---|---|---|---|---|---|
| 1 | DT-HRES-S está bajo BY-NC-SA 4.0, que incluye una restricción de campo de uso (OSD 6 `[F1]`). Abierto: ¿es DT-HRES-S una "dependencia" para TC-03? ¿Una exportación (MVP-05) es una adaptación? | Dejaría de ser necesaria para lo que se publique bajo esta interpretación: ya no habría restricción NC que levantar. Sigue siendo la vía para lo que ya está bajo NC | OSI | Abierto: la OSD define software | Abierto: sin estándar OSI para datos |
| 2 | Igual que la fila 1 para el software. Los docs de DT-HRES-S ya están bajo CC (BY-NC-SA) | Aplica solo al contenido que siga bajo NC | OSI | CC (abierto: cuál variante) | CC (abierto: cuál variante) |
| 3 | Sin conflicto de licencia con BY-NC-SA | Se mantiene tal como está | Cualquier licencia de reuso libre, NC incluida | Igual | Igual |
| 4 | Igual que la fila 1 para el software. Los datos de DT-HRES-S (`data/processed/*.csv`) están bajo BY-NC-SA, no conforme con Open Definition `[F7]` | Dejaría de ser necesaria para lo que se publique bajo este esquema | OSI | Open Definition | Open Definition |
| 5 | Lo propio puede mantener BY-NC-SA, igual que DT-HRES-S. Abierto: si DT-HRES-S es "dependencia" | Se mantiene para lo propio | Lo propio: NC permitido. Dependencias: OSI | Lo propio: NC permitido | Lo propio: NC permitido |

## 6. Formas de licenciar lo propio (no evaluadas)

Solo se nombran, con lo que cada fuente dice. No se comparan ni se recomiendan.

- **Permisiva.** Licencias de software que permiten reuso sin exigir que los derivados mantengan la misma licencia. No se verificó una fuente oficial que defina el término en esta versión; los ejemplos concretos se dejan fuera hasta tenerla.
- **Copyleft.** El término lo usa GNU: describe CC BY-SA como licencia libre con copyleft `[F9]`. La OSD cláusula 3 exige que la licencia permita distribuir derivados bajo los mismos términos que el original `[F1]`.
- **PolyForm Noncommercial.** Licencia diseñada para uso no comercial de software. Según `[F10]`, sirve a quien quiere permitir uso de beneficio público (educadores, investigadores) y reservarse el derecho de negociar licencias comerciales; la misma página dice que no es adecuada para proveedores de herramientas educativas o de investigación que quieran cobrar. La página no dice si OSI la aprueba; no se verificó.
- **Dual licensing.** Ofrecer el mismo material bajo dos conjuntos de términos. El CC FAQ la describe (ver 3.3) `[F3]`, y PolyForm menciona ofrecer una licencia comercial aparte a quien la necesite `[F10]`. **Relación con la sección 3:** dual licensing es una versión formalizada de la ruta que ya existe en ambos `LICENSE` (contactar a los autores para acuerdos separados): lo que hoy es una frase sin proceso se convertiría en una oferta con términos publicados. Las preguntas de la sección 3.7 (quién decide, dónde se pide, cómo se registra) se aplicarían igual.

## 7. Preguntas para el equipo y para DT-HRES

El input recibido acota el trabajo: lo que el equipo debe definir es la licencia, atribución, contribución y citado del repositorio de RealReplic (preguntas 1 a 7). Las preguntas 8 a 15 son sobre DT-HRES-S y no bloquean esa definición.

**Para el equipo de RealReplic**
1. ¿Quién decide el licenciamiento de RealReplic? ¿Quién representa a "Technical Arts MTY" (`LICENSE:3`), capítulo estudiantil del Tec según Felix?
2. ¿La elección de NC fue intencional? ¿Con qué razón, más allá de la frase de `LICENSE:18-19`?
3. ¿Quiénes son "the lead authors" de RealReplic (`LICENSE:19`)? ¿Cómo se atendería hoy una solicitud comercial, y a dónde se envía?
4. ¿Bajo qué licencia entran las contribuciones (DEC-08, DEC-12)? ¿Los contribuyentes conservan su copyright, y otorgarían derechos que permitan permisos comerciales?
5. ¿TC-03 aplica a lo que usamos, a lo que publicamos, o a ambos? ¿Se aplica una definición de "open" para software, docs, datos y hardware por separado? ¿Una obra con licencia pública NC y una ruta de permisos separados cumple TC-03 bajo la lectura elegida (ver 3.6)?
6. De las cinco interpretaciones, ¿cuáles quiere el equipo explorar con más profundidad?
7. ¿Debe crearse `CITATION.cff` en RealReplic o quitarse la mención en `LICENSE:22`? (Solo se pregunta; este documento no edita el `LICENSE`.)

**Para DT-HRES (y las instituciones titulares)**
8. ¿Quién decide el licenciamiento de DT-HRES-S? ¿Qué institución o persona actúa por el "DT-HRES-S Team" (`LICENSE:3-4`)?
9. ¿NC fue intencional en DT-HRES-S? `CITATION.cff:2` dice "Open-Source" y `CITATION.cff:18` declara NC.
10. ¿Quiénes son "the lead authors" en `LICENSE:20`, y cómo se atiende una solicitud comercial?
11. ¿Se firmó un IP agreement con EPICS in IEEE o con las universidades? La página de la convocatoria de octubre 2026 de EPICS in IEEE pide "IP agreements" antes de entregar fondos `[F11]`; no sabemos si aplicó a este proyecto. `CITATION.cff:7-8` lo ubica en el ciclo 2025-2026.
12. ¿Bajo qué licencia aceptaría DT-HRES-S contribuciones, y cuál es el titular de los aportes de estudiantes?
13. ¿Una solución exportada (MVP-05) es una adaptación de DT-HRES-S? Eso determina si ShareAlike aplica a la exportación.
14. ¿Debe corregirse `CITATION.cff:19` (apunta a `Aaron-Cuevas/DT-HRES-S`) o es el repositorio original? (Solo se pregunta.)
15. ¿La licencia de DT-HRES-S cubre sus datos (`data/processed/*.csv`), sus notebooks y su código, o solo parte? (`LICENSE:6` dice "This work".)

## 8. Nota

Este documento no es asesoría legal. Las citas de licencias y de políticas de Creative Commons, OSI, Open Definition, OSHWA, GNU y PolyForm son lecturas de sus textos públicos a la fecha de consulta. Los acuerdos y derechos reales de las instituciones titulares (Tecnológico de Monterrey, Universidad Autónoma de Yucatán, Fundación Internacional de Innovación Social y Sustentabilidad, Villanova University) y de "Technical Arts MTY" pueden requerir confirmación por parte de la institución.

## Anexo: fuentes externas

Todas las páginas se abrieron y leyeron el 2026-12-08, salvo `F12` y `F13` (2026-12-09). Las páginas de GNU y EPICS devolvieron HTTP 403 con el cliente por defecto y se leyeron con encabezados de navegador.

| ID | Fuente | Qué se tomó |
|---|---|---|
| `F1` | Open Source Definition, versión 1.9 (2007-03-22): https://opensource.org/osd | Cláusulas 3, 6 y 7 |
| `F2` | OSD anotada: https://opensource.org/osd-annotated | Justificación de la cláusula 6 |
| `F3` | CC FAQ: https://creativecommons.org/faq/ | No exclusividad, acuerdos separados y suplementarios, quién otorga permisos, CC para software, definición de NC |
| `F4` | Licencias compatibles: https://creativecommons.org/compatiblelicenses | BY-NC-SA 4.0: sin licencias no-CC compatibles |
| `F5` | Texto legal CC BY-NC-SA 4.0: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.txt | Secciones 1(i), 1(j), 1(k), 3(b), 6(c), 7(b) |
| `F6` | CC+ (CC Public Wiki): https://wiki.creativecommons.org/wiki/CCPlus | Protocolo de permisos adicionales |
| `F7` | Open Definition, licencias no conformes: https://opendefinition.org/licenses/nonconformant/ | `by-nc-*` y OD 1.1 #8 |
| `F8` | OSHWA, definición de open source hardware: https://oshwa.org/definition/ | Cláusulas 4, 5 y 8 |
| `F9` | GNU, lista de licencias: https://www.gnu.org/licenses/license-list.html | Entradas CC NonCommercial y CC BY-SA |
| `F10` | PolyForm, why adopt: https://polyformproject.org/why-adopt-polyform | Noncommercial, licencias comerciales |
| `F11` | EPICS in IEEE, convocatoria de octubre 2026: https://epics.ieee.org/october-2026-epics-in-ieee-call-for-proposals/ | *Terms and Conditions*: IP agreements; lista de proyectos pasados |
| `F12` | OSI, FAQ: https://opensource.org/faq | Pregunta sobre CC0 (presentada a OSI en 2012, sin consenso); sin mención de CC BY-NC-SA |
| `F13` | OSI, proceso de revisión y lista de licencias aprobadas: https://opensource.org/licenses/review-process y https://opensource.org/licenses | OSI aprueba licencias contra la OSD; la copia de la lista que se leyó no parece completa |
