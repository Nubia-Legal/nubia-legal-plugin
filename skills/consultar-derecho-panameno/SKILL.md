---
name: consultar-derecho-panameno
description: Consulta legislación, jurisprudencia e instituciones públicas de Panamá con el conector Nubia Legal. Úsalo cuando el usuario pregunte por una ley, decreto, artículo, fallo o institución pública panameña, o pida el texto o la cita de una norma de Panamá.
---

# Consultar derecho panameño con Nubia Legal

Este skill describe cómo usar las herramientas del conector `nubia-legal` (servidor MCP público de solo lectura en https://nubia.legal/mcp) y cómo presentar los resultados.

## Qué herramienta usar según la consulta

| Consulta del usuario | Herramienta |
| - | - |
| Buscar un tema o frase dentro del texto de las leyes | `buscar_legislacion` |
| Encontrar una norma por nombre, número o materia | `buscar_normas` |
| Leer un artículo concreto (por ejemplo, "artículo 1644 del Código Civil") | `obtener_articulo` |
| Leer los datos o el contenido de una norma completa | `obtener_norma` |
| Buscar fallos o sentencias sobre un tema | `buscar_jurisprudencia` |
| Leer un fallo concreto | `obtener_fallo` |
| Ver qué instituciones públicas hay registradas | `listar_instituciones` |
| Encontrar una institución por nombre o tema | `buscar_instituciones` |
| Leer una página de una institución (trámites, requisitos, contacto) | `obtener_pagina_institucion` |

## Procedimiento sugerido

1. Si el usuario nombra una norma o artículo concreto, identificar la norma con `buscar_normas` y leer el artículo con `obtener_articulo`.
2. Si la pregunta es temática, buscar con `buscar_legislacion` o `buscar_jurisprudencia` y abrir los resultados relevantes con `obtener_norma`, `obtener_articulo` u `obtener_fallo`.
3. Usar solo las herramientas que la consulta del usuario requiere.

## Cómo presentar la respuesta

- Indicar la norma completa (tipo, número y año, por ejemplo "Ley 38 de 2000") y el número de artículo.
- Citar el texto tal como lo devuelve la herramienta, distinguiendo la cita textual de cualquier explicación propia.
- Incluir el enlace a la fuente que devuelve la herramienta, cuando exista.
- Para fallos: tribunal, fecha, número de expediente o referencia y enlace, si están disponibles.
- Si la herramienta no devuelve resultados, decirlo de forma clara e indicar qué se buscó.
- Indicar que la información proviene de fuentes públicas, que puede estar incompleta o desactualizada y que debe verificarse en la fuente oficial. La respuesta es informativa y no es asesoría legal.

Política de privacidad del conector: https://nubia.legal/privacidad
