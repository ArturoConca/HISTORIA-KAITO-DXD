---
titulo: "Mapa causal y revelaciones"
estado: "VISTA DERIVADA DE PROPUESTA — PENDIENTE DE APROBACIÓN DEL AUTOR"
fuente_principal: "10-PLANIFICACION/Fase-1-Cronologia-general-PROPUESTA.md"
tags: [planificacion, causalidad, revelaciones, mermaid, propuesta]
---

# Mapa causal y revelaciones

> **Estado y autoridad:** esta es una vista derivada de [[Fase-1-Cronologia-general-PROPUESTA]], una PROPUESTA pendiente de aprobación. Las celdas AUTOR y CANON conservan el alcance de sus fuentes; la organización y las anotaciones no aprueban el conjunto. Prevalece [[../00-INICIO/Politica-de-continuidad]]. No sustituye las decisiones maestras, [[../04-TRAMA/Cronologia-inicial]] ni [[../04-TRAMA/Actos-y-revelaciones]].

[[Indice-planificacion|Índice de planificación]] · [[Mapa-Cronologico-General|Mapa general]] · [[Cronologia-Detallada|Cronología detallada]]

## Cómo leer las conexiones

- `-->` = relación causal, funcional o temática **documentada y rotulada**, con el alcance descrito bajo el panel. No determina fechas ni un mecanismo técnico no escrito.
- `---` = relación contextual o de orden expresamente indicada; **no causal**.
- `-.->` = hipótesis, mecanismo/puente PENDIENTE o contraste alternativo rotulado; no equivale a confirmación. Los nodos auxiliares amarillos no completan huecos.

Cada panel enlaza los E, las fichas y las decisiones contrastadas. Las letras D son decisiones reales; X solo identifica preguntas o desgloses visuales. Las anotaciones de conocimiento se refieren a hechos concretos, no a personajes omniscientes.

## Leyenda visual y de relaciones

| Clase Mermaid | Color suave | Significado textual |
|---|---|---|
| `p` | Azul `#E7F0FA` | P-Kaito. |
| `o` | Lavanda `#EEE8F7` | O-Kaito. |
| `canon` | Verde `#E8F2E9` | Referencia canónica DxD; conservar el nivel de verificación de la tabla. |
| `au` | Melocotón `#FAEBDD` | Decisión del autor, acontecimiento compartido o divergencia AU explícita. No significa que cualquier detalle esté aprobado. |
| `pendiente` | Amarillo `#FFF4CF` | Hecho/mecanismo no fijado o propuesta sin aprobar; el rótulo distingue cada caso. |
| `detalle` | Borde discontinuo | Hay detalles PROPUESTA, PENDIENTES o una contradicción; el relleno sigue identificando el hilo principal. |

El color identifica el tema, **no prueba el estado**. En acontecimientos mixtos se elige un color principal; las líneas A–D y el estado completo constan en la cronología detallada. Los IDs E no cambian si se mueve una escena. Los nodos auxiliares del mapa causal llevan prefijo X y no son acontecimientos añadidos.

## Índice de relaciones

