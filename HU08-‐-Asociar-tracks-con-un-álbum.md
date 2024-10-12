## **Descripción**
Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo.

---

## **Criterios de aceptación**
- [ ] **El sistema debe:**
  - [ ] El usuario debe estar autenticado como coleccionista para poder agregar un track a un álbum .
  - [ ] Si el usuario no está autenticado, se debe mostrar un mensaje de error y redirigirlo a la pantalla de inicio de sesión.
  - [ ] El coleccionista debe poder seleccionar un álbum existente al que desee agregar tracks.

  - [ ] El sistema debe permitir la búsqueda o selección de un álbum específico desde la colección del coleccionista.
  - [ ] El coleccionista debe tener la opción de agregar uno o varios tracks a un álbum desde la pantalla de detalles del álbum.

  - [ ] Cada track debe incluir los siguientes campos obligatorios:
                    Nombre del track.
                    Duración (en formato HH:MM).
  - [ ] El sistema debe permitir agregar el track con éxito solo si todos los campos están completos y en el formato correcto.
  - [ ] El sistema debe validar que el nombre del track no esté vacío.
  - [ ] El campo de duración debe estar en el formato de tiempo correcto (HH:MM) y no puede estar vacío.
  - [ ] Al agregar un track, el sistema debe asociarlo correctamente con el álbum seleccionado.
  - [ ] El track debe aparecer inmediatamente en la lista de tracks asociados al álbum.
  - [ ] Al completar el proceso de agregar un track, el sistema debe mostrar un mensaje de confirmación indicando que el track ha sido agregado exitosamente al álbum.
  - [ ] El sistema debe actualizar la lista de tracks asociados al álbum en tiempo real, sin necesidad de recargar la página. 
  - [ ] Si ocurre un error durante el proceso de agregar un track, como problemas de conexión o errores de validación, el sistema debe mostrar un mensaje de error claro con la opción de reintentar.
  - [ ] Si el álbum no existe o no está disponible, el sistema debe notificar al coleccionista con un mensaje adecuado.

---

## **Wireframes**
- Búsqueda de álbumes
<img width="171" alt="Captura de pantalla 2024-10-12 a la(s) 9 30 51 a  m" src="https://github.com/user-attachments/assets/6b7cf9e3-f77b-4db3-91a5-537c9a299b7e">

- Detalle de álbum opción agregar track:
<img width="171" alt="Captura de pantalla 2024-10-12 a la(s) 9 31 00 a  m" src="https://github.com/user-attachments/assets/c6038d77-2029-46b1-a940-27d64e4c12e0">

- Formulario inicial: Agregar track
<img width="171" alt="Captura de pantalla 2024-10-12 a la(s) 9 31 07 a  m" src="https://github.com/user-attachments/assets/54fb442f-7cde-4ebc-bd90-182689422d7d">

- Formulario con errores: Agregar track
<img width="171" alt="Captura de pantalla 2024-10-12 a la(s) 9 31 15 a  m" src="https://github.com/user-attachments/assets/275535eb-aa41-4ead-8ab3-33240405b213">

- Formulario validado:
<img width="171" alt="Captura de pantalla 2024-10-12 a la(s) 9 31 25 a  m" src="https://github.com/user-attachments/assets/040e04bf-8cfb-4133-8457-c1c440a1a4e6">

- Track agregado exitosamente:
<img width="171" alt="Captura de pantalla 2024-10-12 a la(s) 9 31 33 a  m" src="https://github.com/user-attachments/assets/a635f381-eff5-49f3-a0b6-17d61fe111d1">

