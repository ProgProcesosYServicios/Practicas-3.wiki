# Semáforos y moninores

> Un semáforo verde se pondrá rojo justo
> antes de llegar.
> E.A. Murphy Jr.

RESUMEN: En este capítulo veremos los semáforos, la solución clásica que los sistemas Operativos proporcionan para conseguir exclusión mútua. También veremos los monitores, una solución de mayor nivel de abstracción soportada de manera nativa por Java y su máquina virtual.

En el capítulo anterior vimos varias alternativas para conseguir el uso en exclusión mutua de un recurso, con diferentes niveles de éxito. Decíamos entonces que había tres aproximaciones: buscar una solución software, bus-
car una solución hardware, y buscar ayuda en el sistema Operativo (o en el lenguaje).

El capítulo anterior se centró únicamente en los dos primeros tipos. Aunque algunas de las soluciones eran funcionales, todas sufrían de algún problema, como la necesidad de conocer a las hebras, estar limitados a dos hebras, posibilidad de inanición en caso de contención, o espera activa.

1. [Práctica 3.1: Semáforos
](https://github.com/ProgProcesosYServicios/Practicas-3/wiki/Pr%C3%A1ctica-3.1:-Sem%C3%A1foros)
