# Feature Specification: Gestió de Préstecs d'Equipament d'Aula

**Feature Branch**: `001-equipment-loan-management`

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "Crea l'especificació funcional per a una aplicació de Gestió de Préstecs d'Equipament d'Aula (portàtils, cables HDMI, plaques Arduino, adaptadors)."

## Clarifications

### Session 2026-12-01

- Q: When checking that an equipment code is unique, should "PORT-01" and "port-01" count as the same code or as two different codes? → A: Case-insensitive; codes are normalized to uppercase, so "PORT-01" and "port-01" are the same code.
- Q: When an equipment has past (already returned) loans but no active loan, what should happen if the user tries to delete it? → A: Block deletion whenever the equipment has any loan history (active or returned).
- Q: Should the loan's checkout date/time and return date/time be filled in automatically with the current moment, or typed manually? → A: Auto-filled with the current date/time by default, but editable.
- Q: Which filters should the inventory/consultation view offer? → A: Status filter (Disponible/Prestat) + category filter + free-text search by code or name.
- Q: Should the equipment "category" be a required field chosen from a fixed list, or free text? → A: Required, chosen from a fixed list (Portàtil, Cable HDMI, Placa Arduino, Adaptador, Altre).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Gestió de l'inventari (Priority: P1)

Com a responsable de l'aula, vull donar d'alta equips a l'inventari amb un codi
identificador únic, un nom/descripció i una categoria, per tal de tenir un catàleg
fiable dels recursos disponibles. Cada equip queda en estat "Disponible" acabat de
crear.

**Why this priority**: Sense un inventari no es pot prestar ni consultar res; és la base
de tota l'aplicació i constitueix un MVP vàlid per si mateix (un catàleg d'equips).

**Independent Test**: Es pot provar completament donant d'alta un equip i comprovant que
apareix a l'inventari en estat "Disponible", sense necessitat de cap altra funcionalitat.

**Acceptance Scenarios**:

1. **Given** un inventari buit, **When** l'usuari registra un equip amb codi "PORT-01",
   nom "Portàtil 1" i categoria "Portàtil", **Then** l'equip es desa i apareix com a
   "Disponible".
2. **Given** un equip ja registrat amb el codi "PORT-01", **When** l'usuari intenta
   registrar un altre equip amb el mateix codi, **Then** el sistema rebutja l'operació i
   mostra un missatge d'error clar indicant que el codi ja existeix.
3. **Given** el formulari d'alta, **When** l'usuari deixa el codi o el nom buits,
   **Then** el sistema impedeix desar i mostra un error de validació específic per camp.

---

### User Story 2 - Registre de préstecs (Priority: P2)

Com a responsable de l'aula, vull prestar un equip disponible a un alumne indicant el seu
nom, grup/curs i la data i hora de sortida, per tal de saber qui té cada recurs. En fer el
préstec, l'equip passa automàticament a "Prestat".

**Why this priority**: És la finalitat principal de l'eina (l'objectiu del negoci), però
depèn de tenir inventari (US1). Aporta valor immediat un cop hi ha equips.

**Independent Test**: Es pot provar amb un equip "Disponible" registrant un préstec i
verificant que l'equip canvia a "Prestat" i que el préstec queda associat a l'alumne.

**Acceptance Scenarios**:

1. **Given** un equip en estat "Disponible", **When** l'usuari registra un préstec a
   l'alumne "Anna" del grup "1rDAM" amb data i hora de sortida, **Then** el préstec es
   desa com a actiu i l'equip passa a "Prestat".
2. **Given** un equip ja en estat "Prestat", **When** l'usuari intenta registrar un nou
   préstec sobre aquest equip, **Then** el sistema rebutja l'operació i indica que l'equip
   ja està prestat.
3. **Given** el formulari de préstec, **When** falten el nom de l'alumne, el grup o la
   data i hora de sortida, **Then** el sistema impedeix desar i mostra l'error corresponent.

---

### User Story 3 - Devolució d'equips (Priority: P3)

Com a responsable de l'aula, vull marcar un préstec actiu com a retornat registrant la
data i hora de devolució, per tal que l'equip torni a quedar "Disponible" i pugui tornar
a prestar-se.

**Why this priority**: Completa el cicle de vida d'un equip (sortida i tornada) i allibera
recursos; sense devolució l'inventari es desactualitza ràpidament.

