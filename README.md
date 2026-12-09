# NOMBRE DEL PROYECTO

> Landing page de   VALHALLAN LANDING: breve frase de qué es y para quién.



## Vista previa

Abre `index.html` en el navegador. No necesita instalación.

## Tecnologías

- HTML5 semántico
- Tailwind CSS v3 
- Google Fonts:


## Estructura

```
NOMBRE-CARPETA/
├── index.html
└── assets/
    ├── img/
   
```

## Secciones

| Sección | `id` |
|---|---|
| Encabezado | `#home` |
| Nosotros | `#about` |
| Espacios | `#spaces` |
| Preguntas y boletín | `#faq` |
| Opiniones | `#testimonials` |
| Precios (plus) | `#pricing` |

## Decisiones técnicas

- **Menú móvil:** `<details>` / checkbox con `<label>`, sin JavaScript.
- **Carrusel:** `overflow-x: auto` y `scroll-snap`; los indicadores enlazan a cada tarjeta.
- **Formularios:** `<label>` asociado, `type="email"`, `required` y error con `:user-invalid`.
- **Responsive:** mobile-first, con puntos de corte en 768 px y 1024 px.
- **Colores y medidas:** variables en `:root` (o `tailwind.config`).

## Accesibilidad

- [ ] Un solo `<h1>` y encabezados sin saltos
- [ ] `alt` en las imágenes
- [ ] Foco visible con `:focus-visible`
- [ ] Navegación con la tecla Tab
- [ ] Áreas táctiles de mínimo 44 px

## Revisión final

- [ ] Sin scroll horizontal a 320 px
- [ ] Probado a 768 px y 1024 px
- [ ] Sin `href="#"`, estilos en línea ni `!important`
- [ ] Validado en [validator.w3.org](https://validator.w3.org) sin errores

## Autor

DANIELA PEREZ CLAN TURING
https://uribdaniela12-create.github.io/valhalla-landing/
