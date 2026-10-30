---
titulo: "Registro de cambios de la bóveda"
estado: indice
tags: [indice, mantenimiento]
---

# Registro de cambios

Cada actualización controlada anota aquí qué se tocó, por qué y dónde está la copia previa. Los maestros (`07-MAESTROS/`) y los textos de novela (`Texto-Vol-XX`) **no se modifican**.

## 25/10/2026 — Primera actualización controlada

**Copia previa de todos los archivos tocados:** `90-ARCHIVO-HISTORICO/respaldo-pre-actualizacion-2026-10-25.tar.gz` (Obsidian no lo indexa; restaurar con `tar xzf` desde la raíz de la bóveda).

### Decisiones del autor incorporadas

- [[01-DECISIONES/Confirmaciones-25-10-2026]] ampliada: activación sin gestos ni señalar objetivos; escala de costes (mundano → común → sobrenatural/legendario → excepcional/masivo); presencia sobrenatural (sin aura, análisis especializado y portales potencialmente detectables, sin invisibilidad perfecta); humor no constante; brazos cruzados con doble sentido revelado gradualmente; conducta en Roma. Dos antiguas **[PROPUESTA]** pasan a **[AU — AUTOR]** (anotado en la propia nota). La vigilancia concreta del Vaticano sigue como propuesta pendiente de cotejo.

### Fichas actualizadas (estructura y enlaces conservados)

- [[02-PERSONAJES/P-Kaito]] — sistema, sigilo, combate, dinero en Roma; matiz de Ea.
- [[03-PODERES/Boveda-arquitectura]] — sin gestos; inactiva vs. activa.
- [[03-PODERES/Boveda-costes]] — tabla alineada con la escala aprobada; fila de Ea forzada.
- [[03-PODERES/Combate-de-Kaito]] — postura, revelación gradual, humor no constante.
- [[03-PODERES/Sigilo-y-deteccion]] — propuestas aprobadas movidas a «Confirmado por autor»; Vaticano pendiente de cotejo.
- [[04-TRAMA/Capitulo-02-Propuesta]] — restricciones ampliadas y lista de elementos del borrador antiguo que hay que evitar.
- [[01-DECISIONES/Indice-decisiones]] — descripción de la nota de confirmaciones.

### Referencias corregidas (verificadas contra la fuente, sin inventar)

| Nota | Antes | Comprobación | Ahora |
|---|---|---|---|
| [[03-PODERES/Ea-y-Enkidu]] | «forzar Ea con riesgo extremo de muerte (D64)» | D64 trata la transferencia y el sostén espiritual en el clímax contra Trihexa; **no** habla de forzar Ea. La regla está en el maestro v6 §1.4 [AUTOR] y en D72 («puede morir invocando Ea»). D62–D63 solo dicen que la resonancia no permite usar Ea sin coste. | Cita v6 §1.4 + D72; D64 citado solo para la excepción de Trihexa. |
| [[03-PODERES/Ea-y-Enkidu]], [[02-PERSONAJES/O-Kaito]] | Enkidu aparece «en un duelo» | D44: la primera intervención no tiene por qué ser la última; D93: sin algoritmo. | Añadidos D44 y D93. |
| [[02-PERSONAJES/P-Kaito]] | «Ea no le responde» sin matiz | v6 §1.4, D72, D64. | Matizado. |
| `08-REFERENCIAS-VOLUMENES/Volumen-01…25`, [[05-CANON-DXD/Indice-25-volumenes]], [[00 - INICIO]], [[00-INICIO/NOTAS-DE-EXTRACCION]] | «importar el paquete de textos aparte» | Los 25 `Texto-Vol-XX.md` ya están en la bóveda con marcas «Página PDF». | Enlace directo al texto y nota histórica. |
| [[06-CAPITULOS/Oro-para-pagar-el-pan-BORRADOR-ANTIGUO]] | Cabecera «Capítulo 1» sin aviso | Es el antiguo capítulo 2, no canónico. | Aviso añadido arriba; texto y cabecera originales intactos. |

### Pendiente (no tocado)

