# NBA News - Proyecto Web Frontend

Este proyecto consiste en un sitio web informativo dedicado a la NBA, con secciones como portada, noticias, estadísticas, transmisiones en vivo y contacto. Está construido con HTML5, Bootstrap 5 y estilos personalizados escritos en SASS/SCSS, compilados luego a CSS.

---

## Descripción del código CSS/SASS

El archivo de estilos principal contiene reglas organizadas para distintos componentes clave del sitio:

- **Sección Hero (#hero):**  
  - Contenedor de altura completa (`100vh`) con imagen de fondo y overlay oscuro para mejorar contraste.  
  - Texto centrado con animaciones suaves de aparición (`fadeInDown` para títulos, `fadeInUp` para párrafos).  
  - Uso de `z-index` para gestionar capas entre imagen, overlay y contenido.

- **Animaciones personalizadas:**  
  - `fadeInDown` y `fadeInUp`: animaciones para entradas suaves desplazando elementos verticalmente y con efecto fade.  
  - Animación `fuego`: efecto de brillo y escalado para textos destacados con colores cálidos y sombras luminosas.

- **Botones pequeños en artículos:**  
  - Estilo reducido para botones con `padding` y tamaño de fuente adecuado.

- **Resultados de partidos:**  
  - Estilos para logos de equipos, nombres y puntajes con tamaños legibles.  
  - Resaltado de filas ganadoras con fondo verde claro.  
  - Estilo para el texto "vs" que separa los equipos, con color neutro y tamaño medio.

- **Tablas:**  
  - La primera fila del cuerpo de la tabla está resaltada con fondo amarillo claro y texto en negrita para destacar líderes o elementos importantes.

- **Galería:**  
  - Ítems con bordes redondeados, sombra sutil y efecto hover que agranda la imagen y aclara su brillo.  
  - Imágenes de galería mantienen proporción con `object-fit: cover` y tienen una altura fija para uniformidad.

---

Tecnologías utilizadas
HTML5 semántico

Bootstrap 5 para diseño responsive y componentes UI

SASS/SCSS para estilos organizados, anidación y variables

CSS3 para animaciones, efectos hover y estilos visuales

Notas adicionales
La estructura modular y el uso de SASS facilita mantenimiento y escalabilidad.

Se prioriza la accesibilidad y el contraste para mejorar legibilidad.

El diseño es mobile-first y adaptativo mediante Bootstrap.

Autor
Tu Nombre

Licencia
Este proyecto está destinado para fines educativos y personales.

