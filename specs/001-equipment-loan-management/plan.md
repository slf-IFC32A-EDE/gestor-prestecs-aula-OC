# Implementation Plan: Gestió de Préstecs d'Equipament d'Aula

**Branch**: `001-equipment-loan-management` | **Date**: 2026-12-01 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-equipment-loan-management/spec.md`

## Summary

Aplicació web estàtica de **una sola pàgina** (SPA sense framework) per gestionar
l'inventari d'equipament de l'aula i els seus préstecs. Tot el codi és HTML5 semàntic,
CSS3 modern i JavaScript Vanilla (ES6+), **sense backend ni dependències de tercers**.
La persistència és 100 % al navegador via `localStorage`, tractada com l'única font de
veritat. L'arquitectura es divideix en tres fitxers amb responsabilitats estrictes:
`index.html` (estructura), `css/styles.css` (estils) i dos mòduls JS — `js/storage.js`
(capa de persistència) i `js/app.js` (validació, regles de negoci i UI). El plantejament
compleix els principis I–V de la constitució.

## Technical Context

**Language/Version**: HTML5, CSS3, JavaScript ES6+ (nadiu, sense transpilació)

**Primary Dependencies**: Cap (prohibit qualsevol llibreria/framework/CDN — Constitució I i V)

**Storage**: `localStorage` del navegador (dues claus JSON: equips i préstecs)

**Testing**: Proves manuals al navegador obrint `index.html` directament (sense servidor)

**Target Platform**: Navegadors moderns (dues últimes versions estables de Chrome,
Firefox, Edge, Safari), escriptori i mòbil

**Project Type**: Web application estàtica de client (frontend-only, sense backend)

**Performance Goals**: Interfície responent a l'instant (<100 ms per acció local);
càrrega inicial < 1 s en connexions normals

**Constraints**: Sense build, sense xarxa obligatòria, sense dependències; compliment
estricte de la separació HTML/CSS/JS; validació abans de desar; accessibilitat i
responsivitat

**Scale/Scope**: Inventari de l'aula (de desenes a ~centenars d'equips); 1 responsable;
historial de préstecs creixent però modest

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principi | Com es compleix al pla | Estat |
|----------|------------------------|-------|
| I. Stack Tecnològic Estricte | Només HTML5, CSS3 i JS ES6+; cap preprocessador ni framework | PASS |
| II. Persistència al Navegador | Tota la persistència via `localStorage`; cap backend/API | PASS |
| III. Qualitat i Claredat | Separació estricta HTML/CSS/JS; `storage.js` (dades) vs `app.js` (lògica/UI) | PASS |
| IV. Experiència d'Usuari i Validació | Formularis accessibles i responsius; validació prèvia a cada desament | PASS |
| V. Restricció d'Abast | Zero llibreries de tercers, zero CDN | PASS |

**Resultat**: Cap violació. No cal `Complexity Tracking`.

## Project Structure

### Documentation (this feature)

```text
specs/001-equipment-loan-management/
├── plan.md              # Aquest fitxer (/speckit.plan)
├── research.md          # Output de la Fase 0 (/speckit.plan)
├── data-model.md        # Output de la Fase 1 (/speckit.plan)
├── quickstart.md        # Output de la Fase 1 (/speckit.plan)
├── contracts/           # Output de la Fase 1 (/speckit.plan)
│   ├── data-layer.md
│   └── validation.md
├── checklists/
│   └── requirements.md
└── tasks.md             # Output de /speckit.tasks (NO creat per /speckit.plan)
```

### Source Code (repository root)

```text
.
├── index.html           # Estructura semàntica: capçalera, seccions, formularis, taules
├── css/
│   └── styles.css       # Estils: variables, Grid/Flexbox, responsivitat, accessibilitat
└── js/
    ├── storage.js       # Capa de persistència (lectura/escriptura de localStorage)
    └── app.js           # Validació, regles de negoci, render i enllaç d'events (UI)
```

**Structure Decision**: Single project estàtic (frontend-only). Fitxer `index.html` a
l'arrel com a punt d'entrada; `css/` i `js/` com a carpetes temàtiques. `storage.js`
aïlla tota la interacció amb `localStorage`; `app.js` conté la validació, les regles de
negoci i el render de la UI. No hi ha `src/`, ni `tests/` automatitzats, ni backend.

## Complexity Tracking

> Buit: no hi ha violacions de la constitució que calgui justificar.