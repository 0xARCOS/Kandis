# Kandis

Landing pages estáticas para restaurantes italianos: una web de pedidos a domicilio y una web de trattoria con
reservas.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## Descripción

El repositorio contiene dos páginas autocontenidas (HTML, CSS y JavaScript en un único fichero cada una, sin
dependencias de compilación):

| Página | Qué es |
| --- | --- |
| `index.html` | **Delivery Italian Food**: landing de pedidos a domicilio con estética de pizzería italiana vintage (pizzas, hamburguesas y postres). |
| `trattoria.html` | **Trattoria Bella Vista**: web de restaurante con platos estrella, galería, horarios, ubicación y formulario de reserva. |

## Características

- Diseño adaptable con menú de navegación desplegable en móvil.
- Navegación con desplazamiento suave a cada sección y barra que cambia al hacer scroll.
- Animaciones de aparición (`fade-in`) al recorrer la página.
- `index.html`: secciones de menú, "¿Cómo funciona?" en cuatro pasos y formulario de pedido con validación de
  campos en el navegador.
- `trattoria.html`: formulario de reserva y enlace directo a WhatsApp.
- Iconos de Font Awesome 6 y tipografías de Google Fonts.

Los formularios solo simulan el envío (muestran un mensaje de éxito); falta conectarlos a un backend. Las fotos
de platos usan imágenes de relleno de placehold.co.

## Estructura del proyecto

```
.
├── index.html                          # Landing "Delivery Italian Food"
├── trattoria.html                      # Landing "Trattoria Bella Vista"
├── images/
│   ├── logo.png
│   └── foto_frontal_establecimientos.jpg
├── logo.png                            # Copia de images/logo.png
├── foto_frontal_establecimientos.jpg   # Copia de images/foto_frontal_establecimientos.jpg
└── ç.avif
```

## Uso

No necesita instalación. Abre `index.html` o `trattoria.html` en el navegador, o sirve la carpeta:

```sh
python3 -m http.server 8000
# http://localhost:8000/index.html
# http://localhost:8000/trattoria.html
```

## Autor

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
