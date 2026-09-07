# Reflexión Final

## ¿Qué escenarios no se cubrieron y por qué?

- No se probó el comportamiento de `Registry` bajo concurrencia (varios hilos
  registrando votantes al mismo tiempo). El taller se centró en el dominio
  puro y de un solo hilo; en un sistema real esto exigiría sincronizar el
  acceso al `Set` de ids registrados.
- No se probaron valores extremos de `int` para el `id` (por ejemplo,
  `Integer.MAX_VALUE`), aunque la propiedad `nuncaDevuelveNullNiLanzaExcepcion`
  sí cubre indirectamente ese rango sin encontrar fallos.
- No se validó el atributo `name` de `Person` como parte de las reglas de
  negocio (por ejemplo, nombre vacío o nulo), porque el README no lo definía
  como una regla de registro.

## ¿Qué defectos reales detectaron las pruebas?

- Antes de implementar cada regla (R2, R4, R5, R6), el código devolvía
  `VALID` para entradas que debían rechazarse; el ciclo TDD lo evidenció en
  rojo antes de corregirlo (documentado en la página TDD).
- Las pruebas de mutación (PIT) detectaron un defecto de cobertura, no de
  lógica: el valor límite `edad = 0` no estaba verificado explícitamente,
  aunque el código ya se comportaba correctamente en ese punto. Esto muestra
  que un mutante sobreviviente no siempre revela un error de negocio, pero sí
  revela una debilidad en la suite de pruebas.

## ¿Cómo mejoraría la clase Registry para facilitar su prueba?

- Extraer cada regla de negocio a un método privado con nombre explícito
  (por ejemplo, `esIdInvalido(Person p)`), lo que permitiría probar cada
  regla de forma más aislada y mejoraría la legibilidad.
- Reemplazar el orden de `if` encadenados por una lista de "validadores"
  (patrón Chain of Responsibility), facilitando agregar nuevas reglas sin
  modificar el método principal.
- Inyectar el `Set<Integer>` de ids registrados como dependencia (en vez de
  crearlo internamente), lo que permitiría simular distintos estados de
  "personas ya registradas" sin depender de llamadas previas en la misma
  prueba.

## Comparación cobertura vs. mutación

| Métrica | Resultado |
|---------|-----------|
| Cobertura JaCoCo | 95% |
| Mutation Score (PIT) | 100% |

La diferencia entre ambas métricas fue pequeña, lo que indica que la mayoría
del código ejecutado también estaba realmente verificado. El único caso
donde la cobertura "mentía" fue el de los getters `getName()` y `getGender()`
de `Person`, que se ejecutaban (por eso JaCoCo los contaba como cubiertos)
pero cuyo valor nunca se comprobaba en ninguna aserción. Esto se corrigió
agregando `PersonTest`, que verifica directamente cada getter.

## Conclusión general

Aplicar TDD de forma disciplinada (Rojo → Verde → Refactor) permitió construir
las 7 reglas de negocio de forma incremental y con evidencia constante de que
cada una funcionaba antes de pasar a la siguiente. Las pruebas basadas en
propiedades (jqwik) dieron confianza adicional sobre rangos completos de
entrada, no solo ejemplos puntuales. Y las pruebas de mutación (PIT) fueron
la herramienta que realmente expuso la diferencia entre "código ejecutado" y
"código verificado", llevando la cobertura efectiva del proyecto a su máximo
nivel posible.