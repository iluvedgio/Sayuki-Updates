# Bienvenidas y embeds 💌

Personaliza los mensajes de llegada y crea embeds para tu servidor.

## Configurar una bienvenida

1. Abre **Dashboard → Comunidad → Bienvenidas**.
2. Selecciona el canal.
3. Activa las bienvenidas.
4. Elige el formato.
5. Personaliza el mensaje y su apariencia.
6. Guarda los ajustes.

## Formatos disponibles

### Imagen de bienvenida

Genera una tarjeta con avatar, nombre y mensaje.

Puedes ajustar posiciones, tamaños, colores y fondo
desde **Diseñar la tarjeta**.

La tarjeta se genera como **PNG fijo**:
no conserva animación ni interpreta Markdown.

### Embed

Envía un mensaje con formato de Discord y una imagen o GIF.

Es la opción adecuada si quieres conservar un GIF animado
o utilizar negritas, cursivas y otros formatos compatibles.

## Variables de bienvenida

Puedes incluir:

- `{user}`
- `{username}`
- `{server}`
- `{memberCount}`

Sayuki sustituye estas variables por los datos
del miembro y del servidor.

## Diseñar la tarjeta

Abre **Diseñar la tarjeta** para ajustar sus elementos.

Puedes activar las guías para arrastrar el avatar y el texto.
Las guías son transparentes y están apagadas por defecto.

Para revisar el resultado sin guías, desactívalas.

## Vista previa y prueba

- **Vista previa real:** genera el resultado con tu perfil
  y los ajustes actuales.
- **Enviar prueba al canal:** publica una prueba
  en el canal seleccionado.
- **Guardar bienvenida:** conserva la configuración.

Son acciones distintas. Revisa el canal antes de enviar.

La demostración sin iniciar sesión no publica mensajes
en un servidor real.

## Crear un embed

1. Abre **Editor de embeds**.
2. Escribe el contenido que necesites:
   título, descripción, campos y pie de página.
3. Ajusta color, imagen y miniatura.
4. Revisa la vista previa.
5. Selecciona el canal y envía el mensaje.

Guardar un borrador no publica el embed.

## Formato de texto

En los campos compatibles puedes usar formato de Discord:

- `**texto**` para negrita.
- `*texto*` para cursiva.
- `__texto__` para subrayado.
- `~~texto~~` para tachado.
- `[texto](https://ejemplo.com)` para enlaces.

La apariencia puede variar según el campo de Discord.
El modo tarjeta de bienvenida no interpreta estos formatos.

## Imágenes y GIFs

Utiliza una URL HTTPS directa al archivo,
no el enlace de una página que lo muestra.

El archivo debe seguir disponible y ser accesible.
Algunos enlaces de imágenes pueden caducar.

## Editar un embed publicado

1. Selecciona el canal del mensaje.
2. Pega su ID o enlace en el editor.
3. Pulsa para cargar el mensaje.
4. Modifica el contenido.
5. Pulsa **Guardar cambios en el mensaje**.

Sayuki puede editar los mensajes que ella envió.
No puede modificar el texto de otros usuarios.

Guardar el borrador no cambia el mensaje publicado.

## Si la prueba no se envía

Revisa los permisos de Sayuki en el canal:

- Ver canal.
- Enviar mensajes.
- Insertar enlaces.
- Adjuntar archivos para las tarjetas de imagen.

Si una imagen no carga, comprueba su enlace
y vuelve a generar la vista previa.

[Volver a las guías](README.md)
