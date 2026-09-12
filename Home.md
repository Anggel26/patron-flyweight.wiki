# Patrón Flyweight: pingüinos Gunter

Este proyecto compara dos formas de manejar una gran cantidad de objetos parecidos entre sí: creando un objeto completo por cada uno, o compartiendo la parte que se repite entre todos y guardando aparte solo lo que cambia. La comparación se hace simulando 100,000 pingüinos llamados "Gunter", que solo pueden ser de dos tipos: "Normal" o "With hat".

## MemoryDisplay

Esta clase no tiene nada que ver con la lógica del patrón en sí, es solo una herramienta para medir memoria. El método `getUsedMemoryMB()` toma el objeto `Runtime` de Java, que da acceso a información del entorno de ejecución, y antes de medir nada llama a `System.gc()` para pedirle al recolector de basura que limpie la memoria que ya no se está usando. Como el `gc()` no es instantáneo, se agrega un `Thread.sleep(100)` para darle un pequeño margen de tiempo antes de tomar la medición. Después de eso, se calcula la memoria usada restando la memoria libre (`freeMemory()`) del total reservado por la JVM (`totalMemory()`), y ese resultado se convierte de bytes a megabytes dividiendo entre 1024 dos veces. Esta clase se usa igual en ambos experimentos, antes y después de crear los objetos, para poder comparar cuánto subió el consumo de memoria en cada caso.

## Versión sin Flyweight (paquete `withoutflyweight`)

Aquí la clase `CompleteGunter` mete todo en el mismo objeto: el tipo, el sonido y también la posición (x, y). No hay ninguna separación entre lo que se repite y lo que es único de cada pingüino, así que cada instancia carga con toda la información aunque gran parte de ella (tipo y sonido) sea idéntica a la de miles de otros pingüinos. El método `activate()` simplemente imprime el sonido, el tipo y la posición usando los datos que el propio objeto ya tiene guardados.

En el `Main` de este paquete, el bucle principal recorre 100,000 iteraciones y en cada una decide el tipo del pingüinos alternando entre "Normal" y "With hat" según si el índice es par o impar, genera una posición aleatoria con `Random`, y crea un `CompleteGunter` nuevo desde cero con `new CompleteGunter(...)`, guardándolo en una lista. No hay ningún mecanismo que revise si ya existe un pingüino de ese tipo: cada vuelta del bucle es un objeto completamente independiente en memoria. Luego se activan solo los dos primeros para no llenar la consola, y al final se imprime cuánta memoria se consumió comparando la medición de antes y después de crear los 100,000 objetos.

## Versión con Flyweight (paquete `withflyweight`)

Acá el diseño se separa en tres responsabilidades distintas. La clase `Gunter` solo guarda lo que es común entre pingüino del mismo tipo: el `type` que recibe por constructor y el `sound`, que siempre se fija como "Wenk" sin importar el tipo. Su método `makeSound(x, y)` no guarda ninguna posición propia, la recibe como parámetro cada vez que se llama, precisamente porque ese dato cambia por penguino y no le pertenece al objeto compartido.

`GunterFactory` es la pieza que hace posible la reutilización. Internamente mantiene un `Map<String, Gunter>` donde la llave es el tipo de pingüino. En `getGunter(type)`, primero busca si ya existe un `Gunter` guardado para ese tipo; si no existe (`gunter == null`), recién ahí lo crea con `new Gunter(type)` y lo guarda en el mapa para la próxima vez. Si ya existe, simplemente devuelve la instancia que ya estaba ahí. Esto significa que sin importar si se piden cien o cien mil pingüinos "Normal", solo se va a crear un único objeto `Gunter` de tipo "Normal" en toda la ejecución. El método `getCreatedFlyweightsCount()` solo devuelve cuántas entradas tiene ese mapa, es decir, cuántos objetos compartidos distintos se llegaron a crear en total.

`GunterPosition` es la parte que sí es única por pingüino: guarda su `x`, su `y`, y una referencia al `Gunter` compartido que le corresponde (no una copia, sino el mismo objeto que devuelve la fábrica). Su método `activate()` simplemente le pide a ese `Gunter` compartido que haga sonido, pasándole su propia posición como parámetro.

En el `Main` de este paquete, el bucle también recorre 100,000 veces, decide el tipo igual que en la otra versión y genera una posición aleatoria, pero en vez de crear un `Gunter` nuevo cada vez, le pide el objeto a `factory.getGunter(type)`. Esa llamada solo va a crear un objeto real las primeras dos veces (una por cada tipo distinto), y las 99,998 veces restantes va a reutilizar los mismos dos objetos ya creados. Lo único que se crea de forma individual por cada vuelta del bucle es un `GunterPosition`, que es un objeto mucho más liviano porque solo guarda dos números y una referencia.

## Comparando los resultados

Al final, ambos `Main` imprimen la memoria usada antes y después de crear los objetos, además de cuántos "objetos pesados" se llegaron a crear realmente. En la versión sin Flyweight ese número siempre va a ser igual a la cantidad total de pingüinos simulados, porque cada uno es independiente. En la versión con Flyweight, ese número se queda fijo en la cantidad de tipos distintos que existan (en este caso dos), sin importar si se simulan cien, mil o cien mil pingüinos. Esa diferencia es justamente lo que se refleja en el consumo de memoria: la versión con Flyweight debería mostrar un número bastante menor en "Memory consumed" comparado con la versión sin Flyweight, aunque ambas estén simulando exactamente la misma cantidad de pinguïinos.

## Diagrama UML 
<img width="725" height="449" alt="image" src="https://github.com/user-attachments/assets/72d5da8f-ca80-4923-a3a6-dddd10586ecf" />

