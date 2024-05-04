# Funcionalidades

## 1. Login

**Descripción**: El sistema de login en Ghost CMS permite a los usuarios autenticarse para acceder al panel de administración y gestionar el contenido. Al iniciar sesión, Ghost valida las credenciales ingresadas (como el correo electrónico y la contraseña). Si las credenciales son incorrectas o faltan, el sistema muestra un mensaje de error, evitando el acceso no autorizado. Este proceso de validación garantiza que solo usuarios con permiso puedan acceder a las funciones administrativas y ayuda a mantener la seguridad del sitio.

### Escenarios de prueba


Escenario | Resultado esperado |
-- | -- | 
Tratar de iniciar sesión con credenciales vacías | Se deben mostrar texto "Please fill out the form to sign in." Se debe cambiar el texto de del botón a "Retry" | 
Tratar de iniciar sesión con email con formato invádido, y contraseña en formato válido | Se deben mostrar texto "Please fill out the form to sign in."  Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email con formato vádido, y contraseña en formato válido, pero usuario no registrado | Se deben mostrar texto "There is no user with that email address"  Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email registrado, y contraseña inválida | Se deben mostrar texto "Your password is incorrect"  Se debe cambiar el texto de del botón a "Retry"




## 2. Crear Post
**Descripción**: El usuario puede agregar un post a su catálogo de posts. Entre los elementos de un post están su título, su contenido en diferentes formatos (imágenes, videos), tags asociados y su autor entre otros.

### Escenarios de prueba
Escenario | Resultado esperado |
-- | -- |
Crear un post con título vacío | Se debe crear un post con título de página "untitled" |
Crear un post con título valido | Se debe crear un post con título de página valido|  
Crear un post con url | Se debe visualizar en la configuración del post la url nueva asignada |
Crear un post con tag | Se debe visualizar el tag en la configuración de los tags asignados al post | 

## 3. Crear Página
**Descripción**: Permite al usuario crear páginas web con contenido estático o de larga duración, como páginas de información, acerca de nosotros, contacto, entre otras. A diferencia de las publicaciones de blog, estas páginas suelen ser accesibles desde menús y no aparecen en el flujo cronológico de contenido. Ghost proporciona una interfaz intuitiva para crearlas y editarlas, y ofrece flexibilidad para personalizar su diseño y estructura.
### Escenarios de prueba
Escenario | Resultado esperado |
-- | -- | 
Crear página con fecha invalida | Debe aparecer mensaje de error: Invalid date format, must be YYYY-MM-DD|  
Crear página sin autor | Debe aparecer mensaje de error:At least one author is required. |  
Crear página  sin título | Debe aparece con título Untitled el titulo de la página |  
Crear página con título valido | Debe aparecer en la lista de páginas la página creada con el título asignado|  

## 4. Modificar Post
**Descripción**: Permite al usuario modificar un post cambiando los valores de los elementos mencionados en la funcionalidad de crear post.   
### Escenarios de prueba
Escenario | Resultado esperado |
-- | -- | 
Modificar autor (eliminarlo) después de crear un post| Debe aparecer un error que indica que no se puede modificar el post:At least one author is required.|
Modificar el título de un post después de ser creado| El titulo de la página debe actualizarse al nuevo título del post|
Modificar la url del post después de ser creado | Se debe modificar la url asignada al post en la zona de configuración|
Modificar post con título largo después de ser creado | Debe aparecer error al dar clic en publicar: Validation failed: Title cannot be longer than 255 characters.|

## 5. Modificar Página
**Descripción**: Permite a los usuarios modificar el contenido y el diseño de las páginas existentes, incluyendo texto, imágenes, enlaces y elementos multimedia. 
### Escenarios de prueba
Escenario | Resultado esperado |
-- | -- |
Modificar titulo de la pagina | Se debe modificar titulo de la pagina en la url
Modificar la url de la pagina | Se modifica la url publica
Modificar pagina con titulo largo | Al dar clic en update aparece el error
Modificar autor (eliminarlo) | Debe aparecer error en la parte superior
