# Guía del Model Context Protocol (MCP)

Una guía práctica para entender y usar el **Model Context Protocol** con GitHub y otras integraciones.

---

## ¿Qué es MCP?

El **Model Context Protocol (MCP)** es un estándar abierto que permite a aplicaciones (editores, asistentes IA, integraciones) conectarse a fuentes de datos y herramientas de forma uniforme. Con MCP, un asistente puede usar APIs de GitHub, bases de datos, sistemas de archivos y otros servicios sin que cada aplicación implemente cada integración por separado.

---

## Conceptos clave

| Concepto | Descripción |
|----------|-------------|
| **Servidor MCP** | Proceso que expone recursos y herramientas (p. ej. servidor de GitHub). |
| **Cliente MCP** | Aplicación que consume esos recursos (p. ej. Cursor, Claude Desktop). |
| **Herramientas (tools)** | Acciones que el servidor ofrece (crear repo, buscar código, etc.). |
| **Recursos (resources)** | Datos de solo lectura que el servidor expone (documentos, estado, etc.). |

---

## Configurar el servidor de GitHub en Cursor

1. **Habilitar el servidor**  
   En Cursor, el servidor de GitHub suele estar en *Settings → MCP* o en la configuración del proyecto.

2. **Autenticación**  
   La primera vez que uses herramientas de GitHub, puede que debas llamar a `mcp_auth` (o completar el flujo de login que te indique Cursor) para vincular tu cuenta.

3. **Herramientas típicas del servidor GitHub**  
   - `create_repository` – Crear un repositorio.  
   - `create_or_update_file` – Crear o actualizar un archivo en un repo.  
   - Búsqueda de código, issues, pull requests, usuarios.  
   - Gestión de branches y commits.

---

## Uso típico

- **Crear un repo:** usar `create_repository` con nombre, descripción y visibilidad.  
- **Añadir o editar archivos:** usar `create_or_update_file` con `owner`, `repo`, `path`, `content`, `message` y `branch`.  
- **Consultar datos:** usar las herramientas de búsqueda que exponga el servidor (código, issues, PRs, etc.).

---

## Recursos útiles

- [Model Context Protocol (modelcontextprotocol.io)](https://modelcontextprotocol.io/)  
- [GitHub MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/github)  
- [Documentación de GitHub sobre MCP](https://docs.github.com/en/copilot/concepts/about-mcp)

---

## Buenas prácticas

1. **Autenticación:** Mantén el servidor de GitHub autenticado para no tener que repetir el flujo cada vez.  
2. **Permisos:** Revisa qué permisos pide el servidor (repos, lectura/escritura) y limita al mínimo necesario.  
3. **Errores:** Si una herramienta falla, revisa el mensaje de error; suele indicar permisos, formato de parámetros o estado del repo.

---

*Guía creada para uso con MCP y GitHub.*