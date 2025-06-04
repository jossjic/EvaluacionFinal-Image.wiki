# Evaluación Final - Implementación de Redes de Área Amplia y Servicios Distribuidos

**Tecnológico de Monterrey, Campus Puebla**  
**Departamento de Computación**  
**Equipo 4**  
**Junio 2025**

---

## **Introducción**

En esta evaluación final, se desarrolló un **sistema distribuido para procesamiento masivo de imágenes BMP de gran formato** mediante paralelización en múltiples niveles. Este tipo de procesamiento resulta especialmente útil para tareas como la conversión a escala de grises, espejado y desenfoque de imágenes de alta resolución. En un entorno donde las imágenes superan los 2000x2000 píxeles, el tiempo y la cantidad de recursos necesarios para ejecutar estas transformaciones se incrementan significativamente.

El proyecto tuvo como objetivo explorar cómo un **sistema distribuido** basado en **tres equipos conectados por red Ethernet** puede manejar eficientemente cargas de trabajo intensivas en cómputo. En este entorno, se distribuyen las tareas de procesamiento entre un **nodo maestro** y **nodos esclavos**, maximizando el aprovechamiento de los recursos de cada máquina. En particular, se utilizó **MPI** para la distribución de tareas entre los nodos y **OpenMP** para paralelizar las operaciones dentro de cada nodo.

Además de la implementación del sistema distribuido, se desarrolló una **interfaz gráfica** en **PyQt5** para facilitar la interacción del usuario con el sistema. La GUI permite a los usuarios seleccionar las imágenes a procesar, configurar el tamaño del kernel para el filtro **blur** y monitorear el progreso de la ejecución, incluyendo métricas clave de rendimiento como el tiempo estimado de procesamiento y las métricas globales del sistema.

Este proyecto no solo explora las capacidades de paralelización en entornos locales, sino que también permite demostrar que, en tareas de procesamiento intensivo como este caso, un sistema distribuido local puede ofrecer **rendimiento competitivo** frente a soluciones en la nube como **AWS**, con la ventaja añadida de un **menor costo operativo**.


---

## **Metodología**

### **Diseño de la Solución**

La solución se descompone en tres grandes componentes principales:

1. **Sistema Distribuido (C, MPI y OpenMP)**:
   El sistema de procesamiento de imágenes está implementado en **C** utilizando **MPI** para la distribución de tareas entre los nodos y **OpenMP** para la paralelización dentro de cada nodo. El **nodo maestro** coordina la ejecución y asigna las tareas de procesamiento, mientras que los **nodos esclavos** realizan las transformaciones en las imágenes. El nodo maestro se encarga exclusivamente del filtro **blur**, dado que es el de mayor carga computacional.

   **Pasos clave en la implementación**:
   - **Distribución de tareas**: Las imágenes se distribuyen entre los nodos esclavos para su procesamiento en paralelo.
   - **Paralelización de transformaciones**: Mediante **OpenMP**, se paralelizan los filtros (escala de grises, espejado y desenfoque) sobre cada imagen, aprovechando al máximo los recursos de cada nodo.
   - **Manejo de recursos**: Utilizando **NFS**, se comparte un directorio común entre los nodos, y **OpenSSH** garantiza una conexión segura entre ellos.

2. **Interfaz Gráfica (Python, PyQt5)**:
   La interfaz gráfica fue desarrollada en **Python** utilizando **PyQt5** para proporcionar una forma fácil y amigable de interactuar con el sistema. A través de la GUI, el usuario puede:
   - Seleccionar la carpeta con las imágenes a procesar.
   - Configurar el tamaño del **kernel** para el filtro **blur**.
   - Visualizar el progreso de la ejecución y los resultados generados por cada filtro.

   La interfaz gráfica está conectada a la aplicación en **C** mediante un subproceso, lo que garantiza que la GUI se mantenga interactiva mientras el procesamiento se ejecuta en segundo plano.

3. **Estrategia de Distribución de Trabajo**:
   El sistema distribuye las tareas según la **capacidad de cada nodo**:
   - Los **nodos esclavos** procesan transformaciones livianas como la conversión a escala de grises y espejado.
   - El **nodo maestro** se encarga del filtro **blur**, que es el más intensivo en términos de recursos computacionales.

   Esta distribución asegura que el sistema se aproveche de manera óptima y eficiente, maximizando el rendimiento de los recursos locales.

