# Teoría

Socializa es una plataforma para crear eventos basados en retos.

Para entender como funciona, explicamos los 4 conceptos más usados en detalle:

* Jugador: Los jugadores podemos dividirlos en 3 diferentes.

    * Jugador real: personas físicas que tendrán que buscar los retos y dentro de un evento.
    * Jugador IA: será un jugador ficticio que nos dará una pista, y en principio será estático.
    * Jugador Actor: será un jugador real pero que nos dará una pista y actuará como juador no
      ficticio que podrá moverse.

* Reto: elemento principal para crear un juego. Con muchos retos (dependientes o no entre ellas)
  definiremos un Juego.

* Juego: estará compuesto por un conjunto de retos y definirá una historia, misterio o lo que se
  nos ocurra.

* Evento: definimos un juego en un lugar y hora concretos, además asignaremos los retos a los
  diferentes jugadores (IA, Actor o/y real) y los colocaremos donde nos vengan bien (IA).

Después de estos conceptos, para jugar a un evento de esta plataforma, un jugador real podrá
apuntarse a un evento creado y jugarlo. Para resolver el evento, tendrá que buscar a los jugadores
que contengan los retos y dar con la solución. Puede que el evento no tenga solución, y que
simplemente se quiran dar unos puntos con retos o detalles para irlos recorriendo.


Con un ejemplo quizás se entienda mejor:

* Jugadores:
    
    * Ana (real)
    * Bernardo (real)
    * Carlos (IA)
    * David (IA)
    * Elena (actor)
    * Caja Fuerte (IA)

* Retos:
    
    * Reto 1: las claves del cofre del tesoro las tiene Elena, suele rondar por el parque X.
    * Reto 2: hola, solo recuerdo unos números, XXX y YYY, pero no se lo que significa.
    * Reto 3: la clave no te la diré tan fácilmente, pero podrás averiguarla fácilmente, es el primer número primo con 4 cifras.
    * Reto 4: Has encontrado una caja fuerte, aunque está protegida con un código de 4 cifras.
    * Reto 5: Has averiguado la solución, dentro encuentras 1.000.0001€

* Juego:
    * Título: la búsqueda del tesoro
    * Descripción: Se ha perdido una caja fuerte en tu ciudad, hay 3 personas que tiene información
      útil, el primero que encuentre la solución, se podrá llevar el contenido de la caja
    * Pregunta/Solución: ¿Qué hay dentro de la caja fuerte?/1.000.001 €

* Evento:
    * Será en un pueblo de Huelva el día 01/08/2017 a las 21:00 y terminará el 01/08/2017 a las
      22:00
    * Asignación de retos:
        * Carlos - Reto 1
        * David - Reto 2
        * Elena - Reto 3
        * Caja Fuerte - Reto 4 y Reto 5
    * A cada IA le asignaremos una posición
