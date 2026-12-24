# sistema-academico

Prototipo navegable de un sistema académico, hecho en un solo archivo HTML con CSS y JavaScript vanilla. Muestra cómo se vería el sistema para cuatro roles: administrador, coordinador, docente y estudiante.

**[Ver la demo](https://jeancaicedo.github.io/sistema-academico/)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

![Panel del administrador](docs/captura.png)

## Qué es y qué no es

Es una maqueta para mostrar las pantallas y el flujo. No tiene backend, base de datos ni inicio de sesión real: se entra eligiendo un rol.

Lo que sí responde:

- Menú y pantallas distintas para cada rol.
- Búsqueda en las tablas.
- Registro de asistencia con un sensor simulado y registro manual cuando el sensor falla. Los registros se pierden al recargar la página.

Lo que es solo maqueta:

- Los formularios no guardan nada, y cada uno lo avisa. El botón Editar abre el mismo formulario vacío.
- Las cifras de los paneles, las notas y los horarios son datos de ejemplo escritos en el código. Las personas son inventadas.

## Ejecución

Abrir `index.html` en el navegador. No hay nada que instalar.

## Autor

Jean Caicedo — [@JeanCaicedo](https://github.com/JeanCaicedo)

## Licencia

[MIT](LICENSE)