- Carpetas sueltas `CLAUD/` y `CLAUDE/` (cada una con `.obsidian` y `Bienvenido.md`): parecen restos de instalación; no se borran sin confirmación del autor.
- Calendario del capítulo 2 (abril en el borrador antiguo frente a la llegada de Asia a Kuoh): cotejar con `Texto-Vol-01`.
- Ettore Basile sigue como **[PROPUESTA]**.

## 25/10/2026 — Fase 1 de planificación (sin modificar notas vigentes)

- Creada [[10-PLANIFICACION/Fase-1-Cronologia-general-PROPUESTA]]: cronología general de 96 acontecimientos en cuatro líneas (A–D), con estado de cada uno, contradicciones (C1–C3) y lagunas (L1–L7). **PROPUESTA pendiente de aprobación**; no sustituye a `04-TRAMA/Cronologia-inicial` ni a `Actos-y-revelaciones`.

## 25/10/2026 — Sincronización automática con GitHub

- Servicio `systemd --user` (`sync-kaito-github.timer`, cada 2 min) que hace commit y push a `ArturoConca/HISTORIA-KAITO-DXD` (rama `main`) de los cambios permitidos por `.gitignore`. Nunca usa `--force`; ante conflictos aborta sin tocar nada. Script: `~/.local/bin/sync-kaito-github`. Registros: `journalctl --user -u sync-kaito-github`.

## 27/10/2026 — Adenda LN 1 final y LN 2 (Kuoh, Asia, Riser, Rating Game)

**Copia previa de los archivos tocados:** `90-ARCHIVO-HISTORICO/respaldo-pre-actualizacion-2026-10-27.tar.gz`.

**Fuente:** `07-MAESTROS/HISTORIA_KAITO_DXD_ADENDA_2026-10-27_PARA_CLAUDE_OBSIDIAN_GITHUB.md` (copia literal de la adenda descargada; no editar).

### Notas nuevas

- [[01-DECISIONES/Confirmaciones-27-10-2026-LN1-LN2]] — registro de autoridad (sin número D): orden de sucesos, reglas, correcciones, puntos abiertos y puntos detectados R1–R6.
- [[03-PODERES/Artefacto-de-acceso-compartido]] — ficha de sistema del accesorio prestado a Asia y del segundo objeto curativo.
- [[02-PERSONAJES/Rias-Gremory]] y [[02-PERSONAJES/Koneko-Toujou]] — relación con P-Kaito en LN 1–2.

### Notas actualizadas (texto previo conservado; se añaden secciones fechadas)

- [[02-PERSONAJES/P-Kaito]], [[02-PERSONAJES/Asia-Argento]], [[02-PERSONAJES/Kuroka]].
- [[03-PODERES/Boveda-arquitectura]] (acceso prestado, dulces y tesoros medicinales), [[03-PODERES/Boveda-costes]] (fila de portadora prestada), [[03-PODERES/Sanacion-y-limites]] (alivio parcial de Twilight Healing pasa de PROPUESTA a AU; la parte de Kuroka sigue PROPUESTA).
- [[04-TRAMA/Cronologia-inicial]] (puntos 6–9), [[04-TRAMA/Actos-y-revelaciones]] (nota de Acto I).
- `10-PLANIFICACION/`: anotaciones en E044–E047, E050 y C2 de [[10-PLANIFICACION/Cronologia-Detallada]]; textos y fichas de MG08–MG09 y tabla de rastreo en [[10-PLANIFICACION/Mapa-Cronologico-General]]; fila E045–E046 en [[10-PLANIFICACION/Mapa-Causal-y-Revelaciones]]; nota en [[10-PLANIFICACION/Indice-planificacion]]. **IDs E conservados; 96 filas originales sin cambios; sin IDs nuevos.** [[10-PLANIFICACION/Fase-1-Cronologia-general-PROPUESTA]] no se toca.
- Índices: [[00 - INICIO]], [[00-INICIO/Indice-para-Claude]], [[00-INICIO/Mapa-de-consulta]], [[01-DECISIONES/Indice-decisiones]].

### Pendiente (no decidido)

