# Escenarios BDD (Given – When – Then)

Cada regla de negocio se expresa aquí en lenguaje cercano al negocio, con
trazabilidad directa al test JUnit que la verifica.

| Test (JUnit) | Escenario BDD |
|---------------|----------------|
| **shouldReturnInvalidWhenPersonIsNull** | **Given** la persona es `null`; **When** intento registrarla; **Then** el resultado debe ser `INVALID` |
| **shouldRejectWhenIdIsZeroOrNegative** | **Given** la persona tiene `id = 0`, edad 25 y está viva; **When** intento registrarla; **Then** el resultado debe ser `INVALID` |
| **shouldReturnInvalidBeforeCheckingIfDead** | **Given** la persona tiene `id = 0` y NO está viva; **When** intento registrarla; **Then** el resultado debe ser `INVALID` (el id inválido se evalúa antes que el estado de vida) |
| **shouldRejectDeadPerson** | **Given** la persona tiene 40 años y no está viva; **When** intento registrarla; **Then** el resultado debe ser `DEAD` |
| **shouldRejectInvalidAgeBelowZero** | **Given** la persona tiene edad `-1` y está viva; **When** intento registrarla; **Then** el resultado debe ser `INVALID_AGE` |
| **shouldRejectInvalidAgeOver120** | **Given** la persona tiene edad `121` y está viva; **When** intento registrarla; **Then** el resultado debe ser `INVALID_AGE` |
| **shouldRejectUnderageAt17** | **Given** la persona tiene 17 años, está viva y su id es válido; **When** intento registrarla; **Then** el resultado debe ser `UNDERAGE` |
| **shouldTreatAgeZeroAsUnderageNotInvalidAge** | **Given** la persona tiene 0 años, está viva y su id es válido; **When** intento registrarla; **Then** el resultado debe ser `UNDERAGE`, no `INVALID_AGE` |
| **shouldAcceptAdultAt18** | **Given** la persona tiene 18 años, está viva y su id es válido; **When** intento registrarla; **Then** el resultado debe ser `VALID` |
| **shouldAcceptMaxAge120** | **Given** la persona tiene 120 años, está viva y su id es válido; **When** intento registrarla; **Then** el resultado debe ser `VALID` |
| **shouldRegisterValidPerson** | **Given** la persona tiene 30 años, está viva y su id es válido y único; **When** intento registrarla; **Then** el resultado debe ser `VALID` |
| **shouldRejectDuplicatedId** | **Given** ya registré una persona con un id determinado; **When** intento registrar otra persona con el mismo id; **Then** el resultado debe ser `DUPLICATED` |

## Propiedades como BDD generalizado

Las pruebas basadas en propiedades (jqwik) generalizan estos escenarios a
rangos completos en vez de un solo ejemplo:

- **Given** cualquier persona no viva, con cualquier edad, género e id válidos;
  **When** intento registrarla; **Then** el resultado siempre debe ser `DEAD`.
  (`unaPersonaNoVivaSiempreEsRechazada`)
- **Given** cualquier persona con edad entre 0 y 17 años, viva y con id válido;
  **When** intento registrarla; **Then** el resultado siempre debe ser `UNDERAGE`.
  (`todoMenorDeEdadEsRechazado`)
- **Given** cualquier persona adulta (18 a 120 años), viva y con id válido y único;
  **When** intento registrarla; **Then** el resultado siempre debe ser `VALID`.
  (`todoAdultoValidoSeRegistra`)