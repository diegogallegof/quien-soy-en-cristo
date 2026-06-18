# ¿Quién soy en Cristo Jesús? — Un grafo de identidad bíblica

*Este es el README en español. For the English version, see [README.md](README.md).*

## ¿Qué es esto?

Este repositorio es una **bóveda de Obsidian** — un sistema de gestión del conocimiento ("segundo cerebro") construido alrededor de **100 declaraciones de quién es el creyente cristiano "en Cristo,"** cada una anclada a un pasaje específico del Nuevo Testamento. La lista fue transcrita de una hoja impresa con fecha del **23 de mayo de 2026**.

Cada identidad, cada versículo y cada libro es su propia nota atómica, y todas están cruzadas con enlaces. Al abrir la **vista de grafo** de Obsidian, la lista plana se convierte en un mapa visual que revela patrones: qué libros concentran más identidades (Romanos y 1 Corintios son los grandes núcleos), qué versículos declaran varias identidades a la vez (Ro 8:17, 1Co 3:9, 1P 2:9, Ga 2:20...), y mucho más.

## Estructura del repositorio / bóveda

```
.
├── 00 - Indice/        1 nota   — Índice maestro (MOC) con las 100 identidades
├── 10 - Identidades/   100 notas — una por identidad, numeradas 001–100
├── 20 - Versiculos/    97 notas  — una por pasaje bíblico único
└── 30 - Libros/        20 notas  — una por libro del Nuevo Testamento citado
```

## El modelo de datos (grafo de enlaces)

```
Identidad ──cita──▶ Versículo(s) ──pertenece a──▶ Libro
    │                                                 │
    └────────────── enlace de vuelta ────────────────┘
                            │
                            ▼
                  Índice (MOC maestro)
```

- Cada nota de **Identidad** enlaza a uno o más **Versículos**. Las sub-referencias con letra (ej. Ro 1:7a / Ro 1:7b) comparten una sola nota de versículo (`Ro 1.7`), pues remiten al mismo pasaje.
- Cada nota de **Versículo** enlaza de regreso a cada Identidad que declara, y también a su **Libro**.
- Cada nota de **Libro** lista cada versículo y cada identidad que le pertenece.
- El **Índice** es el único Mapa de Contenido (MOC) que reúne las 100 identidades con sus versículos, agrupadas por libro.

## Plantillas de notas

### 1. Nota de identidad — `10 - Identidades/NNN - Nombre.md`

```markdown
---
tags:
  - identidad
  - libro/2-corintios
numero: 1
---

# 1. Nueva Criatura

**Declaración:** En Cristo Jesús, yo soy **nueva criatura**.

## Referencias bíblicas

- [[2Co 5.17|2 Corintios 5:17]] — [[2 Corintios]]

## Notas personales

> _Escribe aquí tu reflexión sobre esta identidad._

---
Índice: [[¿Quién soy en Cristo Jesús?]]
```

### 2. Nota de versículo — `20 - Versiculos/Lb C.V.md`

```markdown
---
tags:
  - versiculo
  - libro/romanos
---

# Romanos 8:17

**Libro:** [[Romanos]]

🔗 [Ver las 5 versiones en paralelo](https://www.biblegateway.com/passage/?search=Romanos+8%3A17&version=RVR1960;RVC;PDT;NVI;NBV)

## Texto

### Reina-Valera 1960 (RVR1960)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### Reina Valera Contemporánea (RVC)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### La Palabra de Dios para Todos (PDT)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### Nueva Versión Internacional (NVI)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

### Nueva Biblia Viva (NBV)
> _Pega aquí el texto._ — [Abrir en BibleGateway](...)

## Identidades que declara este pasaje

- [[017 - Heredero de Dios|17. Heredero de Dios]]
- [[018 - Co-heredero con Cristo|18. Co-heredero con Cristo]]
```

### 3. Nota de libro — `30 - Libros/Nombre.md`

```markdown
---
tags:
  - libro
---

# Romanos

Identidades en Cristo encontradas en **Romanos**: **25**

## Versículos
- [[Ro 1.17]]
- ... (una entrada por versículo único en este libro)

## Identidades
- [[007 - Amado de Dios|7. Amado de Dios]]
- ... (una entrada por identidad que cita este libro)

---
Índice: [[¿Quién soy en Cristo Jesús?]]
```

### 4. Índice / MOC — `00 - Indice/¿Quién soy en Cristo Jesús?.md`

Dos vistas del mismo conjunto de 100 identidades:

- **Por libro** — los 20 libros, ordenados por cuántas identidades contienen, cada uno enlazando a su nota de libro.
- **Las 100 identidades** — la lista completa numerada (1–100), cada una enlazando a su nota de identidad y a su(s) versículo(s).

## Etiquetas (tags)

Además de los enlaces wiki, cada nota lleva una o más etiquetas para el panel de tags y la búsqueda de Obsidian:

| Tag | Se aplica a |
|---|---|
| `#identidad` | las 100 notas de identidad |
| `#versiculo` | las 97 notas de versículo |
| `#libro` | las 20 notas de libro |
| `#libro/<slug>` | cada nota, con scope del libro al que pertenece |

Los slugs de libro son en minúsculas, sin acentos y con guiones: `libro/romanos`, `libro/1-corintios`, `libro/galatas`, `libro/1-tesalonicenses`, `libro/2-corintios`, etc.

## Estadísticas

**100 identidades · 97 versículos únicos · 20 libros del Nuevo Testamento.**

