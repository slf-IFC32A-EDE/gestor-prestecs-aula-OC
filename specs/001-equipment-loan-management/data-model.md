# Phase 1 Data Model: Gestió de Préstecs d'Equipament d'Aula

**Feature**: 001-equipment-loan-management | **Date**: 2026-12-01

Model de dades persistit a `localStorage`. Dues col·leccions independents, cadascuna
serialitzada com a JSON.

## Claus de `localStorage`

| Clau | Tipus | Contingut |
|------|-------|-----------|
| `gestorPrestecs.equips` | `string` (JSON) | `Equip[]` — array d'equips |
| `gestorPrestecs.prestecs` | `string` (JSON) | `Prestec[]` — array de préstecs |

Si una clau no existeix, es tracta com a col·lecció buida `[]`.

## Entitat: Equip

```json
{
  "id": "3f2a1c9e-7b4d-4e2a-9f10-abcdef123456",
  "codi": "PORT-01",
  "nom": "Portàtil 1",
  "categoria": "Portàtil",
  "estat": "Disponible"
}
```

| Camp | Tipus | Obligatori | Regles |
|------|-------|-----------|--------|
| `id` | string (UUID) | Sí | Generat amb `crypto.randomUUID()`; únic i immutable |
| `codi` | string | Sí | Normalitzat a majúscules, sense espais extrems; únic (case-insensitive) |
| `nom` | string | Sí | No buit |
| `categoria` | string (enum) | Sí | Un de: `Portàtil`, `Cable HDMI`, `Placa Arduino`, `Adaptador`, `Altre` |
| `estat` | string (enum) | Sí | `Disponible` o `Prestat` |

## Entitat: Prestec

```json
{
  "id": "9c8b7a6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "equipId": "3f2a1c9e-7b4d-4e2a-9f10-abcdef123456",
  "codiEquip": "PORT-01",
  "alumne": "Anna",
  "grup": "1rDAM",
  "dataSortida": "2026-12-01T09:30:00.000Z",
  "dataDevolucio": null,
  "estat": "Actiu"
}
```

| Camp | Tipus | Obligatori | Regles |
|------|-------|-----------|--------|
| `id` | string (UUID) | Sí | Generat amb `crypto.randomUUID()`; únic i immutable |
| `equipId` | string (UUID) | Sí | Referència a `Equip.id` |
| `codiEquip` | string | Sí | Còpia del `codi` de l'equip (per llegibilitat de l'historial) |
| `alumne` | string | Sí | No buit |
| `grup` | string | Sí | No buit (text lliure) |
| `dataSortida` | string (ISO 8601) | Sí | `Date.toISOString()`; per defecte el moment actual, editable |
| `dataDevolucio` | string (ISO 8601) \| null | No | `null` si el préstec segueix actiu |
| `estat` | string (enum) | Sí | `Actiu` o `Retornat` |

## Relacions

- Un `Equip` pot tenir **0..n** `Prestec` (historial), però **com a màxim 1 actiu**.
- Un `Prestec` pertany a **exactament 1** `Equip` (via `equipId`).
- La coherència `Equip.estat` ↔ `Prestec.estat` es manté:
  - `Equip.estat = "Prestat"` ⇔ existeix un `Prestec` actiu per a aquest equip.
  - `Equip.estat = "Disponible"` ⇔ no hi ha cap `Prestec` actiu.

## Transicions d'estat

### Equip

```text
Disponible --(registrarPrestec)--> Prestat
Prestat    --(retornarPrestec)---> Disponible
```

### Prestec

```text
Actiu --(retornarPrestec)--> Retornat   (estable; no es reobre)
```

## Regles de validació (resum)

- `codi` únic dins de `Equip[]` (comparació insensible a majúscules).
- No es pot crear un `Prestec` actiu si l'equip ja té un préstec actiu.
- `dataDevolucio` (si present) MUST ser ≥ `dataSortida`.
- No es pot eliminar un `Equip` si té **qualsevol** `Prestec` associat (actiu o retornat).
- Cap dada invàlida arriba a `localStorage` (Constitució IV, FR-015).