# Práctica 3.2: Productores-consumidores insistentes

El problema de los productores-consumidores es clásico en la programación concurrente. Consiste en sincronizar a un grupo de hebras _productoras_ de datos, que depositan los valores producidos dentro de una _cola de tamaño_
finito, del que, simultáneamente, otro grupo de hebras _consumidoras de datos_ extraen los valores para utilizarlos.

Con este problema debe lidiar, por ejemplo, el sistema operativo cuando se conectan dos procesos a través de un pipe (tubería o cauce) como en: 

```$ cat miFichero I more```

En esta primera versión, crearemos una clase _ColaConLímite_ que implementará la cola circular soportando un almacenamiento máximo de 16 valores. Los métodos para añadir y eliminar valores los llamaremos `pon()` y
`quita()`. Si `pon()` no puede añadir el valor porque la cola está llena, o si `quita()` no puede devolver un valor porque esta vacía) ambos generaran una excepción.

* Crea un nuevo proyecto y llamalo `ProductorConsumidor1nsistentes`.

* Crea una nueva clase con el mismo nombre.

* Crea la clase ColaConLimite y programala.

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
