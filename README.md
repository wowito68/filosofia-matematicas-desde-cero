# Filosofía de las Matemáticas desde Cero

Curso abierto de filosofía de las matemáticas: qué son los objetos matemáticos, cómo los conocemos, qué es una demostración y qué hacer con el infinito. Recorre el platonismo, el empirismo, el logicismo, el formalismo, el intuicionismo, los teoremas de Gödel y el estructuralismo, con lecturas de fuentes originales en traducción propia y programas cortos en Python que convierten las preguntas en experimentos.

## Publicación

Cada clase es un Markdown con encabezado de Jekyll. El tema es Just the Docs, el mismo de los demás cursos del blog. Las fórmulas se escriben entre `$$` y KaTeX las dibuja en el navegador. El flujo `.github/workflows/pages.yml` compila con Jekyll y publica en GitHub Pages en cada push a `main`.

Para activar la publicación la primera vez: `Settings → Pages → Build and deployment → Source: GitHub Actions`.

## Cómo ampliar el curso

- Cada módulo es una carpeta con un `index.md` y una clase por archivo, numeradas `01-`, `02-`, …
- Una clase nueva lleva `parent` con el título exacto del módulo y un `permalink` propio.
- Al agregar una clase, enlázala en el `index.md` del módulo y actualiza el estado en la portada.
- Las lecturas son textos de dominio público en México (autores muertos hace más de cien años), traducidos directamente del original. Las ideas de autores más recientes se presentan en paráfrasis, sin citas.
- Al agregar una clase, añade su lectura a `lecturas.md`, la página que reúne todas las fuentes del curso.

## Desarrollo local

- `bundle install && bundle exec jekyll serve`
- El código de las clases usa solo Python estándar: `python3` basta para ejecutarlo.
