# Funcionalidades

| Funcionalidad 1: [Login] | Funcionalidad 2: [Pages] | Funcionalidad 3: Se evalúa la funcionalidad del módulo "Members", esto incluye la creación, edición, eliminación y listado de los Members en la aplicación, además de su busqueda y filtrado correctos a través de un buscador y una herramienta de filtro presente en la aplicación | Funcionalidad 4: [Tags] | Funcionalidad 5: [Posts] |
|--------------------------|--------------------------|-----------------------------|--------------------------|--------------------------|
|Felipe Villalba |Felipe Villalba |Juan Esteban Herrera |Leonardo Cardenas |Víctor Duarte |

## Escenarios de Prueba


| Escenario 1: [Publish a draft] | Escenario 2: [UnPublist a post] | Escenario 3: [List Posts (Drafts)] | Escenario 4: [List Posts (Scheduled)] | Escenario 5: [List Posts (Published)] |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
|Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login|
|When I navigate to the draft section | When I navigate to the published section  | When I navigate to the draft section           | When I navigate to the scheduled section| When I navigate to the Published section           |
|Publish a Draft             | Unpublish a Post           | List Registers          | List Registers            | List Registers             |
|Then The draft was published            |Then The post was unpublished            |Then Validate List Registers             |Then Validate List Registers             |Then Validate List Registers            |
|Logout            | Logout            | Logout           | Logout          | Logout          |



| Escenario 6: Creación de un Member | Escenario 7: Edición de un member creado | Escenario 8: Eliminación de un member | Escenario 9: Filtrado para listar un member por tag | Escenario 10: Busqueda y eliminacion de un member |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
| - Paso 1: Given I navigate to Ghost Page and Login             | - Paso 1: Given I navigate to Ghost Page and Login             | - Paso 1: Given I navigate to Ghost Page and Login            | - Paso 1: Given I navigate to Ghost Page and Login            | - Paso 1: Given I navigate to Ghost Page and Login            |
| - Paso 2: When I create a new member            | - Paso 2: When I create a new member                         | - Paso 2: When I create a new member             | - Paso 2: When I create a new member with the Tag  “label1”          | - Paso 2: When I create a new member            |
| - Paso 3: When I log out  | - Paso 3: When I edit the name and email of the created member            | - Paso 3: When I delete the created member            | - Paso 3: When I click the Filter button in the members page             | - Paso 3: When I click on the search element in the members page             |
| - Paso 4: When I log in and go to members           | - Paso 4: When I go to the dashboard and go back to members            | - Paso 4: When I go to the dashboard and go back to members             | - Paso 4: When I filter with the Tag  “label1”           | - Paso 4: When I type the name of the created member             |
| - Paso 5: Then the new member is listed             | - Paso 5: Then the edited member is listed            | - Paso 5: Then the deleted member is not listed             | - Paso 5: Then the new member is listed            | - Paso 5: Then the member I searched is listed           |


| Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
| - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             |
| - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             |
| - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             |
| - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             |
| - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             |


| Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] | Escenario 1: [Descripción del Escenario 1] |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
| - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             | - Paso 1: [Acción a Realizar]             |
| - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             | - Paso 2: [Acción a Realizar]             |
| - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             | - Paso 3: [Acción a Realizar]             |
| - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             | - Paso 4: [Acción a Realizar]             |
| - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             | - Paso 5: [Acción a Realizar]             |

## Resumen de pro y contras de las herramientas Cypress y Kraken 

### Cypress:
<details>
<summary>Pros</summary>

1. **Fácil de usar:** Cypress tiene una sintaxis sencilla y una interfaz de usuario intuitiva que facilita la creación y ejecución de pruebas.
2. **Amplio soporte:** Ofrece una amplia documentación, comunidad activa y numerosos recursos de aprendizaje, lo que facilita resolver problemas y obtener ayuda.
3. **Rápido y confiable:** Cypress ejecuta pruebas en el mismo contexto que el navegador, lo que lo hace rápido y confiable. 
4. **Captura de instantáneas:** Cypress captura instantáneas durante la ejecución de las pruebas, lo que facilita la identificación de problemas visuales.

</details>

<details>
<summary>Contras</summary>

1. **Limitado a Chrome:** Cypress está limitado a Chrome y Chromium, lo que puede ser problemático si se necesita probar en otros navegadores.
2. **Problemas con aplicaciones complejas:** En algunas ocasiones, Cypress puede tener dificultades para manejar aplicaciones web compleja.

</details>

### Kraken:
<details>
<summary>Pros</summary>

1. **Flexibilidad:** Kraken es una herramienta de prueba de extremo a extremo muy flexible que admite múltiples lenguajes y entornos de prueba.
2. **Soporte para pruebas de regresión visual:** Kraken ofrece capacidades de pruebas de regresión visual que pueden ser útiles para garantizar la integridad visual de la aplicación.
3. **Interfaz intuitiva:** Tiene una interfaz de usuario intuitiva que facilita la creación y ejecución de pruebas.
4. **Compatibilidad con múltiples navegadores:** Kraken es compatible con varios navegadores, lo que permite probar la aplicación en diferentes entornos.

</details>

<details>
<summary>Contras</summary>

1. **Curva de aprendizaje:** Kraken puede tener una curva de aprendizaje más pronunciada debido a su flexibilidad y la variedad de opciones disponibles.
2. **Documentación:** En comparación con Cypress, Kraken puede tener una comunidad y recursos de soporte más limitados.

</details>

   