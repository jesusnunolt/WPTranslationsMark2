# wp-po-translator-es

Skill de IA para traducir archivos `.po` de plugins, temas y archivos *readme* de WordPress al **español de España (`es_ES`)** siguiendo la guía de estilo y el glosario oficial ampliado de **WordPress Polyglots** (`translate.wordpress.org`).

## Características principales

- **Terminología `es_ES` consistente:** incluye un glosario ampliado (`references/glosario-es-es.md`) basado en el glosario oficial de WordPress España y en traducciones reales aprobadas en GlotPress (núcleo, Gutenberg, WooCommerce, seguridad y acciones de interfaz).
- **Guía de estilo oficial de WordPress España:** aplica tuteo o formas impersonales (nunca *usted* ni *vos*), mayúsculas propias del español (evitando el *Title Case* inglés), signos de apertura (`¿`, `¡`) y expresiones naturales.
- **Gestión de cadenas pendientes y `fuzzy`:** traduce cadenas vacías (`msgstr ""`) y revisa/corrige cadenas difusas (`#, fuzzy`), eliminando automáticamente la etiqueta `fuzzy` para que GlotPress las acepte al importar.
- **Protección estricta de sintaxis gettext:** conserva intactos los marcadores de posición (`%s`, `%d`, `%1$s`, `{tag}`), etiquetas HTML/React con comillas escapadas (`\"`), bloques multilínea, formas plurales (`msgstr[0]` / `msgstr[1]`), contextos (`msgctxt`), referencias (`#:`) y comentarios para traductores (`#.`).
- **URL siempre intactas:** prohíbe expresamente traducir direcciones web, dominios, rutas o URL de ejemplo (`https://example.com/...`) y atributos `href`.
- **Entrega lista para GlotPress:** genera un archivo `.po` descargable y un resumen final con el conteo de cadenas traducidas y los términos específicos que conviene revisar manualmente.

## Estructura del repositorio

```text
wp-po-translator-es/
├── SKILL.md                      # Definición e instrucciones principales de la skill
├── references/
│   └── glosario-es-es.md         # Glosario ampliado oficial de WordPress Polyglots (es_ES)
├── README.md                     # Documentación de uso e instalación
├── CONTRIBUTING.md               # Guía para colaborar y ampliar el glosario
├── CHANGELOG.md                  # Historial de versiones
├── LICENSE                       # Licencia MIT
└── .gitignore                    # Exclusiones para archivos temporales y .po/.mo de prueba
```

## Instalación y uso

Esta skill sigue el formato estándar de **Agent Skills** (`SKILL.md` + `references/`), por lo que es compatible con asistentes de IA que soporten skills personalizadas (Gemini, Claude Code, Cursor, Codex, entre otros).

### Opción 1: Instalar en asistentes con soporte de carpeta de skills

Clona este repositorio dentro del directorio de skills de tu herramienta:

```bash
git clone https://github.com/jesusnunolt/wp-po-translator-es.git
```

Asegúrate de mantener juntos `SKILL.md` y la carpeta `references/glosario-es-es.md`.

### Opción 2: Importar manualmente en tu asistente de IA

Si tu plataforma permite crear skills mediante carga de archivos o texto:

1. Carga `SKILL.md` como archivo principal de instrucciones de la skill.
2. Adjunta `references/glosario-es-es.md` como archivo de referencia/conocimiento de la skill.

## Flujo de trabajo recomendado con `translate.wordpress.org`

1. **Exporta solo lo que necesitas desde GlotPress:**
   - Entra en el proyecto del plugin o tema en `translate.wordpress.org` (locale `es_ES`).
   - Aplica el filtro **Sin traducir (*Untranslated*)** (o **Difusas (*Fuzzy*)** si quieres revisarlas).
   - Exporta el archivo en formato **`.po`** (*Portable Object*). No uses `.mo`, ya que es binario y pierde los comentarios de contexto.
2. **Sube el `.po` a tu asistente con la skill activa:**
   - Ejemplo general:
     > *Traduce este archivo `.po` al español de España (`es_ES`), incluyendo las cadenas `fuzzy`, y devuélveme el archivo listo para subir a WordPress.*
   - Ejemplo solo para cadenas sin traducir:
     > *Traduce solo las cadenas marcadas como "untranslated" de este archivo `.po`.*
3. **Revisa el resumen final y el archivo `.po`:**
   - Comprueba especialmente los términos marcados en el apartado de revisión manual (nombres de plantillas, términos específicos del plugin o coincidencias con cadenas ya aprobadas).
4. **Importa en GlotPress:**
   - Sube el archivo `.po` resultante desde la opción **Importar traducciones** del proyecto en `translate.wordpress.org`.

> **Nota sobre buenas prácticas en Polyglots:** Aunque la skill aplica las guías de estilo y realiza validaciones técnicas, **revisa siempre las cadenas antes de importarlas o aprobarlas** en `translate.wordpress.org`, especialmente si eres PTE/GTE o traduces proyectos con terminología propia ya consolidada.

## Contribuciones

¿Quieres añadir nuevos términos al glosario `es_ES` o mejorar alguna regla? Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para ver cómo abrir una *issue* o una *pull request*.

## Referencias oficiales

- [WordPress Translate (GlotPress)](https://translate.wordpress.org/)
- [Glosario oficial de WordPress España (`es_ES`)](https://translate.wordpress.org/locale/es/default/glossary/)
- [Equipo global de WordPress Polyglots](https://make.wordpress.org/polyglots/)

## Licencia

Distribuido bajo licencia [MIT](LICENSE).
