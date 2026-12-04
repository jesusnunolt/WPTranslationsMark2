# Cómo contribuir a `wp-po-translator-es`

¡Las aportaciones de traductores, PTEs y GTEs de la comunidad de WordPress España (`es_ES`) son muy bienvenidas!

## Qué tipo de contribuciones aceptamos

- **Nuevos términos en el glosario (`references/glosario-es-es.md`):** términos recurrentes de WordPress, Gutenberg, WooCommerce o ecosistemas habituales (constructores visuales, formularios, SEO, RGPD/privacidad, accesibilidad) con su traducción consensuada en `es_ES` y una nota breve de contexto.
- **Ajustes a las reglas de traducción (`SKILL.md`):** mejoras para casos límite de sintaxis gettext, manejo de etiquetas, plurales, *changelogs* o *readmes*.
- **Correcciones:** erratas, contradicciones con el glosario oficial de Polyglots o mejoras de claridad.

## Criterios para el glosario

Antes de proponer un término en `references/glosario-es-es.md`:

1. Comprueba el [glosario oficial de WordPress España (`es_ES`)](https://translate.wordpress.org/locale/es/default/glossary/). En caso de conflicto, siempre prevalece el criterio oficial de Polyglots `es_ES`.
2. Indica el contexto cuando una palabra en inglés tenga varias traducciones según su categoría gramatical o uso (por ejemplo, `Post` como sustantivo *Entrada* frente a verbo *Publicar*).
3. Mantén las entradas concisas para no sobrecargar el contexto del modelo de IA.

## Cómo enviar tus cambios

1. Haz un *fork* del repositorio y crea una rama descriptiva (por ejemplo, `glosario/terminos-woocommerce`).
2. Realiza tus cambios manteniendo el formato de las tablas Markdown.
3. Abre una *Pull Request* explicando brevemente el motivo del cambio y, si aplica, ejemplos reales de cadenas de `translate.wordpress.org`.
