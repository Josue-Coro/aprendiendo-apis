# Sesión 2: métodos HTTP con JSONPlaceholder

| Método | URL | Body enviado | Código recibido | Qué devolvió |
| --- | --- | --- | --- | --- |
| GET | /posts/1 | - | 200 | El post completo |
| GET | /posts/99999 | - | 404 | {} (JSON vacío) |
| POST | /posts | {"title":"Mi post","body":"Hola","userId":1} | 201 | El post con id 101 |
| PUT | /posts/1 | id, title, body y userId | 200 | |
| PATCH | /posts/1 | solo title | 200 | |
| DELETE | /posts/1 | - | | |

## Diferencia entre PUT y PATCH
(escríbela con tus palabras)