- [[Mapa-Causal-y-Revelaciones#MC01 — Proyecto y responsables pendientes|MC01 — Proyecto y responsables pendientes]].
- [[Mapa-Causal-y-Revelaciones#MC02 — Las dos conexiones de la Bóveda|MC02 — Las dos conexiones de la Bóveda]].
- [[Mapa-Causal-y-Revelaciones#MC03 — Cráter, expedientes y reputación|MC03 — Cráter, expedientes y reputación]].
- [[Mapa-Causal-y-Revelaciones#MC04 — Operaciones y sospechas de las facciones|MC04 — Operaciones y sospechas de las facciones]].
- [[Mapa-Causal-y-Revelaciones#MC05 — Investigación, duelo y descubrimiento|MC05 — Investigación, duelo y descubrimiento]].
- [[Mapa-Causal-y-Revelaciones#MC06 — Control de Euclid y liberación|MC06 — Control de Euclid y liberación]].
- [[Mapa-Causal-y-Revelaciones#MC07 — Motivaciones de Rizevim|MC07 — Motivaciones de Rizevim]].
- [[Mapa-Causal-y-Revelaciones#MC08 — Herida, transferencia y muerte|MC08 — Herida, transferencia y muerte]].
- [[Mapa-Causal-y-Revelaciones#MC09 — Ea y resolución de Trihexa|MC09 — Ea y resolución de Trihexa]].
- [[Mapa-Causal-y-Revelaciones#MC10 — Pérdida del acceso y playa|MC10 — Pérdida del acceso y playa]].

## MC01 — Proyecto y responsables pendientes

```mermaid
flowchart TB
    %% MC01 · representación derivada; consultar filas E y decisiones enlazadas
    E001["E001 · Proyecto existe; Rizevim no lo creó"]:::au
    class E001 detalle;
    E002["E002 · Origen de tesoros PENDIENTE"]:::pendiente
    E003["E003 · Precursor de Héroes: PROPUESTA"]:::pendiente
    E011["E011 · Traslados a otras células"]:::au
    E022["E022 · Células siguen; mando PENDIENTE"]:::au
    class E022 detalle;
    X01_FUND["X · Fundadores, objetivo y dinero PENDIENTES"]:::pendiente
    X01_TES["X · Procedencia de Ea, Enkidu y catálogo PENDIENTE"]:::pendiente

E001 -->|traslados del proyecto| E011
E011 -->|otras células persisten| E022
X01_FUND -.->|PENDIENTE L1| E001
X01_TES -.->|PENDIENTE L1| E002
E003 -.->|herencia hipotética| E022
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

La existencia del proyecto, los traslados y la continuidad de otras instalaciones están documentadas. No hay creador, financiador ni origen de tesoros identificados. Rizevim no creó ni financió el proyecto; D74 excluye su participación en el laboratorio original. La Facción de Héroes precursora sigue siendo una hipótesis antigua, sin existencia temprana canónica verificada. No se inventa responsable posterior al cráter.

**Acontecimientos:** [[Cronologia-Detallada#E001|E001]] · [[Cronologia-Detallada#E002|E002]] · [[Cronologia-Detallada#E003|E003]] · [[Cronologia-Detallada#E011|E011]] · [[Cronologia-Detallada#E022|E022]].

**Decisiones verificadas:** [[../01-DECISIONES/D74-Rizevim-recogi-a-O-Kaito-por-capricho]].

**Fichas:** [[../03-PODERES/Boveda-arquitectura]].

## MC02 — Las dos conexiones de la Bóveda

```mermaid
flowchart TB
    %% MC02 · representación derivada; consultar filas E y decisiones enlazadas
    E007["E007 · O: acceso completo; Ea íntegra"]:::o
    E008["E008 · P: interfaz incompleta"]:::p
    E014["E014 · Acceso general a P; O conserva el suyo"]:::au
    class E014 detalle;
    E026["E026 · Segundo acceso limita caudal de O"]:::au
    class E026 detalle;
    E081["E081 · Resonancia reduce interferencia"]:::au
    E089["E089 · Toda la autoridad a P, con O vivo"]:::au
    class E089 detalle;
    X02_DET["X · Registros de interferencia: PROPUESTA"]:::pendiente

E007 -->|conserva autoridad superior| E014
E008 -->|recibe acceso real| E014
E014 -->|dos accesos comparten caudal| E026
E014 -->|posibilita coordinación voluntaria| E081
E026 -.->|cómo se detecta: PENDIENTE| X02_DET
E014 ---|transferencia posterior distinta| E089
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

D43/D72 fijan una sola Bóveda y dos conexiones. O no puede apagar el acceso real de P. Comparten capacidad de despliegue; Ea conserva su potencia intrínseca Anti-World y solo su respaldo adicional potencial depende del caudal disponible. Resonancia reduce interferencia, sin curar, crear energía infinita ni igualar portadores. E014 transfiere acceso general; E089 transfiere toda la autoridad. El final técnico de E014 y el método de detección de Euclid siguen PENDIENTES.

**Acontecimientos:** [[Cronologia-Detallada#E007|E007]] · [[Cronologia-Detallada#E008|E008]] · [[Cronologia-Detallada#E014|E014]] · [[Cronologia-Detallada#E026|E026]] · [[Cronologia-Detallada#E081|E081]] · [[Cronologia-Detallada#E089|E089]].

**Decisiones verificadas:** [[../01-DECISIONES/D43-Caudal-operativo-compartido-no-bloqueo-del-protagonista]] · [[../01-DECISIONES/D72-Caudal-interferencia-resonancia-y-amplificaci-n-opcional-de-Ea]] · [[../01-DECISIONES/D64-D65-Conexi-n-sostenida-por-voluntades-y-liberaci-n-elegida]].

**Fichas:** [[../03-PODERES/Boveda-arquitectura]].

## MC03 — Cráter, expedientes y reputación

```mermaid
flowchart TB
    %% MC03 · representación derivada; consultar filas E y decisiones enlazadas
    E016["E016 · O destruye el laboratorio con Ea"]:::au
    E017["E017 · P escapa sin matar; adopta Kaito"]:::p
    class E017 detalle;
    E020["E020 · Azazel ignora que hubo dos portadores"]:::canon
    class E020 detalle;
    E021["E021 · Atribución errónea a P"]:::au
    class E021 detalle;
    E033["E033 · Reputación oscura; no enemigo absoluto"]:::p
    X03_INFO["X · Informante y prueba del fugitivo PENDIENTES"]:::pendiente
    X03_EXP["X · Expedientes de Azazel e Iglesia PENDIENTES"]:::pendiente

E016 -->|Azazel investiga| E020
E016 -->|destrucción atribuida al fugitivo| E021
E017 -->|único fugitivo conocido| E021
X03_INFO -.->|quién informa: PENDIENTE L2| E021
E020 -.->|contenido no aprobado| X03_EXP
E021 -->|D47| E033
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

La atribución es un hecho documentado; su circuito informativo no lo está. No se deduce que Azazel haya creado o distribuido la atribución por haber investigado. D47 fija la reputación de llegada, sin persecución universal. La ficha de sigilo conserva como PROPUESTA el detalle de reconocimiento y expedientes. C1 permanece: el dossier contradice la fuga sin matar; reubicar esas muertes en rescates requiere aprobación.

**Acontecimientos:** [[Cronologia-Detallada#E016|E016]] · [[Cronologia-Detallada#E017|E017]] · [[Cronologia-Detallada#E020|E020]] · [[Cronologia-Detallada#E021|E021]] · [[Cronologia-Detallada#E033|E033]].

**Decisiones verificadas:** [[../01-DECISIONES/D47-Operaciones-clandestinas-escalonadas-de-O-Kaito-opci-n-C]].

**Fichas:** [[../03-PODERES/Sigilo-y-deteccion]] · [[../02-PERSONAJES/P-Kaito]].

## MC04 — Operaciones y sospechas de las facciones

```mermaid
flowchart TB
    %% MC04 · representación derivada; consultar filas E y decisiones enlazadas
    E023["E023 · Euclid condiciona a O"]:::o
    E032["E032 · Ataques discretos sin Ea"]:::o
    class E032 detalle;
    E033["E033 · P llega con reputación oscura"]:::p
    E054["E054 · Más ataques; sospechas sobre P"]:::o
    E064["E064 · Acto III: evidencia de O vivo"]:::p
    class E064 detalle;
    X04_OBJ["X · Objetivo de misiones PENDIENTE"]:::pendiente
    X04_INC["X · Incriminar deliberadamente a P: PENDIENTE"]:::pendiente

E023 -->|O condicionado| E032
E032 -->|rumores y firmas parecidas| E033
E032 -->|crecen escala y frecuencia| E054
E054 -.->|puente de investigación a prueba PENDIENTE| E064
X04_OBJ -.->|PENDIENTE L3| E032
E054 -.->|intención no establecida| X04_INC
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

D47 confirma ataques contra centros de ángeles, caídos y demonios, firmas similares e investigación de Azazel. No confirma el propósito, la intención de incriminar ni las coartadas de P. El vínculo entre ataques e investigación está fijado; el paso exacto de investigación a prueba de que O vive sigue PENDIENTE (L4). La aparición canónica de Euclid ante el lector en LN 14 no prueba que P ya lo conozca.

**Acontecimientos:** [[Cronologia-Detallada#E023|E023]] · [[Cronologia-Detallada#E032|E032]] · [[Cronologia-Detallada#E033|E033]] · [[Cronologia-Detallada#E054|E054]] · [[Cronologia-Detallada#E064|E064]].

**Decisiones verificadas:** [[../01-DECISIONES/D47-Operaciones-clandestinas-escalonadas-de-O-Kaito-opci-n-C]] · [[../01-DECISIONES/D74-Rizevim-recogi-a-O-Kaito-por-capricho]].

**Fichas:** [[../02-PERSONAJES/O-Kaito]] · [[../03-PODERES/Sigilo-y-deteccion]].

## MC05 — Investigación, duelo y descubrimiento

```mermaid
flowchart TB
    %% MC05 · representación derivada; consultar filas E y decisiones enlazadas
    E015["E015 · Súplica mental: el lector la conocerá"]:::au
    E026["E026 · Rizevim quiere liberar caudal"]:::au
    class E026 detalle;
    E054["E054 · Ataques elevan sospechas"]:::o
    E064["E064 · Acto III: P descubre que O vive"]:::p
    class E064 detalle;
    E066["E066 · O prepara Enuma Elish contra P"]:::p
    class E066 detalle;
    E067["E067 · Enkidu ata cuerpo y espacio; O resiste"]:::au
    X05_PRUEBA["X · Primera prueba, lugar y testigos PENDIENTES"]:::pendiente

E054 -.->|de investigación a prueba: PENDIENTE| E064
E064 ---|antes del duelo| E066
E026 -->|orden de matar a P| E066
E066 -->|amenaza extraordinaria| E067
E015 -->|raíz protectora; sin algoritmo| E067
X05_PRUEBA -.->|mecanismo PENDIENTE L4| E064
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

El descubrimiento de E064 precede al duelo. En E067 las cadenas inmovilizan a O antes de liberar Enuma Elish; Euclid no puede retirarlo mientras están tensas. La resistencia de O apaga su intención de matar, las cadenas aflojan y solo entonces Euclid lo retira (D73). La divinidad adquirida de O refuerza la sujeción, sin hacerlo invulnerable. D66: el lector conoce la petición en un POV de la fuga; P nunca recibe ese pensamiento. D93 preserva el misterio de Enkidu, sin reglas automáticas. Lugar, promotor, testigos e inserción del POV PENDIENTES.

**Acontecimientos:** [[Cronologia-Detallada#E015|E015]] · [[Cronologia-Detallada#E026|E026]] · [[Cronologia-Detallada#E054|E054]] · [[Cronologia-Detallada#E064|E064]] · [[Cronologia-Detallada#E066|E066]] · [[Cronologia-Detallada#E067|E067]].

**Decisiones verificadas:** [[../01-DECISIONES/D43b-Enkidu-inmoviliza-a-O-Kaito-f-sicamente-ANTES-de-Enuma-Elish]] · [[../01-DECISIONES/D73-Enkidu-ata-tambi-n-el-espacio-Euclid-falla-antes-de-la-liberaci-n]] · [[../01-DECISIONES/D66-El-lector-conoce-la-petici-n-P-Kaito-solo-la-intuye]] · [[../01-DECISIONES/D93-Enkidu-apariciones-excepcionales-SIN-algoritmo-conocido]].

**Fichas:** [[../03-PODERES/Ea-y-Enkidu]] · [[../04-TRAMA/Actos-y-revelaciones]].

## MC06 — Control de Euclid y liberación

```mermaid
flowchart TB
    %% MC06 · representación derivada; consultar filas E y decisiones enlazadas
    E024["E024 · Euclid injerta canal de mando"]:::o
    class E024 detalle;
    E030["E030 · P desconecta interfaces incompletas"]:::au
    class E030 detalle;
    E067["E067 · Primera resistencia en el duelo"]:::au
    E074["E074 · Recuerdos y pequeñas desobediencias"]:::o
    class E074 detalle;
    E078["E078 · Confianza ganada y límites de Kuroka"]:::au
    E079["E079 · O rechaza el mando con ayuda"]:::au
    class E079 detalle;
    E080["E080 · 6 a 8 capítulos libres; cuerpo óptimo"]:::o
    class E080 detalle;
    X06_TEC["X · Análisis, contención y técnica PENDIENTES"]:::pendiente

E024 -->|canal que debe romperse| E079
E030 -->|experiencia D94 de P| E079
E067 -->|primera fisura, no cura| E074
E074 -->|resistencia propia de O| E079
E078 -->|colaboración de Kuroka| E079
E079 -->|libertad con secuelas psicológicas| E080
X06_TEC -.->|procedimiento PENDIENTE| E079
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

D96 fija la cooperación de P, Ajuka, Azazel, Kuroka y Asia y el rechazo activo de O desde dentro. P no puede imponer órdenes ni superar por fuerza la autoridad de O; el canal es un injerto de Euclid, no esclavitud natural de la Bóveda. D94 no permite retirar la conexión profundamente integrada de P ni otorgarle sanación universal. El debilitamiento automático del canal por ausencia de Euclid sigue siendo PROPUESTA. Ventana LN 19 y técnicas concretas sin aprobar. CIERRE 95 conserva separados duelo, captura de Euclid por Issei, fuga de prisión y recaptura por los hermanos.

**Acontecimientos:** [[Cronologia-Detallada#E024|E024]] · [[Cronologia-Detallada#E030|E030]] · [[Cronologia-Detallada#E067|E067]] · [[Cronologia-Detallada#E074|E074]] · [[Cronologia-Detallada#E078|E078]] · [[Cronologia-Detallada#E079|E079]] · [[Cronologia-Detallada#E080|E080]].

**Decisiones verificadas:** [[../01-DECISIONES/D96-Canal-de-mando-de-Euclid-en-la-interfaz-de-la-B-veda]] · [[../01-DECISIONES/D76-Libertad-de-O-Kaito-resistencia-propia-y-ayuda-externa]] · [[../01-DECISIONES/D94-P-elimina-conexiones-incompletas-con-B-veda-tratamientos]] · [[../01-DECISIONES/CIERRE-95-El-duelo-de-los-Kaitos-y-la-derrota-de-Euclid-por-Issei-son-escenas-independientes]].

**Fichas:** [[../02-PERSONAJES/O-Kaito]] · [[../02-PERSONAJES/Kuroka]].

## MC07 — Motivaciones de Rizevim

```mermaid
flowchart TB
    %% MC07 · representación derivada; consultar filas E y decisiones enlazadas
    E019["E019 · Recoge a O por curiosidad y crueldad"]:::o
    class E019 detalle;
    E023["E023 · Investiga y condiciona con Euclid"]:::o
    E025["E025 · Enkidu no obedece a O"]:::o
    E026["E026 · Quiere matar a P para liberar caudal"]:::au
    class E026 detalle;
    E027["E027 · Great Red y luego invasión de mundos"]:::au
    E066["E066 · Orden de matar en el duelo"]:::p
    class E066 detalle;
    E070["E070 · Encuentra a P, conversa y lo deja vivo"]:::au
    class E070 detalle;
    E073["E073 · Manipula mediante datos y dependencias"]:::au
    class E073 detalle;
    X07_HIP["X · Temor a Enkidu como cambio de plan: PROPUESTA"]:::pendiente

E019 -->|capricho inicial| E023
E023 ---|transición posterior sin fecha| E027
E027 -->|activo estratégico D75| E026
E025 ---|Enkidu codiciado e inaccesible| E027
E026 -->|quiere caudal exclusivo| E066
E070 -->|tentación continuada| E073
E026 -.->|C3 sin resolver| E070
X07_HIP -.->|PROPUESTA, sin aprobación| E070
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

D74 separa capricho inicial de estrategia posterior, sin fechar la conversación de Euclid. D75 fija fase 1: Trihexa contra Great Red con artillería de O; fase 2: arsenal para invasión a otros mundos. La unión E027→E026 expresa la utilidad estratégica del caudal, no fecha la detección de P. C3 sigue abierta: querer a P muerto y luego conversar/manipularlo requiere explicación. La hipótesis de que el duelo muestra un riesgo de Enkidu no se adopta. No se aprueba que Ea sustituya a Trihexa o por sí sola rompa sus sellos.

**Acontecimientos:** [[Cronologia-Detallada#E019|E019]] · [[Cronologia-Detallada#E023|E023]] · [[Cronologia-Detallada#E025|E025]] · [[Cronologia-Detallada#E026|E026]] · [[Cronologia-Detallada#E027|E027]] · [[Cronologia-Detallada#E066|E066]] · [[Cronologia-Detallada#E070|E070]] · [[Cronologia-Detallada#E073|E073]].

**Decisiones verificadas:** [[../01-DECISIONES/D74-Rizevim-recogi-a-O-Kaito-por-capricho]] · [[../01-DECISIONES/D75-Objetivo-estrat-gico-de-Rizevim-Great-Red-invasi-n]] · [[../01-DECISIONES/D43-Caudal-operativo-compartido-no-bloqueo-del-protagonista]].

**Fichas:** [[../02-PERSONAJES/O-Kaito]] · [[../03-PODERES/Boveda-arquitectura]].

## MC08 — Herida, transferencia y muerte

```mermaid
flowchart TB
    %% MC08 · representación derivada; consultar filas E y decisiones enlazadas
    E082["E082 · Documentos incompletos; no comprenden"]:::au
    E084["E084 · Rizevim hiere a O de pie en Agreas"]:::au
    class E084 detalle;
    E085["E085 · P permanece junto a su hermano"]:::p
    E086["E086 · Sanadores alivian; no revierten lesión"]:::au
    class E086 detalle;
    E087["E087 · Issei y Vali matan; Fafnir colabora"]:::au
    E088["E088 · Se liberan sellos de Trihexa"]:::au
    E089["E089 · Aviso; autoridad total; muerte de pie"]:::au
    class E089 detalle;
    X08_SEN["X · Señal observable, sin presciencia: PENDIENTE"]:::pendiente

E084 -->|P elige quedarse| E085
E084 -->|lesión dual; socorro tardío| E086
E084 -->|la herida causa la muerte| E089
E087 -->|activa contingencia| E088
E082 -->|documentos incompletos y recuerdos| E089
E088 -->|solo ahora comprende y avisa| E089
E086 -->|prolonga lucidez para despedida| E089
X08_SEN -.->|señal concreta PENDIENTE| E089
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

D97/D98 fijan el golpe central del pecho: Canceller anula defensas activas al contacto, la fuerza de Rizevim hiere; divinidad y resistencia biológica permanecen. La lesión física y espiritual irreversible mata a O. Los sanadores prolongan su lucidez; transferir no es causa de muerte. D79: solo al activarse la contingencia O une señal, recuerdos y documentos; informa a P mientras vive. Issei y Vali no conocían la contingencia. D100: no quedan cuerpo, cenizas, ropa, objetos ni reliquia; sí perdura temporalmente su voluntad espiritual (D64). El diagrama causal no une E085 con E087: P no causa la victoria del otro frente al quedarse.

**Acontecimientos:** [[Cronologia-Detallada#E082|E082]] · [[Cronologia-Detallada#E084|E084]] · [[Cronologia-Detallada#E085|E085]] · [[Cronologia-Detallada#E086|E086]] · [[Cronologia-Detallada#E087|E087]] · [[Cronologia-Detallada#E088|E088]] · [[Cronologia-Detallada#E089|E089]].

**Decisiones verificadas:** [[../01-DECISIONES/D79-Conocimiento-tard-o-de-la-contingencia-memoria-documentos]] · [[../01-DECISIONES/D97-Agreas-ser-el-lugar-de-la-herida-mortal-de-O-Kaito]] · [[../01-DECISIONES/D98-Fundamento-de-la-desintegraci-n-dorada-de-O-Kaito]] · [[../01-DECISIONES/D100-No-queda-absolutamente-ning-n-resto-material-de-O-Kaito]] · [[../01-DECISIONES/D50-D53-Euclid-contingencia-de-Trihexa-y-desenlace-de-ambos-enemigos]].

**Fichas:** [[../02-PERSONAJES/O-Kaito]].

## MC09 — Ea y resolución de Trihexa

```mermaid
flowchart TB
    %% MC09 · representación derivada; consultar filas E y decisiones enlazadas
    E088["E088 · Trihexa liberado"]:::au
    E089["E089 · O y niños sostienen el vínculo"]:::au
    class E089 detalle;
    E090["E090 · Referencia: sello canónico de líderes"]:::canon
    class E090 detalle;
    E091["E091 · Ea, ofensiva coral y brecha de Great Red"]:::au
    class E091 detalle;
    E092["E092 · Futuro LN 22 a 25 y Shin divergente"]:::au
    class E092 detalle;
    X09_LOG["X · Cuerpos, núcleos, fragmentos y retaguardia PENDIENTES"]:::pendiente

E088 -->|amenaza para el desenlace AU| E091
E089 -->|autoridad y sostén espiritual temporal| E091
E091 -->|sin líderes sellados| E092
E090 -.->|contraste: cierre canónico sustituido| E091
X09_LOG -.->|logística PENDIENTE| E091
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

D64 permite a P usar Ea sostenido por las voluntades de O y de los niños fallecidos, sin consumo de almas y sin convertirlo en portador perfecto. Los niños vivos rescatados en E030 están desconectados y no son esos espíritus. D45–D46/D80: Great Red abre y cierra por sí mismo la segunda brecha a una región AU aislada; la ofensiva coral desplaza todo Trihexa al otro lado. Cierre definitivo sin ruta de retorno; ningún líder queda sellado. Ajuka/Rossweisse pueden coordinar contención, no habilitan la capacidad de Great Red. E090 es contraste canónico, no un sello que se realiza antes del AU; sus cinco días no fijan automáticamente la duración AU.

**Acontecimientos:** [[Cronologia-Detallada#E088|E088]] · [[Cronologia-Detallada#E089|E089]] · [[Cronologia-Detallada#E090|E090]] · [[Cronologia-Detallada#E091|E091]] · [[Cronologia-Detallada#E092|E092]].

**Decisiones verificadas:** [[../01-DECISIONES/D45-D46-Trihexa-y-el-universo-cerrado-de-Great-Red]] · [[../01-DECISIONES/D80-Great-Red-abre-cierra-por-s-mismo-la-segunda-brecha]] · [[../01-DECISIONES/D64-D65-Conexi-n-sostenida-por-voluntades-y-liberaci-n-elegida]].

**Fichas:** [[../03-PODERES/Ea-y-Enkidu]] · [[../04-TRAMA/Actos-y-revelaciones]].

## MC10 — Pérdida del acceso y playa

```mermaid
flowchart TB
    %% MC10 · representación derivada; consultar filas E y decisiones enlazadas
    E009["E009 · Los niños soñaban conocer el mar"]:::au
    E015["E015 · Petición mental de O a Enkidu"]:::au
    E091["E091 · Vínculo extraordinario temporal"]:::au
    class E091 detalle;
    E093["E093 · P elige no retenerlo; pierde acceso"]:::p
    E094["E094 · Recuperación larga; método PROPUESTA"]:::au
    class E094 detalle;
    E096["E096 · P y Kuroka ven claramente la despedida"]:::au
    class E096 detalle;
    X10_RES["X · Manifestación excepcional tras perder acceso"]:::pendiente

E091 -->|tras la batalla| E093
E093 -->|daño acumulado persiste| E094
E093 ---|antes de la manifestación final| E096
E009 -->|sueño compartido del mar| E096
E015 -->|P solo intuye; lector conoce| E096
X10_RES -.->|explicación residual PENDIENTE| E096
    classDef p fill:#E7F0FA,stroke:#7895B2,color:#243746;
    classDef o fill:#EEE8F7,stroke:#9783B5,color:#352B47;
    classDef canon fill:#E8F2E9,stroke:#82A58A,color:#29402E;
    classDef au fill:#FAEBDD,stroke:#B99779,color:#493729;
    classDef pendiente fill:#FFF4CF,stroke:#B7A35A,color:#4B4021;
    classDef detalle stroke-dasharray:5 3;
```

D65: extinguir el vínculo detiene la fuente del deterioro y deja daño acumulado. La recuperación no es instantánea. D66/D93/D99: la playa es despedida excepcional; P ya no puede invocar, Enkidu lo abraza, niños fallecidos juegan y O sonríe. Kuroka ve todo con claridad por esa manifestación, sin adquirir un don. P solo intuye la súplica, jamás recibe confirmación literal. No hay resurrección, rescate garantizado, recuperación de la Bóveda ni nueva reliquia. La explicación del residuo y llegada posterior de otros siguen abiertas. El sueño y la súplica son raíces temáticas/protectoras documentadas; no son una técnica para invocar el epílogo.

**Acontecimientos:** [[Cronologia-Detallada#E009|E009]] · [[Cronologia-Detallada#E015|E015]] · [[Cronologia-Detallada#E091|E091]] · [[Cronologia-Detallada#E093|E093]] · [[Cronologia-Detallada#E094|E094]] · [[Cronologia-Detallada#E096|E096]].

**Decisiones verificadas:** [[../01-DECISIONES/D64-D65-Conexi-n-sostenida-por-voluntades-y-liberaci-n-elegida]] · [[../01-DECISIONES/D66-El-lector-conoce-la-petici-n-P-Kaito-solo-la-intuye]] · [[../01-DECISIONES/D93-Enkidu-apariciones-excepcionales-SIN-algoritmo-conocido]] · [[../01-DECISIONES/D99-Kuroka-y-P-Kaito-ven-juntos-la-despedida-en-la-playa]].

**Fichas:** [[../02-PERSONAJES/Kuroka]] · [[../03-PODERES/Ea-y-Enkidu]].

## Control del conocimiento y de las revelaciones

| Momento / E | Conocimiento documentado | Reserva que debe conservarse |
|---|---|---|
| E015: súplica | O la formula; el lector la conocerá en POV de la fuga (D66). | P nunca oye el pensamiento. Inserción del POV sin fijar; no equivale a mostrar a O vivo al inicio. |
| E017–E021: cráter | P cree muerto a O; Azazel ignora los dos portadores; agentes/Rizevim recogen a O. | Informante, expedientes y distribución entre facciones PENDIENTES (L2). |
| E026: segundo acceso | Euclid y Rizevim saben que existe y limita caudal. | Cómo lo detectan PENDIENTE; no atribuirles el diseño original del proyecto. |
| E032/E054: ataques | Facciones ven firmas similares y sospechan de P. | Sospecha no es prueba de autoría; propósito de misiones PENDIENTE (L3). |
| E045–E046: Kuoh y Riser (autor, 27/10/2026) | Rias y Sona buscan a «Kaito» sin hallar nada verificable; Koneko percibe un olor felino tenue sin identificarlo; P conoce el Rating Game solo por relato posterior. | Rias/Sona no descubren laboratorio, expedientes ni los dos Kaito; Koneko ignora la promesa a Kuroka; ante Rias no se explica la Bóveda («mi problema no se arregla con un collar»). Fuente: [[../01-DECISIONES/Confirmaciones-27-10-2026-LN1-LN2]]. |
| E046: grabación reservada (autor, 29/10/2026) | Testigos en directo (las dos casas, Grayfia, Sirzechs) ven la anomalía de Asia. Sirzechs, Ajuka y Serafall ven el registro íntegro. La copia pública omite solo ese segmento; Sona y Azazel ven la versión editada. | Nadie identifica la Bóveda, a P-Kaito, a O-Kaito ni el laboratorio. La reserva no borra memorias ni rumores; filtraciones y reconocimiento de la firma por Rizevim/Euclid quedan [ABIERTO — RIESGO]. La primera alusión significativa de Azazel sigue en LN 4. Fuente: [[../01-DECISIONES/Confirmaciones-29-10-2026-LN2-Omakes-Video-Reservado]] §2. |
| E046–E047: trama paralela (autor, 30/10/2026) | P y Kuroka conocen la incursión. P conoce la lista de diez niños y la culpa de Hirano; Kuroka presencia su ejecución. Morita coordina la red bajo supervisión. | Kuroka **no** conoce experimentos, vínculo anómalo ni pronóstico; la niña no lo revela. La identidad de Kuroka queda oculta a Rias, Koneko y adultos humanos. Lo que saben Morita y otros de la muerte de Hirano queda [ABIERTO]. Fuente: [[../01-DECISIONES/Confirmaciones-30-10-2026-LN2-Trama-Paralela]]. |
| E064: Acto III | P obtiene primera evidencia de O vivo. | Prueba, difusión entre facciones y momento preciso de exposición al lector PENDIENTES (L4). |
| E066–E067: duelo | P ve a O; Euclid encuentra bloqueo espacial; O resiste. | P no comprende por ello la súplica, el canal entero ni todos los planes de Rizevim. |
| E079: liberación | O y aliados rompen el control cooperando. | No cura todos los reflejos ni concede conocimiento de la contingencia. |
| E082: documentos | P y aliados tienen datos incompletos; O recuerda fragmentos. | Nadie comprende y oculta deliberadamente una hoja explícita de contingencia (D79). |
| E087–E089: activación | Issei y Vali matan sin saber la contingencia; solo después O comprende y avisa a P. | Señal externa y conexión concreta con archivos/recuerdos PENDIENTES. |
| E093–E096: despedida | P deja ir el vínculo; él y Kuroka ven claramente la manifestación final. | P solo intuye la súplica. No hay nueva Bóveda, técnica de invocación ni don nuevo de Kuroka. |

## Actualización de los mapas

Usar el índice de impacto del mapa general para buscar D y E relacionados. Un vínculo sólido conserva solo lo aprobado; los detalles delegados o pendientes siguen en discontinuo/texto PENDIENTE hasta una decisión registrada. Revisar también la columna de conocimiento y las reservas al lector. C1–C3 y L1–L7 siguen en la cronología detallada y en la propuesta original; este archivo no los resuelve.
