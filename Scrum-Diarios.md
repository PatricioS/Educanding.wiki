DIA 8/11/2017 
en que se trabajo ayer ?
....................................................................................................................................................................
en que se va a trabajar hoy ?
........................................................................................................................................................
que problemas tuvimos ?
.............................................................................................................................................................................
DIA 10/11/2017
Se trabajo en la vista de la pagina , usamos una plantilla para tener una linea base en lo visual y creamos los modelos de pregunta,respuesta y comentario y sus respectivos controladores.
.............................................................................................................................................................................
Dia 13/11/2017 
Se trabajo en la gema devise y como poder usarla para la historia de usuario del Registro y cuando usuario quiere loguearse ,tuvimos algunos problemas en tratar de entender como se usaba la gema y poder aprovecharla .Se va querer tratar de avanzar en el proyecto con las historias de usuario de Registro y una vez completada Iniciar Sesion y Cerrar Sesion. 
.............................................................................................................................................................................
Dia 14/11/2017
Se dio por finalizado las historias de usuario del Registro , Iniciar Sesion y Cerrar Sesion ;tuvimos algunos conflictos con las vistas que no coincidian en la pagina  y ahora se va a trabajar en las proximas historias de usuario que son el Crear Pregunta , Ver Pregunta y Ver Listado de Preguntas.
.............................................................................................................................................................................
Dia 15/11/2017
Se concreto la funcionabilidad del Crear Pregunta , Ver y el Listado ; tuvimos que complementar haciendo con un scaffold para que nos creara ciertas funcionabilidades y nosotros lo adaptamos a lo que se necesitabamos.Tuvimos problemas en el alineamiento de formularios .
en el dia 16/11 se terminaran la historias de usuario de Responder a un Post y luego se subira a heroku y nos quedaran pendientes las historias de usuario : Comentar una Pregunta, una Respuesta y Votar.
.............................................................................................................................................................................

Dia 16/11/2017
Se realizo las historia de usuario de Responder un Post y se subio a Heroku.Tuvimos problemas en poner el dominio del host y subir la pagina ala web.
.............................................................................................................................................................................

Dia 21/11/2017 
Se realizo una mejora en la vista de las preguntas y respuestas, y se comenzo a trabajar en la parte de comentarios.
.............................................................................................................................................................................

Dia 22/11/2017
Se solucionaron problemas que se presentaban en el registro como el guardado de los parametros adicionales (nombre, apellido, facultad, puntaje) y la funcionalidad del campo de Nombre y Apellido que debian contener datos. Ademas se solucionó un error en el inicio de la pagina en el cual no mostraba la imagen en la barra de navegación.
Se tuvo un problema en el cual se trabajaba con SQLITE en el Localhost:3000 y POSTGRES en la app de Heroku, el cual se soluciono trabajando con Postgres en ambos lados.
.............................................................................................................................................................................

Dia 26/11/2017
Se realizo la implementacion de la funcionalidad del Comentar Pregunta y el Comentar Respuesta. Se tuvo un problema con las rutas y con los parametros de las funcionalidades.
.............................................................................................................................................................................

Dia 27/11/2017
Se implemento la funcionalidad de Votar Pregunta, Respuesta y comentarios; y se tuvo un problema con las referencias de los votos con los usuarios que ya hayan votado. 
.............................................................................................................................................................................

Dia 29/11/2017
Se implemento la funcionalidad de añadir etiquetas predefinidas a las preguntas, junto con la posibilidad de filtrar aquellas preguntas que contengan dichas etiquetas. Se tuvo un problema en cuanto a la creacion de la pregunta cuando no se seleccionaba ninguna etiqueta pero se pudo resolver.
.............................................................................................................................................................................

Día 2/12/2017
Se realizo la implementación de editar de una pregunta, se agrego también visitas a la pregunta y ahora se muestra el numero de visitas en la vista de la pregunta. Hubo problemas con editar una pregunta, esto era por cuestion de que el editar involucraba poder seleccionar otras etiquetas, y esto era la parte sensible donde el software necesitaba mayor atención para no dar error ya que requiere las validaciones de estas etiquetas.
.............................................................................................................................................................................

Dia 6/12/2017
Se implemento el Ver Perfil, se finalizo eliminar pregunta respuesta y comentario, el problema que se tuvo con Ver Perfil, fue que este involucraba a la gema divise, se tuvieron que realizar cambios adicionales a los acostumbrados para que Ver Perfil funcione de manera correcta.
.............................................................................................................................................................................

Día 7/12/2017
Se mejoraron varias vistas, ahora la facultad esta bien referenciada por los usuarios y preguntas, ahora si un usuario no tiene una facultad, cuando realice una pregunta , se le pedirá que escoja entre las facultades existentes. Lo próximo a realizar serán los permisos y cambio de facultad en el usuario. Se tuvieron problemas con referencia del usuario a la facultad, por el tema que se uso la gema Devise para realizar el usuario, se tuvo que entender como trabajaba esta gema y como hacer para agregar dicha referencia.
.............................................................................................................................................................................

Día 8/12/2017
Se implemento el borrado lógico de etiquetas pedido por el cliente, ahora las etiquetas que se hayan borrado pero aun tengan preguntas se mostraran de color rojo, también se finalizo la funcionalidad "editar" el usuario, ahora el usuario podrá cambiar sus datos personales incluyendo la facultad, también podrá cambiar su contraseña. Se tuvo nuevamente problemas con el usuario por el mismo inconveniente que tuvimos anteriormente, el usuario involucra la gema Devise, se investigo sobre el tema y se pudo completar con éxito la funcionalidad editar el usuario.
.............................................................................................................................................................................

Día 9/12/2017
Se realizaron los permisos con respecto a la tabla de funcionalidades, la búsqueda de preguntas, la elección de mejor respuesta por parte del que realizo la pregunta, ver preguntas con menos respuestas y ver facultades con mas preguntas. Lo siguiente a realizar sera trabajar en la vista para tener una mejor interfaz. Se tuvieron problemas al realizar la búsqueda de preguntas ya que no se sabia como hacerlo en primera instancia, se tuvo que investigar sobre el tema.
.............................................................................................................................................................................

Día 12/12/2017
Se mejoraron las vistas, se adhirió mas información a la vista, se preguntaron dudas con respecto a varias funcionalidades al cliente y se corrigieron varias implementaciones que se habían entendido de forma errónea. Se harán tests de funcionamientos del software para detectar posibles errores, si surge alguna duda del funcionamiento del software se preguntara al cliente.
.............................................................................................................................................................................