# Java Virtual Threads
## Introducción
Con el avance de la computación concurrente y el crecimiento de aplicaciones que requieren manejar miles de tareas simultáneamente, Java ha introducido una nueva forma de manejar la concurrencia: Virtual Threads. Este modelo busca facilitar la creación de aplicaciones altamente concurrentes sin incurrir en la complejidad y costos asociados con los hilos tradicionales.

Java Virtual Threads son una característica incluida como parte del proyecto Project Loom, que tiene como objetivo hacer que la programación concurrente sea más ligera y escalable.

## ¿Qué son los Virtual Threads?
**Los virtual threads (o hilos virtuales)** son una forma liviana de hilos introducida en Java para facilitar el manejo de muchas tareas concurrentes. A diferencia de los hilos tradicionales, que están estrechamente ligados a los hilos del sistema operativo, los virtual threads son gestionados completamente por la JVM (Java Virtual Machine), lo que permite crear una gran cantidad de ellos con un consumo mínimo de recursos.

En lugar de depender de un hilo físico para cada tarea concurrente, los virtual threads permiten que múltiples tareas se ejecuten de manera eficiente sobre un número reducido de hilos reales.

## Conceptos Fundamentales
### Carrier Threads vs Virtual Threads
* **Carrier Threads:** Son los hilos físicos del sistema operativo, sobre los que tradicionalmente Java ejecutaba cada Thread.

* **Virtual Threads:** Son hilos ligeros que se ejecutan sobre los carrier threads. Son programados y gestionados por la JVM, no por el sistema operativo, lo que reduce el costo de creación y cambio de contexto.

Una analogía sería considerar a los carrier threads como pistas de un tren, y a los virtual threads como vagones que pueden moverse por esas pistas según lo necesite la JVM.

## Bloqueo y Escalabilidad
Uno de los mayores desafíos de la programación concurrente es el bloqueo: cuando un hilo espera la finalización de una operación I/O (por ejemplo, leer de la red o de un archivo). En los hilos tradicionales, esto implica que un recurso del sistema operativo queda inactivo.

Con virtual threads, aunque una tarea esté bloqueada, el hilo físico (carrier) puede ser liberado para ejecutar otras tareas, ya que la JVM puede suspender y reanudar virtual threads sin costo elevado. Esto mejora significativamente la escalabilidad, permitiendo manejar decenas o incluso cientos de miles de hilos en una misma aplicación.

## Crear y Gestionar Virtual Threads
Java ha introducido nuevas APIs para facilitar el uso de virtual threads:

![img_1](https://github.com/user-attachments/assets/ce94f4bf-44d8-49d8-b811-2c0dd6d783df)

O mediante ejecutores:

![img_2](https://github.com/user-attachments/assets/69429577-9031-4451-8ecb-84cd4b9d5c8c)

Este modelo mantiene la programación imperativa tradicional, pero con el beneficio de la ligereza de los hilos virtuales.

## Structured Concurrency (Concurrencia Estructurada)
**Structured Concurrency** es otro concepto introducido en el marco de Project Loom. Propone una forma de organizar y controlar la vida útil de las tareas concurrentes. En lugar de lanzar hilos sueltos que pueden quedar sin control, este modelo permite agrupar y supervisar tareas concurrentes como parte de una estructura jerárquica. Mejora la legibilidad, depuración y control de errores en programas concurrentes.

## Ventajas y Desventajas
### Ventajas
* **Altamente escalables:** permiten manejar miles de tareas concurrentes.

* **Simplicidad:** no requieren cambiar el estilo de programación imperativo.

* **Compatibilidad:** funcionan con el modelo de hilos de Java sin romper el código existente.

* **Menor consumo de recursos:** reducen el uso de memoria y la sobrecarga del sistema operativo.

### Desventajas
* **Inmadurez relativa:** aunque ya estables en versiones recientes, aún son una tecnología joven.

* **Dependen de la JVM:** todo el control lo tiene la máquina virtual, lo que puede complicar depuraciones profundas.

* **No optimizan código mal diseñado:** no resuelven problemas si la lógica concurrente no está bien estructurada.

## Escenarios Ideales para su Uso
* Aplicaciones **web o servidores** que deben atender miles de conexiones simultáneas.

* Procesamiento concurrente de archivos o flujos de datos.

* Web crawlers o scrapers que acceden a múltiples páginas al mismo tiempo.

* Sistemas que realizan muchas tareas de entrada/salida (I/O) en paralelo.

## Comparación con Otros Lenguajes
Varios lenguajes ya implementan modelos similares:

* **Go:** usa goroutines, hilos ligeros manejados por el runtime de Go.

* **Kotlin:** ofrece coroutines, una forma flexible y estructurada de concurrencia.

* **Python (asyncio):** permite concurrencia basada en event loops, aunque no está orientada a múltiples hilos físicos.

Java ahora se pone al nivel de estos lenguajes con una implementación que mantiene la sintaxis conocida de Thread pero ofrece una eficiencia mucho mayor.

## Opinión Personal sobre el Futuro de los Virtual Threads
Java Virtual Threads representan un avance importante en la forma en que se escribe código concurrente en Java. Permiten combinar la sencillez de la programación imperativa con la capacidad de manejar grandes volúmenes de concurrencia de manera eficiente.

Personalmente, considero que esta tecnología será ampliamente adoptada en aplicaciones modernas, especialmente en servicios backend y sistemas distribuidos. A medida que se consolide su estabilidad y herramientas de depuración, será una de las características más transformadoras de Java en los últimos años.
