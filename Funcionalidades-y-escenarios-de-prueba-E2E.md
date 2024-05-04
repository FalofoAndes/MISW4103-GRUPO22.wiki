# Funcionalidades

## Login

**Descripción**: El usuario puede agregar un post a su catálogo de posts. Entre los elementos de un post están su título, su contenido en diferentes formatos (imágenes, videos), tags asociados y su autor entre otros.

### Escenarios de prueba


Escenario | Resultado esperado | Resultado esperado
-- | -- | --
Tratar de iniciar sesión con credenciales vacías | Se deben mostrar texto "Please fill out the form to sign in." | Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email con formato invádido, y contraseña en formato válido | Se deben mostrar texto "Please fill out the form to sign in." | Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email con formato vádido, y contraseña en formato válido, pero usuario no registrado | Se deben mostrar texto "There is no user with that email address" | Se debe cambiar el texto de del botón a "Retry"
Tratar de iniciar sesión con email registrado, y contraseña inválida | Se deben mostrar texto "Your password is incorrect" | Se debe cambiar el texto de del botón a "Retry"




## Crear Post
## Crear Página
## Modificar Post
## Modificar Página