- Lista §8 de la nota de confirmaciones (forma del accesorio y del objeto curativo, número de portales/armas, armadura, impronta, diálogos/capítulos/POV, alcance del alivio, valoración posterior del grupo Gremory).
- R1–R6 de la misma nota: dulces y detección de portales, gestos de Asia, C2 acotado, fuerza de clase media, archivos citados que no existen, cotejo del papel canónico de Asia en el Rating Game (`Texto-Vol-02`, p. PDF 65–104).

## 29/10/2026 — LN 2: Rating Game sin narrar, omakes, grabación reservada y regreso de Kaito

**Copia previa (todos los archivos versionados):** `90-ARCHIVO-HISTORICO/RESPALDO-PRE-LN2-OMAKES-2026-10-29/vault-tracked.tar` (fuera de Git).

**Fuente:** `~/Descargas/HISTORIA_KAITO_DXD_ACTUALIZACION_APROBADA_LN2_OMAKES_2026-10-29.md` (aprobado por el autor; fuera de la bóveda). Se contrastó con dos informes críticos de Claude (`~/Descargas/INFORME-CRITICO-KAITO-LN1-LN2-CLAUDE.md` e `INFORME-SEGUNDA-RONDA-KAITO-LN2-OMAKES.md`). Sus propuestas no aprobadas se registran como tales.

### Notas nuevas

- [[01-DECISIONES/Confirmaciones-29-10-2026-LN2-Omakes-Video-Reservado]]: registro de autoridad (sin número D). Prevalece sobre la nota del 27/10 en lo que corrige.
- [[04-TRAMA/Omakes-LN2-Esquemas]]: los dos omakes como **esquemas editoriales**, no prosa.

### Notas actualizadas (texto previo conservado salvo frases superadas)

- [[01-DECISIONES/Confirmaciones-27-10-2026-LN1-LN2]]: **solo** un aviso de supersesión al principio; el cuerpo histórico queda intacto. La adenda literal de `07-MAESTROS/` no se toca.
- [[03-PODERES/Artefacto-de-acceso-compartido]]: delegación temporal sin tercer portador, cierre de seguridad e inactividad sin fuga (en principio), estado de Asia, exposición en el Game, último «campesino», función del segundo objeto y propuestas no aprobadas.
- [[03-PODERES/Boveda-arquitectura]], [[03-PODERES/Boveda-costes]], [[03-PODERES/Sigilo-y-deteccion]] (sección de grabación reservada) y [[03-PODERES/Sanacion-y-limites]].
- [[02-PERSONAJES/Asia-Argento]] (cotejo R6 resuelto; «algo malherida» y «sigue curándose» sustituidos), [[02-PERSONAJES/Rias-Gremory]], [[02-PERSONAJES/P-Kaito]] y [[02-PERSONAJES/Kuroka]].
- [[04-TRAMA/Cronologia-inicial]] (puntos 8, 8a, 8b, 9) y [[04-TRAMA/Actos-y-revelaciones]].
- `10-PLANIFICACION/`:
  - E046 y E047 y nota de mantenimiento de [[10-PLANIFICACION/Cronologia-Detallada]].
  - MG09 y tabla de rastreo de [[10-PLANIFICACION/Mapa-Cronologico-General]].
  - Fila nueva de conocimiento en [[10-PLANIFICACION/Mapa-Causal-y-Revelaciones]].
  - Nota en [[10-PLANIFICACION/Indice-planificacion]].
  - **IDs E conservados; 96 filas originales sin cambios; sin IDs nuevos.**
- [[05-CANON-DXD/Asia-evidencias-LN01-LN06]]: filas de LN 2 y LN 5 (páginas PDF de TDS).
- Índices: [[00 - INICIO]], [[00-INICIO/Indice-para-Claude]], [[00-INICIO/Mapa-de-consulta]], [[01-DECISIONES/Indice-decisiones]].

### Pendiente (no decidido)

- Lista §10 de la nota del 29/10: misión de Kaito durante su ausencia, método de edición del vídeo y filtraciones, custodia del artefacto y última activación, parámetros del cierre y revocación, causa de la impronta, grado de deterioro de Kaito, qué vio Grayfia, preguntas de la familia Gremory, y diálogos, capítulos y POV.

## 30/10/2026 — LN 2: trama paralela de Kaito y Kuroka

