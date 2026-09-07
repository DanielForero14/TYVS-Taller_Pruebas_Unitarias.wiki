# Resultados

## Cobertura de código (JaCoCo)

Cobertura global alcanzada: **95%** (supera el 80% mínimo requerido).

| Paquete | Cobertura |
|---------|-----------|
| `domain.model` | 93% |
| `domain.service` | 100% |
| **Total** | **95%** |

<img width="1113" height="691" alt="Cobertura JaCoCo" src="https://github.com/user-attachments/assets/1ff78005-e26d-4beb-a798-018f493fe7a6" />

Las instrucciones no cubiertas correspondían inicialmente a getters de
`Person` (`getName`, `getGender`) que ninguna prueba de `Registry` ejercitaba
directamente, ya que `Registry` no los usa en su lógica de negocio.

## Pruebas de mutación (PIT)

Mutation Score final: **100%** (supera el 60% mínimo requerido).

| Paquete | Mutation Coverage |
|---------|---------------------|
| `domain.model` | 100% (6/6) |
| `domain.service` | 100% (18/18) |
| **Total** | **100%** |

<img width="939" height="624" alt="PIT Project Summary" src="https://github.com/user-attachments/assets/a8d57792-8d9d-411f-aaa7-ffdc58637270" />

### Análisis de un mutante sobreviviente

Durante el desarrollo, PIT detectó un mutante que sobrevivía en `Registry.java`,
línea 27:

```java
if (p.getAge() < MIN_AGE || p.getAge() > MAX_AGE) {
```

El mutante cambiaba el operador `<` por `<=` (frontera del límite inferior de
edad) y **ninguna prueba lo detectaba**, porque ninguna probaba exactamente el
valor límite `edad = 0`.

**Prueba que lo elimina:** `shouldTreatAgeZeroAsUnderageNotInvalidAge`, que
verifica que una persona de 0 años recibe `UNDERAGE` y no `INVALID_AGE`.

<img width="946" height="542" alt="Mutante linea 27 eliminado" src="https://github.com/user-attachments/assets/d4ff83f8-4793-4995-8ebd-dab94d1256f5" />

**Lección aprendida:** este caso demuestra por qué la cobertura de líneas
(JaCoCo) no es suficiente: la línea 27 ya estaba "cubierta" antes de agregar
esta prueba, pero su valor límite no estaba realmente verificado.

## Pruebas basadas en propiedades (jqwik)

6 propiedades ejecutadas, cada una con 1000 casos generados automáticamente:

| Propiedad | Tipo |
|-----------|------|
| `unaPersonaNoVivaSiempreEsRechazada` | Regla de negocio (R3) — referencia |
| `elResultadoNoDependeDeLaInstancia` | Estructural: determinismo — referencia |
| `nuncaDevuelveNullNiLanzaExcepcion` | Estructural: totalidad — referencia |
| `todoMenorDeEdadEsRechazado` | Regla de negocio (R5) |
| `todoAdultoValidoSeRegistra` | Regla de negocio (R7) |
| `elResultadoSiempreEsUnValorDelEnum` | Estructural: invariante de partición |

Ninguna propiedad falló en la ejecución final; todas se implementaron después
de tener las reglas correspondientes ya construidas mediante TDD.