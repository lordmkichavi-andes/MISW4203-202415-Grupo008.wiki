## 📋 **Historias de Usuario asignadas al Sprint 3**

| **ID**  | **Descripción** | **Puntos de Historia** |
|:-------:|:----------------|:----------------------:|
| [**HU05**](HU05-‐-Consultar-el-listado-de-Coleccionistas) | Consultar listado de coleccionistas | 3 |
| [**HU06**](HU06-‐-Consultar-la-información-detallada-del-coleccionista) | Consultar la información detallada del Coleccionista | 3 |
| [**HU08**](HU08-‐-Asociar-tracks-con-un-álbum) | Asociar tracks con un álbum | 5 |

---

## 🛠 **Tareas Principales**

- **HU05**: 
  - Crear la interfaz para listar coleccionistas disponibles.
  - Consumir la API para obtener el listado de coleccionistas.
  - Implementar la funcionalidad de búsqueda o filtrado de coleccionistas.
  - Manejar errores de carga de datos y mostrar un mensaje al usuario.

- **HU06**: 
  - Crear la interfaz para mostrar el perfil detallado de un coleccionista.
  - Consumir la API para obtener los detalles del coleccionista.
  - Presentar la información del coleccionista en la UI, incluyendo su colección.
  - Gestionar la navegación entre el listado de coleccionistas y su perfil detallado.

- **HU08**: 
  - Crear la interfaz para agregar tracks a un álbum existente.
  - Consumir el endpoint de la API para obtener y asociar tracks al álbum.
  - Implementar lógica para agregar o eliminar tracks del álbum.
  - Manejar respuestas de éxito o error al asociar los tracks.

---

## 👥 **Asignación de Historias**

- **HU05**: Andres Renteria
- **HU06**: Margarita Villafañe
- **HU08**: Javier Fajardo

---

## 📅 **Fechas Importantes**

- **Inicio del Sprint**: 18-11-2024
- **Revisión del Sprint**: 23-11-2024
- **Fin del Sprint**: 30-11-2024

## 🤖 **Revisión de sprint**

- [**APK Sprint 3 - Semana 7 - v3.0.1**](https://github.com/lordmkichavi-andes/MISW4203-202415-Grupo008/blob/3.0.0/app/apks/app-3.0.1.apk)
- [**Documento de perfilamiento**](https://uniandes-my.sharepoint.com/:w:/g/personal/af_renteria2_uniandes_edu_co/EZSccGY7rwVJiOWwETMSEfcBxVWZwK7k_v_JOONmpohuCA?e=sXrKUP)
- [**Documento de perfilamiento - PDF**](https://drive.google.com/file/d/1c-9Mc5XC788IvdUdLNzS23zzY4Cj2Cev/view?usp=sharing)

## 🧪 **Estrategia de Pruebas**  
[**Estrategia de Pruebas y Análisis de Capacidad - Versión 3.0**](https://uniandes-my.sharepoint.com/:w:/g/personal/jm_blancor1_uniandes_edu_co/EYY2GxAbR4BEu-TGpSf99roBDyhWUjAOQ6WoP0x7-HMVlA?e=sx887p)


[**Inventario de Casos de Prueba - Versión 3.0**](https://uniandes-my.sharepoint.com/:w:/g/personal/af_renteria2_uniandes_edu_co/EXAcA-rq3wVMpySwDuvIvOwBnud97PRuevPSJ_B_5h7HgA?e=YRz4M2)

# **⚡ Micro-Optimizaciones en el Proyecto Vinilos**

El proyecto **Vinilos** implementa diversas micro-optimizaciones en su código para garantizar un funcionamiento más eficiente. A continuación, se presentan las principales optimizaciones.

---

## **📑 Lazy Loading en Listas**
- Componentes como **LazyColumn** son utilizados en las pantallas `CollectorsListScreen` y `CollectorDetailScreen` para cargar elementos de forma diferida, minimizando el uso de memoria y mejorando el rendimiento.

---

## **🚀 Manejo Reactivo del Estado**
- Se emplean **`StateFlow`** y **`collectAsStateWithLifecycle`** en clases relacionadas con la UI para observar y manejar los estados de forma reactiva, como en los `ViewModel` y adicional en la pantalla `CollectorListScreen`.

---

## **📉 Consumo de Memoria**
- Uso de **`remember`** en composables para evitar recomposiciones innecesarias y preservar el estado local.
- Centralización de estilos y configuraciones visuales utilizando **`MaterialTheme`**, lo que reduce redundancias y facilita la personalización de componentes.

---

## **🛠️ Accesibilidad**
- **Mejora del contraste de colores** siguiendo las pautas de accesibilidad WCAG (Web Content Accessibility Guidelines), asegurando que los textos y elementos gráficos sean legibles en diferentes condiciones de iluminación.
- **Orden lógico** en la navegación por botones, asegurando que los usuarios puedan navegar fácilmente con lectores de pantalla.
- **Etiquetas descriptivas** en imágenes, íconos y botones mediante el uso de `contentDescription` y `testTag` para facilitar la comprensión y las pruebas automatizadas.
