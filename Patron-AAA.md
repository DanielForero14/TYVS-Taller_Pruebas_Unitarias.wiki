# Patrón AAA (Arrange – Act – Assert)

Todas las pruebas del proyecto (`RegistryTest`, `RegistryPropertiesTest`, `PersonTest`)
siguen la estructura AAA para separar claramente preparación, ejecución y verificación.

## Ejemplo real del proyecto

```java
@Test
@DisplayName("Un id ya registrado antes se rechaza con DUPLICATED")
void shouldRejectDuplicatedId() {
    // Arrange: preparar los datos y el objeto a probar
    Person primeraVez = new Person("Elena", 10, 30, Gender.FEMALE, true);
    Person mismoId = new Person("Otro Nombre", 10, 25, Gender.MALE, true);

    // Act: ejecutar la accion que queremos probar
    RegisterResult primerResultado = registry.registerVoter(primeraVez);
    RegisterResult segundoResultado = registry.registerVoter(mismoId);

    // Assert: verificar el resultado esperado
    assertEquals(RegisterResult.VALID, primerResultado);
    assertEquals(RegisterResult.DUPLICATED, segundoResultado);
}
```

## Pautas usadas en el proyecto

- **Arrange:** se crean los objetos `Person` con los valores exactos que ejercitan
  la regla de negocio bajo prueba (por ejemplo, `age = 17` para probar `UNDERAGE`).
- **Act:** siempre se llama a `registry.registerVoter(...)` y se guarda el resultado
  en una variable, nunca se mezcla con la verificación.
- **Assert:** se usa `assertEquals` comparando contra el valor exacto del enum
  `RegisterResult` esperado.
- **Independencia entre pruebas:** un `@BeforeEach` crea un `Registry` nuevo antes
  de cada prueba, evitando que el estado (`Set` de ids registrados) se comparta
  entre pruebas y contamine resultados.

## Nomenclatura de métodos

Todos los métodos de prueba siguen el patrón `should...When...()` o
`should...()`, describiendo el comportamiento esperado en lenguaje claro,
por ejemplo: `shouldRejectUnderageAt17`, `shouldAcceptAdultAt18`,
`shouldRejectDuplicatedId`.