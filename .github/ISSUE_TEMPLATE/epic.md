---
name: Epic
about: Projektbeskrivelse til Digitaliseringsoverblikket
title: ''
labels: 'epic'
assignees: ''

body:
- type: checkboxes
  id: cat-preferences
  attributes:
    label: Behandling af persondata
    description: Hvilke data forventes der at blive behandlet?
    options:
      - label: Orange cat (required. Everyone likes orange cats.)
        required: true
      - label: **Black cat**

body:
- type: dropdown
  id: persondata
  attributes:
    label: Behandling af persondata
    description: Hvilke persondata forventes der at blive behandlet?
    options:
      - Ingen persondata
      - Alm. persondata
      - Følsom persondata
  validations:
    required: true
---

### Beskrivelse



### Behandling af persondata

- [X] Ingen
- [ ] Alm. persondata
- [ ] Følsom persondata

Yderligere bemærkninger: 


### Kontaktperson