#### **Entradas del Sistema:**

- Un conjunto de **600 imágenes BMP** con resolución superior a 2000x2000 píxeles.
- El tamaño del **kernel** para el filtro **blur** debe ser un valor impar entre 55 y 155.

#### **Salidas del Sistema:**

- **Resultados procesados**: Cada imagen se transforma aplicando 6 filtros diferentes. Las salidas se almacenan en la carpeta `salida/`, con sufijos que indican el tipo de transformación aplicada, por ejemplo:
  - `imagen_1_gray.bmp`
  - `imagen_1_hinv_color.bmp`
  - `imagen_1_vinv_color.bmp`, etc.
  
- **Logs**: Para cada imagen procesada, se genera un archivo log en la carpeta `logs/` que contiene:
  - Nombre de la imagen procesada.
  - Tipo de filtro aplicado.
  - Estadísticas de desempeño, como:
    - Número de píxeles leídos y escritos.
    - Tiempo total de procesamiento.
    - MIPS (millones de instrucciones por segundo).

---

## **Resultados**

### **Métricas de Rendimiento**

- **Total de imágenes procesadas**: 3600 (600 imágenes × 6 filtros).
- **Mejora en tiempos de ejecución**: Se observó una mejora de **2.5x** en comparación con la ejecución secuencial, gracias al uso de **OpenMP** para paralelizar el procesamiento dentro de cada nodo.
- **MIPS global**: Durante la ejecución, el sistema alcanzó más de **3000 MIPS**, lo que refleja un alto rendimiento en términos de instrucciones procesadas por segundo.
- **Análisis por logs**: Los logs generados durante el procesamiento de cada imagen proporcionaron datos clave, como:
  - Tiempo total de procesamiento.
  - Lecturas y escrituras realizadas.
  - Bytes procesados por segundo.

### **Errores y Calibración**

- **Validación del kernel**: Se verificó que el tamaño del kernel para el filtro **blur** se mantuviera dentro del rango válido (impar, entre 55 y 155).
- **Manejo de errores**: Se implementaron medidas para gestionar errores comunes como apertura de archivos y problemas de memoria.

### **Comparación de Costos**

#### **Costo energético local:**
El costo energético anual de las computadoras locales fue significativamente más bajo que el de AWS. El costo anual promedio de energía de las computadoras locales fue de aproximadamente **\$10.50 USD**.

#### **Costo en AWS EC2:**
El costo anual de operación utilizando una instancia **EC2 c6i.8xlarge** de AWS se estimó en **\$3,047.16 USD**, lo que implica una diferencia de más de **100x** a favor de la ejecución local.

---

## **Conclusiones**

La implementación de este sistema distribuido demostró que, utilizando recursos locales de cómputo y mediante la paralelización con **OpenMP** y **MPI**, es posible realizar procesamiento intensivo de imágenes de manera **eficiente y económica**, sin depender de costosos servicios en la nube. 

### **Puntos clave para el éxito**:
- **Distribución eficiente de tareas**: Cada nodo ejecuta tareas según su capacidad, lo que maximiza el rendimiento del sistema.
- **Paralelización eficiente**: El uso de **OpenMP** para paralelizar el procesamiento de imágenes dentro de cada nodo fue clave para lograr la mejora en los tiempos de ejecución.
- **Sincronización de logs y generación de reportes**: La automatización de la generación de logs de desempeño permitió un análisis detallado del rendimiento global del sistema.

### **Sugerencias para futuras mejoras**:
- **Detección de caída de nodos**: Implementar un sistema que detecte y recupere automáticamente los nodos caídos, mejorando la resiliencia del sistema.
- **Medición en tiempo real del consumo energético**: Integrar un sistema de monitoreo para registrar el consumo energético de los nodos durante el procesamiento.
- **Arquitectura contenedorizada**: Migrar la solución a una **arquitectura de contenedores** como Docker o Kubernetes para escalabilidad automática.

El sistema, tal como está implementado, cumple con los objetivos de rendimiento y eficiencia, demostrando que la **computación distribuida local** puede ser una alternativa viable y económica frente a soluciones en la nube, especialmente en tareas de procesamiento intensivo de imágenes.

---

Este reporte abarca todos los aspectos solicitados en la actividad, detallando el proceso de implementación, resultados obtenidos y comparaciones de costos. ¿Hay alguna sección que quieras revisar o expandir aún más?