**Independent Test**: Es pot provar prestant un equip i després marcant-ne la devolució,
verificant que el préstec passa a "Retornat" i l'equip torna a "Disponible".

**Acceptance Scenarios**:

1. **Given** un préstec actiu, **When** l'usuari registra la devolució amb data i hora,
   **Then** el préstec es marca com a "Retornat" amb la data de devolució i l'equip torna
   a "Disponible".
2. **Given** un préstec ja retornat, **When** l'usuari intenta registrar-ne una altra
   devolució, **Then** el sistema rebutja l'operació i indica que el préstec ja està tancat.
3. **Given** un préstec actiu, **When** la data i hora de devolució són anteriors a la
   data i hora de sortida, **Then** el sistema rebutja l'operació i mostra un error de
   validació.

---

### User Story 4 - Consulta i filtratge (Priority: P4)

Com a responsable de l'aula, vull veure d'un cop d'ull quins equips estan disponibles i
quins estan prestats (i qui els té), i consultar l'historial de préstecs retornats, per
tal de prendre decisions ràpides sobre els recursos.

**Why this priority**: Afegeix visibilitat i valor de consulta, però només és útil un cop
hi ha dades generades per US1–US3.

**Independent Test**: Es pot provar amb uns quants equips i préstecs de mostra i verificant
que els estats, els responsables assignats i l'historial es mostren correctament.

**Acceptance Scenarios**:

1. **Given** equips en diversos estats, **When** l'usuari consulta la vista d'inventari,
   **Then** veu cada equip amb el seu estat ("Disponible" o "Prestat") i, si està prestat,
   l'alumne i el grup que el tenen.
2. **Given** un equip prestat, **When** l'usuari consulta l'historial de préstecs,
   **Then** veu el préstec actiu amb la data i hora de sortida.
3. **Given** préstecs ja retornats, **When** l'usuari consulta l'historial,
   **Then** veu aquests préstecs amb la data i hora de sortida i de devolució.
4. **Given** equips de diferents estats i categories, **When** l'usuari aplica un filtre
   per estat, per categoria o una cerca de text (codi o nom), **Then** només es mostren
   els equips que compleixen el criteri.

---

### Edge Cases

- Com es gestiona un codi d'equip buit, amb espais o incorrecte (p. ex. "port-1" vs
  "PORT-01")? El sistema MUST validar el format, normalitzar el codi a majúscules i
  rebutjar duplicats segons la regla de codi únic insensible a majúscules/minúscules.
- Què passa si es vol eliminar un equip que té qualsevol préstec (actiu o ja retornat)?
  El sistema MUST impedir l'eliminació; si el préstec és actiu, suggerirà retornar-lo
  primer.
- Què passa si s'intenta eliminar un equip sense cap préstec? El sistema ha de permetre
  l'eliminació (confirmada) i retirar-lo de l'inventari.
- Què passa si es registra una devolució d'un préstec que ja està retornat? Es rebutja.
- Què passa si l'inventari està buit i es vol registrar un préstec? El sistema només
  permet prestar equips existents en estat "Disponible".
- Què passa si el navegador no permet desar dades (localStorage ple o bloquejat)? El
  sistema MUST avisar l'usuari que no es pot desar i no donar l'operació per correcta.
- Què passa si es recarrega la pàgina? Les dades desades han de persistir.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permetre donar d'alta un equip amb un codi identificador
  únic, un nom/descripció i una categoria obligatòria triada d'una llista tancada
  (Portàtil, Cable HDMI, Placa Arduino, Adaptador, Altre).
- **FR-002**: El sistema MUST rebutjar l'alta d'un equip amb un codi identificador ja
  existent i mostrar un missatge d'error clar. La comparació de codis és
  insensible a majúscules/minúscules: els codis es normalitzen a majúscules en desar-los,
  de manera que "PORT-01" i "port-01" es consideren el mateix codi.
- **FR-003**: El sistema MUST assignar l'estat inicial "Disponible" a tot equip nou.
- **FR-004**: El sistema MUST permetre registrar un préstec d'un equip "Disponible" a un
  alumne indicant nom, grup/curs i data i hora de sortida. La data i hora de sortida
  s'emplenarà automàticament amb el moment actual, tot i que l'usuari la pot editar.
- **FR-005**: El sistema MUST canviar automàticament l'estat de l'equip a "Prestat" en
  registrar el préstec.
- **FR-006**: El sistema MUST rebutjar el préstec d'un equip que ja està en estat "Prestat"
  i mostrar un missatge d'error clar.
