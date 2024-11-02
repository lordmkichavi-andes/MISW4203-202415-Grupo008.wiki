# 🏁 **Inception - Fase Inicial**

## 📋 **Backlog de Historias de Usuario**

| **ID**  | **Descripción** | **Puntos de Historia** | **Sprint Asignado** |
|:-------:|:----------------|:----------------------:|:-------------------:|
| [**HU01**](HU01-‐-Consultar-catálogo-de-álbumes) | Consultar catálogo de álbumes | 5 | Sprint 1 |
| [**HU02**](HU02-‐-Consultar-la-información-detallada-del-álbum) | Consultar la información detallada del álbum | 3 | Sprint 2 |
| [**HU03**](HU03-‐-Consultar-listado-de-artistas) | Consultar listado de artistas. | 3 | Sprint 3 |
| [**HU04**](HU04-‐-Consultar-la-información-detallada-del-artista) | Consultar la información detallada del artista | 3 | Sprint 2 |
| [**HU05**](HU05-‐-Consultar-el-listado-de-Coleccionistas) | Consultar el listado de Coleccionistas | 2 | Sprint 2 |
| [**HU06**](HU06-‐-Consultar-la-información-detallada-del-coleccionista) | Consultar la información detallada del coleccionista | 3 | Sprint 3 |
| [**HU07**](HU07-‐-Crear-álbum) | Crear albúm | 5 | Sprint 1 |
| [**HU08**](HU08-‐-Asociar-tracks-con-un-álbum) | Asociar tracks con un albúm | 5 | Sprint 3 |


---


## 🗓 **Planificación Inicial**

