Dekker había propuesto en la primera mitad de la década de los 60 su algoritmo para arbitrar la entrada en una sección crítica, pero sufría de varios problemas prácticos.

En aquel momento Dijkstra estaba interesado en el diseño de un sistema operativo formado por procesos secuenciales cooperantes) y necesitaba algún mecanismo fiable (y eficiente) para dar soporte a esa cooperación que,
además, pudiera publicarse a los procesos de usuario.

Para eso, condensó las opciones de cooperación en el envío de señales entre procesos, de manera que un proceso pudiera quedar esperando la recepción de una señal especíñca. Esto constituyó una de las primeras formalizaciones de la programación concurrente (1965) que dio origen al concepto de semáforo.

Aunque más adelante veremos todas las implicaciones de este formalismo) como primera toma de contacto lo mejor es considerar a un semáforo como una estructura de datos que tiene dos elementos: un contador (número
natural)) y una cola de procesos. Se plantean únicamente tres Operaciones (todas atómicas) sobre un semáforo:

* Inicializar el contador con un valor no negativo (al definir el semáforo).
* Operación _**acquire()**_ (`wait()` o `P()`: se decrementa el contador. Si es negativo, se añade la hebra actual en la cola y se suspende.
* Operación _**release()**_ (signal() o `V()`: se incrementa el contador. Si el valor no es positivo, se despierta la siguiente hebra en la cola.

El contador de un semáforo indica el “número de slots libres para hacer uso de un recurso compartido” ( permite en terminología Java). Para controlar el acceso a una sección crítica se utilizan por tanto semáforos binarios, es
decir semáforos cuyos contadores se inicializan con 1. El uso de semáforos generales es útil, por ejemplo, para controlar el acceso a un conjunto de impresoras iguales.

La implementación de las operaciones de un semáforo se delegan en el sistema operativo (o en el motor de tiempo de ejecución del lenguaje)? que hará uso de alguna de las técnicas vistas hasta ahora (normalmente las soluciones
hardware).

En esta práctica vamos a hacer uso de un semáforo para conseguir exclusión mutua en la práctica 2.1.

* Haz una copia de la [práctica 2.3](https://github.com/ProgProcesosYServicios/Practicas-2/wiki/Pr%C3%A1ctica-03) y llámala Semaforos. Renombra la clase principal a ese mismo nombre.

* Sustituye el atributo _turno por uno de tipo Semaphore, inicializalo con el valor 1 y reparto justo.

`protected Semaphore _semaphore : new Semaphore(1 , true);`

* Modifca los metodos de entrada y salida de la sección crítica paran que utilicen los métodos `acquireUninterruptibly()` y `release ()` del semáforo. Podríamos utilizar también `acquire()`, pero puede generar
la excepción `InterruptedException` que tendríamos que procesar de alguna forma, y así lo evitamos.

* Prueba la práctica. ¿Funciona bien?

> Sí

La implementación del semáforo garantiza que sólo un proceso podrá tenerlo adquirido en un determinado momento (al ser binario)? y además si una hebra intenta conseguirlo cuando esta bloqueado, quedará suspendida sin consumir procesador. Por tanto) el programa funcionará correctamente.

Nuestro programa ahora mismo es demasiado rápido como para poder analizar los estados por los que atraviesan las hebras.

* Al principio del método sumaN() añade un `sleep()` para retrasar la ejecución un segundo. Esto hara inviable esperar a que el programa termine completamente, pero nos permitirá ver los estados de las he-
bras. Salvo en los momentos de “cambio”, la mayor parte del tiempo la hebra que haya adquirido el semáforo estará dormida (en el `sleep()`) y la otra estará suspendida a la espera de conseguir el semáforo.

* Utiliza `ps aux -L` para ver el estado de las hebras. Comprueba que están todas suspendidas (desde el punto de vista del sistema operativo).

* Usa jps y jstack para mirar el estado de las hebras desde el punto de vista de la JVM. O bien Hebrao o bien Hebra1 estara en estado `TIMED_WAITING` por el `sleep()`. La otra estará en `WAITING` por el semáforo.

* Usa VisualVM para ver la alternancia entre estados de las dos hebras.

A los semáforos que se utilizan de este modo se les suele conocer como _mutex_.
