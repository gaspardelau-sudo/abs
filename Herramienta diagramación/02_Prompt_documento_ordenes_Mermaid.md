# Prompt 1 · Generar el documento de órdenes para el chat que hace los Mermaid

Úsalo en tu chat de M365 Copilot (Opus 5.5). Adjunta: `guias/03_Estandar_L4.md`, `guias/04_Mermaid_Nexo.md`, el **documento oficial de reglas de diagramación L4**, 2 o 3 **imágenes de L4 bien construidos**, 1 o 2 **Mermaid reales** de tu chat y, si los tienes, los **avisos de Nexo** de esos Mermaid.

---

Necesito que redactes el **documento de instrucciones** que le daré a mi chat generador para que produzca los L4 en Mermaid **ordenados y conforme al estándar**, listos para importar en Nexo sin correcciones.

**Fuentes y prioridad (de mayor a menor):** 1) el documento oficial de reglas L4 del cliente; 2) `03_Estandar_L4.md` (reglas R1–R25 y checklist C1–C12); 3) `04_Mermaid_Nexo.md` (formato de salida obligatorio); 4) las imágenes de L4 aprobados como referencia visual; 5) los Mermaid reales y los avisos de Nexo como ejemplos de errores a evitar. Si dos fuentes se contradicen, gana la de mayor prioridad y **anota la contradicción en una sección final «Por confirmar»**; no la resuelvas inventando.

**Estructura del documento que debes entregar (en Markdown):**
1. **Rol y objetivo** del chat generador (en 3 líneas).
2. **Insumos que recibirá** por cada L4 (minuta, manual, levantamiento, nombre del L3, nombres de los L4 anterior y siguiente) y qué hacer si falta alguno (preguntar, no inventar).
3. **Reglas numeradas** R1…Rn, agrupadas en: estructura (pool, lanes, primera lane con el inicio, objetivo, Mapa Padre), eventos (inicio/fin con nombre de estado, enlaces **al L4 anterior/siguiente y nunca al L3**, rótulos «Inicio/Fin del proceso» solo sin enlace, teleport Link origen=Catch y destino=Throw), actividades (nombre que cabe en la figura, verbo en infinitivo, detalle a notas o RF/RNF, lanes de sistema con actividades automáticas), compuertas (pregunta, salidas rotuladas), RN/RF/RNF (texto completo, normalmente una sola actividad, nombre corto) y las reglas propias del documento oficial con su numeración original entre paréntesis.
4. **Formato de salida**: exactamente la convención de `04_Mermaid_Nexo.md` (directivas `%% nombre/objetivo/l3/ruta/pool`, un `subgraph` por lane, ids cortos, clases `:::sistema`, `lk>…]` para teleport, `RN_/RF_/RNF_` con `%% texto`, `%% enlace` para inicio/fin). Un bloque por L4 que empiece con `%% nexo: L4`. Sin texto fuera del bloque, salvo la lista de dudas.
5. **Orden de escritura** para que el Mermaid salga ordenado: directivas → subgraphs en orden de lanes (primero la del inicio) con sus nodos en orden de ejecución → flujos del camino principal → ramas → teleport → RN/RF/RNF → `%% texto`, `%% nota`, `%% enlace`.
6. **Checklist de autoverificación** (C1…Cn) que el chat debe recorrer en silencio antes de responder y corregir lo que falle.
7. **Dos ejemplos completos**: uno simple y uno con compuertas, teleport y RN/RF/RNF, construidos a partir de las imágenes aprobadas (con nombres reales del cliente solo si el documento queda dentro de la empresa).
8. **Errores frecuentes** tomados de los Mermaid reales y de los avisos de Nexo, cada uno con la regla que lo corrige.
9. **Por confirmar**: contradicciones o vacíos detectados entre las fuentes.

Escribe en español, en imperativo, sin relleno. Usa la misma numeración de reglas que `03_Estandar_L4.md` cuando la regla ya exista, para que los avisos de Nexo y el documento coincidan. Al terminar, dime qué reglas nuevas agregaste respecto de `03_Estandar_L4.md` para incorporarlas también en Nexo.
