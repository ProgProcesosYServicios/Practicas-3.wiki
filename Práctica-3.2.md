# Práctica 3.2: Productores-consumidores insistentes

El problema de los productores-consumidores es clásico en la programación concurrente. Consiste en sincronizar a un grupo de hebras _productoras_ de datos, que depositan los valores producidos dentro de una _cola de tamaño_
finito, del que, simultáneamente, otro grupo de hebras _consumidoras de datos_ extraen los valores para utilizarlos.

Con este problema debe lidiar, por ejemplo, el sistema operativo cuando se conectan dos procesos a través de un pipe (tubería o cauce) como en: 

```$ cat miFichero I more```

En esta primera versión, crearemos una clase _ColaConLímite_ que implementará la cola circular soportando un almacenamiento máximo de 16 valores. Los métodos para añadir y eliminar valores los llamaremos `pon()` y
`quita()`. Si `pon()` no puede añadir el valor porque la cola está llena, o si `quita()` no puede devolver un valor porque esta vacía) ambos generaran una excepción.

1.- Crea un nuevo proyecto y llamalo `ProductorConsumidor1nsistentes`. Crea una nueva clase con el mismo nombre.

3.- Crea la clase ColaConLimite y programala.

```
class ColaConLimite {

	/**
	 * Añade un elemento nuevo en la cola.
	 * 
	 * @param v Valor a añadir.
	 * @throws RuntimeException si no hay hueco para añadir el elemento.
	 */
	public void pon(int v) {

		if (_numElemns == TAM_BUFFER)
			// Por comodidad, generamos una RuntimeException. Sería
			// mejor hacer una excepción propia.
			throw new RuntimeException("No hay hueco");
		// Punto crítico para múltiples productores.
		_valores[_poner] = v;
		_poner = (_poner + 1) % TAM_BUFFER;
		++_numElemns; // Crítico entre productores y consumidores

	} // pon

public int quita() {

		if (_numElemns == 0)
			// Por comodidad, generamos una RuntimeException. Sería
			// mejor hacer una excepción propia.
			throw new RuntimeException("No hay nada que quitar");
		// Punto crítico para múltiples consumidores.
		--_numElemns;  // Crítico entre productores y consumidores
		int indiceDevolver = _quitar;
		_quitar = (_quitar + 1) % TAM_BUFFER;
		return _valores[indiceDevolver];

	} // quita

	public boolean vacia() {

		return _numElemns == 0;

	} // estaVacia

```

3.- Implementa un _productor_ como una clase `Runnable`, que reciba en el constructor una instancia de la clase anterior, que será compartida con el _consumidor_. En su método `run()` produce" el siguiente elemento y lo intenta añadir en el _buffer_. Los elementos que se producen son todos los números empezando por el 1 y subiendo de uno en uno en un bucle infinito. si al añadir un elemento en la cola no queda hueco, `pon()` acabará con una excepción. En ese caso, el productor reintentará la inserción hasta consguirlo. Para ver la evolucion del programa, en ese caso escribirá además una L (de Lleno)

```
class Productor implements Runnable {


	Productor(ColaConLimite buffer) {
		_buffer = buffer;
	} // Constructor

	//------------------------------------------------

	@Override
	public void run() {
		int i = 0;
		boolean reintentar = false;
		
		while(true) {
			if (!reintentar)
			++i;

			reintentar = false; 
			                   
			try {
				_buffer.pon(i);
			}
			catch(Exception e) {
					
				System.out.print("L"); // lleno
				reintentar = true;
			}				
		}
	} // run
	
	private ColaConLimite _buffer;

} // class Productor
``` 

4.- Implementa un _consumidor_ de manera similar, como una clase que siga el interfaz ` Runnable``y que reciba en el constructor una instancia de la `ColaConLimite` compartida con el _productor_. En su método `run()` entra en un bucle infinito y  extrae continuamente de la cola el siguiente elemento. Para mostrar la evolución, escribiremos uno de cada mil números (en realidad, los números extraídos que sean divisibles por 1000). Además, detectaremos la excepción generada por `quita(), en cuyo caso escribiremos una `V` (de Vacío).

Como ahora veremos, en el programa principal lanzaremos únicamente un produtor y un consumidor. Aprovechando este conocimiento en el consumidor añadimos una comprobación para validar que recibimos todos los números consecutivos. De esa forma comrpobamos si la concurrencia está funcionando bien ( al menos aparentemente, en la ejecución actual).

