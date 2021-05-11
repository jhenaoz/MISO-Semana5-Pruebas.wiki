
## Kraken
| Pros   | Contras|
| ------ | -------------------- |
| comunicacion entre varios dispositivos        | No tiene buena documentacion|
| comunicacion y pruebas con dispositivos mobiles       | Tiene muchas dependencias para hacer una sola prueba web (Java, Ruby, Android, chromium variables de entorno, lo cual lo hace inviable o muy dificil de configurar para un ambiente de integracion continua)                     |
|        |La gema estaba desactualizada con respecto a el codigo fuente, no tienen despliegue automatico                      |
|        |La mantiene un grupo de investigacion con poca experiencia tecnica                      |
|        |Tiene una arquitectura basada en eventos, todas las herramientas post selenium (puppeter, cypress y Playwright) que lo que justamente intentan es remover la latencia para reducir los flaky test en las ejecuciones de pruebas. |

## Playwright

| Pros | Contras|
| ---- | -------------------- |
| Esta basado en promesas, es compatible con la todos los navegadores | la documentacion no es tan facil de asimilar como otras herramientas del mercado |
| Es fácil de integrar con otros frameworks, y acepta selectores CSS para buscar elementos específicos en la página web | Sin embargo, los pasos que se realizan manual, en la automatización no se comportan igual, en aplicación como GHOST no es posible utilizar un ID como selector |
|Mantenido por microsoft, commits frecuentes y buena documentacion        |                 |
|Se puede adaptar a cualquier framework de pruebas (mocha, jasmine, jest, etc)       |                 |
|Permite interceptar peticiones http y realizar pruebas independientes del estado del servidor       |                 |


## Cypress

| Pros | Contras|
| ---- | -------------------- |
| Incluye un UI que permite administrar mejor las pruebas | Es difícil interactuar con variables que se procesan por debajo de la aplicación, que no están a la vista |
| La curva de aprendizaje para entender y realizar las pruebas no es muy amplia, existe mucha documentación | Tiene irregularidades en la automatización el comportamiento es diferente cuando se realizan los mismos pasos de forma manual |
| Es muy fácil para conocer las propiedades de los elementos con el cual se quiere interactuar utilizando el selector de elementos| Aunque en aplicación como GHOST no es posible utilizar un ID como selector, en la mayoría de los casos estos son dinámicos y se debe recurrir al objeto completo o una clase CSS (que no se genere dinámicamente)|
|Permite interceptar peticiones http y realizar pruebas independientes del estado del servidor       |                 |

