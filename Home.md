# Evaluación Final - Implementación de Redes de Área Amplia y Servicios Distribuidos

**Tecnológico de Monterrey, Campus Puebla**  
**Departamento de Computación**  
**Equipo 4**  
**4 de Junio de 2025**

**Integrantes del Equipo**
- José Juan Irene Cervantes - A01736671
- Luis Ángel Cruz García - A01736345
- Christian Raúl Jiménez Hernández - A01736302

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
   El sistema de procesamiento de imágenes está implementado en **C** utilizando **MPI** para la distribución de tareas entre los nodos y **OpenMP** para la paralelización dentro de cada nodo. El **nodo maestro** coordina la ejecución, asigna las tareas de procesamiento, despliega la interfaz y procesa, mientras que los **nodos esclavos** se concentran en las transformaciones en las imágenes, exlcusivamente.

   **Pasos clave en la implementación**:
   - **Distribución de tareas**: Las imágenes se distribuyen entre los nodos para su procesamiento en paralelo.
   - **Paralelización de transformaciones**: Mediante **OpenMP**, se paralelizan los filtros (escala de grises, espejado y desenfoque) sobre cada imagen, aprovechando al máximo los recursos de cada nodo.
   - **Manejo de recursos**: Utilizando **NFS**, se comparte un directorio común entre los nodos, y **OpenSSH** garantiza una conexión segura entre ellos.
   - **Manejo de fallas**: Al momento de perder la conexión con alguno de los dispositivos, el programa se detiene.


2. **Interfaz Gráfica (Python, PyQt5)**:
   La interfaz gráfica fue desarrollada en **Python** utilizando **PyQt5** para proporcionar una forma fácil y amigable de interactuar con el sistema. A través de la GUI, el usuario puede:
   - Seleccionar la carpeta con las imágenes a procesar.
   - Configurar el tamaño del **kernel** para el filtro **blur**.
   - Visualizar el progreso de la ejecución y los resultados generados por cada filtro.

   La interfaz gráfica está conectada a la aplicación en **C** mediante un subproceso, lo que garantiza que la GUI se mantenga interactiva mientras el procesamiento se ejecuta en segundo plano.

3. **Estrategia de Distribución de Trabajo**:
   El sistema distribuye las tareas según la **capacidad de cada nodo**:
   - Los **nodos esclavos** trabajan con *4 hilos* coordinados por **OpenMP** y 1 proceso coordinado por *MPI*.
   - El **nodo maestro** trabajan con *20 hilos* coordinados por **OpenMP** y 11 procesos coordinados por *MPI*.

Esta distribución asegura que el sistema aproveche de manera óptima los recursos de cómputo disponibles, maximizando la eficiencia y minimizando el tiempo de ejecución. Sin embargo, si el objetivo fuera priorizar el ahorro energético, se podría considerar redistribuir más procesos hacia los nodos esclavos, que, aunque tienen un menor consumo energético, requieren más tiempo para completar los procesos. De este modo, se equilibraría el rendimiento con el consumo de energía, priorizando la eficiencia energética a costa de un incremento en los tiempos de procesamiento.

#### **Entradas del Sistema:**

- Un conjunto de **600 imágenes BMP** con resolución superior a 2000x2000 píxeles.
- El tamaño del **kernel** para el filtro **blur** debe ser un valor impar entre 55 y 155.

## **Descripción del Código**

El código se organiza en dos archivos principales: `main.c` y `filtros_img.h`. A continuación, se detalla la implementación de cada filtro y su correspondiente procesamiento.

### **Filtros Aplicados:**

1. **Escala de Grises (`to_grayscale`)**:

Este filtro convierte una imagen en formato BMP a escala de grises. La conversión se realiza utilizando la fórmula ponderada de luminosidad:

`gray = 0.21R + 0.72G + 0.07B`

En este filtro, cada píxel de la imagen se lee y se calcula su valor en escala de grises. Luego, los valores RGB de cada píxel se actualizan con este valor gris. Este proceso se realiza para toda la imagen, y los resultados se escriben en una nueva imagen BMP.

2. **Espejo Horizontal a Color (`mirror_horizontal_color`)**:
Este filtro realiza un espejado horizontal de la imagen en color. Para cada fila de la imagen, los píxeles se invierten horizontalmente, manteniendo el padding de cada fila intacto. Los resultados de este filtro se guardan en una nueva imagen BMP, manteniendo el formato y las características originales de la imagen.

