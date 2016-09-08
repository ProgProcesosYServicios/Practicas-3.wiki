# Práctica 3.3: Productores-consumidores con espera activa

En la práctica 3.2, tanto el productor como el consumidor hacen uso de la excepción generada por la cola para averiguar cuando no se ha podido realizar la Operación, y reintentarlo.

Esto no es más que una “espera activa” encubierta, pues tanto el productor como el consumidor están esperando a que vuelva a haber hueco en la cola, o haya algo que consumir, respectivamente.

Para intentar eliminar esa espera activa, el primer paso es hacerla explícita. En lugar de tenerla oculta dentro de la captura de la excepción, vamos a modiñcar el programa para que no intentemos añadir un elemento hasta
que no estemos seguros de que hay hueco, o no intentemos extraerlo hasta que no sepamos que hay algo. En esta práctica _seguiremos haciendo espera activa_; pero nos servirá como punto de partida para intentar eliminarla.

1.- Haz una copia del proyecto de la práctica 3.2 y cambiale el nombre por ProductorConsumidorEsperaActiva. Ponle el mismo nombre a la clase principal.

2.- En el productor, elimina la captura de la excepción y toda la infraestructura para reintentar una inserción. En su lugar, haz una espera activa para no intentar añadir un elemento si no hay hueco. El código ahora queda mucho más sencillo:

```
	@Override
	public void run() {
		int i = 0; // Último número generado.
		boolean reintentar = false;

		while (true) {
			while (_buffer.estaLlena())
				System.out.println("L");

			_buffer.pon(i);

		}
	} // run
```
3.- En el consumidor, modifica el bucle de una manera similar. Añade la espera activa de manera explícita y elimina la captura de la excepción, que no debería saltar nunca:

```
	@Override
	public void run() {
		int anterior = 0;
		int nuevo;
		while (true) {
			while(_buffer.vacia())
				System.out.print("V"); // Vacío
			
			nuevo = _buffer.quita();	

			if ((nuevo % 1000) == 0)
				System.out.println(" " + nuevo);
			if (anterior != (nuevo - 1)) {
				System.out.println("¡¡¡NOS HEMOS SALTADO UNO!!!");
				System.exit(1);
			}
			anterior = nuevo;
		} // while
	} // run
```

4.- Ejecuta el programa, tanto en multiprocesador como en un monoprocesador (con taskset o start /affinity) y observa el resultado. ¿Funciona? ¿Notas algo peculiar?

5.- La espera activa genera “mucho ruido” con las L y las V y es difícil conseguir que el programa avance deprisa. Para paliarlo, modifica el tamaño del buffer de la cola circular a 16.000 elementos. Eso dismi-
nuye las posibilidades de que haya que hacer espera en ambas hebras. Ejecuta el programa durante un rato para comprobar que se generan muchos más números y, aparentemente, el programa concurrente es correcto.

Que en una ejecución el programa parezca funcionar no significa necesariamente que sea correcto; puede ser, simplemente, que estamos teniendo suerte porque la condición de carrera es improbable que aparezca de mane-
ra perjudicial (y quizá salga a la luz en el peor momento). Merece la pena reflexionar acerca de dos cuestiones a la vista de este código:

1.- Ya vimos que los métodos `vacia()`y `estaLlena()` no bloqueaban el semáforo del _buffer_. Ahora que se utilizan ambos como antesala a la llamada a`quita()` y a `pon()`. ¿Sigues pensando que es una decisión correcta?

2.- Qué ocurriría si hubiera más de un productor o más de un consumidor?

Gracias a que vacia() y estaLlena() solo leen un atributo, y que ese atributo sólo se modifica una vez en los métodos pon() y quíta() no es necesario llamarlos en exclusión mútua sobre la cola. Sin embargo, la existencia
de múltiples productores 0 múltiples consumidores ocasiona condiciones de carrera. Desde que un productor comprueba que tiene hueco para añadir un elemento nuevo hasta que lo añade pasa un tiempo durante el cual la
condición _podría cambiar_.

Para resolverlo una opción sería usar un semáforo más, compartido entre el productor y el consumidor, que se adquiriera antes de entrar en la espera activa y se liberara tras añadir o eliminar el elemento. ¿Funcionaría?

