# CaminoOptimo 🧭

Aplicación de escritorio en Java para el cálculo de **rutas accesibles** dentro de un campus o ciudad, utilizando el **algoritmo de Dijkstra** adaptado a distintos perfiles de accesibilidad (silla de ruedas, dificultad visual, movilidad reducida, sin restricciones).

El usuario carga la imagen de un plano, dibuja sobre ella un grafo (nodos y caminos) con el mouse, marca los obstáculos de cada tramo (rampas, escaleras, caminos bacheados, obstáculos elevados) y luego obtiene la ruta más corta que su perfil puede transitar sin cruzar tramos inaccesibles para él.

> 🔗 Repositorio: `https://github.com/Kuro0457/Camino-Optimo-para-Personas-Discapacitadas`

---

## Características

- **Editor de mapas interactivo**: carga una imagen (plano/mapa) y permite crear nodos y caminos haciendo click con el mouse.
- **Clasificación de caminos** por tipo de superficie/obstáculo: Normal, Rampa, Escaleras, Bacheado, Obstáculo elevado — cada uno con su propio color en el mapa.
- **Perfiles de accesibilidad** (`TipoPersona`): Silla de ruedas, Dificultad para la vista, Movilidad reducida, Persona sin restricciones. Cada perfil define, mediante `EnumSet`, qué tipos de camino puede usar.
- **Rutas accesibles exclusivas**: el algoritmo de Dijkstra descarta durante el cálculo cualquier arista que el perfil seleccionado no pueda transitar, garantizando una ruta 100% compatible.
- **Persistencia del grafo**: guardar y cargar el grafo creado en un archivo `.grafo` (serialización Java).
- **Interfaz gráfica en Swing** organizada por secciones (`CardLayout`): configuración del mapa, edición del grafo y cálculo de ruta.

---

## Estructura del proyecto

```
tema6/
├── pom.xml
└── src/
    └── main/
        ├── java/
        │   ├── main/
        │   │   └── main.java            # Punto de entrada de la aplicación
        │   ├── gui/
        │   │   ├── gui.java              # Ventana principal (JFrame + CardLayout)
        │   │   ├── PanelConfiguracion.java# Cargar imagen, modos de edición, guardar/cargar grafo
        │   │   ├── PanelMapa.java         # Canvas interactivo (nodos, aristas, obstáculos)
        │   │   └── PanelRuta.java         # Selección de perfil, origen, destino y cálculo de ruta
        │   ├── modelo/
        │   │   ├── Nodo.java
        │   │   ├── Arista.java
        │   │   ├── TipoArista.java
        │   │   ├── TipoPersona.java
        │   │   └── Grafo.java
        │   └── algoritmo/
        │       └── Dijkstra.java          # Dijkstra adaptado a rutas accesibles
        └── resources/
            └── icons/
                └── uneg_logo.png
```

---

## Requisitos previos

- **JDK 21** o superior instalado y configurado (`JAVA_HOME`).
- **Apache Maven** (o el Maven integrado en NetBeans).
- **NetBeans IDE** (11 o superior recomendado) con soporte para proyectos Maven.

Puedes verificar tu instalación de Java con:

```bash
java -version
```

---

## Instalación y configuración en NetBeans

### 1. Clonar el repositorio

```bash
git clone https://github.com/Kuro0457/Camino-Optimo-para-Personas-Discapacitadas
```

### 2. Abrir el proyecto en NetBeans

1. Abre **NetBeans**.
2. Ve a **Archivo → Abrir Proyecto...** (*File → Open Project...*).
3. Navega hasta la carpeta clonada y selecciona la subcarpeta **`tema6`** (la que contiene el `pom.xml`).
4. NetBeans detectará automáticamente que es un proyecto Maven y lo importará.
5. Espera a que NetBeans descargue las dependencias del proyecto (barra de progreso inferior).

### 3. Configurar el JDK del proyecto (si es necesario)

Si NetBeans no usa el JDK 21 por defecto:

1. Click derecho sobre el proyecto → **Propiedades** (*Properties*).
2. En la sección **Sources**, verifica que el nivel de **Source/Binary Format** sea `21`.
3. Si no tienes el JDK 21 registrado, agrégalo desde **Tools → Java Platforms** en NetBeans.

### 4. Ejecutar el proyecto

- Click derecho sobre el proyecto → **Run** (o el botón ▶ de NetBeans).
- NetBeans compilará con Maven y ejecutará la clase principal configurada en el `pom.xml`:
  ```
  main.main
  ```

### Ejecutar desde línea de comandos (alternativa)

Si prefieres no usar NetBeans, también puedes compilar y ejecutar con Maven directamente:

```bash
cd tema6
mvn clean compile
mvn exec:java
```

---

## Uso de la aplicación

1. **Cargar imagen del mapa**: en la sección de configuración, pulsa "Cargar imagen del mapa..." y selecciona el plano (jpg, png, gif o bmp).
2. **Agregar nodo**: selecciona el modo "Agregar nodo" y haz click sobre el mapa para crear los puntos de referencia.
3. **Agregar camino**: selecciona "Agregar camino" y haz click sobre dos nodos para conectarlos (camino normal por defecto).
4. **Agregar obstáculo**: selecciona "Agregar obstáculo", elige el tipo (Rampa, Escaleras, Bacheado u Obstáculo elevado) en la lista, y haz click sobre un camino ya creado para asignarle ese tipo.
5. **Eliminar**: click derecho sobre un nodo o camino para eliminarlo (con confirmación).
6. **Guardar / cargar grafo**: usa los botones "Guardar grafo..." y "Cargar grafo..." para persistir el trabajo en un archivo `.grafo`.
7. **Calcular ruta**: ve a la sección "Calcular ruta", elige el perfil de persona, el nodo de origen y el de destino, y obtén la ruta accesible más corta resaltada en el mapa (color azul).

### Código de colores de los caminos

| Color   | Tipo de camino       |
|---------|-----------------------|
| Gris    | Normal                |
| Verde   | Rampa                 |
| Naranja | Escaleras             |
| Marrón  | Bacheado              |
| Rojo    | Obstáculo elevado     |
| Azul    | Ruta calculada        |

---

## Tecnologías utilizadas

- **Java 21**
- **Maven** (`exec-maven-plugin` para ejecución directa)
- **Swing** (interfaz gráfica)
- Algoritmo de **Dijkstra** (cola de prioridad / `PriorityQueue`)

---

## Autor

Proyecto del Tema 6 "Grafos" desarrollado por Axel Barreto — Ingeniería en Informatica - Tecnicas de Programacion 3 - Semestre 4.