[**Sprint 1**](🚀-Sprint-1)
  - HU01, HU07.
  - #### Documentación:
    - [**Cálculo de Velocidad del equipo**](https://uniandes-my.sharepoint.com/:x:/g/personal/jm_blancor1_uniandes_edu_co/EbvsPjJnMdtDjO8XyvRYgj8B5SdWkmn0Frk9UlxMPz0JGQ?e=Tzs8mx)

[**Sprint 2**](🚀-Sprint-2) 
  - HU02, HU04, HU05.

[**Sprint 3**](🚀-Sprint-3) 
  - HU03, HU06, HU08.

---


## 🎨 **Diseño de UX/UI**

- Herramienta utilizada: **Figma**.
- Enlace al prototipo navegable: [** LINK DE FIGMA **](https://www.figma.com/design/LHPjiMR6PoKYuAWbi2r7eM/Vinilos?node-id=0-1&node-type=canvas&t=GWMBEE4ae88TwvN1-0).

---

## 👥 **Reglas de Trabajo**

- **Reunión semanal**: Lunes 08:00 p.m. (Hora Colombia, GMT-5).
- **Herramientas**: Slack y Teams para la comunicación.
- **Acta de reunión inicial**: [**Ver acta**](https://docs.google.com/document/d/1_5Vzie94FU-hsvSRcMWF8i_Ll-uOjIGB/edit?usp=sharing&ouid=114589588904379458673&rtpof=true&sd=true).

---

## 🔄 **Retrospectiva DAKI**

Detalles de la retrospectiva y los aprendizajes obtenido [**Enlace a la Retrospectiva DAKI**](https://github.com/lordmkichavi-andes/MISW4203-202415-Grupo008/wiki/%23-%F0%9F%8C%9F-Retrospectiva-DAKI-%F0%9F%8C%9F).

---

## 💻 **Instrucciones para Configuración Local**

### 1. Requisitos del Entorno

Para compilar y ejecutar esta aplicación de manera local, asegúrate de tener instalado:

- **Android Studio**: versión recomendada 4.2 o superior. versión usada **2024.1.2** (Koala Feature Drop).
  
- **Java Development Kit (JDK)**: versión 11 o superior. versión usada **23.0.1**.

- **Gradle**: El proyecto incluye un archivo `gradle-wrapper`, por lo que no es necesario instalar Gradle manualmente.


### 2. Configuración Inicial

1. Clona el repositorio desde GitHub:

   - En tu terminal, utiliza el siguiente comando para descargar el proyecto:
     `git clone https://github.com/lordmkichavi-andes/MISW4203-202415-Grupo008.git`

   - Luego, entra en el directorio del proyecto con:
     `cd MISW4203-202415-Grupo008`

2. Abre el proyecto en **Android Studio**:

   - Selecciona la opción **Open an existing project** y navega hasta el directorio del proyecto.

3. **Sincroniza las dependencias**:

   - Android Studio debería detectar automáticamente el archivo `build.gradle` y comenzar la sincronización.
   - Si se presentan errores de sincronización, asegúrate de que tu versión de Gradle es compatible con la versión de Android Studio instalada.

### 3. Compilar y Ejecutar la Aplicación

1. Configura un dispositivo de prueba:

   - Puedes utilizar un emulador de Android o un dispositivo físico conectado.

2. Compila y ejecuta la aplicación:

   - En Android Studio, utiliza las opciones del menú para compilar y ejecutar el proyecto.

> La aplicación debería compilarse y desplegarse en el dispositivo seleccionado.

---

## 🔍 **Pruebas Automatizadas - Ejecución Específica de Pruebas E2E**

Este proyecto incluye pruebas de extremo a extremo (E2E) para verificar el correcto funcionamiento de las funcionalidades clave en la aplicación. Estas pruebas están diseñadas para simular la interacción del usuario en dos flujos principales.

### Clases de Prueba y Métodos

1. **AddAlbumScreenE2E**

   Esta clase de prueba verifica la funcionalidad de la pantalla para agregar un álbum en el perfil de usuario "Coleccionista".

   - **Métodos principales**:
     - `testAddAlbumSuccessfullyAsCollector`: Valida que un coleccionista puede agregar un álbum con todos los datos completos y correctos.
     - `testAlbumAdditionFailsWithIncompleteFields`: Asegura que el botón "Agregar" esté deshabilitado si hay campos incompletos, evitando la adición de álbumes con datos insuficientes.

2. **GetAlbumesScreenE2E**

   Esta clase de prueba evalúa la visualización del catálogo de álbumes para el perfil de usuario "Visitante".

   - **Métodos principales**:
     - `testAlbumCatalogIsDisplayedForVisitorProfile`: Verifica que el catálogo de álbumes se muestre correctamente cuando el perfil de usuario es "Visitante".
     - `testAlbumLoadingMessageIsDisplayed`: Confirma que se muestra un mensaje de carga mientras se obtienen los datos del catálogo de álbumes.

### Ejecución de Pruebas Individuales

Para ejecutar pruebas específicas en cada clase:

- **Desde Android Studio**:
  - Abre el archivo de prueba deseado (`AddAlbumScreenE2E.kt` o `GetAlbumesScreenE2E.kt`).
  - Haz clic derecho sobre el método de prueba que deseas ejecutar y selecciona la opción **Run 'NombreDeLaPrueba'** para ejecutarla individualmente.

- **Desde la Terminal**:

   Para ejecutar todas las pruebas de una clase completa, utiliza los siguientes comandos en la terminal:

   - Para ejecutar todas las pruebas en `AddAlbumScreenE2E`, escribe:

     `./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class="co.edu.uniandes.vinilos.AddAlbumScreenE2E"`

   - Para ejecutar todas las pruebas en `GetAlbumesScreenE2E`, escribe:

     `./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class="co.edu.uniandes.vinilos.GetAlbumCatalogE2ETest"`

> **Nota**: Los resultados de cada prueba, incluyendo el tiempo de ejecución en milisegundos, se mostrarán en la consola de Android Studio o en la terminal. Esto permite analizar el rendimiento de cada flujo de prueba.

---
