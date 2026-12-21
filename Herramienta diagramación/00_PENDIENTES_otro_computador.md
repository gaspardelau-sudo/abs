# Pendientes en el computador de la empresa

Marca cada punto cuando lo termines. Nexo también te recuerda los insumos (puntos 5 a 9) cada vez que lo abres.

> **Importante:** el repositorio de GitHub debe ser **privado** y nunca debe contener la carpeta `datos/` (ya está excluida en `.gitignore`). Ahí quedan datos del cliente, insumos y logos.

## A. Instalar
1. [ ] Descarga el repositorio (GitHub → Code → Download ZIP).
2. [ ] Cierra el panel de Nexo. Reemplaza la carpeta de Nexo por la nueva **conservando tu `datos/`**.
3. [ ] Abre Nexo con `Iniciar.pyw`. Si tienes Python en consola, corre `python -m unittest discover -s pruebas` (deben pasar todas).

## B. Configurar (página Ajustes)
4. [ ] Tu nombre, la carpeta compartida del equipo (si la crean) y los alias de autores de EA (`usuarioEA = Nombre`). Sube los 2 logos.

## C. Insumos para cerrar el estándar (déjalos en `datos/insumos/...` y súbelos al chat de desarrollo)
5. [ ] **Medición del L3** (`datos/insumos/medicion_l3`): abre un L3 hecho a mano con L4 enlazados, ejecuta `Medir_EA.py` y mide: opción 18 sobre un L4 dentro del L3; 10 sobre el «Ir a Mapa Padre»; 11 sobre un enlace de inicio/fin; 1, 16 y 17 sobre líneas RN/RF/RNF.
6. [ ] **Documento oficial de reglas de diagramación L4** (`datos/insumos/reglas_l4`).
7. [ ] **Detalle de los scripts que hiciste** (`datos/insumos/scripts`).
8. [ ] **Imágenes de L4 bien construidos** (`datos/insumos/imagenes_l4`).
9. [ ] **Uno o dos Mermaid reales** generados por tu Copilot (`datos/insumos/mermaid`).

## D. Probar en EA (paquete de pruebas)
10. [ ] Casos V1 a V8 de `guias/VERIFICAR_EA.md` (L4 en el L3, complementar debajo, doble clic, enlaces, Direct, escaneo, rutas fijas).
11. [ ] Sube la taxonomía (Excel) en «Avance» y escanea un L2 (`SCM > PTP > …`).

## E. Copilot
12. [ ] Pega `01_Contexto_Nexo_para_Copilot.md` en tu chat y sube lo que te pida.
13. [ ] Con `02_Prompt_documento_ordenes_Mermaid.md` genera el documento de órdenes para el chat que hace los Mermaid.
14. [ ] Con `03_Prompt_Skill_Mermaid.md` genera la Skill (o las instrucciones del agente) y pruébala con 3 L4 seguidos sin avisos en Nexo.

## F. Volver al chat de desarrollo (computador personal)
15. [ ] Trae: el TXT de medición, el documento de reglas, los scripts, las imágenes, los Mermaid reales, los avisos de Nexo de las pruebas V1–V8 y cualquier error. Con eso se ajustan `config.py` (estereotipos), la guía 03 y el lector Mermaid.
