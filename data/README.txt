Descripción de las columnas:

- [reporter]: variable que se reporta en la fila ("[xcor] of turtles" es la coordenada x; "[ycor] of turtles" es la coordenada y; "[heading] of turtles" es el ángulo de orientación*)
- [run number]: número de corrida (10 en total)
- max-cohere-turn, max-separate-turn, vision, minimum-separation, population, max-align-turn: parámetros del modelo (son los mismos valores para todas las corridas, en este caso son los valores por defecto del modelo)
- [step]: tiempo transcurrido en una corrida (las simulaciones se detienen en el tiempo 1000 y se registran cada 5 pasos por lo que hay 200 registros de tiempo para cada corrida)
- [0], [1], ..., [99]: ID del agente (100 agentes en total)

Las dimensiones del mundo de NetLogo [-35.5 a 35.5) en X y en Y y el mundo se enrrosca como un toro.

* En NetLogo 0° son las 12 hr, 90° las 3 hr, 180° las 6 hr y 270° las 9 hr.
