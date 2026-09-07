# Clases de Equivalencia y Valores Límite

## Matriz de clases de equivalencia

| Atributo | Clase | Rango / condición | Resultado esperado | Valores límite probados |
|----------|-------|--------------------|---------------------|---------------------------|
| Persona | Nula | `person == null` | INVALID | (no aplica) |
| Documento (id) | Inválido | `id ≤ 0` | INVALID | `id = 0` |
| Estado de vida | No viva | `alive = false` | DEAD | (no aplica) |
| Edad | Inválida (baja) | `edad < 0` | INVALID_AGE | `edad = -1` |
| Edad | Inválida (alta) | `edad > 120` | INVALID_AGE | `edad = 121` |
| Edad | Menor de edad | `0 ≤ edad < 18` | UNDERAGE | `edad = 0`, `edad = 17` |
| Edad | Adulto válido | `18 ≤ edad ≤ 120` | VALID (si demás reglas pasan) | `edad = 18`, `edad = 120` |
| Documento (id) | Duplicado | id ya registrado antes | DUPLICATED | (segunda inscripción) |
| Documento (id) | Único | id no registrado | VALID (si demás reglas pasan) | (primera inscripción) |

## Matriz de pruebas (entrada → test que lo cubre)

| Caso | Entrada representativa | Resultado esperado | Test que lo cubre |
|------|--------------------------|---------------------|---------------------|
| Persona nula | `null` | INVALID | `shouldReturnInvalidWhenPersonIsNull` |
| Id inválido | `id=0, age=25, alive=true` | INVALID | `shouldRejectWhenIdIsZeroOrNegative` |
| Persona muerta | `age=40, alive=false` | DEAD | `shouldRejectDeadPerson` |
| Muerta + id inválido (orden) | `id=0, alive=false` | INVALID | `shouldReturnInvalidBeforeCheckingIfDead` |
| Edad negativa | `age=-1, alive=true` | INVALID_AGE | `shouldRejectInvalidAgeBelowZero` |
| Edad mayor a 120 | `age=121, alive=true` | INVALID_AGE | `shouldRejectInvalidAgeOver120` |
| Menor de edad (17) | `age=17, alive=true` | UNDERAGE | `shouldRejectUnderageAt17` |
| Menor de edad (0, límite) | `age=0, alive=true` | UNDERAGE | `shouldTreatAgeZeroAsUnderageNotInvalidAge` |
| Adulto límite inferior | `age=18, alive=true` | VALID | `shouldAcceptAdultAt18` |
| Adulto límite superior | `age=120, alive=true` | VALID | `shouldAcceptMaxAge120` |
| Registro válido | `age=30, alive=true, id único` | VALID | `shouldRegisterValidPerson` |
| Id duplicado | mismo `id` dos veces | 1ª VALID, 2ª DUPLICATED | `shouldRejectDuplicatedId` |
| Getters de Person | valores del constructor | valores exactos | `shouldExposeAllConstructorValues` |

## Justificación de los bordes elegidos

- **`edad = 0` y `edad = 17`:** límites de la clase `UNDERAGE`. El borde `0` es
  especialmente importante porque las pruebas de mutación (PIT) demostraron que,
  sin probarlo explícitamente, un cambio de `<` a `<=` en la validación de edad
  mínima pasaba desapercibido.
- **`edad = 18` y `edad = 120`:** límites de la clase válida; confirman que los
  bordes inclusivos funcionan correctamente (ni de más ni de menos).
- **`edad = -1` y `edad = 121`:** un paso fuera de los límites biológicos válidos.
- **`id = 0`:** borde exacto de la condición `id ≤ 0`.