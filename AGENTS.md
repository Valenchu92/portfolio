# AGENTS.md

Guía de contexto y reglas de trabajo para el repositorio del portfolio personal de Valentín Mora.

## Resumen del proyecto

Sitio web estático de una sola página construido únicamente con **HTML, CSS y Vanilla JavaScript** (sin frameworks, librerías externas ni paso de compilación), basado en el template `nisarhassan12/portfolio-template`.

## Estructura del repositorio

- `index.html`: Documento principal con las secciones `#top` (header y navegación), `#work` (proyectos), `#clients` (clientes/empresas), `#about` (perfil y CV), `#contact` (contacto) y `<footer>`.
- `index.css`: Hoja de estilos principal con fuentes locales (`@font-face`), variables CSS en `:root`, diseño responsive y clases siguiendo convención BEM.
- `index.js`: Lógica mínima en Vanilla JS para foco de teclado (`user-is-tabbing`) y visibilidad del botón `.back-to-top` al hacer scroll.
- `images/`: Imágenes, logos e íconos SVG/PNG locales.
- `fonts/`: Fuentes locales (`HKGrotesk-Regular.woff`, `Jost-Regular.ttf`).
- `README.md` y `LICENSE.md`: Documentación y licencia del template original.
- `Base de Historial Laboral y Perfil Técnico - Valentín Mora.md`: Documento de referencia local con el perfil, experiencia y proyectos reales para poblar el portfolio (ignorado por Git en `.gitignore`).

## Vista previa y verificación local

No hay dependencias que instalar ni scripts de build o test. Para probar cambios localmente con rutas relativas funcionando correctamente, servir la raíz con un servidor estático:

```bash
python3 -m http.server 8000
```

Después de editar `index.html`, `index.css` o `index.js`, verificar en navegador (escritorio y móvil) que:
- No haya errores de consola ni recursos faltantes (`./images/...`, `./fonts/...`).
- Todos los enlaces (`href`), botones e imágenes (`alt`) sean válidos y no queden placeholders del template (`Syed Ali Hussnain`, `Lorem ipsum`, `you@example.com`, enlaces `#` sin destino o comillas sin cerrar).

## Convenciones y restricciones

1. **Mantener el stack puro**: No introducir frameworks (React, Tailwind, etc.), bundlers ni dependencias de npm salvo pedido explícito.
2. **Estilos y BEM**:
   - Usar `rem` teniendo en cuenta que `html` define `font-size: 62.5%` (`1rem = 10px` en escritorio, `52%` en `max-width: 1000px`).
   - Reutilizar las variables definidas en `:root` (`--black`, `--pink`, `--white`, `--white-1`, `--gutter-*`, `--font-size-*`) y mantener la nomenclatura BEM existente (`.work__box`, `.about__content`, `.footer__social-links`, etc.).
3. **Activos locales**:
   - Guardar nuevas imágenes en `images/` y referenciarlas con rutas relativas (`./images/...`).
   - Para capturas en `.work__image`, mantener proporciones homogéneas entre proyectos (el template recomienda `1366 x 767px`).
4. **Accesibilidad**:
   - Conservar los `role` semánticos, el manejo de foco con teclado (`user-is-tabbing` en `index.js`) y escribir atributos `alt` y `title` claros en español o inglés según el idioma elegido para el sitio.
5. **Privacidad y Git**:
   - No modificar `.gitignore` para trackear `Base de Historial Laboral y Perfil Técnico - Valentín Mora.md`.
   - Antes de publicar datos de contacto en `index.html` (como teléfono personal), confirmar explícitamente con el usuario qué datos desea hacer públicos.

