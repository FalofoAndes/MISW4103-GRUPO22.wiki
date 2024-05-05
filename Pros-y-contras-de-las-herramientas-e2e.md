# Pros y contras de las herramientas usadas para pruebas E2E

## Kraken

Pros | Contras|
--|--|
Hace uso de Gherkins que nos permite trabajar con el patrón Given - When - Then| No permite probar más de un escenario al tiempo con el mismo usuario|
Se asemeja al lenguaje natural lo cual genera acercamiento entre el desarrollador y los interesados| Seria bueno actualizar la herramienta a las ultimas versiones de las dependencias así se tendría una mejor experiencia | Se deberia poder desde un inicio configurar para solo trabajar con web
Dispone de scripts que se usan desde los archivos .feature en Gherkins y ahorra tiempo en creación de steps| No se encuentra información para ejecutar la funcionalidad headless|
Es multiplataforma||
Maneja señalización entre usuarios para trabajar entre plataformas de forma sincronizada ||
||

## Playwright

Pros | Contras|
--|--|
Es muy rápido cuando se hace el uso de "headless", cuenta con diferentes opciones de ejecución de pruebas bastante amigables con el usuario|La curva de Aprendizaje, tomaría tiempo, pero si uno está familiarizado con JS o TS, se agilizaría el aprendizaje|
Es flexible en todo sentido, tanto en el uso de lenguajes de programación como en las diferentes versiones con las que cuenta de navegadores|--|
Al día de hoy se encuentran buenas fuentes de consulta, todas ellas muy completas facilitando la curva de aprendizaje|--|
Es flexible a la hora de implementar los patrones POM o "Given-When-Then"|--|
||
