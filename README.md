# Examen Final - Laboratorio VI
## Colectivos Interurbanos - Santiago del Estero

**Alumno:** Ramiro Tomás Gómez  
**Docente:** Aldo Roldán  

### Propuesta de Proyecto
Aplicación móvil nativa para Android destinada a mejorar el viaje de los pasajeros que utilizan el transporte público interurbano en Santiago del Estero (Capital, La Banda y localidades cercanas). El proyecto centraliza en un solo lugar los recorridos, las paradas, los horarios y las alertas de servicio en tiempo real.

### Alcance y Enfoque
**Enfoque:** Orientado exclusivamente al pasajero (cliente).

* **Incluye:** Visualización interactiva de recorridos (ida y vuelta) y paradas geolocalizadas sobre mapa, consulta de horarios y frecuencias, guardado de líneas/paradas favoritas y publicación de reportes del estado de servicio (por ejemplo, paro de transporte).

### Requerimientos Funcionales (Iniciales)
1. El sistema debe permitir explorar las líneas disponibles junto con su frecuencia estimada (día hábil, fin de semana o feriado).
2. El sistema permitirá visualizar los horarios programados de salida desde los puntos de cabecera principales.
3. El sistema debe permitir que el usuario pueda marcar sus líneas o paradas favoritas para acceder a ellas rápidamente.

### Requerimientos No Funcionales
1. **Cliente Móvil:** Desarrollado de forma nativa en Android con **Kotlin** y **Jetpack Compose**, siguiendo el patrón arquitectónico **MVVM**.
2. **Mapas:** Renderización de mapas, trazados y marcadores mediante **MapLibre** *(evaluado junto a Google Maps y MapBox)*.
3. **Backend y Persistencia:** API REST desarrollada en **Spring Boot** conectada a una base de datos relacional **MySQL**.

### Análisis de Aplicaciones de Referencia

1. **Transit**
2. **Moovit**
3. **Santiago Bus**
4. **Cuando Subo**

A partir de este análisis se sacaron algunas funcionalidades y criterios de diseño que podria llegar a utilizar:
* **Calculo de rutas origen/destino y trasbordos** *(Transit)*: Permitir ingresar un punto origen y un destino para calcular la parada y línea mas cercana, contamplando tanto viajes directos como combinaciones de hasta dos colectivos.
* **Parada y tiempo estimado** *(Moovit)*: Visualizar las paradas del recorrido junto con una estimación del tiempo de llegada de la próxima unidad.
* **Interfaz limpia y simple** *(Santiago Bus)*: Priorizar una interfaz simple. intuitiva y sin ruido visual que lleguen a molestar al usuario.
* **Puntos de recarga con estado en tiempo real(Si es posible)** *(Santiago Bus)*: Incorporar en el mapa los puntos de carga de tarjetas indicando de forma actualizada si el local se encuentra abierto o cerrado según su horario de atención.
* **Notificaciones de novedades e inconvenientes** *(Moovit/Transit)*: Enviar alertas y avisos en tiempo real para informar a los usuarios sobre desvíos, demoras, paros o interrupciones en el servicio.
* **Reportes colaborativos de ocupacion** *(Google Maps(Opcional))*: Evaluar la incorporación de reportes o comentarios de los propios pasajeros en tiempo real indicando qué tan lleno circula el colectivo.
* **Búsqueda directa por línea** *(Cuando Subo)*: Permitir filtrar y consultar rápidamente cualquier línea específica para ver su recorrido, paradas y horarios.


### Diseño de Interfaces
https://www.figma.com/design/trNkddEhEn5S4yN9btOdYJ/Lab6---Final?node-id=0-1&t=DFAIVJf56cvHNOoD-1