3. **Espejo Vertical a Color (`mirror_vertical_color`)**:
Similar al filtro anterior, este realiza un espejado vertical de la imagen. En este caso, las filas de la imagen se invierten en orden de abajo hacia arriba. Este filtro también respeta el padding de las filas y asegura que las imágenes resultantes mantengan la integridad del formato BMP.

4. **Espejo Horizontal en Escala de Grises (`mirror_horizontal_gray`)**:
Este filtro primero convierte la imagen a escala de grises utilizando la función `to_grayscale()`, y luego aplica el filtro de espejado horizontal. Se genera una imagen temporal en escala de grises antes de aplicar el espejado, y finalmente, se elimina la imagen intermedia.

5. **Espejo Vertical en Escala de Grises (`mirror_vertical_gray`)**:
Este filtro sigue una lógica similar a `mirror_horizontal_gray`, pero aplica un espejo vertical en lugar de horizontal. La imagen se convierte a escala de grises antes de aplicar el espejado vertical, y al igual que en el filtro anterior, se elimina el archivo temporal generado.

6. **Desenfoque (`apply_blur`)**:
El filtro de desenfoque se realiza mediante una técnica de convolución separable. Primero se aplica un desenfoque horizontal en la imagen (promedio de píxeles vecinos a lo largo del eje X), y luego un desenfoque vertical (promedio de píxeles vecinos a lo largo del eje Y). Este proceso se repite para cada píxel de la imagen, manteniendo el padding intacto. La función permite que el tamaño del kernel de desenfoque sea ajustable, con un valor que puede variar entre 55 y 155 (siempre impar). Esta operación es computacionalmente intensiva, por lo que se reserva para el nodo maestro en el sistema distribuido.


### **Código Principal Paralelizado:**

1. **Lectura de Imágenes**: 
El archivo `main.c` se encarga de explorar la carpeta de entrada (`img/`) y leer hasta 600 imágenes en formato BMP. Estas imágenes se almacenan en un arreglo dinámico para su posterior procesamiento.

2. **Paralelización con OpenMP**: 
La directiva `#pragma omp parallel for` se utiliza para paralelizar el procesamiento de las imágenes. Esto permite que cada filtro sea aplicado a varias imágenes simultáneamente, aprovechando múltiples hilos en cada máquina.

3. **Generación de Reportes**:
Al finalizar el procesamiento de todas las imágenes, el sistema genera un archivo `reporte_total.txt` que consolida los resultados de todos los logs generados. Este archivo incluye las métricas globales del sistema, descritas más adelante.

Este enfoque modular permite aplicar distintas transformaciones a cada imagen de manera eficiente y controlada, asegurando que los recursos del sistema se aprovechen al máximo y que el procesamiento se realice de forma distribuida y paralelizada.

### **Manejo de archivos con procesos del sistema operativo y wrapper:**

Se utilizan dos scripts esenciales para optimizar la gestión de archivos y la ejecución del procesamiento de imágenes:

1. **Script de Compresión de Archivos (`comprimir_destino.sh`)**:  
   Este script busca archivos `.bmp` en el directorio de destino, los comprime en archivos ZIP en grupos de 10 y elimina los archivos originales tras la compresión exitosa. Todo el proceso se registra en un archivo de log, lo que permite llevar un control del estado de la compresión y detectar errores en el proceso. Esto con la finalidad de eficientar el alamcenamiento en el nodo maestro.

2. **Script Wrapper para el Procesador de Imágenes (`procesador_wrapper.sh`)**:  
   Este script detecta la arquitectura de la máquina (x86 o ARM) y ejecuta el binario adecuado para la arquitectura del sistema. Si la arquitectura no es reconocida, el script muestra un error y termina la ejecución. Esto garantiza que el sistema de procesamiento de imágenes se ejecute correctamente en nodos con diferentes arquitecturas.

Ambos scripts automatizan tareas clave, mejorando la eficiencia y la gestión del sistema de procesamiento de imágenes distribuido.

### **Manejo de Archivos y Logs:**

Cada filtro genera un archivo de log que contiene información sobre el rendimiento del procesamiento, incluyendo:

