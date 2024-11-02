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

### 📋 Requisitos del Entorno

Para compilar y ejecutar esta aplicación de manera local, asegúrate de tener instalado:

- **🛠️ Android Studio**: versión recomendada 4.2 o superior.  
  - **Versión usada**: 2024.1.2 (Koala Feature Drop)

- **☕ Java Development Kit (JDK)**: versión 11 o superior.  
  - **Versión usada**: 23.0.1

- **⚙️ Gradle**: El proyecto incluye un archivo `gradle-wrapper`, por lo que no es necesario instalar Gradle manualmente.

### 📝 Configuración Inicial

1. **Clona el repositorio**:
   - Abre la terminal y usa:
     ```bash
     git clone https://github.com/lordmkichavi-andes/MISW4203-202415-Grupo008.git
     cd MISW4203-202415-Grupo008
     ```

2. **Abre el proyecto en Android Studio**:
   - En **Android Studio**, selecciona **Open an existing project** y navega hasta el directorio del proyecto.

3. **Sincroniza las dependencias**:
   - Android Studio debería detectar automáticamente el archivo `build.gradle` y comenzar la sincronización.
   - Si hay errores de sincronización, verifica la compatibilidad de Gradle con tu versión de Android Studio.

### ▶️ Compilar y Ejecutar la Aplicación

1. **Configura un dispositivo de prueba**:
   - Usa un emulador de Android o un dispositivo físico conectado.

2. **Ejecuta la aplicación**:
   - En Android Studio, utiliza el botón de **Run** o presiona `Shift + F10` para compilar y desplegar la aplicación en tu dispositivo.

---

## 🔍 **Pruebas Automatizadas - Ejecución de Pruebas E2E**

El proyecto incluye pruebas de extremo a extremo (E2E) para verificar las funcionalidades clave de la aplicación. Estas pruebas simulan la interacción del usuario en dos flujos principales.

### 📂 Clases de Prueba

#### 1️⃣ **AddAlbumScreenE2E**
   - Valida la funcionalidad de la pantalla para agregar un álbum en el perfil "Coleccionista".
   - **Métodos**:
     - `testAddAlbumSuccessfullyAsCollector`: Verifica que un coleccionista puede agregar un álbum con todos los datos completos.
     - `testAlbumAdditionFailsWithIncompleteFields`: Asegura que el botón "Agregar" esté deshabilitado si faltan datos.

#### 2️⃣ **GetAlbumCatalogE2ETest**
   - Evalúa la visualización del catálogo de álbumes para el perfil "Visitante".
   - **Métodos**:
     - `testAlbumCatalogIsDisplayedForVisitorProfile`: Verifica que el catálogo se muestra correctamente.
     - `testAlbumLoadingMessageIsDisplayed`: Confirma que aparece un mensaje de carga mientras se obtienen los datos.

### 🚀 Ejecución de Pruebas

#### 🔹 Desde Android Studio:
   - Abre el archivo de prueba (`AddAlbumScreenE2E.kt` o `GetAlbumCatalogE2ETest.kt`).
   - Haz clic derecho en el método que deseas ejecutar y selecciona **Run 'NombreDeLaPrueba'**.

#### 🔹 Desde la Terminal:
   - Ejecuta todas las pruebas de una clase completa con los siguientes comandos:

     - Para **AddAlbumScreenE2E**:
       ```bash
       ./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class="co.edu.uniandes.vinilos.AddAlbumScreenE2E"
       ```

     - Para **GetAlbumCatalogE2ETest**:
       ```bash
       ./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.class="co.edu.uniandes.vinilos.GetAlbumCatalogE2ETest"
       ```

> **ℹ️ Nota**: Los resultados de cada prueba, incluyendo el tiempo de ejecución en milisegundos, aparecerán en la consola de Android Studio o en la terminal para facilitar el análisis de rendimiento.

---