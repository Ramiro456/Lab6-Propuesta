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