- Nombre del archivo procesado.
- Tipo de filtro aplicado.
- Número de lecturas y escrituras realizadas.
- Tiempo total de procesamiento.
- MIPS alcanzados (millones de instrucciones por segundo).
- Bytes procesados por segundo.

Esta información se guarda en archivos de texto dentro de la carpeta `logs/`, y se utiliza para generar un reporte total con los resultados consolidados de todas las transformaciones realizadas sobre las imágenes.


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

## **Reflexiones individuales**

***Christian Raul Jimenez Hernandez***

En mi criterio, este proyecto representó un verdadero reto técnico integrar conocimientos de programación paralela, sistemas distribuidos y diseño de interfaces gráficas. Al desarrollar un sistema capaz de procesar imágenes BMP de gran formato mediante MPI y OpenMP, aprendí no solo a coordinar nodos y procesos, sino también a optimizar recursos según las capacidades de cada maquina.

Uno de los aspectos más interesantes que observer fue diseñar una arquitectura eficiente que distribuyera tareas en función del rendimiento de cada nodo. El uso de logs detallados y métricas de desempeño permitió evaluar con precisión la mejora obtenida frente a soluciones secuenciales, y comprobar que un sistema local bien diseñado puede competir en eficiencia con servicios en la nube como AWS, pero con un costo operativo significativamente menor.

Además, la integración de una GUI en PyQt5 mejoró la experiencia de usuario y me permitió trabajar en la interoperabilidad entre Python y C, manteniendo la interfaz responsiva pese al procesamiento en segundo plano. Como estudiante, este proyecto me ayudó a consolidar habilidades técnicas, pero también a desarrollar una perspectiva más crítica sobre la toma de decisiones en arquitectura de sistemas, priorizando rendimiento, consumo energético y escalabilidad.

Por tal razón, durenta este proyecto aprendí que los sistemas distribuidos locales bien diseñados son una alternativa viable y poderosa para tareas de procesamiento intensivo, y mtivado con seguir perfeccionando este tipo de soluciones en proyectos futuros.


***José Juan Irene Cervantes***

En mi opinión, este fue un proyecto bastante interesante. Al inicio se sentía como un desafío mucho mayor, considerando que íbamos a utilizar dispositivos de red físicos, paralelización y procesamiento de imágenes, pero con el tiempo me di cuenta de que, progresando poco a poco y esforzándote, puedes conseguir lo que sea.

Lo que más disfruté fue combinar distintas áreas de la computación que pocas veces se trabajan en conjunto: desde la programación paralela con OpenMP, hasta la comunicación entre nodos usando MPI, pasando por la virtualización de sistemas y el manejo de archivos mediante scripts en bash. Fue un proyecto divertido y retador, especialmente por la parte de la coordinación entre nodos y el control de cargas de trabajo según la capacidad de cada máquina.

Me hubiera gustado tener la oportunidad de escalar este sistema a un entorno más amplio, con más computadoras y diferentes tipos de tareas, no solo procesamiento de imágenes. Creo que este tipo de arquitectura distribuida tiene un gran potencial para ser aplicada en otras áreas, como simulaciones científicas, análisis de datos o sistemas de recomendación. Este proyecto reforzó mi interés por seguir explorando el campo de los sistemas distribuidos y la computación paralela.

***Luis Angel Cruz García***

El proyecto abarcó diferentes temas, por lo que fue retador y dejó un gran aprendizaje, desde la primera parte de transformaciones locales paralelizadas, hasta pasar a un sistema distribuido, comprendí diferentes conceptos, como transformaciones hechas desde un nivel más bajo de código, hasta comprender la conexión de varias computadoras y poder controlar el proceso desde una interfaz gráfica.

Sin dejar de lado que pude notar el impacto de las características de hardware de los equipos de manera más directa, buscando maneras de aprovechar dichas características al máximo.

Por último, quiero mencionar que el uso de máquinas virtuales y dispositivos de redes, me ayudar a reforzar otras áreas de estudio, como lo es el uso de Linux y la correcta conexión entre dispositivos a través de una red. En cuanto a trabajo a futuro, se podría escalar el proyecto a utilizar sistemas en la nube o aumentar el número de computadoras conectadas, para de esta manera, también poder incrementar la carga y disminuir los tiempos.