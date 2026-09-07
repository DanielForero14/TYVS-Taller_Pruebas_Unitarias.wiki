# Taller de Pruebas Unitarias — Registraduría

## Equipo
- Daniel Felipe Forero Sánchez

## Resumen del dominio

Este proyecto simula el servicio de registro de votantes de una registraduría.
La clase `Registry` valida a una `Person` mediante el método `registerVoter(Person)`,
aplicando 7 reglas de negocio en orden estricto:

| Orden | Regla | Resultado |
|-------|-------|-----------|
| R1 | Persona nula | INVALID |
| R2 | Documento (id) ≤ 0 | INVALID |
| R3 | Persona no viva | DEAD |
| R4 | Edad fuera de 0–120 | INVALID_AGE |
| R5 | Edad menor a 18 | UNDERAGE |
| R6 | Id ya registrado antes | DUPLICATED |
| R7 | Cumple todas las anteriores | VALID |

## Alcance del taller

- Desarrollo guiado por pruebas (TDD): ciclo Rojo → Verde → Refactor.
- Patrón AAA (Arrange–Act–Assert) en todas las pruebas.
- Clases de equivalencia y valores límite.
- Escenarios BDD (Given–When–Then).
- Cobertura de código con JaCoCo.
- Pruebas de mutación con PIT.
- Pruebas basadas en propiedades con jqwik.

## Resultados finales

| Métrica | Resultado |
|---------|-----------|
| Cobertura JaCoCo (global) | 95% |
| Mutation Score (PIT) | 100% |
| Pruebas por ejemplo | 12 (RegistryTest) + 1 (PersonTest) |
| Propiedades jqwik | 6 |

   ## Páginas de esta Wiki

   - [[TDD (Red-Green-Refactor)]]
   - [[Patron AAA]]
   - [[Clases de Equivalencia]]
   - [[BDD]]
   - [[Resultados]]
   - [[Reflexion Final]]