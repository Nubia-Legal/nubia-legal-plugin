# Cómo subir Nubia Legal al directorio de Claude (guía para Henry)

Son dos envíos en https://claude.ai/directory/manage: primero el conector (el servidor https://nubia.legal/mcp) y luego el plugin (esta carpeta). No envíes nada hasta tener el OK final.

## A. Subir la carpeta a GitHub (privado primero)

1. Instala GitHub CLI si no lo tienes (`winget install GitHub.cli`) y entra: `gh auth login`.
2. Desde esta carpeta (C:\Users\Henrry Isaac Durán\nubia-legal-plugin) crea el repo privado y súbelo:
   `gh repo create nubia-legal-plugin --private --source . --remote origin --push`
3. Escribe tu usuario de GitHub en `.claude-plugin/plugin.json` (campo `repository`, hoy dice TU_USUARIO_GITHUB), y haz commit y push:
   `git add -A && git commit -m "Ajustar URL del repositorio" && git push`
4. En claude.ai, conecta tu cuenta de GitHub (el portal te lo pide) e instala la app "Claude GitHub App" en ese repositorio (el portal te da el enlace). Acepta el aviso de que el código privado se sube a Anthropic para escaneo.
5. Cuando el plugin esté aprobado, pasa el repo a público (obligatorio para publicar):
   `gh repo edit TU_USUARIO/nubia-legal-plugin --visibility public --accept-visibility-change-consequences`
   Luego en el portal pulsa "Check for new commits".

## B. Envío 1: conector MCP (Submit new > MCP connector)

| Campo | Qué poner |
| - | - |
| URL del servidor | https://nubia.legal/mcp |
| Nombre | Nubia Legal: Derecho Panameño |
| Autenticación | Ninguna (servidor público de solo lectura) |
| Descripción corta | Consulta leyes, artículos, fallos e instituciones públicas de Panamá con enlace a la fuente. |
| Descripción larga | Nubia Legal conecta Claude con una base de legislación, jurisprudencia e instituciones públicas de Panamá. Permite buscar normas por nombre, número o tema, leer artículos concretos, consultar fallos y encontrar páginas de instituciones públicas. Todas las herramientas son de solo lectura, no requieren cuenta y devuelven el texto con la referencia de norma, artículo y enlace a la fuente. Los datos provienen de fuentes públicas; la información es orientativa y no constituye asesoría legal. |
| Idioma | Español |
| Sitio web | https://nubia.legal |
| Política de privacidad | https://nubia.legal/privacidad |
| Soporte | soporte@nubia.legal |
| Herramientas | 9, todas de solo lectura: buscar_legislacion, buscar_normas, obtener_articulo, obtener_norma, buscar_jurisprudencia, obtener_fallo, listar_instituciones, buscar_instituciones, obtener_pagina_institucion |
| Ejemplos de prompts | "¿Qué dice el artículo 1644 del Código Civil de Panamá?" / "Busca fallos sobre contratos de arrendamiento" / "¿Qué institución atiende reclamos de consumidores?" |

Guía del conector: https://claude.com/docs/connectors/building/submission.md

## C. Envío 2: plugin (Submit new > Plugin bundle)

1. Repository: `TU_USUARIO/nubia-legal-plugin`. Plugin path y branch: déjalos vacíos.
2. Pulsa Validate. No debe haber hallazgos "Blocking". Si salen, avísame y los corrijo.
3. Listing details: se leen solos de `plugin.json` y README.md (nombre `nubia-legal`, descripción corta ya incluida).
4. Data handling (respuestas sugeridas):
   - ¿Lee o guarda datos personales? No.
   - ¿Envía datos a servicios distintos de sus conectores declarados? No (solo las consultas de búsqueda a nubia.legal/mcp, que es el conector declarado).
   - ¿Cuánto conserva datos? Registro técnico de uso por 90 días.
   - ¿Está dirigido a menores de 18? No: es una herramienta de consulta jurídica para adultos.
5. Compliance: contacto soporte@nubia.legal y marca las 4 casillas.
6. Review and submit: deja "GitHub push webhook" y pulsa "Submit for review".

## D. Antes de enviar, confirma

- soporte@nubia.legal ya recibe correo.
- https://nubia.legal/privacidad tiene la sección "Plugin y conector MCP".
- El otro agente terminó de poner `title` a las 9 herramientas del servidor.
- Revisaste el README y el skill y diste el OK.
