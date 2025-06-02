Welcome to the EvaluacionFinal-Image wiki!

**Tecnológico de Monterrey, Campus Puebla**
**Departamento de Computación**
**Evaluación Final - Implementación de Redes de Área Amplia y Servicios Distribuidos**
**Equipo 4**
**Junio 2025**

---

### Introducción

En esta evaluación final se desarrolló un sistema distribuido para procesamiento masivo de imágenes BMP de gran formato mediante paralelización en múltiples niveles. Se conectaron tres equipos portátiles por red Ethernet simulando una granja de cómputo heterogénea, donde un nodo maestro coordina la asignación dinámica de tareas, mientras que los nodos esclavos ejecutan filtros de transformación, a excepción del filtro blur que se reserva al nodo maestro por su alta carga computacional.

Complementariamente, se desarrolló una interfaz gráfica en PyQt5 que facilita al usuario la selección del conjunto de imágenes, la configuración del kernel para el filtro blur y la visualización de resultados, tiempo estimado de ejecución y métricas globales del sistema.

---

### Metodología

**Diseño de la Solución**
El sistema se compone de:

* Un ejecutable en C con MPI + OpenMP que distribuye el procesamiento de imágenes.
* Una GUI en Python con PyQt5 que ejecuta el binario, actualiza el estado del procesamiento y muestra resultados.
* Compartición de directorios mediante NFS y autenticación con OpenSSH.

**Entradas del Sistema:**

* Carpeta con 600 imágenes BMP (resolución >2000x2000).
* Tamaño de kernel (blur) entre 55 y 155 (impar).

**Salidas del Sistema:**

* Por cada imagen: 6 salidas distintas en carpeta `salida/`, identificadas por sufijo (\_gray, \_hinv\_color, etc.).
* Logs individuales en `logs/` y reporte consolidado `reporte_total.txt`.

**Condiciones de Operación:**

* Nodo maestro ejecuta el programa desde consola o GUI.
* Nodo esclavo se mantiene en escucha y solicita trabajo de forma dinámica.
* Solo el maestro ejecuta `apply_blur`, todos los nodos ejecutan los demás filtros.

---

### Resultados

**Métricas de Rendimiento:**

* Total de imágenes procesadas: 3600 (600 originales x 6 filtros).
* Tiempos de ejecución: mejora promedio de 2.5x frente a ejecución secuencial.
* MIPS global >3000 MIPS.
* Análisis por logs: tiempo, lecturas, escrituras, bytes por segundo.

**Errores y Calibración:**

* Validación de kernel (valor impar entre 55 y 155).
* Manejo de errores por apertura de archivos, uso de memoria y procesamiento.
* El programa fue probado con distintos sets de imágenes para verificar estabilidad.

**Comparación de Costos:**

* Computadoras locales:

  * Costo estimado anual energético promedio: \$10.50 USD.
* AWS EC2 c6i.8xlarge:

  * Costo anual aproximado: \$3,047.16 USD.
* Diferencia de más de 100x a favor de ejecución local para este caso.

---

### Conclusiones

La implementación de este sistema distribuido permitió aprovechar el poder de cómputo combinado de tres equipos para acelerar el procesamiento masivo de imágenes sin requerir infraestructura costosa en la nube. El uso de MPI para distribución, OpenMP para paralelismo por hilos, y una GUI intuitiva brindó una experiencia completa, eficiente y accesible.

Entre los factores clave para los buenos resultados están:

* Correcta división de tareas entre nodos.
* Uso exclusivo del maestro para tareas pesadas (blur).
* Sincronización de logs y reporte global automatizado.

Como extensión futura, se podría:

* Integrar detección de caída de nodos.
* Medir consumo energético en tiempo real.
* Migrar a arquitectura contenedorizada para escalar automáticamente.

El sistema cumple satisfactoriamente con los objetivos planteados, demostrando que la computación distribuida local puede ser eficiente, económica y pedagógicamente valiosa para problemas de procesamiento intensivo como este.
