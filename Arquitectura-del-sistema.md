El presente documento describe la arquitectura del sistema de software **Vinilos**. Su propósito principal es servir como guía y referencia, proporcionando una visión estructurada del diseño técnico del sistema. Esta aplicación móvil está diseñada para gestionar colecciones de álbumes de vinilos, artistas y coleccionistas.

## Información del equipo

|Proyecto | Vinilos |
| ------ | ------ |
|    Grupo    |    008    |
|    Integrantes    |      Nombre  |
|       |      Javier Fajardo Rodríguez   |
|       |      Joyce María Blanco Romero   |
|       |      Margarita Isabel Villafañe Porras   |
|       |      Andrés Rentería  |

## Contexto del problema

La aplicación **Vinilos** está diseñada para satisfacer las necesidades de los entusiastas de la música que coleccionan álbumes de vinilos. Con la creciente popularidad de los vinilos y el interés en colecciones musicales, existe una necesidad clara de un sistema que permita a los usuarios gestionar, explorar y compartir sus colecciones.

## Requerimientos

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

------
## Stack tecnológico

1. Frontend (Móvil)
- **Lenguaje**: Kotlin
- **Plataforma**: Android (o multiplataforma usando Kotlin Multiplatform)

-----
## Estrategia de Arquitectura

- **Vista funcional**

![vynils_ Componentes](https://github.com/user-attachments/assets/166d4b88-360c-4765-8603-4acacf841ff7)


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

![Vynils_ Clases](https://github.com/user-attachments/assets/9ac1e112-d2ee-4fa0-8fe7-7f50ea7febb1)


Este es un diagrama de clases, que muestra los elementos principales del sistema y cómo se relacionan entre sí. A continuación, se describen los elementos clave del diagrama:

**Notaciones:**

| Notación | Descripción |
| ------ | ------ |
|  <img width="153" alt="Captura de pantalla 2024-10-20 a la(s) 6 16 59 p  m" src="https://github.com/user-attachments/assets/a56d4fe6-51fc-4711-836c-7a9cce614ffb">  |   Cada clase es un bloque que representa un elemento del sistema, como una persona, una acción o una entidad (como un álbum). Dentro de cada bloque, hay atributos (datos que almacena) y métodos (funciones que puede realizar).  |
|  <img width="86" alt="Captura de pantalla 2024-10-20 a la(s) 6 18 26 p  m" src="https://github.com/user-attachments/assets/edadb634-598b-478a-a2b2-7a4ab0015c1b"> | Esta línea indica una relación de agregación: La agregación es un tipo de relación de asociación más específica que indica una relación "parte-todo" entre dos clases, donde una clase (la "parte") puede existir de manera independiente de la otra (el "todo"). En otras palabras, la agregación muestra que una clase contiene o está compuesta por instancias de otra clase, pero no se considera una relación de dependencia estricta. |
|![Captura de pantalla 2024-10-24 214843](https://github.com/user-attachments/assets/c3d0e8b8-c075-4eb9-a7b8-62d33ec2f3e6)| Esta línea índica una relación de asociación: La asociación índica que las dos clases conectadas interactúan entre sí, sin que una dependa de la otra |
|![Captura de pantalla 2024-10-24 214858](https://github.com/user-attachments/assets/6d4f6ec9-1fee-481b-a790-2aa09e646e31) |Esta línea indica una relación de composición: La composición es un tipo de relación de asociación más específica que indica una relación "parte-todo" entre dos clases, donde una clase (la "parte") no puede existir de manera independiente de la otra (el "todo"). En otras palabras, la composición muestra que una clase contiene o está compuesta por instancias de otra clase y se considera una relación de dependencia estricta.|



- **Vista de desarrollo**
![Vynils_ Paquetes](https://github.com/user-attachments/assets/d51ac55d-b6b4-4952-a2a1-bb7ce517f1ce)

Este es un diagrama de paquetes, que muestra los sub-sistemas principales, cómo se relacionan entre sí  y cómo se agrupan. A continuación, se describen los elementos clave del diagrama:

| Notación | Descripción |
| ------ | ------ |
| ![Captura de pantalla 2024-10-24 215803](https://github.com/user-attachments/assets/51c0e5de-5cb2-4a38-b9fc-e66f2b4c984b) | Este es un paquete y representa un sub-sistema de la aplicación. Dentro de cada paquete podremos encontrar los componentes lógicos que le darán forma a la aplicación|
|![Captura de pantalla 2024-10-24 214843](https://github.com/user-attachments/assets/d1e36623-7cbd-4541-abc9-adadfbca6128) | Esta es una relación de asociación, la cuál representa cómo los subsistemas están conectados entre sí, es decir, cuales subsistemas se comunican. |