Identidades por libro (algunas identidades citan versículos en más de un libro — ej. la #66 "Salvo por gracia" abarca Efesios, Gálatas y 2 Tesalonicenses — por lo que los totales suman ligeramente más de 100):

| Libro | Identidades |
|---|---|
| Romanos | 25 |
| 1 Corintios | 17 |
| 1 Pedro | 12 |
| 2 Corintios | 10 |
| Efesios | 10 |
| Gálatas | 9 |
| Colosenses | 4 |
| 1 Tesalonicenses | 3 |
| Filipenses | 3 |
| Hebreos | 3 |
| Mateo | 2 |
| Marcos | 1 |
| Lucas | 1 |
| Hechos | 1 |
| 2 Tesalonicenses | 1 |
| Juan | 1 |
| 2 Pedro | 1 |
| 1 Juan | 1 |
| Judas | 1 |
| Apocalipsis | 1 |

## Cómo abrirla en Obsidian

1. Clona (o copia) este repositorio a tu máquina.
2. En Obsidian: **Open folder as vault** → selecciona la carpeta `quien-soy-en-cristo`.
3. Abre la **vista de grafo** (`Ctrl/Cmd + G`). Sugerencia: activa colores por carpeta usando estos filtros de grupos:
   - `path:"10 - Identidades"`
   - `path:"20 - Versiculos"`
   - `path:"30 - Libros"`

## Estado del contenido — qué está completo y qué es marcador de posición

Esta bóveda se entrega como un **andamiaje completo**: toda la estructura y los enlaces están en su lugar, pero dos categorías de contenido se dejan intencionalmente como marcadores de posición para que el lector los complete de forma personal:

- **Texto bíblico** (`20 - Versiculos/*.md`) — cada nota de versículo tiene 5 secciones vacías, una por traducción (RVR1960, RVC, PDT, NVI, NBV), cada una con un enlace directo a BibleGateway y un marcador `_Pega aquí el texto._`. El texto bíblico **no está incluido** porque estas traducciones son material con derechos de autor — pégalo tú desde el enlace de BibleGateway (los editores permiten la cita personal de versículos individuales).
- **Reflexión personal** (`10 - Identidades/*.md`) — cada nota de identidad termina con un marcador `_Escribe aquí tu reflexión sobre esta identidad._`, diseñado para que registres tu propio pensamiento sobre esa declaración de identidad.

## Notas de transcripción / posibles erratas

Las referencias se transcribieron **tal como aparecen impresas** en la hoja original. Algunas pueden no corresponder a la cita más habitual para esa identidad — conviene verificarlas si vas a estudiar estos pasajes en detalle:

- **#97 "Casa de Cristo. He 3:14"** — el versículo que se cita habitualmente para esta identidad es **He 3:6** (He 3:14 corresponde a la identidad #98, "Participante de Cristo").
- **#87 "Nación santa. 1P 2:9a"** — la secuencia de letras para las identidades #85–88 sugiere que debería ser **1P 2:9c/d** (la hoja repite la letra "a" tanto para #85 como para #87).
- **#66 "Salvo por gracia"** incluye **2 Ts 2:3** entre sus referencias, pasaje que no habla de salvación por gracia; posiblemente la referencia correcta sea **2 Ti 1:9**.

Las letras a/b/c en un mismo versículo (ej. Ro 1:7a y Ro 1:7b) comparten una única nota de versículo, pues remiten al mismo pasaje.

## Notas técnicas

### Normalización Unicode de nombres de archivo en macOS (NFC vs. NFD)

Si clonas este repositorio en macOS (APFS) y `git status` muestra archivos con tildes/ñ (como `Más`, `Gálatas`, `Nación`, `Día`) como **sin trackear** (untracked), aunque ya están confirmados en el repositorio y su contenido es idéntico, ejecuta:

```bash
git config core.precomposeunicode true
```

**Por qué ocurre:** APFS devuelve los nombres de archivo desde `readdir()` en forma NFD (acentos descompuestos — `a` + acento combinante como dos puntos de código), mientras que el índice de este repositorio los almacena en NFC (precompuestos — `á` como un solo punto de código). Sin `core.precomposeunicode`, git compara bytes crudos y ve dos rutas distintas para el mismo archivo. Esta configuración le dice a git que normalice los nombres a NFC antes de comparar, haciendo que `git status` quede limpio.

## Cómo publicar en GitHub

Desde una terminal dentro de esta carpeta:

```bash
git init                      # ya hecho en este repositorio
git add .
git commit -m "..."
# Con GitHub CLI (primero: gh auth login):
gh repo create quien-soy-en-cristo --public --source=. --push
# O manualmente: crea el repositorio vacío en github.com y luego:
# git remote add origin https://github.com/TU_USUARIO/quien-soy-en-cristo.git
# git branch -M main && git push -u origin main
```

Si usas **Claude Code** en tu laptop, puedes pedirle directamente: *"descomprime este zip en ~/Documents, ábrelo como bóveda de Obsidian y publícalo como repositorio en mi GitHub"* — él ejecuta los pasos anteriores (tú realizas la autenticación de GitHub).

## Licencia / derechos de autor

No se declara una licencia formal para la estructura y las notas de esta bóveda. El texto bíblico enlazado a través de BibleGateway sigue siendo propiedad intelectual de sus respectivos editores (RVR1960, RVC, PDT, NVI, NBV) — solo se permite y se incluye la cita personal de versículos individuales, no la reproducción masiva.
