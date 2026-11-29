# Autoroles 🎭

Los autoroles permiten que cada persona se añada o quite un rol
mediante botones o reacciones en un mensaje del servidor.

## Antes de empezar

Necesitas un mensaje con embed. Puedes enviarlo desde el editor
de embeds de Sayuki o elegir uno existente.

Copia la **ID del mensaje** o su enlace.
El embed no tiene un ID separado.

Para copiar IDs, activa en Discord:
**Ajustes → Avanzado → Modo desarrollador**.

Después abre el menú del mensaje y selecciona
**Copiar ID del mensaje**.

## Configurar desde el dashboard

La configuración está reservada a administradores.

1. Abre **Comunidad → Autoroles**.
2. Pulsa **Nuevo**.
3. Selecciona el canal del mensaje.
4. Pega la ID o el enlace y pulsa **Cargar mensaje**.
5. Elige **Botones** o **Reacciones con emoji**.
6. Añade los roles y sus opciones.
7. Revisa la vista previa.
8. Pulsa **Guardar configuración**.
9. Pulsa **Aplicar al mensaje** para activarlos.

Guardar conserva la configuración.
Aplicar actualiza los controles del mensaje, conservando el embed.

## Modo botones

Cada opción puede tener:

- Un rol.
- Texto para el botón.
- Un emoji opcional.
- Color azul, gris, verde o rojo.

Al pulsar el botón se añade el rol.
Al volver a pulsarlo se quita.

Sayuki solo puede editar los botones de sus propios mensajes.
Los mensajes con controles de otras funciones pueden rechazarse
para evitar sobrescribirlos.

## Modo reacciones

Cada rol necesita un emoji distinto.

- Añadir la reacción da el rol.
- Retirar la reacción quita el rol.

Este modo también puede usarse en mensajes con embed de otros autores,
si Sayuki tiene acceso y los permisos necesarios.

## Emojis disponibles

Puedes usar:

- Emojis normales: `🎮`, `❤️`, `🌸`.
- Códigos estándar: `:heart:` o `:video_game:`.
- Emojis disponibles del servidor: `:nombre_exacto:`.
- El formato completo: `<:nombre:ID_DEL_EMOJI>`.
- Para animados: `<a:nombre:ID_DEL_EMOJI>`.

Los formatos con ID son ejemplos: debes reemplazarlos por
el emoji real que copiaste de Discord.

Si varios emojis comparten nombre, utiliza su formato completo.
Para usar uno externo, Sayuki debe tener acceso a él y permiso
de **Usar emojis externos** en el canal.

## Permisos necesarios

Sayuki necesita **Administrar roles**.

Los roles que asigne deben:

- Estar debajo de su propio rol.
- Ser editables y no automáticos.
- No conceder permisos de administración o moderación.

Para las reacciones también necesita acceso al canal,
**Añadir reacciones** y **Leer historial de mensajes**.

## Desactivar autoroles

Desactivar una configuración impide seguir usando sus asociaciones.

Esto no quita los roles que las personas ya recibieron.
Los controles antiguos pueden seguir visibles en el mensaje.

## Comandos disponibles

También puedes configurar autoroles con:

- `/aroles crear`
- `/aroles opcion`
- `/aroles editar`
- `/aroles publicar`
- `/aroles lista`
- `/aroles quitar`
- `/aroles eliminar`

El **ID de la configuración** que devuelve Sayuki es distinto
de la **ID del mensaje de Discord**.

Después de cambiar opciones con comandos,
usa `/aroles publicar` para aplicarlas.

## No se asigna el rol

Revisa la jerarquía, los permisos de Sayuki y que hayas pulsado
**Aplicar al mensaje** después de guardar.

Si utilizas botones, comprueba que el mensaje lo haya enviado Sayuki.

[Volver a las guías](README.md)
