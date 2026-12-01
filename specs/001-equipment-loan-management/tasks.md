---
description: "Task list for Gestió de Préstecs d'Equipament d'Aula"
---

# Tasks: Gestió de Préstecs d'Equipament d'Aula

**Input**: Design documents from `/specs/001-equipment-loan-management/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Proves manuals (quickstart.md); no automated test framework (prohibit per Constitució V).

**Organization**: 4 fases incrementals per capa tècnica. Les tasques de negoci/UI es
maquen amb [US1]–[US4] per traçabilitat amb l'especificació.

> Nota de disseny: per a `contracts/data-layer.md`, `js/storage.js` és **només**
> persistència; les regles de negoci i la validació viuen a `js/app.js`. Per això la
> Fase 2 cobreix la persistència i la Fase 3 cobreix les regles de negoci.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: executable en paral·lel (fitxers diferents, sense dependències)
- **[Story]**: user story (US1–US4)
- Rutes exactes incloses a cada tasca

## Phase 1: Estructura HTML i estils base (index.html i css/styles.css)

**Purpose**: Esquelet semàntic i estils base, sense lògica.

- [ ] T001 Create `index.html` base structure: `<!DOCTYPE html>`, `<head>` with UTF-8 + viewport meta and `<link>` to `css/styles.css`, semantic `header`/`main`/`footer` landmarks in `index.html`
- [ ] T002 [P] Create base styles (CSS variables, reset, typography, Grid/Flexbox layout, responsive breakpoints) in `css/styles.css`
- [ ] T003 [P] Add accessible base styles (`:focus-visible`, color contrast, form control styling) in `css/styles.css`
- [ ] T004 Add inventory section markup (alta form + filters + table/cards container) in `index.html`
- [ ] T005 Add active-loans section and loan-history section markup in `index.html`
- [ ] T006 Include `js/storage.js` then `js/app.js` with `defer` at the end of `<body>` in `index.html`

---

## Phase 2: Capa de persistència localStorage i regles de negoci (js/storage.js)

**Purpose**: Persistència a `localStorage` com a única font de veritat (Constitució II).

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T007 [P] Implement `carregarEquips()` and `guardarEquips()` using key `gestorPrestecs.equips` in `js/storage.js`
- [ ] T008 [P] Implement `carregarPrestecs()` and `guardarPrestecs()` using key `gestorPrestecs.prestecs` in `js/storage.js`
- [ ] T009 Implement `guardarEstat(equips, prestecs)` returning `boolean` with quota/failure handling (FR-017) in `js/storage.js`

**Checkpoint**: Persistència a punt — les user stories poden començar.

---

## Phase 3: Connexió amb el DOM, formularis i renderitzat (js/app.js)

**Purpose**: Regles de negoci, validació i render (Constitució III i IV).

### User Story 1 - Gestió de l'inventari (P1) 🎯 MVP

- [ ] T010 [US1] Implement `normalitzarCodi()`, `codiExisteix()` and `validarCodi()` enforcing `data-model.md` `Equip.codi` (uppercase, unique case-insensitive) and `Equip.nom` (required) in `js/app.js`
- [ ] T011 [US1] Implement `afegirEquip({codi, nom, categoria})` returning a `Resultat`, creating an `Equip` with new `id` and `estat = "Disponible"` per `data-model.md` `Equip.estat` and `Equip.categoria` (enum) in `js/app.js`
- [ ] T012 [US1] Implement `eliminarEquip(equipId)` enforcing no associated `Prestec` per `data-model.md` `Prestec.equipId` relation in `js/app.js`
- [ ] T013 [US1] Wire the inventory alta form, delete buttons and inventory render (cards/table) in `js/app.js` and `index.html`

### User Story 2 - Registre de préstecs (P2)

- [ ] T014 [US2] Implement `registrarPrestec({equipId, alumne, grup, dataSortida})` validating the equip is `Disponible` and the fields per `data-model.md` `Prestec.equipId`, `Prestec.codiEquip`, `Prestec.alumne`, `Prestec.grup`, `Prestec.dataSortida` in `js/app.js`
- [ ] T015 [US2] Set `Equip.estat = "Prestat"` and add an active `Prestec` (`estat = "Actiu"`) per `data-model.md` `Prestec.estat`; wire the loan form in `js/app.js` and `index.html`

### User Story 3 - Devolució d'equips (P3)

- [ ] T016 [US3] Implement `retornarPrestec({prestecId, dataDevolucio})` validating `data-model.md` `Prestec.dataDevolucio` ≥ `Prestec.dataSortida` and `Prestec.estat` in `js/app.js`
- [ ] T017 [US3] Free the equip to `estat = "Disponible"` per `data-model.md` `Equip.estat` and render active loans with return buttons in `js/app.js` and `index.html`

### User Story 4 - Consulta i filtratge (P4)

- [ ] T018 [US4] Implement query helpers `obtenirEquips`, `obtenirEquipsDisponibles`, `obtenirEquipsPrestats`, `obtenirPrestecsActius`, `obtenirHistorial`, `filtrarEquips` in `js/app.js`
- [ ] T019 [US4] Render inventory with status + current borrower, active-loans list and history table in `js/app.js` and `index.html`

**Checkpoint**: US1–US4 funcionals i testables de manera independent.

---

## Phase 4: Validacions d'interfície, filtres i dades inicials de prova

**Purpose**: Refinament de UX, filtres, accessibilitat i dades de mostra.

- [ ] T020 [P] Add inline per-field error messages and an `aria-live` global region in `js/app.js` and `index.html`
- [ ] T021 [P] Implement the status + category + free-text filter controls in `index.html` and wire them in `js/app.js`
- [ ] T022 [P] Add a sample seed-data loader (equip + préstec examples per `data-model.md` shapes) for manual testing in `js/app.js`
- [ ] T023 [P] Verify responsive layout and keyboard navigation in `css/styles.css` and `index.html`
- [ ] T024 Run the `quickstart.md` manual validation scenarios in the browser

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: sense dependències — comença immediatament.
- **Phase 2 (Foundational)**: depèn de Phase 1 — BLOQUEJA totes les user stories.
- **Phase 3 (User Stories)**: depèn de Phase 2; US1→US2→US3→US4 en ordre de prioritat.
- **Phase 4 (Polish)**: depèn de les user stories completades.

### User Story Dependencies

- **US1 (P1)**: després de Phase 2 — sense dependències d'altres stories (MVP).
- **US2 (P2)**: després de Phase 2 — integra amb US1 però és test independent.
- **US3 (P3)**: després de Phase 2 — integra amb US1/US2 però és test independent.
- **US4 (P4)**: després de Phase 2 — consumeix dades de US1–US3.

### Within Each Story

- Models/helpers abans de serveis; serveis abans de render; core abans d'integració.

### Parallel Opportunities

- T002/T003 (css) i T004/T005 (html) poden anar en paral·lel dins de Phase 1.
- T007 i T008 són [P] dins de Phase 2.
- Dins de cada user story, les tasques de fitxers diferents marcades [P] van en paral·lel.
- Totes les tasques [P] de Phase 4 són independents entre si.

---

## Parallel Example: Phase 2

```bash
Task: "Implement carregarEquips/guardarEquips in js/storage.js"
Task: "Implement carregarPrestecs/guardarPrestecs in js/storage.js"
```

## Parallel Example: Phase 4

```bash
Task: "Add inline error messages + aria-live in js/app.js and index.html"
Task: "Implement filter controls in index.html and js/app.js"
Task: "Add sample seed-data loader in js/app.js"
```

---

## Implementation Strategy

### MVP First (User Story 1)

1. Complete Phase 1 (Setup)
2. Complete Phase 2 (Foundational — CRITICAL)
3. Complete Phase 3 US1 (T010–T013)
4. **STOP and VALIDATE**: alta d'equip + eliminació segons quickstart.md secció A/E
5. Demo if ready

### Incremental Delivery

1. Setup + Foundational → base a punt
2. + US1 → MVP (catàleg d'equips)
3. + US2 → préstecs
4. + US3 → devolucions
5. + US4 → consulta/filtres
6. + Phase 4 → poliment i dades de prova

### Parallel Team Strategy

1. Setup + Foundational en equip
2. Després: Developer A → US1, Developer B → US2, Developer C → US3/US4
3. Integració independent per story

---

## Notes

- [P] = fitxers diferents, sense dependències.
- [US#] = traçabilitat amb spec.md.
- Cada user story és completable i test independentment.
- Commit després de cada tasca o grup lògic.
- Atura als checkpoints per validar la story de manera independent.