# Funcionalidades

| Funcionalidad  | Descripción                                                                                                                                          | Autor                |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------|
| Login          | Esta funcionalidad permite a los usuarios iniciar sesión en la aplicación.                                                                           | Felipe Villalba      |
| Pages          | Esta funcionalidad permite la gestión de páginas en la aplicación.                                                                                    | Felipe Villalba      |
| Members        | Se evalúa la funcionalidad del módulo "Members", incluyendo creación, edición, eliminación y listado, así como búsqueda y filtrado de miembros.    | Juan Esteban Herrera |
| Tags           | Esta funcionalidad permite la gestión de etiquetas en la aplicación.                                                                                   | Leonardo Cardenas    |
| Posts          | Esta funcionalidad permite la creación, edición y gestión de publicaciones en la aplicación.                                                         | Víctor Duarte        |

## Escenarios de Prueba


| Escenario 1: [Publish a draft] | Escenario 2: [UnPublist a post] | Escenario 3: [Create Posts (Drafts)] | Escenario 4: [List Posts (Scheduled)] | Escenario 5: [List Posts (Published)] |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
|Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login | Given I navigate to Ghost Page Login|
|When I navigate to the draft section | When I navigate to the published section  | When I navigate to the draft section           | When I navigate to the scheduled section| When I navigate to the Published section           |
|Publish a Draft             | Unpublish a Post           | Create Draft         | List Registers            | List Registers             |
|Then The draft was published            |Then The post was unpublished            |Then Draft was created             |Then Validate List Registers             |Then Validate List Registers            |
|Logout            | Logout            | Logout           | Logout          | Logout          |



| Escenario 6: Creación de un Member | Escenario 7: Edición de un member creado | Escenario 8: Eliminación de un member | Escenario 9: Filtrado para listar un member por tag | Escenario 10: Busqueda y eliminacion de un member |
|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------|
| Given I navigate to Ghost Page and Login             | Given I navigate to Ghost Page and Login             | Given I navigate to Ghost Page and Login            | Given I navigate to Ghost Page and Login            | Given I navigate to Ghost Page and Login            |
| When I create a new member            | When I create a new member                         | When I create a new member             | When I create a new member with the Tag  “label1”          | When I create a new member            |
| When I log out  | When I edit the name and email of the created member            | When I delete the created member            | When I click the Filter button in the members page             | When I click on the search element in the members page             |
| When I log in and go to members           | When I go to the dashboard and go back to members            | When I go to the dashboard and go back to members             | When I filter with the Tag  “label1”           | When I type the name of the created member             |
| Then the new member is listed             | Then the edited member is listed            | Then the deleted member is not listed             | Then the new member is listed            | Then the member I searched is listed           |



## Resumen de pro y contras de las herramientas ResembleJS y BackstopJS

## ResembleJS:

### Pros

1. **Fácil de usar:** ResembleJS es relativamente sencillo de implementar y usar lo que lo hace una solucion rapida para proyectos pequeños
2. **Documentación completa:** Ofrece una amplia documentación, lo que facilita resolver problemas y obtener ayuda.
3. **Informes detallados:** Genera informes que resaltan las discrepancias entre las imágenes.



### Contras

1. **Escalabilidad:** No es recomendable usar en proyectos grandes que requieran un gran cantidad de pruebas automatizadas
2. **Porcentaje de fiabilidad:** El reporte ha pesar de ser detallado, deja a la intepretacion del Analista de pruebas confirmar si es o no una incidencia. 



## BackstopJS:

### Pros

1. **Informes detallados:** Genera informes que resaltan las discrepancias entre las imágenes y ademas los reportes con mas interactuables.
2. **Umbral de acierto:** Permite establecer un umbral de acierto, que establece si una prueba pasa o falla según el porcentaje de similitud hallado de las imágenes.
3. **Facil Configurar:** Ofrece una configuración simple, su diseño y documentación permite una rápida adopción.
4. **Automatización de pruebas visuales:** Permite capturar y comparar imagenes entre diferentes vsersiones, lo que ayuda a detectar visualmente cualquier cambio.




### Contras
1. **Configuración manual:** Requiere scripts manuales para capturar capturas de pantalla, comparar imágenes y generar informes.
2. **Rendimiento:** La ejecución de las pruebas utilizan una mayor cantidad de recursos computacionales, lo cual lleva a un mayor tiempo de ejecución.
3. **Curva de aprendizaje:** Aunque BackstopJS es relativamente fácil de usar, puede llevar tiempo aconstumbrarse a su sintaxis y configuración.