```
class Consumidor implements Runnable {
	

	private ColaConLimite _buffer;
	
	Consumidor(ColaConLimite buffer) {
		
		_buffer = buffer;
		
	} // Constructor

	//------------------------------------------------

	
	@Override
	public void run() {
		// Para comprobar la corrección (aparente al menos) de
		// la concurrencia comprobamos que los números que
		// vamos sacando de la cola son los esperados.
		int anterior = 0;
		int nuevo;
		while(true) {			
			try {
				nuevo = _buffer.quita();
			}
			catch(Exception e) {
				// No hay nada que coger. Repetimos el bucle.
				System.out.print("V"); // Vacío
				continue;
			}
			//_dc.mutex.release();
			// Escribimos uno de cada 1000 números para no
			// escribir demasiado.
			if ((nuevo % 1000) == 0)
				System.out.println(" " + nuevo);
			// Comprobamos que estamos recibiendo todos
			// los números y que no repetimos.
			if (anterior != (nuevo - 1)) {
				System.out.println("¡¡¡NOS HEMOS SALTADO UNO!!!");
				System.exit(1);
			}
			anterior = nuevo;
		} // while
	} // run



} // class Consumidor

```


5.- Por último, en el programa principal lanzamos una hebra de cada tipo y terminamos:

```
public class ProductorConsumidorInsistentes {

	
	public static void main(String[] args) {
		ColaConLimite buffer = new ColaConLimite();
		
		Productor p = new Productor(buffer);
		Consumidor c = new Consumidor(buffer);

		new Thread(p, "Productor").start();
		new Thread(c, "Consumidor").start();

	} // main

} // class ProductorConsumidorInsistentes
```

6.- Qué conclusiones sacas sobre la implementación de `ColaConLimite` para un uso concurrente de productores y consumidores? Ejecuta el programa para ver si el resultado coincide con ellas.

> Al cabo de un rato se ha saltado uno, esto es debido a que comparten el número de elementos.

El _buffer_ o, más exactemente, sus atributos deben utilizarse _en exlusión mutua_ para evitar situaciones de carrera. Eso significa que los métodos `pon()` y `quita()` deben encerrarse en _secciones críticas_. Al igual que hicimos en la práctica 3.1. utilizaremos un semáforo para conseguirlo.

Para eso, tenemos dos opciones:

1.- Hacer que los productores y consumidores compartan la cola circular _y el semáforo_, y forzarlas a recordar que tienen que utilizarlo para crear las secciones críticas

2.- Hacer que sea la propia `ColaConLimite` quien guarde el semáforo y asuma la responsabilidad de usar sus atributos en exclusión mutua.

Como los semáforos y el problema de los productores/consumidores son anteriores a la orientación a objetos, históricamente se utiliza la primera opción. Peor por simplicidad para inicializarlo con un 1 y reparto justo.

1.- Añade en la clase `ColaConLimite` un nuevo atributo con el semáforo. Llama al constructor para iniciarlizarlo con un 1 y reparto justo.

``Semaphore _mutex = new Semaphore (1,true);``

2.- Modifica el método `pon()` para adquirir el semáforo como primera instrucción, y liberarlo al final:
```
	public void pon(int v) {
		_mutex.acquireUninterruptibly();
		// [ ..Código original..]
		_mutex.release();
	} // pon
```
3.- Modifica el método `quita()^ para hacer lo mismo. Por culpa del `return` ahora es un poco más incómodo.

```
	public int quita() {
		_mutex.acquireUninterruptibly();
		if (_numElemns == 0)
			// Por comodidad, generamos una RuntimeException. Sería
			// mejor hacer una excepción propia.
			throw new RuntimeException("No hay nada que quitar");
		// Punto crítico para múltiples consumidores.
		--_numElemns;  // Crítico entre productores y consumidores
		int indiceDevolver = _quitar;
		_quitar = (_quitar + 1) % TAM_BUFFER;
		_mutex.release();
		return _valores[indiceDevolver];

	} // quita
```
4.- Ejecuta de nuevo el programa. ¿Funciona bien?

> No, imprime L y se ha parado

5.- Es muy probable que el progama se haya detenido y no se generen más números. Utiliza `jps`y `jstack` para  ver el estado de la hebra productora y consumidora. Comprueba que _ambas_ están esperando a adquirir el semáforo ¿Como es posible?

Cuando se programa con semáforos _hay que se muy cuidadoso_. Como seguramente hayas descubierto, el problema está en que tanto `pon()` como `quita()`puedan terminar preciditadamente generando una excepción, _olvidando liberar el semáforo_.

Para solucionarlo, podemos modificar ambos métodos y llamar al método `release()` del semáforo antes de hacer el `throw`. Una solución más elegante (y menos propensa a fallos) es utilizar un bloque `try-finally`. el compilador de Java (y la máquina virtual) garantizan que el bloque `finally` se ejcutará _siempre_, independientemente del modo en el que el flujo de ejecución haya salido del `try`.

1.- Modifica de nuevo el código del método `pon()`, y garantiza que el semáforo es liberado en todos los casos.

```
	public void pon(int v) {
		_mutex.acquireUninterruptibly();

		try {
		// [ Código original ...]
		}
		finally{
		  _mutex.release();
		}

		
	} // pon
```

2.- Haz lo mismo co `quita()`. Ahora se puede usar el código inicial, con el `return` dentro del bloque `try`.

En `ColaConlimite`hemos concertido en seccion críticas a `pon()` y a quita, pero no al resto de sus métodos, como `vacia()` o `estaLlena()`. ¿Es correcto?