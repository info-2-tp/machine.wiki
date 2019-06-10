Mesa giratoria con una sierra que se regula en altura

# Glosario
* **App:** Aplicación desktop que va a servir los Cortes.
* **Bloque:** Bloque de goma espuma.
* **Mesa:** Mesa giratoria donde se colocan los Bloques.
* **Placa:** Son las hojas que van a surgir a partir de los cortes del bloque, es el producto final, tienen como característica la altura.

# Consideraciones
* En cada carga los bloques tienen que ser todos del mismo tamaño, de lo contrario se podría informar de un error, prendiendo un led de error y o mostrando en el display el error.
* Los bloques pueden ser de cualquier tamaño, siempre y cuando todos sean del mismo tamaño. Ejemplo de caso, con un bloque de 1 metro, se piden placas de 10cm, se realizan los cortes y queda de remanente un bloque de 70cm, ese bloque puede utilizarse para cortes posteriores.

# Funcionalidad Basica
La Mesa puede estar vacía o tener Bloques.

0. La mesa se encuentra lista, con el led de lista para recibir bloques encendido.
1. El operario carga los bloques y presiona el botón de comenzar.
2. La mesa comienza a girar siempre en el puto de partida. 
3. Avanza hasta que detecta el primer bloque y calcula la altura con un sensor de ultrasonido.
4. Sigue avanzando hasta que da una vuelta completa (hay un sensor que detecta cuando la mesa da una vuelta completa, preguntar a Cristian).
5. En ese momento el sensor ultrasónico detecto varios cambios de distancias, con eso se calcula la cantidad de bloques que hay en la mesa.
6. Se envía a la App la altura de los bloques (todos deben tener la misma altura) y la cantidad de bloques.
7. Recibe de la app la cantidad de cortes que tiene que hacer y la altura, por ejemplo, si puede ser {4, 100} es decir 4 cortes de 100 milímetros.
8. En cada vuelta de la mesa, posiciona la sierra en la altura del siguiente corte, siguiendo el ejemplo, en la primer vuelta va a posicionar la sierra en la altura 900mm (si el bloque es de un metro), en la siguiente vuelta en la altura 800mm, y así hasta que hacer los 4 cortes.
9. Al termina las 4 vueltas le envía un ACK (acknowledge).
10. Se prende el led de lista para la siguiente carga de bloques y la maquina se para.
11. Comienza todo el ciclo nuevamente.