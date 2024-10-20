El presente documento describe la arquitectura del sistema de software **Vinilos**. Su propósito principal es servir como guía y referencia, proporcionando una visión estructurada del diseño técnico del sistema. Esta aplicación móvil está diseñada para gestionar colecciones de álbumes de vinilos, artistas y coleccionistas.

##- **Información del equipo**

|Proyecto | Vinilos |
| ------ | ------ |
|    Grupo    |    008    |
|    Integrantes    |      Nombre  |
|       |      Javier Fajardo Rodríguez   |
|       |      Joyce María Blanco Romero   |
|       |      Margarita Isabel Villafañe Porras   |
|       |      Andrés Rentería  |

##- **Contexto del problema**

La aplicación **Vinilos** está diseñada para satisfacer las necesidades de los entusiastas de la música que coleccionan álbumes de vinilos. Con la creciente popularidad de los vinilos y el interés en colecciones musicales, existe una necesidad clara de un sistema que permita a los usuarios gestionar, explorar y compartir sus colecciones.

##- **Requerimientos**

1. **Consultar catálogo de álbumes**
   - El sistema debe permitir a los usuarios consultar una lista de álbumes disponibles.

2. **Consultar la información detallada de un álbum**
   - El sistema debe mostrar detalles de un álbum, incluyendo:
     - Nombre del álbum
     - Artista
     - Año de lanzamiento
     - Lista de canciones

3. **Consultar el listado de artistas**
   - El sistema debe mostrar una lista de artistas disponibles en la aplicación.

4. **Consultar la información detallada de un artista**
   - El sistema debe mostrar detalles de cada artista, incluyendo:
     - Nombre
     - Discografía
     - Géneros musicales

5. **Consultar el listado de coleccionistas**
   - El sistema debe mostrar un listado de coleccionistas registrados en la aplicación.
   - Los usuarios deben poder ver colecciones públicas de vinilos.

6. **Consultar la información detallada de un coleccionista**
   - El sistema debe permitir ver información de los coleccionistas, incluyendo:
     - Nombre del coleccionista
     - Colección de vinilos pública

7. **Crear y gestionar una colección de vinilos (para coleccionistas)**
   - Los coleccionistas deben poder crear y gestionar su propia colección de vinilos.
   - El sistema debe permitir agregar, editar o eliminar álbumes de la colección personal.

------
##- **Stack tecnológico**

1. Frontend (Móvil)
- **Lenguaje**: Kotlin
- **Plataforma**: Android (o multiplataforma usando Kotlin Multiplatform)

-----
##- **Estrategia de Arquitectura**

- **Vista funcional**

![diagramas_uniandes_202404-page-13](https://github.com/user-attachments/assets/2205a466-261b-4823-9ffb-e56e0758020c)

Este es un diagrama de componentes, que muestra cómo está organizado el sistema en términos de módulos o componentes principales y cómo interactúan entre ellos. A continuación se explica de forma sencilla cada parte y las notaciones utilizadas:

**Estructura General:** El diagrama está dividido en dos capas principales:

- Actividades: La parte del sistema que corresponde a las pantallas de la aplicación donde el usuario puede consultar y gestionar álbumes, artistas y coleccionistas.
- Proveedores: Encapsula el acceso a las fuentes de datos (bases de datos o APIs), gestionando la obtención, almacenamiento y actualización de información relacionada con álbumes, artistas, tracks y coleccionistas.

**Notaciones:**

| Notación | Descripción |
| ------ | ------ |
|    <img width="180" alt="Captura de pantalla 2024-10-20 a la(s) 6 10 48 p  m" src="https://github.com/user-attachments/assets/c9bb7845-f707-4858-a61b-f5f088d2270f">|   Cada rectángulo representa un módulo del sistema, que es como un bloque que tiene una tarea específica.     |
|    <img width="148" alt="Captura de pantalla 2024-10-20 a la(s) 6 11 53 p  m" src="https://github.com/user-attachments/assets/4a43c706-6b2d-4b49-a5fc-34bc2b0a5916">  |     Estas líneas muestran cómo los módulos se comunican o interactúan entre ellos.   |
|    <img width="116" alt="Captura de pantalla 2024-10-20 a la(s) 6 12 03 p  m" src="https://github.com/user-attachments/assets/49b98bc0-3541-475b-b0c1-18ea6b707865">  |     Estos círculos etiquetados son los puntos donde un componente ofrece una funcionalidad específica que puede ser usada por otro componente.  |


- **Vista de información**

![class-diagram__1_](uploads/2469deffaa2d1ce793e5134bff8d067d/class-diagram__1_.jpeg)


Este es un diagrama de clases, que muestra los elementos principales del sistema y cómo se relacionan entre sí. A continuación, se describen los elementos clave del diagrama:

**Notaciones:**

| Notación | Descripción |
| ------ | ------ |
|  ![Captura_de_pantalla_2024-10-13_a_la_s__2.56.29_p._m.](uploads/435afac9e0a5f680041c119d1737ade4/Captura_de_pantalla_2024-10-13_a_la_s__2.56.29_p._m..png)  |   Cada clase es un bloque que representa un elemento del sistema, como una persona, una acción o una entidad (como un álbum). Dentro de cada bloque, hay atributos (datos que almacena) y métodos (funciones que puede realizar).  |
|  ![Captura_de_pantalla_2024-10-13_a_la_s__2.58.47_p._m.](uploads/c03bb92483829c9281d23bb0e412de08/Captura_de_pantalla_2024-10-13_a_la_s__2.58.47_p._m..png) | Esta línea indica una relación de agregación: La agregación es un tipo de relación de asociación más específica que indica una relación "parte-todo" entre dos clases, donde una clase (la "parte") puede existir de manera independiente de la otra (el "todo"). En otras palabras, la agregación muestra que una clase contiene o está compuesta por instancias de otra clase, pero no se considera una relación de dependencia estricta. |
|  ![Captura_de_pantalla_2024-10-13_a_la_s__3.01.45_p._m.](uploads/3af801b710468aff3fccc9aff9517314/Captura_de_pantalla_2024-10-13_a_la_s__3.01.45_p._m..png) | Esta línea indica una relación de asociación: Una relación de asociación representa una conexión entre dos clases que indica que una clase (llamada "clase que contiene") utiliza o está relacionada de alguna manera con otra clase (llamada "clase objetivo"). Esta relación se suele indicar con una línea que conecta las dos clases.|