- **FR-007**: El sistema MUST permetre marcar un préstec actiu com a retornat registrant
  la data i hora de devolució. La data i hora de devolució s'emplenarà automàticament amb
  el moment actual, tot i que l'usuari la pot editar.
- **FR-008**: El sistema MUST alliberar l'equip (tornar-lo a "Disponible") en registrar la
  devolució del seu préstec actiu.
- **FR-009**: El sistema MUST rebutjar la devolució d'un préstec que ja està retornat.
- **FR-010**: El sistema MUST rebutjar una devolució amb data i hora anteriors a la data i
  hora de sortida del mateix préstec.
- **FR-011**: El sistema MUST mostrar l'inventari amb l'estat de cada equip i, per als
  equips prestats, l'alumne i el grup que els tenen.
- **FR-012**: El sistema MUST permetre consultar l'historial de préstecs (actius i
  retornats) amb les dates i hores corresponents.
- **FR-013**: El sistema MUST permetre eliminar un equip de l'inventari només si no té
  cap préstec associat (ni actiu ni històric/retornat).
- **FR-014**: El sistema MUST impedir l'eliminació d'un equip amb qualsevol préstec (actiu
  o ja retornat) i indicar-ne el motiu; si el préstec és actiu, caldrà retornar-lo abans.
- **FR-015**: El sistema MUST validar tots els camps obligatoris abans de desar qualsevol
  alta, préstec o devolució i mostrar errors clars per camp.
- **FR-016**: El sistema MUST persistir totes les dades al navegador de manera que
  sobrevisquin a la recàrrega de la pàgina.
- **FR-017**: El sistema MUST avisar l'usuari si no es pot desar la informació (per
  limitacions del navegador) sense donar l'operació per completada.
- **FR-018**: El sistema MUST permetre filtrar l'inventari per estat ("Disponible" o
  "Prestat"), per categoria i mitjançant una cerca de text lliure sobre el codi o el nom.

### Key Entities *(include if feature involves data)*

- **Equip**: Recurs físic de l'aula. Atributs clau: codi identificador únic (ex. "PORT-01"),
  nom/descripció, categoria obligatòria d'una llista tancada (Portàtil, Cable HDMI, Placa
  Arduino, Adaptador, Altre) i estat ("Disponible" o "Prestat").
- **Préstec**: Assignació temporal d'un equip a un alumne. Atributs clau: equip associat,
  nom de l'alumne, grup/curs, data i hora de sortida, data i hora de devolució (nul·la si
  segueix actiu) i estat ("Actiu" o "Retornat").
- **Alumne**: Persona que rep l'equip. Atributs clau: nom i grup/curs. Es registra com a
  part del préstec (no cal un registre d'alumnes independent).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un responsable pot donar d'alta un equip nou en menys d'1 minut des de
  l'inici del formulari.
- **SC-002**: Un responsable pot registrar un préstec o una devolució en menys de 30
  segons.
- **SC-003**: En qualsevol moment, l'usuari veu en una sola pantalla l'estat de tots els
  equips i qui té cada equip prestat.
- **SC-004**: Cap dada es desa si és invàlida: el 100 % de les dades persistides compleix
  les regles de negoci (codi únic, equip disponible, devolució coherent).
- **SC-005**: Les dades es conserven correctament en recarregar la pàgina (0 pèrdues de
  dades en el mateix navegador).
- **SC-006**: El 100 % de les operacions refusades mostren un missatge d'error comprensible
  per a un usuari no tècnic.

## Assumptions

- L'aplicació és d'ús local per a una sola aula i un sol responsable; no es preveu
  multiusuari ni autenticació en aquesta versió.
- Les dades es desen al mateix navegador i equip; no es comparteixen entre dispositius.
- El "grup/curs" és un text lliure (p. ex. "1rDAM", "2nASIX") sense validació contra un
  llistat predefinit.
- La categoria és obligatòria i es tria d'una llista tancada: Portàtil, Cable HDMI,
  Placa Arduino, Adaptador i Altre.
- El codi identificador es normalitza a majúscules i és insensible a
  majúscules/minúscules: "PORT-01" i "port-01" es consideren el mateix codi; es recomana
  un format lliure però únic (p. ex. "PORT-01").
- No es preveu edició de dades ja desades (només alta, préstec, devolució, eliminació i
  consulta) en aquesta versió.
- L'ús requereix un navegador modern amb `localStorage` disponible.