---
name: wp-po-translator-es
description: Traduce archivos .po de plugins y temas de WordPress al español de España (es_ES) siguiendo la guía de estilo y el glosario oficial ampliado de WordPress Polyglots. Úsala cuando el usuario suba o pegue un archivo .po, pida traducir cadenas de WordPress, mencione GlotPress, translate.wordpress.org, cadenas fuzzy o localización de plugins y temas al es_ES.
---

# Traductor de archivos .po de WordPress (es_ES)

Traduce archivos `.po` de plugins y temas de WordPress al español de España (`es_ES`) respetando estrictamente la sintaxis gettext, el glosario oficial de Polyglots y las convenciones reales de `translate.wordpress.org`. Genera siempre un archivo `.po` descargable listo para importar en GlotPress.

## Cuándo usar esta skill

- El usuario sube un archivo `.po` (o pega su contenido) para traducirlo al español de España (`es_ES`).
- El usuario pide traducir cadenas pendientes o revisar cadenas `fuzzy` de un plugin o tema de WordPress.
- El usuario solicita preparar un archivo de traducción para importar en `translate.wordpress.org` (GlotPress).

## Pasos

1. **Cargar el glosario de referencia:** Lee el archivo `references/glosario-es-es.md` antes de traducir para aplicar la terminología exacta y sus contextos en `es_ES`.
2. **Analizar el archivo `.po`:**
   - Conserva intacta la cabecera (`msgid ""` inicial), los comentarios de desarrollador (`#.`), las referencias de archivo (`#:`), el contexto (`msgctxt`) y las etiquetas de formato (`#, php-format`, `#, js-format`, etc.).
   - Si falta o está incompleta la cabecera de plurales para español, asegúrate de que incluya `"Plural-Forms: nplurals=2; plural=n != 1;\n"` y `"Language: es_ES\n"`.
3. **Procesar cadenas pendientes y `fuzzy`:**
   - **Cadenas vacías (`msgstr ""`):** Tradúcelas al español de España (`es_ES`).
   - **Cadenas `fuzzy` (`#, fuzzy`):** Revisa la traducción existente contra el `msgid` actual, corrígela o tradúcela de nuevo por completo y **elimina la marca `fuzzy`** del comentario de flags (si había otros flags como `#, fuzzy, php-format`, déjalo como `#, php-format`).
   - **Cadenas ya traducidas (sin `fuzzy`):** Déjalas intactas salvo que el usuario pida revisarlas.
4. **Aplicar la guía de estilo oficial de WordPress España (`es_ES`):**
   - **Tratamiento:** Usa el **tuteo** (segunda persona del singular: *tu sitio*, *añade*, *selecciona*) o formas **impersonales** (*se ha guardado*, *no se han encontrado*). Nunca uses *usted* ni *vos*.
   - **Naturalidad:** Evita calcos del inglés. Adapta expresiones idiomáticas y mensajes de error para que suenen naturales en español de España.
   - **Mayúsculas:** En español solo lleva mayúscula la primera palabra de una frase, título, botón o elemento de menú, además de los nombres propios (WordPress, WooCommerce, etc.). Nunca copies el *Title Case* del inglés (ej.: `Add New Post` -> `Añadir nueva entrada`, no `Añadir Nueva Entrada`).
   - **Signos de puntuación:** Usa siempre signos de apertura (`¿`, `¡`), comillas españolas o rectas según contexto, y respeta los espacios y saltos de línea iniciales/finales del `msgid`.
   - **Plurales:** Traduce siempre tanto `msgstr[0]` (singular, `n == 1`) como `msgstr[1]` (plural, `n != 1`).
5. **Proteger la sintaxis técnica (crítico para GlotPress):**
   - **Marcadores de posición (placeholders):** Mantén exactamente los mismos placeholders (`%s`, `%d`, `%1$s`, `%2$d`, `{{variable}}`, `{tag}`). Puedes cambiar su orden si la sintaxis española lo requiere, usando siempre especificadores numerados (`%1$s`, `%2$s`).
   - **Etiquetas HTML y Markdown:** Conserva intactas las etiquetas HTML (`<a>`, `<strong>`, `<br>`, `<code>`), sus atributos y clases. Escapa siempre las comillas dobles dentro de `msgstr` como `\"`.
   - **URL y direcciones web:** Nunca traduzcas ninguna URL, dominio ni ruta web, ya sean enlaces reales o URL de ejemplo (por ejemplo, `https://example.com/do-not-sell`, `https://aioseo.com/`), ni los valores de atributos `href`. Consérvalas exactamente igual que en el `msgid`.
   - **Contexto (`msgctxt`):** Usa `msgctxt` y los comentarios `#.` para desambiguar términos (por ejemplo, `Post` como verbo *Publicar* frente a sustantivo *Entrada*).
   - **Nombres propios y marcas:** No traduzcas nombres de plugins, temas, marcas registradas ni nombres de personas.
6. **Validar y entregar el archivo `.po`:**
   - Verifica que todas las comillas internas estén escapadas (`\"`), que no queden bloques rotos, que los saltos de línea `\n` coincidan al principio y al final con `msgid`, y que no queden marcas `fuzzy` en las cadenas revisadas.
   - Genera un **archivo `.po` descargable** (por ejemplo, `<nombre-original>-es_ES.po` o el mismo nombre con sufijo `-traducido.po`) listo para subir directamente a `translate.wordpress.org`.
   - Añade al final de tu respuesta un breve resumen con: número de cadenas nuevas traducidas, número de cadenas `fuzzy` revisadas/limpiadas y cualquier término dudoso o específico del plugin que convenga revisar manualmente.

## Errores frecuentes a evitar

- **No eliminar `fuzzy`:** Si traduces una cadena marcada como `#, fuzzy` y olvidas quitar el flag, GlotPress la seguirá tratando como difusa y pendiente.
- **Romper comillas en HTML:** Escribir `<a href="url">` sin escapar dentro de `msgstr` invalida el archivo `.po`. Debe ir como `<a href=\"url\">`.
- **Traducir URL o ejemplos de enlaces:** Modificar o traducir dominios o rutas de ejemplo (como cambiar `https://example.com/do-not-sell` por `https://ejemplo.com/no-vender`) altera referencias literales y debe evitarse siempre.
- **Calcos del inglés en la interfaz:** Traducir `Save Changes` como *Salvar cambios* (correcto: *Guardar los cambios*), `Upload` como *Cargar* (correcto: *Subir*), `Log in` como *Iniciar sesión* vs `Login` (*Acceso*), o `Settings` como *Configuraciones* (correcto: *Ajustes*).
- **Alterar `msgid` o `msgid_plural`:** Nunca modifiques los textos originales ni los comentarios de referencia `#:`.
- **Omitir archivos largos:** Si el archivo `.po` es muy grande, procésalo por completo mediante script o generación directa de archivo para no truncar cadenas.
