# LexQuest — RPG Jurídico (Estilo Habitica)

Sistema de gamificación web para aprender **Derecho Civil**, **Responsabilidad Civil**, **Derecho de la Construcción** y **Arbitraje**, combinando la lógica RPG de **Habitica** (HP, XP, MP, Oro, Clases Jurídicas, Hábitos, Diarias y *Boss Quests*) con repetición espaciada (**SRS SM-2**).

## Jugar en línea
Una vez activado GitHub Pages, puedes abrirlo directamente en:
`https://bautistabarnett.github.io/lexquest/`

## Estructura del Proyecto
- `index.html` / `app/index.html` — Aplicación web autocontenida (funciona 100% en navegador con `localStorage` y exportación/importación JSON).
- `schemas/retos.schema.json` — Esquema JSON formal de validación.
- `data/curriculum.json` — 21 nodos curriculares en 3 niveles (Fundamentos, Operación y Reclamos, Dominio Experto).
- `data/challenges_pilares.json` — 32 desafíos (`micro_reto` y `caza_error`) con citas doctrinales y normativas.
- `data/quests.json` — 2 Expedientes ramificados y 4 *Boss Quests* integradores.
- `data/writing_workshops.json` — 4 ejercicios de Taller de Redacción Jurídica con rúbrica automática.
- `data/player_default.json` — Perfil inicial RPG.
