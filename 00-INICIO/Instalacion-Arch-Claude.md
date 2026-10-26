---
titulo: "Instalación local Arch Linux + Claude"
estado: guia
tags: [linux, claude, obsidian]
---

# En Arch Linux / HyDE: Obsidian y Claude

## 1. Abrir la bóveda

Descomprime el ZIP principal y selecciona la carpeta **HISTORIA_KAITO_OBSIDIAN** desde Obsidian → *Abrir carpeta como bóveda*. Todos los `.md` ya son notas. No hace falta importación ni cuenta de Obsidian.

Instalación Obsidian: https://obsidian.md/download . Alternativa Flatpak oficial documentada: `flatpak install flathub md.obsidian.Obsidian` (si Flatpak/Flathub está configurado).

## 2. Opción recomendada con Claude Pro: Claude Code (Linux)

Claude Code está incluido en Claude Pro según documentación de Anthropic, sujeto a límites de la cuenta. Se instala desde https://code.claude.com/docs/ y se puede ejecutar **directamente en la carpeta** de la bóveda. Así Claude encuentra y lee archivos por nombre o búsqueda `rg`, sin importar todo el contenido en una sola conversación. Requiere iniciar sesión y permiso de lectura del directorio.

```bash
cd ~/Documentos/HISTORIA_KAITO_OBSIDIAN   # ajustar ruta real
claude
```

La raíz incluye `CLAUDE.md`: manda a Claude a consultar el índice y leer archivos puntuales. También puedes usar la herramienta de búsqueda `rg -n 'Diodora|cicatriz' .` desde terminal.

## 3. Si prefieres Claude web

**Claude en navegador no lee directamente tu carpeta local de Obsidian.** Sube las fichas pertinentes al proyecto Claude, sin el archivo histórico completo. El RAG de Pro puede buscar dentro de contenido subido, cuando se active automáticamente. No presume ahorro fijo del 95%. Índice inicial recomendado: `00-INICIO/Indice-para-Claude.md` + dos o tres fichas de personajes/poderes + decisiones recientes. Adjunta capítulo concreto al chat de redacción.

## 4. Opcional, MCP / Obsidian

Plugins comunitarios como *Semantic Notes Vault MCP* conectan un servidor de búsquedas desde Obsidian a clientes MCP locales; requieren instalación, configuración y permisos. No exponer el servidor al exterior sin autenticación. Para Claude Code **no hace falta** MCP: basta acceso al directorio Markdown. En Claude web un servidor `localhost` no es accesible.

## 5. Biblioteca LN

El paquete aparte de 25 `.md` de texto se puede descomprimir directamente en `08-REFERENCIAS-VOLUMENES/`, conservando una nota por volumen, con separación por página PDF; no se carga en cada prompt automáticamente.
