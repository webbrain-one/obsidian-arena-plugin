# Plugin de Are.na para Obsidian

Permite guardar bloques de [Are.na](are.na/about) como notas de Obsidian.

![demo](./.github/demo.gif)

[Instalar aquí](https://obsidian.md/plugins?id=arena)

## Características

> [!IMPORTANT]
> Si deseas guardar bloques privados, necesitas [crear un token de acceso personal](#create-your-arena-personal-access-token)

- Local first: guarda bloques de Are.na en tus notas de Obsidian.
- Muestra bloques de Are.na en tus notas de Obsidian, bloque <-> nota.
- Soporte para todos los tipos de bloques.
- Abre fácilmente los bloques de Are.na en tu navegador.
- Sin DB -> el nombre del archivo es el id del bloque.

Si quieres ver alguna funcionalidad implementada, abre un issue o un PR.

## Uso

### Crea tu token de acceso personal de Are.na

1. Ve a [dev.are.na/oauth/applications](https://dev.are.na/oauth/applications) e inicia sesión con tu cuenta de Are.na (esta es la API oficial de Are.na).
   ![](./.github/ap.png)

2. Crea una nueva aplicación.
   ![](./.github/ap2.png)

- Ponle a la aplicación el nombre que quieras (ej. Obsidian plugin).
- Establece la redirect URI como `https://example.com` (no importa cuál sea).
- Envía (Submit).

3. Copia el `Personal Access Token` e ingrésalo en los ajustes del plugin.
   ![](./.github/ap3.png)

### Insertar bloque

1. Abre la paleta de comandos y busca `Insert Are.na block`.
2. ¡Listo! El bloque se insertará en tu nota actual (y se guardará localmente en la carpeta `are.na`).
