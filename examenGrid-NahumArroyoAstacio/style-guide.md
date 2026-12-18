# Landing page VultureHome
## Requisitos 
- Realiza la maquetación de la landing page de VultureHome.
- Utiliza CSS Grid al menos para la maquetación de los contenedores exteriores y Flexbox en los elementos internos que consideres necesario.
- La página tiene un diseño responsive, con breakpoints en 768px y 1024px.
- El código utilizado debe estar bien estructurado, indentado, claro y comentado.
- Usa BEM para el nombrado de clases
- Utiliza variables (custom properties).
- Se puede consultar documentación offline. No está permitido el uso de IA ni agentes durante el desarrollo del ejercicio.
- Tu pantalla será monitorizada y grabada durante la realización de la prueba. Podrás ser requerido a posteriori para su defensa.

## Guía de estilos
### Colores: 
- Pizarra oscuro: #0f172a
- Pizarra medio: #1e293b 
- Ámbar Corporativo: #d97706 
- Verde Esmeralda: #15803d 
- Gris Hielo: #f8fafc 
- Blanco Puro: #ffffff  
- Gris Pizarra Suave: #64748b  
- Gris Borde Sutil: #e2e8f0 
  
### Degradados
- Hero: (180deg, rgba(15, 23, 42, 0.75) 0%, rgba(15, 23, 42, 0.45) 55%, rgba(15, 23, 42, 0.88) 100%)
- Banner intermedio: (90deg, rgba(15, 23, 42, 0.88) 0%, rgba(15, 23, 42, 0.48) 100%)

### Sombras
- Tarjetas de ventajas: 0 4px 14px rgba(15, 23, 42, 0.04)
  
### Tipografías
- Tipografías:
  - Titulares y cifras destacadas: *Montserrat*
  - Resto de textos: *Plus Jakarta Sans*
  
- Tamaño, grosor y espaciado del texto:
  - h1 (titular hero): 1.75rem, 2.25rem, 2.75rem (móvil, desktop); peso 700; altura de línea 1.2
  - h2 (títulos de sección): 1.75rem; peso 700; altura de línea 1.2
  - h3 (títulos tarjetas): 1.2rem; peso 700; altura de línea 1.2
  - Párrafos y enlaces: 1rem; pesos 400; altura de línea 1.6
  - Resto de tamaños: oscilan entre 0.75rem y 1.2rem (poner de forma aproximada)
  - iconos sociales: 2.25rem
 
### Iconografía Font Awesome
- Necesario enlazar archivo all.css suministrado y carpeta *webfonts* en la raíz del proyecto 
- Los iconos se insertan con etiqueta <i></i>
- Clases a utilizar:
  - fa-brands fa-facebook-f
  - fa-brands fa-x-twitter
  - fa-brands fa-instagram
  - fa-brands fa-linkedin-in

### Contenedor principal
  - Anchura máxima: 1200px

### Otras medidas
  - Altura mínima hero 55vh en móvil y 70vh a partir de tablet
  - Anchura logo: 260px
  - Altura imágenes blog: 185px
  - Altura imagen banner intermedio: 42vh
  - Cards: 
    - Altura imágenes cards: 215px
    - Ancho mínimo: 280px, se colocan de forma automática, sin responder a media-queries
    - Quedan siempre totalmente alineadas, independientemente de la cantidad de texto que tengan 

### Breakpoints
  - 768px
  - 1024px

## Rúbrica corrección
- Estructura carpetas y rutas
- Código (ordenado, indentado, comentado, nombres de clases representativos)
- HTML (estructurado y semántico)
- Aplicación de BEM
- Uso de variables
- Configuración y uso de fuentes
- Imágenes responsive
- Propiedades texto (tamaños, grosor, altura de línea,...)
- Pseudoelementos ::after y/o ::before
- Centrado layout y uso containers
- Dimensiones y espaciado (márgenes, paddings,...) 
- Uso de Flexbox (alineaciones, dimensionamiento)
- Grid (cuadrícula, colocación, auto-fill/auto-fit, subgrid)
- Configuración media-queries
- Prueba funcional (responsive en todas las secciones)