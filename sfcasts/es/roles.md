# Roles de usuario

Profundicemos un poco más en los roles de usuario y en cómo se pueden usar para controlar el acceso
a diferentes partes de tu aplicación. Tenemos este enlace a nuestra página `/parts`,
que muestra un montón de piezas de naves espaciales. Vamos a restringir el acceso a esta página solo a los
capitanes de naves espaciales.

Lo primero es lo primero: tenemos que encontrar este controlador. En tu IDE, ve a
`src/Controller/PartController` y ve al método `index()`.

Aquí, si no son capitanes, queremos lanzar una excepción, concretamente
una excepción de acceso denegado.

## Proteger el controlador

Dentro, al principio, añade `if (!$this->isGranted('ROLE_CAPTAIN'))`.
Crear un rol es así de sencillo. No hace falta que lo registres en ningún sitio, ¡simplemente puedes
empezar a usarlo! El único requisito es que, para que se reconozca como un rol, debe empezar por `ROLE_`.

Dentro de ` `if``, escribe ` `throw $this->createAccessDeniedException('Only captains allowed!')``:

[[[ code('ad9767f3f7') ]]]

Este método, al igual que `isGranted()`, es otro ayudante que proviene de `AbstractController`.
Lanza la excepción correcta, que será capturada por el sistema de seguridad de Symfony y gestionada
adecuadamente.

## Comprobando nuestro trabajo

Ve a la aplicación en tu navegador y actualiza la página `/parts`. Vaya. Nos redirige a
la página `/login`. Esta es una característica de nuestro autenticador `form_login`. Cuando se lanza una excepción de acceso denegado
y el usuario no ha iniciado sesión, se te redirigirá a la página de inicio de sesión.
¡Qué guay!

Vale, pues inicia sesión con `picard@enterprise.space` y la contraseña `makeitso`. Mmm, seguimos en la
página`/login`... Estamos conectados porque veo el mensaje de cierre de sesión, pero esperaba que
nos redirigieran a la página que lanzó la excepción de acceso denegado... Otra característica genial
del autenticador `form_login`.

Abre el panel del perfilador y haz clic en «Buscar perfiles». Así verás todas las peticiones recientes.

Esta `POST` a `/login` fue cuando enviamos el formulario de inicio de sesión. Luego nos redirigieron a `/parts`, que
daba un error 403. Pero después, volvemos a estar en `/login`... Esperaba que me redirigieran a `/parts`,
pero no que luego me volvieran a redirigir a `/login`...

El problema aquí es Turbo. Está captando el envío del formulario y ve que la redirección es un error,
así que simplemente se queda en la página actual. No es la mejor experiencia...

## Ajustando el formulario de cierre de sesión

Aunque Turbo funciona bien con los formularios normales de Symfony, nuestro formulario de inicio de sesión no se gestiona de la misma forma.
Quiero que el usuario vea el error de acceso denegado para que entienda cuál es el problema.

Para solucionarlo, basta con desactivar Turbo para nuestro formulario de inicio de sesión. Primero, reinicia la sesión cerrando la sesión.

Ahora abre `templates/security/login.html.twig`... busca el elemento `<form>`... y añade el atributo
`data-turbo="false"`:

[[[ code('e52f1817a1') ]]]

## Probemos de nuevo el inicio de sesión

Vamos a intentarlo otra vez. Haz clic en «Piezas» e inicia sesión de nuevo como `picard@enterprise.space`...
`makeitso`. Y... ¡genial! Estamos en la página de piezas y vemos el error 403 de acceso denegado.

¡Esto es totalmente normal! Aunque Jean-Luc es capitán, su cuenta de usuario aún no tiene el
`ROLE_CAPTAIN` que estamos comprobando.

## `denyAccessUnlessGranted()`

Antes de asignarle este rol a su cuenta, veamos algunas formas alternativas de comprobar si tiene este rol.
En `PartController::index()`, podemos sustituir todo este bloque `if` por
`$this->denyAccessUnlessGranted('ROLE_CAPTAIN')`:

[[[ code('7e45e88255') ]]]

Este es otro helper que hace lo mismo que nuestra instrucción `if`. Podríamos
añadir aquí nuestro mensaje de error personalizado, pero veamos cómo queda el predeterminado.

Vuelve al navegador y actualiza la página... Sigue apareciendo un error 403, pero ahora nuestro mensaje es:

> Acceso denegado. El usuario no tiene `ROLE_CAPTAIN`.

La verdad es que este mensaje me gusta más, ya que explica el problema con mayor claridad. Recuerda que
estos mensajes personalizados nunca se muestran al usuario final. Son solo para nosotros, los desarrolladores,
para ayudarnos a entender el problema.

## `#[IsGranted]` Atributo de método

Como no hay ninguna lógica asociada al lanzamiento de la excepción de acceso denegado y queremos que todo el método esté protegido,
podemos eliminarlo por completo y usar un atributo de método. Encima del método, añade `#[IsGranted('ROLE_CAPTAIN')]`:

[[[ code('0f60ceeb12') ]]]

Ahora actualiza la página… el mismo error.

## `#[IsGranted]` Atributo de clase

Nuestro ` `PartController` ` solo tiene un método de acción, pero si tuviéramos varios métodos que requirieran todos el mismo rol, podríamos
mover el atributo al nivel de la clase:

[[[ code('cc4405f412') ]]]

Prueba eso… y actualiza la página otra vez… el mismo error. ¡Me encanta que el código de mi controlador sea limpio y sencillo!

## Panel «Security Profiler»

Para ver con más detalle lo que pasa entre bastidores, abre el panel del perfilador de seguridad y haz clic en la
pestaña «Decisión de acceso». La sección «Registro de decisiones de acceso» nos muestra todas las comprobaciones que se han realizado para esta
petición. Podemos ver que se realizó una comprobación para `ROLE_CAPTAIN` y que se denegó.

## Añadir el rol

¡Es hora de convertir oficialmente a Jean-Luc en capitán! Abre `src/Story/AppStory` y busca dónde creamos su usuario.
Añade `'roles' => ` y, en un array, `ROLE_CAPTAIN`:

[[[ code('d28a9583c1') ]]]

En tu terminal, vuelve a cargar los fixtures con:

```terminal
symfony console foundry:load-fixtures
```

Actualiza la página… nos hemos desconectado porque hemos actualizado los fixtures. Vuelve a iniciar sesión…

¡Genial, ya estamos dentro! Vuelve al panel del perfilador de seguridad. En primer lugar, comprueba la propiedad « `Roles` ».
Tenemos « `ROLE_CAPTAIN` » y « `ROLE_USER` ». Recuerda que en « `User::getRoles()` » tenemos una lógica que siempre añade
«`ROLE_USER` ». « `ROLE_CAPTAIN` » es dinámico, ya que se almacena en la base de datos.

Echa otro vistazo al registro de «Decisiones de acceso». ¡Ahora se ha concedido el acceso a `ROLE_CAPTAIN`!

Y también `ROLE_USER`... ¿Qué lo ha comprobado? Recuerda que en nuestra plantilla `base.html.twig` usamos
`is_granted('ROLE_USER')` para determinar si debemos mostrar el enlace de inicio de sesión o de cierre de sesión:

[[[ code('fcd4f2b349') ]]]

¡Este registro también muestra estas comprobaciones!

A continuación, veremos cómo se pueden heredar roles de otros roles.
