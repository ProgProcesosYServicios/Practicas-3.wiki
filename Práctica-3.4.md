# Práctica 3.4: Semáforos como método de sincronización

En la práctica 3.3 hemos visto el problema de la no atomicidad entre la comprobación de la condición sobre un dato, y el uso de esa información sobre el mismo. En un escenario con múltiples productores, un productor querría comprobar que la cola no esta llena y llamar a su método `pon()` de manera atómica sin que otros productores se adelanten. 

En esta práctica, vamos a asumir que tenemos varios productores y varios consumidores, pero _ignoraremos_ por el momento ese problema, y nos centraremos en _eliminar la espera activa_ de modo que, por ejemplo, n consumidor se suspenda cuando no haa nada que consumir, y espere a que un productor se encuentra la cola llena, se suspenderá esperando que el siguiente consumidor le despierte. Para eso, vimos en la práctica 1.15 que podíamos utilizar suspend() y resume(). Sin embargo, en la práctica 2.11 comprobamos que utilizar `suspend()` y `resume()`. Sin embargo, en las prácticas 2.9 y 2.11 comprobamos que utilizarlos podía llevar a inanición en ausencia de contención (al sufrir el problema `resume()` perdido).

Intentemos otra vez eliminar la espera activa con la experiencia adquirida, para hacer un análisis de las dificultades. En un entorno de múltiples productores y múltiples consumidores para que un consumidor pueda despertar a un productor esperando algún elemento es necesario que se conozcan.

En la práctica 2.0 había solamente dos hebras de manera que una siempre despertaba a la otra. Por su parte en la práctica 2.11 había también solo dos hebras, pero cada una de ellas se "registraba" como hebra a ser depertada en una variable compartida, para facilitar la implementación.
Ahora tenemos dos razones para que una hebra esté suspendida: esperando un dato, o esperando un hueco. Además, podríamos tener al mismo tiempo varias hebras esperando por la misma causa (varios consumidores esperando datos). Por tanto, generalizaremos la idea de la práctica 2.11 y en lugar de tener una única variable compartida, tendremos "dos colas de hebras", una con consumidores esperando elementos, y otra con productores esperando un hueco en el buffer.

En este nuevo escenario, en _psuedocódigo_, el código del consumidor será algo así:

```
Consumidor(){
   while(true)
      while(bufferVacio())
         hebrasEsperaElementos.add(this);
         suspend();
      }
      Consumir un item de la cola
      if (antes el buffer estaba lleno)
         hebrasEsperaHueco.despertarAUno();
   }
}
```

