# Historia TDD (Rojo → Verde → Refactor)

Este proyecto siguió el ciclo TDD para implementar las reglas R1 a R7 de `registerVoter`.
A continuación se documentan los ciclos completos.

---

## Ciclo 1 — Id inválido (R2)

**🔴 Rojo:** Se escribió `shouldRejectWhenIdIsZeroOrNegative`, esperando `INVALID`
para una persona con `id = 0`. La prueba falló porque `Registry` aún devolvía `VALID`.

**🟢 Verde:** Se agregó la validación mínima:
```java
if (p.getId() <= 0) {
    return RegisterResult.INVALID;
}
```

**🔵 Refactor:** Se reordenaron las validaciones para que siguieran el orden oficial
R1→R7 del README (id se valida ANTES que si está viva), y se agregó la prueba
`shouldReturnInvalidBeforeCheckingIfDead` para dejar ese orden documentado en código.

---

## Ciclo 2 — Edad biológica (R4)

**🔴 Rojo:** Se escribieron `shouldRejectInvalidAgeBelowZero` y
`shouldRejectInvalidAgeOver120`, esperando `INVALID_AGE`. Ambas fallaron
(`expected: <INVALID_AGE> but was: <VALID>`).

**🟢 Verde:** Se agregó:
```java
if (p.getAge() < 0 || p.getAge() > 120) {
    return RegisterResult.INVALID_AGE;
}
```

**🔵 Refactor:** Se extrajeron las constantes `MIN_AGE = 0` y `MAX_AGE = 120`
para eliminar los "números mágicos" del código.

---

## Ciclo 3 — Mayoría de edad (R5)

**🔴 Rojo:** Se escribió `shouldRejectUnderageAt17`, esperando `UNDERAGE`. Falló
con `expected: <UNDERAGE> but was: <VALID>`. Las pruebas de 18 y 120 años ya
pasaban porque la lógica de R4 no las afectaba.

**🟢 Verde:** Se agregó:
```java
if (p.getAge() < 18) {
    return RegisterResult.UNDERAGE;
}
```

**🔵 Refactor:** Se extrajo la constante `ADULT_AGE = 18`.

---

## Ciclo 4 — Id duplicado (R6)

**🔴 Rojo:** Se escribió `shouldRejectDuplicatedId`, registrando dos personas
con el mismo id en la misma instancia de `Registry`. La segunda debía dar
`DUPLICATED` pero dio `VALID`, porque `Registry` no tenía memoria de ids.

**🟢 Verde:** Se agregó un `Set<Integer> registrados` (variable de instancia)
que guarda cada id exitosamente registrado, y se valida antes de aceptar uno nuevo.

**🔵 Refactor:** Ninguno adicional; el `@BeforeEach` ya existente en `RegistryTest`
garantiza que cada prueba reciba un `Registry` limpio, evitando que el estado de
una prueba contamine a otra.

---

## Ciclo 5 — Valor límite no cubierto (detectado por mutación, PIT)

**🔴 Rojo (detectado indirectamente):** PIT reportó un mutante sobreviviente en
la línea `if (p.getAge() < MIN_AGE || ...)`: cambiar `<` por `<=` no rompía
ninguna prueba, porque ninguna probaba exactamente `edad = 0`.

**🟢 Verde:** Se agregó `shouldTreatAgeZeroAsUnderageNotInvalidAge`, que verifica
que `edad = 0` da `UNDERAGE` (y no `INVALID_AGE`). Esto mató el mutante.

**🔵 Refactor:** No fue necesario modificar producción; el defecto era de
cobertura de pruebas, no de lógica.