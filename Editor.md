# Editor

Si ya sabemos la [teoría](Teoria), pongámonos a crear nuestro primer Evento. Para ello, lo primero
que tenemos que hacer será crear nuestro juego.

## Crear un juego

* Entramos [aquí](http://socializa.wadobo.com/editor/) y pulsamos en **Nuevo juego**

* Necesitamos un nombre y una descripción
* Players view other player: este botón sirve para permitir que los jugadores se vean entre ellos o
  no se vean. Dependiendo del tipo de Juego que queramos, lo permitiremos o no. Si los jugadores
  reales no tienen que interactuar entre ellos, podemos ponerlo en OFF; en el caso de que tengan
  interactuar entre ellos, lo ponemos en ON.
* Definir la solución: aquí crearemos las preguntas que tendremos que responder para completar el
  Juego. Hay dos tipos:
    * text: donde tras la pregunta nos mostrará un campo de texto y tendremos que escribir nosotros
      la solución.
    * option: donde añadiremos opciones y tendremos que elegir entre una de esas opciones.
* Retos: para definir un nuevo Reto pulsaremos el botón **Add new challenge**. El reto tiene un
  nombre, una descripción y una posible dependencia o hijo.
    * Dependencia:  Si un reto depende de otro, se necesitará su depedencia para resolver.
    Por ejemplo, si el reto1 depende del reto2, hasta que el reto2 no se encuentre, el reto1 no podrá resolverse.
    Para crear una dependencia podemos hacerlo desde la descripción del Reto seleccionando de quien
    depende, o pinchando con el botón izquierdo encima del reto en el grafo y seleccioando quien
    necesitará la dependencia del primer reto seleccionado.
    * Hijo: Si un reto tiene un hijo, quiere decir que ese padre debe de tener una pregunta definida
      para que al resolverla, demos la pista hija.
      Por ejemplo, una persona te dice que si resuelve la ecuación x - 2 = 4, te dará uns pista.
      Para crear un hijo hacemos click con el botón derecho encima de un reto del grafo (padre), y
      seleccionamos otro reto (hijo).

NOTA: Podemos jugar con las dependencias y las personas reales para conseguir que existan diferentes
roles, y que cada jugador real, consiga diferentes respuestas. Para ello crearemos un Reto que
asignaremos a cada jugador real que sea el Reto rol, y del cual dependerá las respuestas de los
demás jugadores. Así podemos conseguir que el jugador1, consiga pistas que el jugador2 no podrá, y
viceversa.


## Crear un evento

* Entramos [aquí](http://socializa.wadobo.com/editor/) y pulsamos en **Nuevo evento**

* Rellenamos los campos que nos piden, nombre, precio, max players, etc.
    * Vision distance es la distancia que tendrás para poder ver a otros jugadores en el mapa
    * Interaction distance es la distancia a la que podrás interactuar con los demás jugadores. Esta
      distancia tiene que ser menor o igual a la distancia de visión, ya que sino vemos a los
      jugadores, no podremos interactuar con ellos. La recomendación es que sea de unos 10-15 metros
      aproximadamente, para que los jugadores tengan que moverse cerca de donde esté el personaje.
    * Start date y End date son las fechas de comienzo y fin del evento.

* Seleccionamos un juego para crear este evento, una vez seleccionado, nos abrirá un mapa donde
  tenemos que hacer dos cosas:
    * Icono arriba derecha (pentágono): servirá para añadir un polígono en el mapa que será el lugar
      donde se desarrollará el evento.
    * Icono arriba derecha (marcador mapa): servirá para añadir nuevos jugadores en puntos concretos.
* Una vez añadida la zona y los jugadores que necesitemos, tendremos que asignar las diferentes
  pistas a estos jugadores, arrastrando desde la columna Clues a la columna Players. Por ahora, dejaremos todos los jugadores con position, ya que IA y actor están pendientes de funcionar. Podemos asignarle varias Clues a cada jugador.
* Una vez hecho todo esto, guardamos, y el evento debería de aparecer en la lista de eventos en el
  juego. Si todavía no tienes el juego, puedes descargarlo desde [aquí](https://play.google.com/store/apps/details?id=com.wadobo.socializa)


