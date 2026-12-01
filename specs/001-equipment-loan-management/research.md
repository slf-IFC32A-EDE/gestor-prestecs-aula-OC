# Phase 0 Research: Gestió de Préstecs d'Equipament d'Aula

**Feature**: 001-equipment-loan-management | **Date**: 2026-12-01

L'especificació no conté cap `[NEEDS CLARIFICATION]` pendent (tots resolts a la sessió de
clarificació). Aquesta recerca fixa les decisions tècniques derivades de la constitució i
de l'especificació.

## D1. Persistència: format i claus de `localStorage`

- **Decision**: Dues claus JSON independents: `gestorPrestecs.equips` i
  `gestorPrestecs.prestecs`, cadascuna amb un array serialitzat amb `JSON.stringify`.
- **Rationale**: Separa les dues col·leccions, simplifica lectura/escriptura i evita
  reescriure dades no modificades. `localStorage` és l'única font de veritat (Constitució II).
- **Alternatives considered**: Una sola clau amb un objecte `{equips, prestecs}` (rebutjat:
  obliga a reescriure tot en cada canvi); `IndexedDB` (rebutjat: complexitat innecessària
  per a l'escala; la constitució emfatitza simplicitat).

## D2. Identificadors interns vs. codi d'equip

- **Decision**: Cada equip i cada préstec tenen un `id` intern únic (generat amb
  `crypto.randomUUID()`); el `codi` de l'equip (ex. "PORT-01") és l'identificador humà
  únic i normalitzat a majúscules.
- **Rationale**: El `codi` pot canviar de format o haver de ser llegible; un `id` intern
  estable evita trencar relacions equip↔préstec. `crypto.randomUUID()` és API estàndard
  estable (Constitució: només APIs estables).
- **Alternatives considered**: Usar el `codi` com a clau primària (rebutjat: acopla la
  relació a un valor editable i sensible a majúscules).

## D3. Normalització del codi (case-insensitive)

- **Decision**: En afegir un equip, el `codi` es converteix a majúscules i es retallen
  espais abans de validar la unicitat; es desa ja normalitzat.
- **Rationale**: Resolt a la clarificació Q1; garanteix que "PORT-01" i "port-01" no
  puguin coexistir.
- **Alternatives considered**: Comparació sensible a majúscules (rebutjat per la decisió del
  client).

## D4. Validació i maneig d'errors

- **Decision**: Les funcions de negoci retornen un resultat estructurat
  `{ ok: true, dades }` o `{ ok: false, error: { camp, missatge } }`. No es fan `alert()`;
  els errors es mostren en missatges inline associats al camp i en una regió `aria-live`.
- **Rationale**: Facilita proves i complimint el Principi IV (validació clara i accessible).
- **Alternatives considered**: Llançar excepcions (rebutjat: més complexitat per a un
  projecte didàctic); `alert()` natiu (rebutjat: inaccessible i poc controlat).

## D5. Dates i hores

- **Decision**: Les dates es desen com a cadenes ISO 8601 (`toISOString()`), i es mostren
  en format local llegible. Sortida i devolució s'emplenaran amb el moment actual per
  defecte, editables (clarificació Q3).
- **Rationale**: ISO 8601 és ordenable i inequívoca; el format local millora la llegibilitat.
- **Alternatives considered**: `Date` objectes (rebutjat: no serialitzen bé a JSON);
  timestamps numèrics (rebutjat: menys llegibles en depurar).

## D6. Estratègia de proves

- **Decision**: Proves manuals guiades per `quickstart.md`, obrint `index.html` sense
  servidor, cobrint cada escenari d'acceptació i regla de negoci.
- **Rationale**: La constitució mana proves al navegador sense servidor; no hi ha runner
  automatitzat perquè això introduiria dependències (prohibit).
- **Alternatives considered**: Framework de proves (rebutjat: viola Constitució V).

## D7. Gestió de la quota/escriptura fallida

- **Decision**: `guardarEstat()` retorna `false` si `localStorage.setItem` llança
  (quota plena o mode privat); `app.js` mostra un avís i no dona l'operació per vàlida.
- **Rationale**: Compleix FR-017 i l'edge case de `localStorage` no disponible.
- **Alternatives considered**: Ignorar l'error (rebutjat: pèrdua de dades silenciosa).

Tots els interrogants tècnics han quedat resolts; no queden `NEEDS CLARIFICATION`.