**Copia previa:** commit `f02ae4a` de Git. No se tocó `90-ARCHIVO-HISTORICO/`.

**Fuente:** `~/Descargas/HISTORIA_KAITO_DECISIONES_AUTOR_TRAMA_PARALELA_30-10-2026.md` (fuera de la bóveda). El informe de Claude de la misma fecha es análisis no aprobado.

### Notas nuevas

- [[01-DECISIONES/Confirmaciones-30-10-2026-LN2-Trama-Paralela]]: registro de autoridad (sin número D). Prevalece sobre la del 29/10 en lo que corrige.
- [[04-TRAMA/Trama-paralela-LN2-Desarrollo-abierto]]: secuencia aprobada, propuestas sin aprobar e ideas retiradas.

### Notas actualizadas

- [[01-DECISIONES/Confirmaciones-29-10-2026-LN2-Omakes-Video-Reservado]]: **solo** un aviso de supersesión al principio.
- [[02-PERSONAJES/P-Kaito]], [[02-PERSONAJES/Kuroka]], [[02-PERSONAJES/Asia-Argento]], [[02-PERSONAJES/Koneko-Toujou]] y [[02-PERSONAJES/Rias-Gremory]].
- [[03-PODERES/Artefacto-de-acceso-compartido]], [[03-PODERES/Boveda-arquitectura]], [[03-PODERES/Boveda-costes]], [[03-PODERES/Combate-de-Kaito]], [[03-PODERES/Sigilo-y-deteccion]] y [[03-PODERES/Sanacion-y-limites]].
- [[04-TRAMA/Cronologia-inicial]], [[04-TRAMA/Actos-y-revelaciones]] y [[04-TRAMA/Omakes-LN2-Esquemas]].
- `10-PLANIFICACION/`: E046, E047, E049, E057, C2 y nota de mantenimiento de [[10-PLANIFICACION/Cronologia-Detallada]]; MG09 y rastreo de [[10-PLANIFICACION/Mapa-Cronologico-General]]; fila de conocimiento en [[10-PLANIFICACION/Mapa-Causal-y-Revelaciones]]; nota en [[10-PLANIFICACION/Indice-planificacion]]. **IDs E conservados; 96 filas originales sin cambios; sin IDs nuevos.**
- Índices: [[00 - INICIO]], [[00-INICIO/Indice-para-Claude]], [[00-INICIO/Mapa-de-consulta]], [[01-DECISIONES/Indice-decisiones]].

### Pendiente (no decidido)

- [[01-DECISIONES/Confirmaciones-30-10-2026-LN2-Trama-Paralela]] §7 y las cuestiones abiertas de [[04-TRAMA/Trama-paralela-LN2-Desarrollo-abierto]].

## 30/10/2026 — Segunda ronda: la ronda, Kuroka ante Hirano y escaleta

**Copia previa:** commit `c73ea80` de Git.

**Fuente:** decisiones A y B del autor, posteriores a ese commit. Registradas en [[01-DECISIONES/Confirmaciones-30-10-2026-LN2-Trama-Paralela]] §8.

- **Nota nueva:** [[04-TRAMA/Escaleta-Volumen-2]], propuesta editorial completa del volumen 2.
- **Actualizadas:** [[01-DECISIONES/Confirmaciones-30-10-2026-LN2-Trama-Paralela]], [[01-DECISIONES/Confirmaciones-29-10-2026-LN2-Omakes-Video-Reservado]] (aviso), [[01-DECISIONES/Indice-decisiones]], [[04-TRAMA/Trama-paralela-LN2-Desarrollo-abierto]], [[02-PERSONAJES/P-Kaito]], [[02-PERSONAJES/Kuroka]], [[04-TRAMA/Cronologia-inicial]], [[10-PLANIFICACION/Cronologia-Detallada]] (E046, E047), [[10-PLANIFICACION/Mapa-Cronologico-General]], [[10-PLANIFICACION/Mapa-Causal-y-Revelaciones]], [[10-PLANIFICACION/Indice-planificacion]] e índices de inicio. **Sin IDs nuevos.**
- **Pendiente:** lista «Asuntos para revisión del autor» de [[04-TRAMA/Escaleta-Volumen-2]].
