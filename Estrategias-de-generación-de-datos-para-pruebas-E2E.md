
# Herramienta webdriverIo con framework cucumber
## Estrategias de generación de datos Apriori:

Se generaron datos previamente establecidos en una tabla dentro de un Scenario Outline. 

Un "Scenario Outline" es una característica de Gherkin, en esté caso el lenguaje de especificación utilizado es Cucumber pensado para el desarrollo (BDD). Los "Scenario Outlines" se utilizan para ejecutar el mismo escenario varias veces con diferentes conjuntos de datos. Esto ayuda a evitar la repetición de código y permite probar múltiples combinaciones de entradas y resultados en una sola definición de escenario.

    Feature: Create page in ghost

    Scenario Outline: I create page's title with data apriori

    Given I go to ghost
    When I login with "<email>" and "<password>"
    And I go to create page
    And I enter a "<title>"
    Then I see that the publish button there is "<Visibility>"
    
    Examples:
      | title                |   Visibility    |
      |                      |      Hide       |
      | Long Title           |      Hide       |
      |Normal Title          |    Displayed    |
      | ･✿ヾ╲(｡◕‿◕｡)╱✿･ﾟ  |    Displayed    |

## Estrategia de generación de datos Online 
### Estrategia de generación de datos semi aleatoria
Se crean tres esquemas en Mockaroo: dates, titles y login.  
![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/cf72d7b7-71d6-493a-b59b-a55503daf84a)

Cada esquema contiene los campos a utilizar con su nombre y tipo de dato. 
Por ejemplo el esquema "dates" contiene los datos generados por la aplicación siguiendo el uso de unos patrones asignados. 
![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/32787251-de56-4e8a-9487-8f4712a62ead)
 
Posteriormente se publican como un API y se hace uso de su enlace para consultar los datos requeridos en las pruebas automatizadas.
![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/a73b925d-1b2c-4210-88f4-77bc78407284)


### Estrategia de generación de datos aleatorios:

Se hace uso de la librería faker para la generación aleatoria durante la ejecución de las pruebas e2e.  
Se realiza la instalación con npm install.

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/bf636ecd-7d26-4efa-8a8f-66809bb2c5df)

Se importa la librería faker en el archivo javascript referente a los steps de las pruebas.  

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/e780ab5c-c929-41d5-a609-dfb053d6aa7b)

En el siguiente ejemplo se hace uso de faker para la generación de datos aleatorios en los campos email y password, para los escenarios de la feature Login.

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/a6c9f3c2-8005-44ac-80b1-737252a73de3)



# Herramienta playwright
## Estrategias de generación de datos Apriori:

Se generaron datos previamente establecidos en un archivo JSON llamado `data-apriori.json`. 

Se pusieron datos que se usan en los diferentes escenarios, tales como string vacío, campo de email, string con caracteres especiales, string con 256 carácteres, entre otros. Los datos que se tienen son: 

- validEmail
- validPassword
- emptyString
- oneSpaceString
- randomStringNoSpaces
- randomEmailString
- randomString
- stringSpecialChar
- string100
- string256
- string500
- randomLongString
- randomHugeString
- emojiString

En el código de los escenaros, se carga el JSON, y se accede a las propiedades según se corresponda. 

## Estrategia de generación de datos Online 
### Estrategia de generación de datos semi aleatoria
Se hizo uso de la librería Faker con una semilla base para la generación aleatoria durante la ejecución de las pruebas. Esto hace que en cada ejecución se tengan los mismos datos base, pero generados de forma automática.  
Se realiza la instalación con npm install.

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/bf636ecd-7d26-4efa-8a8f-66809bb2c5df)

Se importa la librería faker en el archivo javascript referente a los steps de las pruebas.  

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/158386711/54d0526d-0678-4510-8f29-c7e27b580868)

Se establece la semilla: 

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/158386711/4e720cd2-0a0a-4bed-bb4c-52bca56e2fac)
 
### Estrategia de generación de datos aleatorios:

Se hace uso de la librería faker para la generación aleatoria durante la ejecución de las pruebas e2e.  
Se realiza la instalación con npm install.

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/157659620/bf636ecd-7d26-4efa-8a8f-66809bb2c5df)

Se importa la librería faker en el archivo javascript referente a los steps de las pruebas.  

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/158386711/54d0526d-0678-4510-8f29-c7e27b580868)

En el siguiente ejemplo se hace uso de faker para la generación de datos aleatorios en los campos email y password, para los escenarios de la feature Login.

![image](https://github.com/FalofoAndes/MISW4103-GRUPO22/assets/158386711/a6c3c13e-8178-4a4c-a590-a1c77cb60fff)
