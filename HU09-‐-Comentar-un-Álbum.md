| Identificador           | HU09                 | 
|-------------------------|--------------------------------| 
| Nombre                  |    Comentar un álbum     | 
| Puntos de HU | 5 |
| Descripción             |    **Como** coleccionista **quiero** comentar un álbum **para** dar a conocer mi opinión    | 
| Criterios de aceptación |  |
|| El usuario debe poder ver un formulario con un campo de área de texto para ingresar su comentario cuando acceda a la _sección de comentarios _ de un álbum con el _botón de la sección para agregar un comentario_ en la parte _superior derecha_ del _detalle del álbum_ |
|| El formulario de comentario contredrá una sección del usuario que realiza el comentario, las estrellas que desea asignar al comentario y el cuadro de texto para realizar el comentario |
|| Si el comentario excede una longitud definida (500 caracteres), se debe mostrar un mensaje de error indicando el límite de caracteres: _El comentario supera el límite de caracteres (500)_ |
|| Si el usuario no selecciona las estrellas de calificación deberá salir un mensaje de: _Seleccione la calificación por número de estrellas_ |
|| El usuario debe poder enviar su comentario utilizando un botón claramente identificado como _Comentar_ |
|| El usuario debe poder cancelar el envío de su comentario utilizando un botón identificado como _Cancelar_ |
|| El botón de _Comentar_ y _Cancelar_ se encontrarán en las sección inferior del área del comentario a publicar |
|| Al enviar el comentario, se debe mostrar un mensaje de confirmación de éxito: _Comentario publicado correctamente_ |
|| El comentario debe aparecer inmediatamente en la lista de comentarios debajo del álbum al enviarse y registrarse de manera correcta |
|| El usuario debe poder ver las _estrellas_ asignadas como calificación al comentario |
|| Si ocurre un error en la publicación, se debe mostrar un mensaje de error: _Error al publicar el comentario, inténtelo de nuevo_ |
| Mockups | | 
| Navegación a sección de álbumes| ![image](https://github.com/user-attachments/assets/885a3865-332d-4f45-aa00-b223694c40bd) |
|Vista de ingreso detalle de álbum|  ![image](https://github.com/user-attachments/assets/f61d98ba-620e-457f-b5f8-993050238894) |
| Sección de lista de comentario de álbum | ![image](https://github.com/user-attachments/assets/18c322cd-5da0-4f78-83b1-90153e84ef40) |
| Modal de ingreso de comentario | ![image](https://github.com/user-attachments/assets/8934e1e6-b7a1-48bd-8222-c9c2b687194b) |
| Mensaje de éxito de comentario | ![image](https://github.com/user-attachments/assets/3b0ae4e5-96b6-467d-932a-81a7d9d9e6e1) |
| Mensajes de errores de comentario | ![image](https://github.com/user-attachments/assets/1a872fc8-c1a8-4398-b6a5-b04155f069b4)|

| Autor                   | Luis Alejandro Bogotá   | 

### Revisión
| Criterio      | Comentario       | Realizado por |
|---------------|------------------|---------------|
| Completo      | La historia no es completa; agregaría un screenshot del mensaje de error durante la publicación. **Corregido, se añaden mensajes de flujo cuando hay mensajes de error en la publicación de comentarios** | Jaime Gallo |
| Consistente   | La historia es consistente. | Jaime Gallo |
| Negociable    | La historia es negociable, pues se pueden ajusta detalles durante su implementación. | Jaime Gallo |
| Valiosa       | La historia genera valor para el negocio. | Jaime Gallo |
| Estimable     | La historia contiene suficiente información para estimarla. | Jaime Gallo |
| Pequeña       | La historia es lo suficientemente pequeña para trabajarse durante una iteración. | Jaime Gallo |
| Comprobable   | Cada uno de los criterios de aceptación son comprobables. | Jaime Gallo |