<!--
Sync Impact Report
==================
Version change: (new document) → 1.0.0
Modified principles:
  - [PRINCIPLE_1_NAME] → I. Stack Tecnològic Estricte
  - [PRINCIPLE_2_NAME] → II. Persistència al Navegador
  - [PRINCIPLE_3_NAME] → III. Qualitat i Claredat del Codi
  - [PRINCIPLE_4_NAME] → IV. Experiència d'Usuari i Validació
  - [PRINCIPLE_5_NAME] → V. Restricció d'Abast (No Third-Party Libraries)
Added sections:
  - Restriccions de Dependències i Compatibilitat (Section 2)
  - Flux de Treball i Control de Qualitat (Section 3)
  - Governance (amendment procedure, versioning policy, compliance review)
Removed sections: none
Follow-up TODOs: none
-->

# Gestor de Préstecs d'Equipament de l'Aula Constitution

## Core Principles

### I. Stack Tecnològic Estricte

El projecte MUST emprar exclusivament HTML5 semàntic, CSS3 modern i JavaScript
Vanilla (ES6+). No s'accepten preprocessors (Sass, Less), transpiladors (Babel,
TypeScript) ni frameworks de cap mena. L'HTML MUST ser semàntic i validable; el CSS
MUST aprofitar capacitats modernes (variables, Grid, Flexbox) sense frameworks
externs; el JavaScript MUST ser ES6+ natiu, sense dependències.

**Rationale**: Un stack minimalista garanteix que l'aplicació funcioni en qualsevol
navegador modern sense cadena de build, i manté el codi auditable i didàctic per a
l'àmbit educatiu.

### II. Persistència al Navegador

Tota la persistència de dades MUST residir 100 % al navegador mitjançant
`localStorage`. Està PROHIBIT qualsevol backend, base de dades externa, API remota o
servei d'autenticació. Les dades MUST sobreviure a la recàrrega de la pàgina i el
codi MUST tractar `localStorage` com l'única font de veritat.

**Rationale**: L'absència de backend simplifica el desplegament, evita exposar dades
i assegura que el projecte funcioni completament fora de línia.

### III. Qualitat i Claredat del Codi

El codi MUST ser modular, amb noms de variables i funcions descriptius i sense
abreviatures opaques. La separació de responsabilitats és estricta i innegociable:
l'estructura viu a l'HTML, els estils al CSS i la lògica i les dades al JavaScript.
Cap fitxer MUST barrejar responsabilitats (p. ex. estils inline o lògica dins de
l'HTML).

**Rationale**: La separació estricta i la nomenclatura clara fan el codi llegible,
mantenible i avaluable, i redueixen el risc d'errors per acoplament.

### IV. Experiència d'Usuari i Validació

La interfície MUST ser neta, accessible (semàntica, contrast i navegació per teclat)
i responsiva (disseny adaptable a mòbil, tauleta i escriptori). Abans de desar qualsevol
dada, el codi MUST validar els camps i mostrar errors clars i comprensibles a
l'usuari; cap dada invàlida MUST arribar a `localStorage`.

**Rationale**: La validació prèvia evita dades corruptes i la UX accessible i responsiva
garanteix que l'eina serveixi a tots els usuaris en qualsevol dispositiu.

### V. Restricció d'Abast (No Third-Party Libraries)

Queda PROHIBIDA la instal·lació i ús de llibreries de tercers, incloent-hi però no
limitant-se a React, Bootstrap, jQuery o qualsevol CDN extern. Tot el codi MUST ser
propi i autosuficient. Qualsevol necessitat funcional MUST cobrir-se amb HTML, CSS i
JavaScript Vanilla.

**Rationale**: Prohibir dependències manté el projecte lleuger, sense cadena de build,
reproductible i coherent amb el stack estricte del Principi I.

## Restriccions de Dependències i Compatibilitat

El projecte no té cap dependència de tercers en runtime ni en build. No s'incorpora
cap CDN, font web remota, script extern o recurs al·licat a un altre origen. Tots els
recursos (fonts, icones, imatges) MUST ser locals o generats amb CSS/SVG inline.

L'aplicació MUST funcionar en les dues últimes versions estables dels navegadors
moderns (Chrome, Firefox, Edge, Safari) sense polyfills ni flags. El codi JavaScript
MUST emprar només APIs estàndard estables; no s'accepten APIs experimentals darrere
d'un flag.

## Flux de Treball i Control de Qualitat

Tot canvi MUST respectar la separació de responsabilitats del Principi III abans de
fer commit. Abans de cada commit, l'autor MUST verificar manualment que: (a) no s'ha
introduït cap dependència externa, (b) la persistència continua passant per
`localStorage` i (c) la validació d'errors segueix present.

Les proves es fan al navegador sobre `index.html` obrint-lo directament (sense
servidor). Cada canvi funcional MUST provocar una revisió de la constitució si
introdueix una tecnologia, dependència o pràctica no contemplada en aquest document.

## Governance

Aquesta constitució és la norma suprema del projecte i preval sobre qualsevol altra
pràctica, preferència o convenció. En cas de conflicte, els principis d'aquest
document tenen prioritat.

**Enmienda**: Qualsevol modificació d'un principi o d'una secció MUST documentar-se en
un Sync Impact Report, aprovar-se explícitament per l'equip i registrar la data
d'enmienda. Es MUST afegir un pla de migració quan l'enmienda introdueixi un canvi
incompatible.

**Versionat**: S'usa SemVer (MAJOR.MINOR.PATCH). MAJOR per eliminacions o
redefinacions incompatibles de principis; MINOR per afegir un principi o expandir
materialment una guia; PATCH per aclariments, correccions o retocs no semàntics.

**Compliment**: Tota revisió de codi (PR o revisió manual) MUST verificar el compliment
d'aquesta constitució. La complexitat no justificada s'ha de rebutjar. La guia de
desenvolupament en temps d'execució és aquest mateix document
(`.specify/memory/constitution.md`).

**Version**: 1.0.0 | **Ratified**: 2026-12-01 | **Last Amended**: 2026-12-01