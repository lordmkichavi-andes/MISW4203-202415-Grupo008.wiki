## **Descripción**
Como coleccionista quiero agregar un albúm al listado.
---

## **Criterios de aceptación**
- [ ] **El sistema debe:**
  - [ ] El sistema debe validar que todos los campos obligatorios del álbum (nombre, portada, fecha de lanzamiento, descripción, género y sello discográfico) estén completos antes de permitir la creación del álbum.
  - [ ] Si algún campo obligatorio no se completa o está en un formato incorrecto, el sistema debe mostrar un mensaje de error claro con la razón específica en los siguientes casos: "Todos los campos son obligatorios, por lo tanto se debe mostrar un mensaje de validación por cda campo faltante", "La duplicidad del albúm se debe validar con el siguiente mensaje:El nombre del albúm no debe estar duplicado", "Algunos campos debe mostrarse en el formato correcto por ejemplo: La portada debe ser una URL válida, La fecha de lanzamiento debe estar en un formato de fecha válido.".
  - [ ] Si todos los campos son válidos, el álbum debe ser creado correctamente y almacenado en la base de datos.
  - [ ] La respuesta debe incluir nuevo registro creado del álbum en el listado general de albumes.  

---

## **Wireframes**
- Agregar nuevo álbum:
<img width="186" alt="Captura de pantalla 2024-10-11 a la(s) 8 46 48 p  m" src="https://github.com/user-attachments/assets/e86b7e7c-573e-47a6-9480-07c077632a85">

- Formulario nuevo álbum:
<img width="184" alt="Captura de pantalla 2024-10-11 a la(s) 8 47 04 p  m" src="https://github.com/user-attachments/assets/438e53e6-b320-4fab-81f4-200fe9615f76">

- Formulario con errores:
<img width="184" alt="Captura de pantalla 2024-10-11 a la(s) 8 47 11 p  m" src="https://github.com/user-attachments/assets/fa7902d4-7c12-456c-abd6-3f58a17b369c">

- Formulario habilitado
<img width="184" alt="Captura de pantalla 2024-10-11 a la(s) 8 47 16 p  m" src="https://github.com/user-attachments/assets/36f5a825-713d-4200-895a-c3907fbd0405">

- Álbum agregado correctamente
<img width="219" alt="Captura de pantalla 2024-10-11 a la(s) 10 20 49 p  m" src="https://github.com/user-attachments/assets/fe766485-78ba-4f8e-b156-76cf876fd8f3">

