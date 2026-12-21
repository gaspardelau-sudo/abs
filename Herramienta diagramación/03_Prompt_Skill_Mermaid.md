# Prompt 2 · Generar la Skill del generador de Mermaid

Úsalo **después** del Prompt 1, cuando el documento de órdenes ya produzca 3 L4 seguidos sin avisos de reglas en Nexo. Adjunta: el documento de órdenes final, `guias/04_Mermaid_Nexo.md`, los 2 o 3 Mermaid que pasaron sin avisos y las imágenes de referencia.

> Si tu Copilot no admite «Skills» con ese nombre, usa el mismo resultado como **instrucciones y conocimiento de un agente** (por ejemplo, un agente de Copilot o un cuaderno con archivos de referencia): el contenido es el mismo.

---

Convierte el documento de órdenes adjunto en una **Skill** reutilizable para generar L4 en Mermaid con la convención de Nexo, de modo que cualquier consultor de la Fábrica obtenga siempre el mismo formato de entrada.

**Entrega estos archivos, cada uno en su propio bloque de código y con su ruta como título:**

1. `nexo-l4-mermaid/SKILL.md`
   - Encabezado YAML con `name: nexo-l4-mermaid` y una `description` de una oración que diga cuándo usarla (al pedir un L4 BPMN para EA/Nexo o al convertir minutas, manuales o levantamientos en un L4).
   - Cuerpo breve (máximo ~150 líneas): rol, insumos requeridos y qué preguntar si faltan, el procedimiento en pasos (leer insumos → identificar lanes y orden → redactar actividades y eventos → enlaces al L4 anterior/siguiente → RN/RF/RNF → escribir el Mermaid en el orden fijo → recorrer el checklist → responder), y el formato de respuesta (solo el bloque Mermaid y, al final, «Dudas» si existen).
   - Remite a los archivos de `referencias/` en vez de copiar todo su contenido.
2. `nexo-l4-mermaid/referencias/reglas.md` — las reglas numeradas completas (misma numeración que `03_Estandar_L4.md`) y el checklist.
3. `nexo-l4-mermaid/referencias/formato_mermaid.md` — la convención de `04_Mermaid_Nexo.md`, con la tabla de formas y clases.
4. `nexo-l4-mermaid/referencias/ejemplos.md` — los Mermaid aprobados, cada uno con 2 líneas que expliquen qué reglas ilustra.
5. `nexo-l4-mermaid/referencias/errores_frecuentes.md` — error → regla → corrección.

**Condiciones:**
- No inventes reglas que no estén en el documento de órdenes; si detectas un vacío, déjalo en una sección «Por confirmar» de `reglas.md`.
- La salida de la Skill debe importarse en Nexo sin cambios: un bloque por L4 que empiece con `%% nexo: L4`, ids cortos, `subgraph` por lane, `%% texto` para cada RN/RF/RNF y `%% enlace` solo hacia L4 reales.
- Al final agrega una **prueba de aceptación**: 3 pedidos de ejemplo (uno simple, uno con compuertas y teleport, uno con RN/RF/RNF en varias lanes) y el criterio «importa en Nexo sin errores y sin avisos [ESTÁNDAR]».
- Escribe en español y en imperativo.
