Mesa giratoria con una sierra que se regula en altura

# Glosario
* **App:** Aplicación desktop que va a servir los Cortes.
* **Bloque:** Bloque de goma espuma.
* **Corte:** Representa cómo se va a cortar un bloque de goma espuma, incluye la altura del bloque y la altura de los cortes que se le va a hacer.
* **Mesa:** Mesa giratoria donde se colocan los Bloques.

# Funcionalidad Basica
La Mesa puede estar vacía o tener Bloques.

1. Al comenzar la Mesa tiene que avanzar hasta que un detector (a una distancia de la sierra) detecta que hay presencia de un Bloque.
2. Se frena la Mesa
2. En ese momento se comunica con la App enviándole la altura del Bloque.
3. La maquina recibe la lista de cortes que debe realizar sobre el Bloque.
4. Verifica que las alturas de los cortes no sumen mas que la altura de Bloque.
5. Si está bien, posiciona la sierra a la altura del siguiente corte empezando de arriba hacia abajo.
6. Avanza la mesa hasta detectar el fin del Bloque.
7. Detiene la sierra y retrocede la mesa hasta detectar el comienzo del Bloque.
8. Sigue con el siguiente corte hasta que termina de cortar todo el Bloque.