# Quickstart: Validació Manual — Gestió de Préstecs d'Equipament d'Aula

**Feature**: 001-equipment-loan-management | **Date**: 2026-12-01

Guia de proves manuals al navegador. **No cal servidor**: obre `index.html` directament
(doble clic o `file://`). No hi ha comandes de build ni dependències.

## Requisits previs

- Un navegador modern (Chrome, Firefox, Edge o Safari).
- El fitxer `index.html` a l'arrel del projecte.
- `localStorage` habilitat (no mode incògnit restrictiu).

## Com posar-ho en marxa

1. Obre `index.html` al navegador.
2. Obriu la consola de desenvolupador (F12) per observar possibles avisos.
3. Per reiniciar les proves, esborreu les dades del lloc (Application/Storage → Clear)
   o executeu a la consola:
   ```js
   localStorage.removeItem('gestorPrestecs.equips');
   localStorage.removeItem('gestorPrestecs.prestecs');
   location.reload();
   ```

## Escenaris de validació (mapats a l'especificació)

### A. Alta d'equip (US1, FR-001/002/003)
1. Afegeix un equip amb codi `port-01`, nom `Portàtil 1`, categoria `Portàtil`.
   - **Esperat**: es desa i apareix com a **Disponible**; el codi es mostra `PORT-01`.
2. Intenta afegir un altre equip amb codi `PORT-01`.
   - **Esperat**: es rebutja amb error de codi duplicat.
3. Deixa el codi o el nom buits i desa.
   - **Esperat**: error de validació específic per camp; no es desa res.

### B. Registre de préstec (US2, FR-004/005/006)
1. Amb un equip **Disponible**, registra un préstec a `Anna`, grup `1rDAM`.
   - **Esperat**: el préstec queda **Actiu** i l'equip passa a **Prestat**.
2. Intenta prestar el mateix equip (ja **Prestat**).
   - **Esperat**: es rebutja amb l'error "equip ja prestat".
3. Deixa buit l'alumne o el grup.
   - **Esperat**: error de validació; no es desa.

### C. Devolució (US3, FR-007/008/009/010)
1. Registra la devolució del préstec actiu.
   - **Esperat**: el préstec passa a **Retornat** amb data de devolució; l'equip torna a
     **Disponible**.
2. Intenta tornar a fer la devolució del mateix préstec.
   - **Esperat**: es rebutja (préstec ja tancat).
3. Prova una devolució amb data anterior a la sortida.
   - **Esperat**: error de validació de data.

### D. Consulta i filtratge (US4, FR-011/012/018)
1. Amb equips de diferents estats i categories, aplica el filtre **Disponible**,
   el filtre **Prestat**, un filtre de **categoria** i una **cerca de text**.
   - **Esperat**: només es mostren els equips que compleixen el criteri.
2. Consulta l'historial.
   - **Esperat**: es veuen els préstecs actius i els retornats amb les seves dates.

### E. Eliminació i casos límit (FR-013/014, Edge Cases)
1. Intenta eliminar un equip **amb qualsevol** préstec (actiu o retornat).
   - **Esperat**: es rebutja; s'indica el motiu.
2. Elimina un equip **sense** cap préstec (confirma l'acció).
   - **Esperat**: desapareix de l'inventari.
3. Recarrega la pàgina.
   - **Esperat**: totes les dades es conserven (FR-016, SC-005).
4. (Opcional) Simula quota plena escrivint moltes dades o bloquejant `localStorage`.
   - **Esperat**: avís de no-desament i operació no donada per vàlida (FR-017).

## Resultat esperat global

- Cap dada invàlida arriba a `localStorage` (SC-004).
- Totes les operacions refusades mostren un missatge comprensible (SC-006).
- L'equip es pot donar d'alta en < 1 min i prestar/devoloir en < 30 s (SC-001/002).

> Per als detalls de camps i funcions, vegeu [data-model.md](./data-model.md) i
> [contracts/](./contracts/).