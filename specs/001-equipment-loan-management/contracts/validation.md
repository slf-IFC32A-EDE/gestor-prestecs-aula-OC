# Contract: Validació i Regles de Negoci (`js/app.js`)

**Feature**: 001-equipment-loan-management | **Date**: 2026-12-01

`app.js` exposa la lògica de negoci i la validació. Cada funció de mutació retorna un
**resultat estructurat** uniforme:

```text
{ ok: true,  dades: <object> }                 // èxit
{ ok: false, error: { camp: <string|null>, missatge: <string> } }  // error
```

`camp` identifica el camp concret quan l'error és d'un camp; és `null` per a errors
globals (p. ex. equip ja prestat, quota plena).

> Objecte global: `window.GestorApp`. Les funcions de negoci no toquen el DOM
> directament; el render es fa a part (vegeu `render()` i `enllaçarEvents()`).

## Funcions de negoci

### `afegirEquip(dades: { codi, nom, categoria }): Resultat`
- **Valida**: `codi`, `nom` i `categoria` presents; `categoria` dins de l'enum; `codi`
  normalitzat (majúscules, sense espais extrems) i **únic** (case-insensitive).
- **Efecte (si `ok`)**: crea un `Equip` amb `id` nou i `estat = "Disponible"`, l'afegeix a
  la col·lecció i desa via `GestorStorage.guardarEstat`.
- **Errors**:
  - `camp: "codi"` → buit o duplicat.
  - `camp: "nom"` → buit.
  - `camp: "categoria"` → valor fora de l'enum.
  - `camp: null` → fallada de desament (quota).

### `registrarPrestec(dades: { equipId, alumne, grup, dataSortida }): Resultat`
- **Valida**: `equipId` existent; equip en estat `"Disponible"`; `alumne` i `grup` no buits;
  `dataSortida` vàlida (per defecte, ara; editable).
- **Efecte (si `ok`)**: crea un `Prestec` amb `estat = "Actiu"` i `dataDevolucio = null`,
  posa `Equip.estat = "Prestat"`, desa.
- **Errors**:
  - `camp: "equipId"` → equip inexistent.
  - `camp: null` → equip ja prestat.
  - `camp: "alumne"` / `camp: "grup"` → buit.
  - `camp: "dataSortida"` → data invàlida.
  - `camp: null` → fallada de desament.

### `retornarPrestec(dades: { prestecId, dataDevolucio }): Resultat`
- **Valida**: `prestecId` existent i amb `estat = "Actiu"`; `dataDevolucio` vàlida i
  **≥ `dataSortida`** (per defecte, ara; editable).
- **Efecte (si `ok`)**: posa `Prestec.estat = "Retornat"`, `dataDevolucio` assignada,
  `Equip.estat = "Disponible"`, desa.
- **Errors**:
  - `camp: "prestecId"` → préstec inexistent.
  - `camp: null` → préstec ja retornat.
  - `camp: "dataDevolucio"` → buida, invàlida o anterior a la sortida.
  - `camp: null` → fallada de desament.

### `eliminarEquip(equipId: string): Resultat`
- **Valida**: `equipId` existent; l'equip **no** té cap `Prestec` associat (ni actiu ni
  retornat).
- **Efecte (si `ok`)**: retira l'equip de la col·lecció i desa.
- **Errors**:
  - `camp: "equipId"` → equip inexistent.
  - `camp: null` → equip amb historial de préstecs (cal retornar/tancar abans).
  - `camp: null` → fallada de desament.

## Funcions de consulta

### `obtenirEquips(): Equip[]`
Retorna tots els equips (còpia de la col·lecció).

### `obtenirEquipsDisponibles(): Equip[]`
Retorna els equips amb `estat === "Disponible"`.

### `obtenirEquipsPrestats(): Equip[]`
Retorna els equips amb `estat === "Prestat"`, amb l'alumne/grup del préstec actiu.

### `obtenirPrestecsActius(): Prestec[]`
Retorna els préstecs amb `estat === "Actiu"`.

### `obtenirHistorial(): Prestec[]`
Retorna els préstecs retornats (`estat === "Retornat"`), ordenats per `dataDevolucio` desc.

### `filtrarEquips(criteri: { estat?, categoria?, text? }): Equip[]`
Aplica filtres combinables: per `estat`, per `categoria` i cerca de text (codi o nom,
insensible a majúscules).

## Funcions auxiliars de validació

- `normalitzarCodi(codi: string): string` → retorna el codi en majúscules i sense espais.
- `codiExisteix(codi: string): boolean` → comprovació case-insensitive.
- `validarDataISO(valor: string): boolean` → `true` si és una data ISO 8601 vàlida.

## Render i events (a `app.js`)

- `render(): void` → dibuixa inventari, préstecs actius i historial a partir de l'estat.
- `enllaçarEvents(): void` → connecta els formularis i botons amb les funcions de negoci.
- Missatges d'error: inline per camp + regió `aria-live` global; cap `alert()`.