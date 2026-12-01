# Contract: Capa de Dades (`js/storage.js`)

**Feature**: 001-equipment-loan-management | **Date**: 2026-12-01

`storage.js` exposa **només** funcions de persistència. No conté regles de negoci ni
validació (això viu a `app.js`). Totes les funcions són pures pel que fa a la UI: no
toquen el DOM.

> Nota: `window.GestorStorage` és l'objecte global que agrupa aquestes funcions. Les
> funcions es carreguen abans que `app.js` a `index.html`.

## Constants

| Nom | Valor |
|-----|-------|
| `CLAU_EQUIPS` | `"gestorPrestecs.equips"` |
| `CLAU_PRESTECS` | `"gestorPrestecs.prestecs"` |

## Funcions

### `carregarEquips(): Equip[]`
- **Descripció**: Llegeix i deserialitza `CLAU_EQUIPS`.
- **Retorna**: Array d'equips. `[]` si la clau no existeix o el JSON és nul.
- **Errors**: Si el JSON és corrupte, retorna `[]` i registra un avís a consola.

### `guardarEquips(equips: Equip[]): boolean`
- **Descripció**: Serialitza i desa `equips` a `CLAU_EQUIPS`.
- **Retorna**: `true` si s'ha desat; `false` si `setItem` llança (quota/mode privat).
- **Efecte**: Cap canvi parcial (es desa tot l'array d'una vegada).

### `carregarPrestecs(): Prestec[]`
- **Descripció**: Llegeix i deserialitza `CLAU_PRESTECS`.
- **Retorna**: Array de préstecs. `[]` si la clau no existeix o el JSON és nul.
- **Errors**: JSON corrupte → `[]` + avís a consola.

### `guardarPrestecs(prestecs: Prestec[]): boolean`
- **Descripció**: Serialitza i desa `prestecs` a `CLAU_PRESTECS`.
- **Retorna**: `true` / `false` (mateixa semàntica que `guardarEquips`).

### `guardarEstat(equips: Equip[], prestecs: Prestec[]): boolean`
- **Descripció**: Desa ambdues col·leccions de manera atòmica des del punt de vista de la
  UI (primer equips, després préstecs).
- **Retorna**: `true` només si **ambdues** es desen correctament; `false` en cas contrari.
- **Nota**: Si la segona falla, la UI mostrarà l'error i l'operació es considerarà no vàlida
  (FR-017); l'author de la fallada es pot recuperar tornant a desar.

## Tipus de retorn i errors

- Les funcions de lectura no llançen: de tornen `[]` en condicions anòmales.
- Les funcions d'escriptura no llançen: retornen `boolean`.
- `storage.js` **no** mostra missatges a l'usuari; només `app.js` ho fa.

## Exemple d'ús (des de `app.js`)

```js
const equips = GestorStorage.carregarEquips();
const prestecs = GestorStorage.carregarPrestecs();
// ...mutar arrays...
const ok = GestorStorage.guardarEstat(equips, prestecs);
if (!ok) { /* mostrar avís de no-desament */ }
```