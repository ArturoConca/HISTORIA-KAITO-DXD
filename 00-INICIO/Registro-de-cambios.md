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
