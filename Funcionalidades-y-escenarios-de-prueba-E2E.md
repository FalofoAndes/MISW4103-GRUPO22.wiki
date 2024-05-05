# Funcionalidades

## 1. Login

**Descripción**: El sistema de login en Ghost CMS permite a los usuarios autenticarse para acceder al panel de administración y gestionar el contenido. Al iniciar sesión, Ghost valida las credenciales ingresadas (como el correo electrónico y la contraseña). Si las credenciales son incorrectas o faltan, el sistema muestra un mensaje de error, evitando el acceso no autorizado. Este proceso de validación garantiza que solo usuarios con permiso puedan acceder a las funciones administrativas y ayuda a mantener la seguridad del sitio.

### Escenarios de prueba


Escenario | Resultado esperado | Pasos
-- | -- | -- | 
Tratar de iniciar sesión con credenciales vacías | Se deben mostrar texto "Please fill out the form to sign in." Se debe cambiar el texto de del botón a "Retry" | 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email y un password vacio
 | | | 3. Presionar el botón Sign in
 | | | 4. Validar que se muestre el mensaje "Please fill out the form to sign in."
Tratar de iniciar sesión con email con formato invádido, y contraseña en formato válido| Se deben mostrar texto "Please fill out the form to sign in."  Se debe cambiar el texto de del botón a "Retry"| 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email con un formato invalido y password correcto
 | | | 3. Presionar el botón Sign in
 | | | 4. Validar que se muestre el mensaje "Please fill out the form to sign in."
Tratar de iniciar sesión con email con formato vádido, y contraseña en formato válido, pero usuario no registrado | Se deben mostrar texto "There is no user with that email address"  Se debe cambiar el texto de del botón a "Retry"| 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email con un formato valido no registrado y password correcto
 | | | 3. Presionar el botón Sign in
 | | | 4. Validar que se muestre el mensaje "There is no user with that email address"
Tratar de iniciar sesión con email registrado, y contraseña inválida | Se deben mostrar texto "Your password is incorrect"  Se debe cambiar el texto de del botón a "Retry"| 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email valido y un password incorrecto
 | | | 3. Presionar el botón Sign in
 | | | 4. Validar que se muestre el mensaje "Your password is incorrect"


## 2. Crear Post
**Descripción**: El usuario puede agregar un post a su catálogo de posts. Entre los elementos de un post están su título, su contenido en diferentes formatos (imágenes, videos), tags asociados y su autor entre otros.

### Escenarios de prueba
Escenario | Resultado esperado | Pasos
-- | -- |-- |
Crear un post con título vacío | Se debe crear un post con título de página "untitled" | 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar contenido 
 | | | 7. Volver a la sección posts
 | | | 8. Validar que el primer post de la lista tenga como título "Untitled"
Crear un post con título valido | Se debe crear un post con título de página valido| 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Volver a la sección posts
 | | | 8. Validar que el primer post de la lista tenga como título "Normal Title"  
Crear un post con url | Se debe visualizar en la configuración del post la url nueva asignada | 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Dar click en el botón Settings
 | | | 8. Cambiar la url por "url-new-post"
 | | | 9. Publicar el post
 | | | 10. Navegar a la url BasePath/url-new-post
 | | | 11. Validar que la pagina tenga el título "Normal Title"
Crear un post con tag | Se debe visualizar el tag en la configuración de los tags asignados al post | 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Dar click en el botón Settings
 | | | 8. Ingresar un nuevo tag "news"
 | | | 9. Publicar el post
 | | | 10. Navegar al post publicado
 | | | 11. Validar que el tag "news" este presente

## 3. Crear Página
**Descripción**: Permite al usuario crear páginas web con contenido estático o de larga duración, como páginas de información, acerca de nosotros, contacto, entre otras. A diferencia de las publicaciones de blog, estas páginas suelen ser accesibles desde menús y no aparecen en el flujo cronológico de contenido. Ghost proporciona una interfaz intuitiva para crearlas y editarlas, y ofrece flexibilidad para personalizar su diseño y estructura.
### Escenarios de prueba
Escenario | Resultado esperado  | Pasos
-- | -- |  -- | 
Crear página con fecha invalida | Debe aparecer mensaje de error: Invalid date format, must be YYYY-MM-DD | 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page 
 | | | 6. Dar click en el botón Settings
 | | | 7. Ingresar una fecha con un formato diferente a YYYY-MM-DD
 | | | 8. Validar que se muestre el mensaje de error "Invalid date format, must be YYYY-MM-DD "
