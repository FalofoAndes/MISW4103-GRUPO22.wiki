# Funcionalidades

## 1. Login

**Descripción**: El sistema de login en Ghost CMS permite a los usuarios autenticarse para acceder al panel de administración y gestionar el contenido. Al iniciar sesión, Ghost valida las credenciales ingresadas (como el correo electrónico y la contraseña). Si las credenciales son incorrectas o faltan, el sistema muestra un mensaje de error, evitando el acceso no autorizado. Este proceso de validación garantiza que solo usuarios con permiso puedan acceder a las funciones administrativas y ayuda a mantener la seguridad del sitio.

### Escenarios de prueba


Escenario | Resultado esperado | Resultado esperado
-- | -- | --
Tratar de iniciar sesión con credenciales vacías | Se deben mostrar texto "Please fill out the form to sign in." | Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email con formato invádido, y contraseña en formato válido | Se deben mostrar texto "Please fill out the form to sign in." | Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email con formato vádido, y contraseña en formato válido, pero usuario no registrado | Se deben mostrar texto "There is no user with that email address" | Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email registrado, y contraseña inválida | Se deben mostrar texto "Your password is incorrect" | Se debe cambiar el texto de del botón a "Retry"




## 2. Crear Post
**Descripción**: El usuario puede agregar un post a su catálogo de posts. Entre los elementos de un post están su título, su contenido en diferentes formatos (imágenes, videos), tags asociados y su autor entre otros.

### Escenarios de prueba
Escenario | Resultado esperado | Resultado esperado
-- | -- | -- |
Crear un post con título vacío y cuerpo vacío | Se debe crear un post con titulo "untitled" | Verificar que no se haya creado la etiqueta que tiene el cuerpo del post |
Crear un post con título correcto | Se debe crear un post con titulo correcto |  |
Crear un post con url | Se debe visualizar el post en la url asignada | Se debe visualizar el post en la url asignada|
Crear un post con tag | Se debe visualizar el tag en la url publica | Se debe visualizar el tag en la url publica|

## 3. Crear Página
**Descripción**: Permite al usuario crear páginas web con contenido estático o de larga duración, como páginas de información, acerca de nosotros, contacto, entre otras. A diferencia de las publicaciones de blog, estas páginas suelen ser accesibles desde menús y no aparecen en el flujo cronológico de contenido. Ghost proporciona una interfaz intuitiva para crearlas y editarlas, y ofrece flexibilidad para personalizar su diseño y estructura.
### Escenarios de prueba
Escenario | Resultado esperado | Resultado esperado
-- | -- | -- |
Crear pagina con fecha invalida | Debe aparecer mensaje de error |  |
Crear pagina sin autor | Debe aparecer mensaje de error |  |
Crear pagina sin titulo | debe aparece con titulo untitled |  |
Crear pagina con titulo valido | Debe aparecer en la lista |  |

## 4. Modificar Post
**Descripción**: Permite al usuario modificar un post cambiando los valores de los elementos mencionados en la funcionalidad de crear post.   
### Escenarios de prueba
Escenario | Resultado esperado | Resultado esperado
-- | -- | --
## 5. Modificar Página
**Descripción**: Permite a los usuarios modificar el contenido y el diseño de las páginas existentes, incluyendo texto, imágenes, enlaces y elementos multimedia. 
### Escenarios de prueba
Escenario | Resultado esperado | Resultado esperado
-- | -- | --