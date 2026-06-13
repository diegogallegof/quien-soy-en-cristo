# ¿Quién soy en Cristo Jesús? — Segundo cerebro en Obsidian

Bóveda de Obsidian con las **100 identidades del creyente en Cristo**, transcritas de la hoja impresa (23 de mayo de 2026). Cada identidad, versículo y libro bíblico es una nota enlazada, de modo que la **vista de grafo** revela patrones: qué libros concentran más identidades (Romanos y 1 Corintios son los grandes núcleos), qué versículos declaran varias identidades a la vez (Ro 8:17, 1Co 3:9, 1P 2:9, Ga 2:20…), etc.

## Estructura

```
00 - Indice/        → Nota índice (MOC) con las 100 identidades
10 - Identidades/   → 100 notas, una por identidad (001–100)
20 - Versiculos/    → 97 notas, una por pasaje bíblico único
30 - Libros/        → 20 notas, una por libro del Nuevo Testamento citado
```

Enlaces: **Identidad → Versículo(s) → Libro**, y todo apunta de regreso al índice.

## Cómo abrirla en Obsidian

1. Copia (o clona) esta carpeta a tu máquina.
2. En Obsidian: **Open folder as vault** → selecciona la carpeta `quien-soy-en-cristo`.
3. Abre la vista de grafo (`Ctrl/Cmd + G`). Sugerencia: en los filtros del grafo, activa colores por carpeta o usa grupos:
   - `path:"10 - Identidades"` → un color
   - `path:"20 - Versiculos"` → otro
   - `path:"30 - Libros"` → otro

## Cómo subirla a tu GitHub

Desde una terminal dentro de la carpeta:

```bash
git init
git add .
git commit -m "Bóveda: ¿Quién soy en Cristo Jesús? (100 identidades)"
# Con GitHub CLI (gh auth login primero):
gh repo create quien-soy-en-cristo --public --source=. --push
# O manualmente: crea el repo vacío en github.com y luego:
# git remote add origin https://github.com/TU_USUARIO/quien-soy-en-cristo.git
# git branch -M main && git push -u origin main
```

Si usas **Claude Code** en tu laptop, basta con pedirle: *"descomprime este zip en ~/Documents, ábrelo como bóveda de Obsidian y publícalo como repositorio en mi GitHub"* — él ejecuta los pasos de arriba (tú haces la autenticación de GitHub).

## Notas de transcripción

- Las referencias se transcribieron **tal como aparecen impresas**. Posibles erratas del original que quizá quieras corregir:
  - **#97 "Casa de Cristo. He 3:14"** — tradicionalmente es **He 3:6** (He 3:14 corresponde a #98).
  - **#87 "Nación santa. 1P 2:9a"** — el orden del versículo sugiere **1P 2:9c/d** (la hoja repite "a").
  - **#66** incluye "2Ts 2:3", que no habla de salvación por gracia; podría ser **2Ti 1:9**.
- Las letras a/b/c (p. ej. Ro 1:7a y 1:7b) comparten una sola nota de versículo (Ro 1.7).
- Cada nota de versículo tiene 5 secciones de texto (RVR1960, RVC, PDT, NVI, NBV) con enlace directo a BibleGateway para cada versión y un enlace de comparación en paralelo. El texto bíblico de estas versiones tiene derechos de autor, por lo que no se incluye: pégalo tú desde el enlace (la cita personal de versículos individuales está permitida por los editores).

## Estadísticas

- 100 identidades · 97 versículos únicos · 20 libros del Nuevo Testamento
- Libros con más identidades: Romanos (26), 1 Corintios (17), 2 Corintios (12), Efesios (11), 1 Pedro (11), Gálatas (10)
