# Nubia Legal: Derecho Panameño

Plugin de Claude que conecta con el servidor MCP público de Nubia Legal (`https://nubia.legal/mcp`) para consultar legislación, jurisprudencia e instituciones públicas de Panamá.

## Qué hace

Cuando el usuario pregunta por una ley, un artículo, un fallo o una institución pública panameña, Claude puede usar las herramientas del servidor para buscar el texto en la base de Nubia Legal y mostrar la norma, el artículo y el enlace a la fuente. Todas las herramientas son de solo lectura: el plugin no crea, modifica ni borra nada.

## Herramientas del conector

| Herramienta | Para qué sirve |
| - | - |
| `buscar_legislacion` | Busca texto en la legislación panameña |
| `buscar_normas` | Busca normas (leyes, decretos, resoluciones) por nombre, número o tema |
| `obtener_articulo` | Devuelve el texto de un artículo de una norma |
| `obtener_norma` | Devuelve los datos y el contenido de una norma |
| `buscar_jurisprudencia` | Busca fallos y sentencias |
| `obtener_fallo` | Devuelve el contenido de un fallo |
| `listar_instituciones` | Lista las instituciones públicas registradas |
| `buscar_instituciones` | Busca instituciones públicas por nombre o tema |
| `obtener_pagina_institucion` | Devuelve el contenido de una página de una institución |

## Cómo usarlo

Instale el plugin y haga preguntas en lenguaje natural, por ejemplo: "¿Qué dice el artículo 1644 del Código Civil de Panamá?" o "Busca fallos sobre contratos de arrendamiento". El skill incluido (`consultar-derecho-panameno`) describe qué herramienta corresponde a cada tipo de consulta y cómo presentar la cita.

## Datos y privacidad

- El servidor es público, de solo lectura y no requiere cuenta ni inicio de sesión.
- Las consultas que usted escribe (por ejemplo, el texto de búsqueda o el número de un artículo) se envían a `https://nubia.legal/mcp`. El plugin no envía datos a ningún otro servicio ni guarda nada por su cuenta.
- El servidor conserva un registro técnico de uso por 90 días.
- No escriba datos personales ni información confidencial en las búsquedas.
- Política de privacidad: https://nubia.legal/privacidad (sección "Plugin y conector MCP").

## Límites

- Esto no es asesoría legal ni crea una relación abogado-cliente. Verifique siempre el texto en la fuente oficial (Gaceta Oficial u organismo emisor) antes de usarlo en un trámite o proceso.
- Los datos provienen de fuentes públicas y pueden estar incompletos o desactualizados.

## Soporte

Correo: soporte@nubia.legal. Sitio: https://nubia.legal

## Licencia

MIT. Consulte el archivo `LICENSE`.
