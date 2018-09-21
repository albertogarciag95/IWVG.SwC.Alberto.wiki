# Práctica de Software Colaborativo

En esta práctica pondremos a prueba nuestra capacidad para colaborar en proyectos de software, tanto desde el punto de vista del arquitecto, como del equipo de programadores. A continuación se especifican las mejoras que se llevarán a cabo, y al final de la wiki, una serie de puntos que el programador deberá seguir para ejecutar su tarea correctamente.

## Descripción de las tareas a realizar:

### Issue #1:

**Ampliación de la clase `Point`.
Poder modificar las coordenadas**: Crear un método `setX()` y `setY()`, mas otro método `setPoint()`, que modifique ambas coordenadas.

Además, el programador deberá tener en cuenta [los siguientes aspectos:](https://github.com/albertogarciag95/IWVG.SwC.Alberto/wiki#importante)



### Issue #2:

**Ampliación de la clase `User`.
Presentar el nombre en mayúsculas**: para un usuario, poder pasar su nombre completo (nombre y apellidos) a mayúsculas.
Para ello implementar el método userNameToUpperCase().

Además el programador deberá tener en cuenta [los siguientes aspectos:](https://github.com/albertogarciag95/IWVG.SwC.Alberto/wiki#importante)



### Issue #3:

**Ampliación de la clase `DecimalCollection`.
Añadir el método `media()`**: Calculará y devolverá la media aritmética de los elementos de la colección.

Además el programador deberá tener en cuenta [los siguientes aspectos:](https://github.com/albertogarciag95/IWVG.SwC.Alberto/wiki#importante)



### Issue #4:

**Ampliación de la clase `Fraction`.
Incluir métodos `isPropia()`, `isImpropia()`**: Las fracciones propias son aquellas cuyo numerador es menor que el denominador, y las fracciones impropias el resto. Ambos métodos:
* Devolverán `true` si la fracción es propia o impropia, respectivamente.
* Devolverán `false` si la fracción no es propia ni impropia, respectivamente.

Además el programador deberá tener en cuenta [los siguientes aspectos:](https://github.com/albertogarciag95/IWVG.SwC.Alberto/wiki#importante)



### Issue #5:

**Ampliación de la clase `Fraction`:
Comparar fracciones**. Para cada fracción se podrán calcular las operaciones `isHigherThan()` y `isLowerThan()`. Ambas recibirán otra fracción como parámetro:
* `isHigherThan()` devolverá `true` si la fracción dada es **mayor** que la que recibimos como parámetro, y `false` si se da cualquier otro caso.
* `isLowerThan()` devolverá `true` si la fracción dada es **menor** que la que recibimos como parámetro, y `false` si se da cualquier otro caso.

Además el programador deberá tener en cuenta [los siguientes aspectos:](https://github.com/albertogarciag95/IWVG.SwC.Alberto/wiki#importante)



### Issue #6:

**Ampliación de la clase `Fraction`:
Incluir métodos `multiply()` y `divide()`**, que recibirán dos fracciones y harán dichas operaciones, devolviendo el resultado. Ambos métodos retornarán la fracción resultante. No olvidemos lo siguiente:
* Para dividir fracciones basta con calcular **el producto cruzado** de las mismas. El numerador resultante será = `numeradorF1 * denominadorF2`. El denominador resultante será = `denominadorF1 * numeradorF2`.
* Para multiplicar fracciones basta con multiplicar numeradores y denominadores de forma **lineal**.

Además el programador deberá tener en cuenta [los siguientes aspectos:](https://github.com/albertogarciag95/IWVG.SwC.Alberto/wiki#importante)


## Importante:

* **Calidad y claridad en el código**.
* **Pruebas unitarias que cubran toda la lógica las nuevas funcionalidades**.
* **Merge con la rama develop**.
* **Asegurar en cualquier caso el correcto despliegue en Travis CI**.

Y por supuesto, para cualquier duda que tengáis no dudéis en comunicaros conmigo a través de los tickets. ¡Buena suerte!

