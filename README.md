# Recorridos de Árboles Binarios - Estructura de Datos

**Universidad Técnica de Ambato**  
**Carrera:** Ingeniería de Software  
**Asignatura:** Estructura de Datos  
**Curso:** Tercero B  
**Tema:** Recorridos de árboles binarios: Inorden, Preorden, Postorden y BFS

**Nombre:** Jair Alexander Leon Tusa

## Objetivo general
Implementar y analizar los principales recorridos de árboles binarios utilizando C++ y Java, aplicando estructuras de datos dinámicas, recursividad y colas.

## Resultados de aprendizaje
Al finalizar la práctica, el estudiante será capaz de:

1. Explicar la diferencia entre recorridos DFS y BFS.
2. Implementar recorridos Inorden, Preorden y Postorden con recursividad.
3. Implementar BFS usando una cola.
4. Comparar la implementación en C++ y Java.
5. Aplicar recorridos de árboles a un caso real del proyecto final.

## Contenido

| Archivo / Carpeta | Descripción |
|---|---|
| 🖼️ `assets/` | Recursos de apoyo |
| 📝 `ATIVIDADES REALIZADAS/` | Ejercicios y códigos desarrollados en la práctica |
| 📸 `capturas/` | Evidencias y capturas de pantalla de la ejecución |
| 📖 `docs/` | Guía práctica para la clase |
| 👥 `exercises/` | Ejercicios para trabajo grupal |
| 🎓 `moodle/` | Banco de preguntas tipo Moodle |
| 💻 `src/` | Código fuente principal (contiene las implementaciones en C++ y Java) |
| ⚙️ `.gitignore` | Configuración de archivos ignorados por Git |
| 📜 `LICENSE` | Licencia de uso del repositorio |

## Reglas de recorrido

| Recorrido | Orden |
|---|---|
| Inorden | Izquierda → Raíz → Derecha |
| Preorden | Raíz → Izquierda → Derecha |
| Postorden | Izquierda → Derecha → Raíz |
| BFS | Nivel por nivel usando cola |

## Ejecución en C++

```bash
cd src/cpp
g++ main.cpp -o recorridos
./recorridos
```

## Ejecución en Java

```bash
cd src/java
javac Main.java
java Main
```

## Actividad  sugerida:

1. Clonar el repositorio.
2. Ejecutar el código base.
3. Agregar mínimo 5 nodos nuevos.
4. Mostrar los cuatro recorridos.
5. Modificar el caso de aplicación al proyecto final.
6. Subir evidencias al repositorio GitHub del grupo.

## Entregables

- Captura de ejecución en consola.
- Código fuente comentado.
- README del grupo.
- Explicación del caso real.
- Link del repositorio GitHub.

## Código de Practica implementado en (ATIVIDADES REALIZADAS/)

## Capturas de ejecución en consola (VisualStudioCode)

## Ejercicio 1

### Ejecución en C++
![Ejecución C++](capturas/capturaC1.png)

### Ejecución en Java
![Ejecución Java](capturas/capturaJ1.png)

## Ejercicio 2

### Ejecución en C++
![Ejecución C++](capturas/capturaC2.png)

### Ejecución en Java
![Ejecución Java](capturas/capturaJ2.png)

## Ejercicio 3

### Ejecución en C++
![Ejecución C++](capturas/capturaC3.png)

### Ejecución en Java
![Ejecución Java](capturas/capturaJ3.png)

## Ejercicio 4

### Ejecución en C++
![Ejecución C++](capturas/capturaC4.png)

### Ejecución en Java
![Ejecución Java](capturas/capturaJ4.png)

## Ejercicio 5

### Ejecución en C++
![Ejecución C++](capturas/capturaC5.png)

### Ejecución en Java
![Ejecución Java](capturas/capturaJ5.png)

## Explicación del caso real

### Arquitectura de un Sistema Web
En el desarrollo de software, las estructuras de datos no solo sirven para almacenar números, sino para modelar la arquitectura de los sistemas. En este proyecto, se aplicó la teoría de Árboles Binarios para representar la jerarquía de los módulos de un Sistema Web (Usuarios, Inventario, Reportes, etc.).

Cada recorrido del árbol tiene una aplicación práctica y real en la gestión de este sistema:

-**Preorden (Raíz → Izquierda → Derecha)** - Renderizado de Menús:
En el desarrollo frontend, los menús laterales o barras de navegación (navbars) se construyen de lo general a lo específico. El preorden nos permite extraer la información exactamente en este orden: primero muestra la categoría principal (ej. "Usuarios") y luego despliega sus subcategorías ("Registrar", "Buscar").

-**Postorden (Izquierda → Derecha → Raíz)** - Resolución de Dependencias:
A nivel de backend o en la carga de módulos (como en Webpack o configuraciones de Spring Boot/JHipster), un contenedor principal no puede inicializarse si sus componentes internos fallan. El postorden garantiza que el sistema procese, compile o verifique primero los módulos más profundos y dependientes antes de levantar el módulo padre. También es el recorrido que se usa si necesitamos eliminar la estructura completa de memoria sin dejar punteros huérfanos.

-**Recorrido por Niveles (BFS)** - Generación de Sitemaps y Accesibilidad:
Navegar por niveles es fundamental para entender la experiencia del usuario (UX) y el SEO. Un recorrido BFS nos permite generar el Sitemap (mapa del sitio web) estructurando las páginas según la cantidad de "clics" de profundidad que se necesitan para llegar a ellas desde el inicio.

## Rúbrica breve sobre 10 puntos

| Criterio | Puntaje |
|---|---:|
| Implementación correcta de recorridos | 3 |
| Uso correcto de recursividad y cola | 2 |
| Código comentado y organizado | 1.5 |
| Aplicación al proyecto final | 2 |
| Uso de GitHub e IA documentada | 1.5 |