Crear página sin autor | Debe aparecer mensaje de error:At least one author is required. |   1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page 
 | | | 6. Dar click en el botón Settings
 | | | 7. Eliminar el autor que aparece por defecto
 | | | 8. Validar que se muestre el mensaje de error "At least one author is required"
Crear página  sin título | Debe aparece con título Untitled el titulo de la página | 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page
 | | | 6. Ingresar contenido 
 | | | 7. Volver a la sección pages
 | | | 8. Validar que la primer pagina de la lista tenga como título "Untitled"  
Crear página con título valido | Debe aparecer en la lista de páginas la página creada con el título asignado| 1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Volver a la sección pages
 | | | 8. Validar que la primer pagina de la lista tenga como título "Normal Title"  

## 4. Modificar Post
**Descripción**: Permite al usuario modificar un post cambiando los valores de los elementos mencionados en la funcionalidad de crear post.   
### Escenarios de prueba
Escenario | Resultado esperado  | Pasos
-- | -- |  -- | 
Modificar autor (eliminarlo) después de crear un post| Debe aparecer un error que indica que no se puede modificar el post:At least one author is required.|1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección posts
 | | | 8. Seleccionar el ultimo post creado
 | | | 9. Dar click en el botón Settings
 | | | 10. Eliminar el autor
 | | | 11. Validar que se muestre el mensaje de error "At least one author is required"
Modificar el título de un post después de ser creado| El titulo de la página debe actualizarse al nuevo título del post|1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección posts
 | | | 8. Seleccionar el ultimo post creado
 | | | 9. Cambiar el título a "New Title"
 | | | 10. Publicar el post
 | | | 11. Navegar al nuevo post
 | | | 12.  Validar que se muestre el título "New Title"
Modificar la url del post después de ser creado | Se debe modificar la url asignada al post en la zona de configuración|1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección posts
 | | | 8. Seleccionar el ultimo post creado
 | | | 9. Cambiar la url
 | | | 10. Navegar a la url creada
 | | | 11.  Validar que se muestre correctamente el post
Modificar post con título largo después de ser creado | Debe aparecer error al dar clic en publicar: Validation failed: Title cannot be longer than 255 characters.|1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion posts
 | | | 5. Dar click en el botón New Post 
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección posts
 | | | 8. Seleccionar el ultimo post creado
 | | | 9. Cambiar el título a uno con más de 255 caracteres
 | | | 10. Validar que se muestre el mensaje de error "Validation failed: Title cannot be longer than 255 characters"

## 5. Modificar Página
**Descripción**: Permite a los usuarios modificar el contenido y el diseño de las páginas existentes, incluyendo texto, imágenes, enlaces y elementos multimedia. 
### Escenarios de prueba
Escenario | Resultado esperado  | Pasos
-- | -- | -- |
Modificar título de la pagina | Se debe modificar título de la pagina |1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección pages
 | | | 8. Seleccionar la ultima pagina creada
 | | | 9. Cambiar el título a "New Title"
 | | | 10. Publicar la pagina
 | | | 11. Navegar a la nueva pagina
 | | | 12.  Validar que se muestre el título "New Title"
Modificar la url de la pagina| Se debe modificar la url asignada a la pagina en la zona de configuración|1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección pages
 | | | 8. Seleccionar la ultima pagina creada
 | | | 9. Cambiar la url
 | | | 10. Navegar a la url creada
 | | | 11.  Validar que se muestre correctamente la pagina
Modificar pagina con titulo largo | Debe aparecer error al dar clic en publicar: Validation failed: Title cannot be longer than 255 characters.|1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección pages
 | | | 8. Seleccionar la ultima pagina creada
 | | | 9. Cambiar el título a uno con más de 255 caracteres
 | | | 10. Validar que se muestre el mensaje de error "Validation failed: Title cannot be longer than 255 characters"
Modificar autor (eliminarlo) | Debe aparecer error en la parte superior|1. Ingresar a la url de Ghost
 | | | 2. Ingresar un Email registrado y password correcto
 | | | 3. Presionar el botón Sign in 
 | | | 4. Navegar a la seccion pages
 | | | 5. Dar click en el botón New Page
 | | | 6. Ingresar el título "Normal Title"
 | | | 7. Regresar a la sección pagesla ultima pagina creado
 | | | 9. Cambiar el título a uno con más de 255 caracteres
 | | | 10. Validar que se muestre el mensaje de error "Validation failed: Title cannot be longer than 255 characters"
